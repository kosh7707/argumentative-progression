# Argumentative Progression

An agent skill for planning, drafting, revising, and reviewing academic papers. It focuses each passage on what a reader can conclude from the evidence and why that conclusion matters next.

## Before and after

**Before**

> Endpoint selection plays a vital role when evaluating system latency, and careful metric design is essential for fair comparison. Measured from request transmission under matched conditions, System X returned its first data in 10 ms and completed the requested response in 80 ms, whereas System Y took 30 ms for both. Because the two metrics yield notably different values, researchers should consider both timing definitions carefully when interpreting benchmark results.

**After**

> Measured from request transmission under matched conditions, System X returned its first data 20 ms earlier than System Y (10 ms vs. 30 ms), yet System Y delivered the requested response 50 ms earlier than System X (30 ms vs. 80 ms). Selecting the system with the shorter time to first data would therefore choose the slower responder in this comparison. How often this reversal occurs across workloads remains untested.

## When to use it

Invoke `$argumentative-progression` in Codex, `/argumentative-progression` in Claude Code or the Antigravity app and CLI, or name the skill in your prompt:

- **Revise a passage that circles or wanders into side cases** — *"Tighten `introduction.tex` and `results.tex` so each paragraph states what matters to the claim without adding unsupported detours. Keep citation keys, units, and LaTeX macros intact."*
- **Check whether a draft's argument holds up** — *"Review `introduction.tex` and `discussion.tex` for an adjacent-field researcher. Separate missing explanations from claims that need new evidence."*
- **Choose a central claim and plan from raw notes** — *"Compare the main claims these notes can support, outline the best-supported framing, and mark what can move to an appendix."*

You can request feedback in one language (for example, Korean) while keeping manuscript prose in another. For reviews or major reframings, run the skill in a fresh session (or an isolated subagent) on the saved files so earlier ideas from a long drafting thread do not anchor the judgment.

## Install

Clone into your tool's personal skills directory:

**[Codex](https://developers.openai.com/codex/skills/)**

```sh
git clone https://github.com/kosh7707/argumentative-progression.git "$HOME/.agents/skills/argumentative-progression"
```

**[Claude Code](https://code.claude.com/docs/en/skills)**

```sh
git clone https://github.com/kosh7707/argumentative-progression.git "$HOME/.claude/skills/argumentative-progression"
```

**[Antigravity](https://antigravity.google/docs/skills)**

```sh
git clone https://github.com/kosh7707/argumentative-progression.git "$HOME/.gemini/config/skills/argumentative-progression"
```

Antigravity App and CLI also load `$HOME/.agents/skills`; use `$HOME/.gemini/config/skills` for Antigravity IDE or an Antigravity-only install. For manual setup, copy [SKILL.md](SKILL.md) and [references/](references/) into a folder named `argumentative-progression`.

## Details

See [SKILL.md](SKILL.md) and [references/contrasts.md](references/contrasts.md) for the full editorial rules, [evaluation/](evaluation/README.md) for blinded smoke-test tasks, or [open an issue](https://github.com/kosh7707/argumentative-progression/issues) with a short synthetic example. Released under the [MIT License](LICENSE).
