# Prompt construction

Rules for constructing and debugging a prompt sent to an LLM API, where every rule carries the
measurement that justifies it.

A prompt is not a request to a helpful colleague. It is a construction with four measurable
properties: where attention goes, what the decoder is physically allowed to emit, what survives for
tomorrow's post-mortem, and what you actually measured when you said it improved.

The numbers come from one production pipeline: a small self-hosted model behind vLLM, scoring long
documents against a fixed checklist, around twenty structured calls over one document. Read them as
evidence that a mechanism exists, then re-measure the magnitude on your own stack. That is the whole
method here.

## The one rule that outranks the rest

**Before reading any A/B result, measure that the mechanism fired at all.** An ineffective mechanism
and an unfired mechanism produce identical metrics. Reasoning enabled under a strict schema once
produced 19 reasoning tokens in a whole run, together with a perfectly honest-looking "no effect"
verdict.

## What's inside

| File | Contents |
|---|---|
| [`SKILL.md`](SKILL.md) | Eight sections: instruction order and prefix cache, grammar over prose, copy-vs-compose fields, abstention, reasoning and sampling, what to log, measurement, repair by taxonomy. Plus a pre-ship checklist. |
| [`references/symptoms.md`](references/symptoms.md) | Symptom to mechanism. Read the row matching what you observed; each names the cheapest check that separates two causes producing identical output. |

## Use it as a Claude Code skill

```bash
git clone https://github.com/r-ms/prompt-construction.git \
  ~/.claude/skills/prompt-construction
```

Claude Code loads it on its own when a task involves writing or debugging a prompt, a response
schema, or sampling parameters. To invoke it deliberately, ask for the `prompt-construction` skill by
name. Works the same in a project directory under `.claude/skills/`.

## Use it without Claude Code

`SKILL.md` reads as a standalone document. Two entry points:

- Shipping a prompt: work through **Before you ship a prompt** at the bottom, then read the section
  behind any item you cannot check off.
- Something is misbehaving: start from `references/symptoms.md` and follow the mechanism it names.

## Sources

Vendor documentation is quoted verbatim (Anthropic, OpenAI, Google, Qwen, vLLM, Thinking Machines),
with the disagreements left visible rather than resolved. Where three vendors give three different
answers about instruction placement, that is the finding.

Measured numbers are from my own pipeline and belong to my stack. Single-question and
single-criterion results are labelled as such, because they show a mechanism exists without
establishing its size anywhere else.

## License

MIT. If a rule here saves you a bad conclusion, I would like to hear which one.
