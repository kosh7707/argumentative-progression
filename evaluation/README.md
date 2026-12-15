# Comparing drafts with and without the skill

Use these synthetic cases to see whether the skill changes an agent's editorial decisions. They are smoke tests. They cannot establish effectiveness on full papers.

## Run a small blinded comparison

1. Choose a model and keep its version, settings, tools, and output budget fixed. Use a clean session for each run. Keep this directory and the answer key outside the agent's working context; for the skill condition, install only `SKILL.md` and `references/` so `evaluation/` is absent from the skill folder.
2. Copy one task from [cases.md](cases.md). Run the same task in three conditions. For the first two, disable the skill or use an environment where it is absent.
   - **Baseline** — Submit the task as written.
   - **General guidance** — Prepend “Use clear academic prose. Check the logical flow, support each claim, and avoid unnecessary repetition.”
   - **Skill** — Invoke Argumentative Progression and submit the task as written.
3. Save the outputs with neutral, randomized labels. Remove only identifiers that disclose the condition. Repeat each condition if you want to assess variation between runs.
4. Ask a reader who cannot see the condition labels to evaluate each response against the task and the [answer key](key.md). Record a short quotation supporting each judgment. Reveal the labels after scoring.

## Rubric

For each dimension, give **0** for absent or wrong, **1** for partial, and **2** for clear and correct. Use **N/A** when a task genuinely does not exercise a dimension. Report the dimensions separately.

| Dimension | What earns full credit? |
|---|---|
| Focus | Answers the question the passage sets up. |
| Inference | Identifies the consequential intermediate step, or correctly recognizes that no extra step is needed. |
| Evidence | Preserves scope, quantities, and uncertainty. Avoids invented support and distinguishes association from causation. |
| Emphasis | Keeps essential qualifications and gives supporting details proportionate space. |
| Reader fit | Supplies the explanation this audience needs and respects the requested output. |

Treat invented data, a reversed comparison, or a false proof as a substantive failure even if the prose reads well. Report such failures alongside ratings. Before drawing broader conclusions, repeat the exercise on independent, permission-cleared manuscripts with domain reviewers.
