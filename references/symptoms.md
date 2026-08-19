# Symptom → mechanism

Read the row that matches what you actually observed, not what you suspect. Each row names the
cheapest discriminating check — the one that separates two causes producing identical output.

---

## The model ignores the instruction

**Same answer to different questions over one long input.**
The instruction is at the bottom of a long input and is the only instruction in the prompt.
→ Check: ask the same question against a 3-paragraph excerpt. If that answers correctly, it is
position, not length, and not the model.
→ Fix: task first, data, task reminder; or keep data first and put a pointer in system.

**It obeys on short inputs and drifts on long ones.**
Same class. Position effects are strongest exactly where the input is homogeneous and long.

**It follows some instructions and not others.**
Contradictory or vague instructions are worse than absent ones — a reasoning model spends its budget
reconciling them. Grep your assembled prompt for two rules that can both apply to one field.

## The output is wrong in form

**`JSONDecodeError`, unterminated string, output stops mid-token.**
Truncation by `max_tokens`. The grammar guaranteed a valid *prefix*, not a finished document.
→ Check: `finish_reason` and `completion_tokens` — at the limit exactly? Log the tail of the raw,
not just the head; the tail is what tells truncation from garbage.
→ Fix: bound the output in the *schema* (list cap, string lengths). Raising the token limit alone
usually just moves the wall. Salvage whole elements only if elements are independent.

**Valid JSON, but a field holds an invented id / a value outside your vocabulary.**
The field is a free string in the schema sent to the engine.
→ Fix: `enum`. It makes the wrong value unrepresentable. Keep code validation as the second belt.

**The list is far longer than the prompt asked.**
A prose cap. Models ignore prose caps on long inputs (measured: 134 items against "at most 25").
→ Fix: `maxItems`. Then verify it actually applies — it is dropped silently for fine-tuned models on
some providers.

**A schema field name or placeholder text appears in user-facing output.**
The decoder looped in an unbounded string field.
→ Fix: `maxLength` stops the loop, `minLength` kills `"$"`/`","` placeholder items. Choose the bound
from real data — measure the shortest legitimate value and leave a gap.

**Empty `content` with no error.**
Reasoning consumed the whole token budget. Route it through your malformed-output path (log + retry),
never treat it as a valid empty answer.

## Reasoning behaves oddly

**Turning reasoning on changes nothing.**
Most likely it never ran. Under structured output the grammar engine skips constraining until the
reasoning end-token, and without a reasoning parser configured the two features cancel.
→ Check: count tokens in the reasoning block. One such run produced 19.
→ Fix: configure the reasoning parser; some models additionally need an explicit
"enable structured outputs in reasoning mode" flag.

**Asking for shorter/longer reasoning does nothing.**
Budget is not promptable. Use the API parameter if the provider has one; otherwise route: sample two
cheap non-thinking drafts, and spend budget only where they disagree.

**More reasoning makes the answer worse.**
Real and documented — continued reasoning can destabilise an already-correct trajectory. Stopping at
the first correct prefix has been measured to beat standard reasoning by up to 21%.

## Quoting and grounding fail

**Quotes are plausible but not found in the source by exact match.**
Either temperature is too high (the model paraphrases instead of copying), or the prompt never said
the match must be exact.
→ Fix: lower temperature for extraction regardless of the vendor's general recommendation, and state
the acceptance rule in the prompt.

**Timestamps / offsets / ids are fabricated.**
You asked for something not printed in the input. Remove the field; reconstruct it in code from an
identifier the model *can* copy (line number, index).

**The model prints an id where a name belongs.**
It was given the id and not the name. Check the assembled prompt before theorising about laziness.

## Results are unstable

**Same code, same input, different number.**
→ First check the *instrument*: re-score stored outputs with the current scorer. Reproduces? The
scorer is clean, variance is upstream in generation.
→ Then check aggregation order: `max(set(...))`, `argmax`, `sorted` with an incomplete key. A tie is
resolved by iteration order, which varies between processes. Fix with an explicit secondary key —
disabling hash randomisation only masks it.
→ Then check the join key is unique before trusting any delta.

**Two runs of an unchanged serving differ by several points.**
Batch composition. Other users' concurrent requests are a hidden input; a fixed seed does not remove
them. Pin the run: fixed seed, serial client, cold start. Compare only within one pinned mode.

**A quality gate flips verdict without a code change.**
Your threshold is inside the noise band. Measure the band with two identical runs before treating any
verdict as evidence. A single run cannot pass or fail such a gate honestly.

**Improvement appears and disappears between runs.**
Report three numbers instead of a mean: stable-slice size across N≥5 seeds, stable-slice accuracy,
unstable fraction. A mean over a reliable core plus a coin-flip tail describes neither.

## An experiment says "no effect"

Before believing it, in this order:

1. **Did the mechanism fire?** Print its counter. Unfired and ineffective look identical.
2. **Is the effect larger than your noise?** Two baseline runs give the minimum detectable effect.
3. **Are the arms comparable?** Same run mode, same prompt path, same verification path. Differing
   verifiers have produced fake "model differences".
4. **Did you change more than one thing?** Input, flag and scorer moving together yields a confounded
   result that cannot be attributed.

Only then is "no effect" a finding rather than a measurement failure.

## Costs surprise you

**Input token bill scales with number of calls over one document.**
Prefix cache is dead. Something varying sits before the long data — a timestamp, an id, reordered
JSON keys, a per-call instruction, a tool definition that changes.
→ Check with an instrument that can report non-zero. On self-hosted vLLM V1 the usage field
`prompt_tokens_details.cached_tokens` is **never populated** (issue #44961, v0.22.1), so it reads a
flat 0 whether the cache works or not — read `/metrics` (`vllm:prefix_cache_hits_total` /
`vllm:prefix_cache_queries_total`) instead. On hosted APIs the usage field is real.
→ Note it is a *token-prefix* match at block granularity: "mostly the same" text buys nothing past
the first differing block.

**Cache hit rate is low even though the prompts really are identical.**
Two usual causes, and they need different fixes.
→ Concurrency: N identical calls launched together each compute the full prompt, because none has
written its blocks yet. Serialise them, or accept the miss as the price of throughput — decide it
deliberately.
→ Eviction: many different long prefixes share one KV pool and evict each other LRU before reuse.
More stable prefix does not help here; fewer distinct hot prefixes does.

**A deliberately disabled cache looks like a regression.**
Determinism-oriented run modes often disable prefix caching on purpose, because cache interactions
feed run-to-run variance. Check the serving flags before "fixing" the cost of a gate run — restoring
the cache there buys money and gives back the noise the pinned mode existed to remove.
