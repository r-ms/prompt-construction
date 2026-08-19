---
name: prompt-construction
description: "Rules for constructing and debugging a prompt sent to an LLM API — where the instruction goes relative to long data, structured output and grammars, reasoning control, sampling and seeds, what to log, and how to tell whether a change actually helped. Every rule carries the measurement that justifies it. TRIGGER — read BEFORE writing or editing any prompt string, JSON/response schema, or sampling parameters sent to a model, and whenever an LLM call misbehaves: instruction ignored, wrong or invented field, malformed or truncated JSON, list longer than asked, unstable results between runs, an A/B that shows no effect, or a quality gate that flips verdict without a code change. SKIP only when the task involves no LLM call at all."
---

# Prompt construction

A prompt is not a request to a helpful colleague. It is a construction with four measurable
properties: **where attention goes**, **what the decoder is physically allowed to emit**, **what
survives for tomorrow's post-mortem**, and **what you actually measured** when you said it improved.

Every number below is measured, not folklore. They come from one production pipeline: a small
self-hosted model behind vLLM, scoring long documents against a fixed checklist, ~20 structured
calls over one document. Read them as evidence that a mechanism exists, and re-measure the
magnitude on your own stack — that is the whole method this file teaches.

---

## The one rule that outranks the rest

**Before reading any A/B result, measure that the mechanism fired at all.**

An ineffective mechanism and an unfired mechanism produce identical metrics. Separate them with a
direct observation, always cheap:

| Turned on | Print this before believing anything |
|---|---|
| reasoning / thinking | tokens actually produced in the reasoning block |
| prefix cache | server-side hit counters — **not** `cached_tokens`, see §1 |
| list cap in grammar | how many responses came back *exactly* at the cap |
| tool / function | call count |
| structured output | did any request fall back to non-strict mode |

Measured: `enable_thinking` under structured output is silently choked by xgrammar without
`--reasoning-parser` — the placebo run produced **19 reasoning tokens** and a perfectly honest-looking
"no effect" verdict. vLLM documents the cause: the engine "will use `end_token_id` to check if the
reasoning content is present … and skip the structured output if it is the case".

---

## 1. Order: two classes of instruction, not one

Split every prompt into two kinds and place them differently:

- **Class A** — who you are, what is forbidden, output format. → **system / very top**.
- **Class B** — the specific question about *this* data. → **after the data**.

The failure everyone hits is class B standing alone at the bottom of a long input.

**Measured (a 10B MoE model, ~1800-token document, 15 sections):** the shape `DOCUMENT … TASK`
returned the same canned answer to all four different questions. The same input trimmed to 3
sections answered correctly — so it was position, not length, and not model weakness. Fix
`TASK → DOCUMENT → TASK REMINDER`: 3 of 4 questions repaired.

Vendors disagree, and the disagreement is real — do not inherit it, measure it:

| Source | Verbatim |
|---|---|
| Anthropic | "Put longform data at the top … Queries at the end can improve response quality by up to 30 percent in tests" |
| OpenAI (GPT-4.1) | "place your instructions at both the beginning and end … better than only above or below. If you'd prefer to only have your instructions once, then above the provided context works better than below" |
| Google | "supply all the context first. Place your specific instructions or questions at the very end" + "Place essential behavioral constraints, role definitions (persona), and output format requirements in the System Instruction" |
| OpenAI, on itself | "the exact optimal content and order may vary by which model you are using" |

**Prefix cache is the counterweight — but it is not a "longer prefix is better" lever.** A
byte-identical `system + long data` prefix is computed once and reused; anything varying placed
*before* the data moves the reuse boundary to position zero. The quantity to maximise is
**shared tokens × number of reuses**, not prefix length. Four bounds, all from vLLM's own docs:

- **Prefill only.** "APC only reduces the time of processing the queries (the prefilling phase) and
  does not reduce the time of generating new tokens (the decoding phase)." The payoff scales with the
  prompt-to-output ratio — large for long-document extraction, negligible for long generations.
- **Block granularity, full blocks only.** "We only cache full blocks." So what matters is *where the
  divergence point sits*, not how much text is "mostly the same": one varying byte early discards
  everything after it, and a partial trailing block never caches. Push the stable/varying boundary as
  far down as possible and keep everything above it byte-identical.
- **Cached blocks are evicted LRU from the same KV pool.** Many *different* long prefixes compete and
  thrash — you pay memory for blocks evicted before reuse. This is the case where a longer stable
  prefix is actively worse.
- **Concurrent identical requests all miss.** N byte-identical calls launched together each compute
  the whole prompt, because none has written its blocks yet. Serialising them trades throughput for
  hit rate — a real decision, not a detail.

Turning it on is safe — "APC in general does not reduce the performance of vLLM" — which is a
different claim from "a longer prefix is always better."

Cheap compromise that keeps both ordering and cache: leave data first, and put a *pointer* in
system — "the concrete task is at the end of the message; do only that."

