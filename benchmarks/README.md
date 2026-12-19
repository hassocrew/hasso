# Benchmark results

This folder shows how each AI model hassō offers does in six subjects. It is built from hasso.studio's public catalogue (`https://hasso.studio/api/cloud/catalog/`), the same list [hasso.studio/ai-models](https://hasso.studio/ai-models) shows. The catalogue version and the date are in the commit message.

| File | What's in it |
|---|---|
| [models.csv](models.csv) | One row per model: where it runs (on this computer, online free, online paid), the exact file and revision for models on your computer, the memory needed, and a score per subject (knowledge, maths, coding, instructions, tools, vision). |
| [results.csv](results.csv) | Every result behind those scores, with its source. `ours` marks the ones we measured. |
| [measured-by-us.csv](measured-by-us.csv) | Only the results we measured ourselves. They were run on the file hassō downloads (a quantised GGUF), not on the full model, and each links to the run's full report. |
| [tests.csv](tests.csv) | The tests, which subject each belongs to, and the one test per subject that sets that subject's score. |

## How a subject's score is made

Each subject has one test that sets its score (`counts_for_subject` in tests.csv):

| Subject | Test |
|---|---|
| Knowledge | GPQA Diamond |
| Maths | AIME 2026 |
| Coding | Terminal-Bench 2 |
| Instructions | IFBench |
| Tools | τ²-Bench |
| Vision | MMMU-Pro |

We use the published result where there is one. Where there isn't, we estimate it from the model's other tests in that subject, or measure it ourselves on the file.

Published results are usually for the full model. A model on your computer runs a smaller, quantised copy, which can score lower. That's why we measure some ourselves on the file.

## How we measure

These are the runs in measured-by-us.csv, and the table on [hasso.studio/bench](https://hasso.studio/bench).

- **The file.** We run the exact GGUF file the app downloads. Each report names its quantisation and checksum.
- **The engine.** llama.cpp, using the build named in each report, with the app's own settings for context, cache and thinking.
- **The questions.** Each question is asked in a fresh conversation. Some tests use a sample of the full set, and each report shows how many questions were asked. An answer that ran out of room counts as wrong.
- **One run per model.** Scores from a single run can move a few points between runs.
- **The computer.** It changes how fast an answer comes, not whether it's right. Each report names it.

Every report, question by question, is at `https://hasso.studio/api/cloud/bench/<model>/<test>/`, linked from each row.

Corrections are welcome: open an issue with the source.

Licence: [CC BY 4.0](../LICENSE), Hasso Studio Ltd. Results by others belong to their sources, which are linked on each row.
