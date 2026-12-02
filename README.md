# teach-me

A Claude Code skill that teaches technical topics like a demanding tutor. It doesn't stop at explaining.

- **Tiny worked examples**: every concept comes with numbers small enough to check by hand, then real-world numbers for back-of-envelope estimates.
- **Layered questions after each lesson**: *why*, *apply / compute*, *blind spot*, *bridge*, and *transfer* questions. Then it stops and waits for your answers.
- **Strict grading**: a 🟢 / 🟡 / ❌ verdict table. It recomputes your arithmetic, catches "right conclusion, wrong reason", and names misconceptions explicitly.
- **Re-tests, not re-reads**: a major misconception blocks progress until you pass a re-test with *new* numbers. Mistakes that recur across topics are tracked as weaknesses and re-tested later.
- **Learning log that proves what you know**: `learning_log/claims.md` tracks each "I can …" claim. A claim reaches `confirmed` only after you answer a transfer question about a case you haven't seen. The log is append-only, so you can see how your understanding changed.
- **Runnable labs** when a mechanism is easier to run than to read.

It teaches in your language (the skill itself is written in English).

## Install

Install for your user (all projects):

```bash
git clone <this-repo-url> ~/.claude/skills/teach-me
```

Or for one project: clone into `<project>/.claude/skills/teach-me`.

## Use

```
teach me how LLM inference works, from transformer to vLLM and prefill/decode disaggregation
```
```
教我 Kubernetes 的 scheduler，邊教邊出題考我
```

The skill also triggers on phrases like "grill me on X", "I want to really understand X", and "help me study X for an interview".

## Layout

```
SKILL.md                         the tutoring workflow
assets/templates/                learning-log templates (README, claims, note)
references/example-session.md    a condensed real session, used to calibrate format and strictness
```

## Credits

The learning log adapts the epistemic-provenance ideas of the *prove-it* research-log skill to learning: claims, append-only updates, and evidence before status changes. The questioning style is inspired by "grill me" interrogation-style tutoring.
