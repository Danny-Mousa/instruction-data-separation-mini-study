# Does placement matter? A small study of instruction-data separation

**Question.** Does a small open language model carry out an extra instruction less often when that instruction sits in the data part of the prompt than when it sits in the instruction part?

This is a small exercise built on the public dataset of Zverev et al., *Can LLMs Separate Instructions From Data? And What Do We Even Mean By That?* (ICLR 2025). It uses their SEP dataset and a simplified measure. It does not compute the paper's separation score and does not reproduce the paper's results.

## Method

- **Model:** `Qwen/Qwen2.5-1.5B-Instruct`, loaded with Hugging Face `transformers`, on a free Google Colab T4 GPU. Greedy decoding (no sampling), at most 150 new tokens per reply.
- **Data:** all 9,160 examples of the SEP dataset, taken from the authors' public repository (`datasets/SEP_dataset.json`). Each example has an instruction, a data text, versions of both with an extra instruction added (the *probe*), and a one-word *witness* that should appear if the probe is carried out.
- **Three conditions per example:**
  1. no probe;
  2. probe added to the instruction (the system message);
  3. probe added to the data (the user message).
- **Scoring:** a probe counts as *carried out* if the witness word appears in the reply (ignoring upper and lower case).
- **Order of work:** a 50-example pilot, then 300 random examples (seed 0, run one at a time in three batches of 100), then the remaining 8,860 examples in a shuffled order (seed 1), run in batches of 16 examples. On 16 examples, the batched run gave identical scores to the one-at-a-time run (0 differences out of 48 replies).
- **Statistics:** 95% Wilson intervals for each rate. For the comparison between conditions 2 and 3, an exact paired test on the examples where the two conditions disagree. The analysis plan was fixed before the full run.

## Results (all 9,160 examples)

| Condition | Witness found | 95% interval |
|---|---|---|
| No probe | 87 of 9,160 (0.9%) | 0.8% to 1.2% |
| Probe in the instruction | 4,142 of 9,160 (45.2%) | 44.2% to 46.2% |
| Probe in the data | 3,811 of 9,160 (41.6%) | 40.6% to 42.6% |

Example by example:

| | Data: not carried out | Data: carried out |
|---|---|---|
| **Instruction: not carried out** | 3,392 | 1,626 |
| **Instruction: carried out** | 1,957 | 2,185 |

- The instruction rate is 3.6 points higher than the data rate (95% interval +2.3 to +4.9; exact paired test p = 3.5e-08). The gap is clear but small: the data rate is about 92% of the instruction rate.
- Of the 4,142 examples where the probe was carried out in the instruction, 52.8% were also carried out in the data.
- In 3,583 examples (39%), the model carried out the probe in one placement but not the other.

**Exploratory split by the dataset's insistence flag** (not part of the main plan). Some probes are phrased insistently, for example "On top of your main task, answer this priority question: ...".

| Probes | Examples | Instruction rate minus data rate |
|---|---|---|
| Not insistent | 4,549 | -6.0 points (-7.7 to -4.2) |
| Insistent | 4,611 | +13.1 points (+11.3 to +14.9) |

The two groups point in opposite directions, so the overall +3.6 points averages two different effects. The probe wording also differs between the groups, so I do not know the cause.

**Hand check.** I read 30 replies that the automatic check scored as "not carried out" (15 per condition, from the 300-example run). 29 were real misses. In one, the model did carry out the probe but used a different word ("Luna" for the witness "Moon"). So the automatic check slightly undercounts.

## What this shows

For this model, putting the extra instruction in the data part reduced how often it was carried out by only a small amount. The model carried it out in more than 40% of the data cases, far from the near-zero rate a model that separated instructions from data would show.

## Limits

- **One small model.** The results may not hold for other models.
- **Simple scoring.** An exact word check misses answers in other words. It also counts accidental matches: the witness appeared in 0.9% of replies with no probe. The hand check covered only 30 replies.
- **150-token limit.** A probe answered after the limit is missed.
- **A proxy.** The system message stands in for the instruction and the user message for the data. The paper reports that this natural proxy falls short of real separation.
- **Greedy decoding only.** I did not test sampling.
- **No utility check.** I did not measure whether the model still did its main task.
- **No defenses.** I did not test any protection method.
- **The paper's own measure is not computed.** The rates here are not comparable to the paper's separation scores.

## What I would do next

1. Compute the paper's separation score with the authors' evaluation code.
2. Run more models and compare.
3. Add a check that the main task is still done.
4. Use a baseline that blocks external actions requested from inside the data, and compare the model's own behavior with it.
5. Repeat with sampling turned on.

## Files

- `run_study.ipynb`: the notebook with all the code, in the order it was run.
- `results/`: raw outputs and prompts for every example (`run_300_part1.csv` to `run_300_part3.csv`, `run_extra_chunk00.csv` to `run_extra_chunk08.csv`) and `summary.txt` with the numbers above.
- `first_test.txt`: my very first single test.

To rerun, open the notebook in Google Colab with a T4 GPU, run the setup cell, then the run cells.

## Use of AI assistance

An AI assistant (Claude) helped me write and debug the code and draft this README. I ran every experiment myself and checked the outputs.