Static content up, varying content down — that ordering rule comes from caching, and it is the exact
opposite of "instructions up" when your instruction varies per call.

**On hosted APIs the economics invert for low reuse:** a cache *write* is priced differently from a
read, so a prefix used once can cost more than not caching at all. There is a break-even number of
reuses — look it up for the provider instead of assuming. Self-hosted vLLM has no write surcharge;
you pay only GPU time.

Never assume the cache works — but pick an instrument that can report a non-zero.

> **Trap, measured in production.** A pipeline logged `usage.prompt_tokens_details.cached_tokens`
> per document and read **0.00% across 41 runs and 7.8M prompt tokens**. The cache was fine.
> vLLM's V1 OpenAI serving layer never populates `prompt_tokens_details` (open issue
> [#44961](https://github.com/vllm-project/vllm/issues/44961), affects v0.22.1), so
> `details.get("cached_tokens") or 0` reads an absent field as a real zero — an error that can only
> point one way and therefore looks like a finding. Prefix caching works at engine level; only the
> API field is missing.
> **Use the server's own counters instead** — `/metrics`: `vllm:prefix_cache_hits_total` and
> `vllm:prefix_cache_queries_total`. On hosted APIs the usage field is genuine; on self-hosted vLLM
> V1 it is not. Verify your instrument can emit a non-zero before believing a zero.

## 2. Form: grammar outranks prose

**Prose constraints are obeyed while convenient; schema constraints are obeyed always.**

Measured: a prose cap "return at most 25" sat in the prompt for months and returned **134 items** on
a long input. `maxItems` in the schema stops generation physically.

- Cap list length, enumerate allowed ids, and bound string lengths **in the schema**, not in prose.
  An `enum` makes a wrong id unrepresentable; a `maxLength` stops a looping decoder — one loop put a
  schema field name into a bullet of a customer-facing report.
- Grammar is the first belt, code validation the second. **And**, not or — grammar cannot tell a
  correct id from an incorrect one, only an absent one from a present one.
- **A grammar guarantees a valid PREFIX, not a finished document.** Truncation by `max_tokens`
  yields schema-conformant, unparseable output. OpenAI documents it as a normal response state
  (`incomplete_details.reason === 'max_output_tokens'`). Raising the limit is not the fix — the same
  input then produced 23558 characters and hit the new limit too.
- Salvage whole elements from a truncated list **only when elements are independent**. Where the
  answer is a whole (a scored checklist, a plan), a partial answer is a wrong answer, not a smaller one.
- Constraints are not portable: OpenAI drops `minItems`/`maxItems` for fine-tuned models, silently.
  Verify with a run that deliberately violates the constraint.

**Schema key names are a second instruction channel.** Changing only key wording measurably moves
accuracy with prompt, model and decoding fixed (arXiv 2604.14862). Read your schema as text the model
obeys, not only as a data contract.

## 3. Make the answer a copy, not an invention

For every field, ask: is this **copied** from the input or **composed**?

- Anything that must be a fact has to be printed in the input in the form you ask back. Number the
  lines and ask for the line number.
- Anything the model will inevitably invent — timestamps, offsets, ids — **do not ask for at all**.
  Reconstruct in code from what it copied. One pipeline deliberately withholds word timestamps from
  the model for exactly this reason: shown them, it invents them.
- **Tell the model the rule that will reject its answer.** If code drops a span that is not an exact
  substring, say so in the prompt, in terms of the action: "copy character by character; a value not
  found by exact match is discarded automatically."
- **Before blaming the model, check the input contains what you asked it to print.** A digest carrying
  ids without names made synthesis invent names — 78 of 130 headings came back as bare numbers. Print
  the assembled prompt and look for the thing you want back.

## 4. Abstention is a first-class answer

Under a strict schema every field must be filled; if "I don't know" is unrepresentable the model
fills it with an invention. Three conditions, all required:

1. **Representable** — `null` or a dedicated value exists in the schema.
2. **Permitted** — the prompt names it an acceptable outcome.
3. **Handled** — code does something with it (demote the status, route to a human).

Never let uncertainty become a business status: "the model is unsure" and "this did not happen" read
identically to a user and mean opposite things. A logit gap is a cheap router — in one measurement
gate errors concentrated at gap ≤ 1.0 against a median of 6+ for correct decisions (thresholds are
model-specific, recalibrate).

## 5. Reasoning and sampling

- Reasoning is a **parameter**, not a request. Its *budget* is not promptable — models ignore "think
  less/more"; use the API parameter where one exists. Turning it on for one specific question doubled
  recall for one failure class (measured on a single question, not a claim about the whole task).
- **Sampling profiles belong to the task, not to the vendor.** Qwen states "DO NOT use greedy
  decoding" and recommends 0.6–0.7; an extraction pipeline runs 0.1, because 0.6 broke verbatim
  quoting — the model paraphrases and the exact-match check then drops it. Generation wants
  diversity; extraction does not.
- **Seed per vote.** N byte-identical prompts sharing one seed collapse voting into N copies of one
  sample — you get unanimity that means you counted the same thing three times. Offset by vote index:
  independent *and* reproducible.
- **A retry must re-roll the seed**, or it deterministically replays the same invalid output. Use
  strides that cannot collide across retry levels.
- A fixed seed alone does not give reproducibility — see §7.

## 6. Keep the signal you paid for

The parsed result is the tip. Store the rest, per attempt: **raw text before parsing**, structured
error, prompt hash, **schema hash**, usage, latency, parent node.

- The **schema hash** is what later separates "this raw is invalid under the *new* schema" from "this
  raw was invalid all along". Without it, every schema refactor retroactively poisons your archive.
- Degrade honestly: if you truncate a stored raw, keep its sha256 and true length, so later you know
  you lost data rather than the model being terse.
- Capture must be best-effort and unable to fail the run — latch it off on its own exception.
- Strip user data from validation errors (`include_input=False` and equivalents) — libraries embed the
  offending value by default, which is usually the payload you must not log.
- Pin provenance next to the run: prompt/registry version, hash of the reference data interpolated
  into the prompt, code revision. **A prompt's version must move when the data interpolated into it changes**, not only when
  the template string changes.
- Freeze a measured line byte-for-byte, with a comment naming the effect, the conditions, and what it
  does **not** fix. One such line is worth +28.6 pp of status accuracy for us; a well-meant rewording
  silently spends it.

## 7. Measurement — where most conclusions die

**Two runs minimum, and compare files, not printed summaries.** "The code did not change" and "the
result is the same" are different claims.

- One quality gate scored **64.84%** and **57.45%** on an unchanged serving; the two runs agreed on
  only 62.5% of items. The pass threshold sat *inside* the noise band, so it was measuring which way
  the noise leaned.
- Decompose noise instead of averaging it. Dominant and removable: batch composition — concurrency
  inside the measurement. Irreducible: kernel non-determinism. Pin the run (fixed seed, serial client,
  cold start) and treat the residual as your margin. **Numbers from different run modes are not
  comparable.**
- Why a seed is not enough, verbatim: "from the perspective of an individual user, the other
  concurrent users are not an 'input' to the system but rather a nondeterministic property"
  (Thinking Machines). At temperature 0 they observed **80 unique completions out of 1000**.
- **One mean can hide two populations.** Across 6 seeds only 60% of the scored items were stable;
  on the stable slice accuracy was 0.840, on the unstable slice 0.375 — a coin flip. Report
  stable-slice size, its accuracy, and the unstable fraction. Improvement means moving items out of
  the tail, not raising the mean.
- **Disagreement between samples is a strong error detector**: 57.1% error when votes split vs 21.7%
  when unanimous (p = 0.00006). Routing 28% of items catches 51% of errors. But read it from the
  **raw votes** — one common aggregation rule returns `is_disagreement=False` by construction under
  `minority_veto`, so the obvious field is a constant, and reading it yields a confident false zero.
- **Suspect the instrument before the subject.** Re-score *stored* outputs with the current scorer: if
  the number reproduces, the scorer is clean and the variance is upstream. And check any join key is
  actually unique (`len(keys) == len(set(keys))`) before trusting a delta — a non-unique key once
  handed us a plausible number of the opposite sign.
- Beware order-dependent aggregation: `max(set(...))`, `argmax`, `sorted` with an incomplete key.
  A tie is then broken by iteration order, which differs between processes.

## 8. Repair by taxonomy, never by tuning

Never reword a prompt until the metric improves — you learn nothing and it does not accumulate.
Group failures from traces into classes and treat each one at its mechanism:

| Failure class | Treatment | What does not work |
|---|---|---|
| did not find a fact that is present | enable reasoning for that question | asking it to "look carefully" |
| found it, assigned the wrong type | contrastive definitions + examples from gold cases | longer type descriptions |
| could not quote | repair the *representation* of the input + verify span in code | demanding verbatimness harder |
| gate decided by coin flip | route on model confidence | rewording the gate |

Measured on a single question, this catalogue moved accuracy 0.67 → 0.96. If one change improves
every class at once, you almost certainly measured noise.

---

## Before you ship a prompt

1. Two instruction classes, placed apart; a pointer at the top if the task sits at the bottom.
2. Every constraint that matters expressed in the schema; code validation still present.
3. Every field classified copy-vs-compose; invented fields removed and reconstructed in code.
4. Abstention representable, permitted, handled.
5. `raw`, `cached_tokens`, schema hash and prompt version logged per attempt.
6. Mechanism-fired counters printed for anything you switched on.
7. Baseline run recorded twice, so you know your minimum detectable effect before claiming one.

When debugging a specific misbehaviour, read `references/symptoms.md` — symptom → likely mechanism.
