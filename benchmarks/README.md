# Benchmark results

How each AI model hassō offers does in six subjects, from hasso.studio's catalogue on 2026-12-09. The same figures are on [hasso.studio/ai-models](https://hasso.studio/ai-models).

| File | What's in it |
|---|---|
| [models.csv](models.csv) | One row per model: where it runs, the exact file and revision for models on your computer, memory needed, and a score per subject (knowledge, maths, coding, instructions, tools, vision). |
| [results.csv](results.csv) | Every result behind those scores, with its source. `ours` marks the ones we measured. |
| [measured-by-us.csv](measured-by-us.csv) | Only the results we measured ourselves, on the file hassō downloads (a quantised GGUF), not the full model. Each links to the run's details. |
| [tests.csv](tests.csv) | The tests, which subject each belongs to, and the one test per subject that sets that subject's score. |

## How a subject's score is made

Each subject has one test that sets its score (`counts_for_subject` in tests.csv): GPQA Diamond for knowledge, AIME 2026 for maths, Terminal-Bench 2 for coding, IFBench for instructions, τ²-Bench for tools and MMMU-Pro for vision. We use the published result where there is one. Where there isn't, we estimate it from the model's other tests in that subject, or measure it ourselves on the file.

Published results are usually for the full model. A model on your computer runs a smaller, quantised copy, which can score lower; that's why we measure some ourselves on the file.

These files are updated from time to time. Corrections are welcome: open an issue with the source.

Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), Hasso Studio Ltd. Results by others belong to their sources, linked on each row.
