# Argumentative Progression

**Every sentence makes sense. Why is the paper still hard to follow?**

Argumentative Progression is an agent skill for planning, writing, and reviewing academic papers. It asks what a reader can conclude after each passage and why that conclusion matters later in the paper.

[Install](#install) · [Try it](#try-it) · [Read the skill](SKILL.md) · [Evaluate it](evaluation/README.md)

## What changes in a draft?

Consider a hypothetical study of two systems. Both timers start when a request is sent.

| System | Time to first data | Time to requested response |
|---|---:|---:|
| X | 10 ms | 80 ms |
| Y | 30 ms | 30 ms |

**Before**

> The two timing metrics yield different values. Selecting an appropriate metric is therefore important when evaluating performance.

The draft leaves the practical question open. Would the choice of metric change which system a reader selects?

**After**

> X returned its first data 20 ms earlier than Y, yet Y delivered the requested response 50 ms earlier than X. Choosing the system with the shortest time to first data would have selected the slower responder in this comparison.

The **intermediate conclusion** is that the ranking reverses. A comparison across the rows reveals it. The same table cannot tell us how often this happens. That distinction determines whether a paper needs another sentence or another experiment.

## Install

Clone this repository into the personal skills directory of the tool you use. Run one of these commands in a shell with Git installed.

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

Antigravity App and CLI also load skills from `$HOME/.agents/skills`; use `$HOME/.gemini/config/skills` if you use Antigravity IDE or want an Antigravity-only install.

For a manual installation, place [SKILL.md](SKILL.md) and the entire [references](references/) directory together in a folder called `argumentative-progression`. The skill consists of Markdown instructions. It requires no separate runtime or API key.

## Try it

Start a new session in your manuscript directory. Use `$argumentative-progression` in Codex, `/argumentative-progression` in Claude Code or the Antigravity app and CLI, or name the skill in your prompt. Replace the file names below with your own, or paste an excerpt.

```text
$argumentative-progression Review introduction.tex and results.tex for a
researcher in an adjacent field. Where does the paper first ask the reader
to accept a claim it has not established? Identify the smallest repair.
Leave the files unchanged.
```

| Task | Example request |
|---|---|
| [Design](references/design.md) | Given these notes, outline the strongest argument the evidence supports. Which details can move to an appendix, and what must stay? |
| [Writing](references/writing.md) | Draft two paragraphs that explain how the result changes the reader’s interpretation. Preserve the limitations and citation keys. |
| [Review](references/review.md) | Compare the question in the introduction with the answer in the conclusion. Separate missing explanations, missing evidence, and misplaced emphasis. |

You can ask for feedback in one language and manuscript prose in another. The [contrast cases](references/contrasts.md) illustrate decisions across empirical, mathematical, and qualitative work.

## How it works

1. Establish the intended reader and the question the paper promises to answer.
2. Work backward from the claim to identify what would justify it. Read the evidence independently to find implications, including ones that challenge the claim.
3. Check each inference. Keep independent lines of evidence when each resolves a distinct uncertainty.
4. Test what readers would lose if a passage were compressed. Keep decisive qualifications near the claims they limit.

The skill can help identify what a given draft establishes. It cannot recover missing observations or verify a source it has not seen. The [evaluation guide](evaluation/README.md) provides a small comparison protocol and synthetic tasks. No controlled improvement in manuscript quality is claimed.

## Further reading

- [Saadat-Yazdi and Wagemans, *Finding the Missing Link*](https://doi.org/10.1007/s10503-025-09682-z) on reconstructing implicit steps in an argument.
- [Gallagher, *The orbital argumentation of AI writing*](https://meresophistry.substack.com/p/seeking-human-traces-in-ai-writing) and [Rettberg, *LLMs are metaphor machines*](https://doi.org/10.1007/s00146-026-03310-4) on orbital argumentation, where prose repeatedly approaches a point without resolving it.
- [Queiroz Da Silva et al., *Process-Oriented Evaluation of AI-Assisted Scientific Writing*](https://arxiv.org/abs/2606.15583) on sentence-level and discourse-level features of scientific abstracts.
- [Purdue OWL, *Toulmin Argument*](https://owl.purdue.edu/owl/general_writing/academic_writing/historical_perspectives_on_argumentation/toulmin_argument.html) on the warrant connecting evidence to a claim.

## Feedback and license

[Open an issue](https://github.com/kosh7707/argumentative-progression/issues) with a short, shareable example, the expected judgment, and what the agent produced. Please use synthetic or anonymized material.

Released under the [MIT License](LICENSE).
