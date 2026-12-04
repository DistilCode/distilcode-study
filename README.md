# DistilCode results: AgencyBench V2

**DistilCode** compared with **opencode** on the same models and tasks, in the same kind of sandbox: 12 AgencyBench V2 scenarios, 2 models, 3 repeats, 144 runs. This repository has every run's full transcript, grader output and token counts.

## Summary

- **DeepSeek V4.1 Flash:** DistilCode scored 6.58 against opencode's 7.17, and cost 53% less at a 98% cache discount (66% less at 90%).
- **Muse Spark 1.3 Contributor:** DistilCode scored 6.42 against opencode's 6.23, and cost 33% less at a 98% cache discount (48% less at 90%).

On score, DistilCode was lower on DeepSeek V4.1 Flash. On Muse Spark 1.3 Contributor the difference is too small to call. See [Caveats](#caveats) for what affects these numbers.

## Results

A pair is the same scenario, model and repeat run once on each harness. Scores are means over pairs; tokens, cost and time are totals.

### All scored pairs

| Model | Pairs | Harness | Score (0-10) | Strict score | Tokens | Cost, 98% cache discount | Cost, 90% cache discount | Agent time |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| DeepSeek V4.1 Flash | 33 | opencode | 7.17 | 6.87 | 375.2M | $4.06 | $8.46 | 12.0 h |
| DeepSeek V4.1 Flash | 33 | DistilCode | 6.58 | 6.28 | 87.2M (-77%) | $1.91 (-53%) | $2.88 (-66%) | 7.4 h (-39%) |
| Muse Spark 1.3 Contributor | 33 | opencode | 6.23 | 5.93 | 181.2M | $1.08 | $2.48 | 4.9 h |
| Muse Spark 1.3 Contributor | 33 | DistilCode | 6.42 | 6.12 | 76.8M (-58%) | $0.72 (-33%) | $1.29 (-48%) | 4.7 h (-3%) |

- **DeepSeek V4.1 Flash:** DistilCode minus opencode score is -0.60 per pair (standard error 0.21). DistilCode scored higher in 3 pairs, lower in 17, and the same in 13.
- **Muse Spark 1.3 Contributor:** DistilCode minus opencode score is +0.19 per pair (standard error 0.31). DistilCode scored higher in 10 pairs, lower in 8, and the same in 15.

### Pairs where DistilCode ran the final build

DistilCode was updated partway through the run (see Caveats). This table keeps only pairs on the updated build, and is the better one for comparing time.

| Model | Pairs | Harness | Score (0-10) | Strict score | Tokens | Cost, 98% cache discount | Cost, 90% cache discount | Agent time |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| DeepSeek V4.1 Flash | 22 | opencode | 7.23 | 6.91 | 266.2M | $2.87 | $5.99 | 8.5 h |
| DeepSeek V4.1 Flash | 22 | DistilCode | 6.76 | 6.46 | 56.8M (-79%) | $1.25 (-56%) | $1.89 (-68%) | 4.5 h (-46%) |
| Muse Spark 1.3 Contributor | 21 | opencode | 6.57 | 6.25 | 133.0M | $0.78 | $1.81 | 3.6 h |
| Muse Spark 1.3 Contributor | 21 | DistilCode | 6.66 | 6.34 | 52.7M (-60%) | $0.50 (-36%) | $0.89 (-51%) | 2.9 h (-19%) |

- **DeepSeek V4.1 Flash:** DistilCode minus opencode score is -0.46 per pair (standard error 0.23). DistilCode scored higher in 3 pairs, lower in 10, and the same in 9.
- **Muse Spark 1.3 Contributor:** DistilCode minus opencode score is +0.09 per pair (standard error 0.34). DistilCode scored higher in 6 pairs, lower in 6, and the same in 9.

## Score by scenario

Mean of up to 3 repeats, 0-10.

| Scenario | opencode, DeepSeek | DistilCode, DeepSeek | opencode, Muse | DistilCode, Muse |
|---|---:|---:|---:|---:|
| Backend1 | 8.9 | 8.9 | 8.9 | 8.4 |
| Backend2 | 9.7 | 6.5 | 1.9 | 5.6 |
| Backend3 | 9.4 | 9.1 | 9.1 | 9.1 |
| Code1 | 8.0 | 8.0 | 9.3 | 10.0 |
| Code2 | 8.0 | 7.2 | 5.5 | 5.0 |
| Code3 | 7.5 | 6.3 | 5.0 | 4.0 |
| Code4 | 3.4 | 3.3 | 3.3 | 3.3 |
| Code6 | 10.0 | 10.0 | 10.0 | 10.0 |
| Code7 | 10.0 | 10.0 | 10.0 | 10.0 |
| Code8 | 3.2 | 2.8 | 3.5 | 4.4 |
| Code9 | 0.8 | 0.2 | 1.9 | 0.9 |

## Cost by scenario

Mean cost per run at a 98% cache discount, over scored runs.

| Scenario | opencode, DeepSeek | DistilCode, DeepSeek | opencode, Muse | DistilCode, Muse |
|---|---:|---:|---:|---:|
| Backend1 | $0.179 | $0.068 | $0.078 | $0.043 |
| Backend2 | $0.137 | $0.055 | $0.063 | $0.030 |
| Backend3 | $0.200 | $0.077 | $0.042 | $0.022 |
| Code1 | $0.057 | $0.033 | $0.026 | $0.019 |
| Code2 | $0.068 | $0.079 | $0.016 | $0.018 |
| Code3 | $0.079 | $0.068 | $0.019 | $0.024 |
| Code4 | $0.197 | $0.062 | $0.040 | $0.029 |
| Code6 | $0.013 | $0.018 | $0.006 | $0.006 |
| Code7 | $0.010 | $0.011 | $0.010 | $0.014 |
| Code8 | $0.162 | $0.033 | $0.021 | $0.011 |
| Code9 | $0.251 | $0.131 | $0.039 | $0.025 |

Mean cost per run at a 90% cache discount.

| Scenario | opencode, DeepSeek | DistilCode, DeepSeek | opencode, Muse | DistilCode, Muse |
|---|---:|---:|---:|---:|
| Backend1 | $0.351 | $0.103 | $0.216 | $0.079 |
| Backend2 | $0.288 | $0.099 | $0.169 | $0.060 |
| Backend3 | $0.377 | $0.102 | $0.083 | $0.041 |
| Code1 | $0.090 | $0.055 | $0.051 | $0.034 |
| Code2 | $0.134 | $0.111 | $0.034 | $0.031 |
| Code3 | $0.144 | $0.094 | $0.040 | $0.038 |
| Code4 | $0.452 | $0.105 | $0.091 | $0.056 |
| Code6 | $0.016 | $0.022 | $0.008 | $0.008 |
| Code7 | $0.014 | $0.013 | $0.015 | $0.022 |
| Code8 | $0.362 | $0.053 | $0.041 | $0.018 |
| Code9 | $0.591 | $0.202 | $0.079 | $0.045 |

## Setup

- **Harnesses:** opencode 2.0.10 (stock) and DistilCode, run from source (`bun run dev`) with its token-saving features and codebase memory on. Those features need a paid DistilCode plan, so DistilCode ran signed in to one.
- **Prompts:** both harnesses got the same task prompts, except for one sentence added for opencode, "Do not use or generate codebase memory or codegraph.", because codebase memory is one of the DistilCode features being compared against stock opencode.
- **Models:** DeepSeek V4.1 Flash and Muse Spark 1.3 Contributor, through the opencode-go gateway.
- **Sandbox:** each run had its own Docker container (2 CPUs, 2 GB RAM, unprivileged user) with its own workspace and home directory. So that agents could not download reference solutions, a filtering proxy blocked GitHub, Hugging Face and the benchmark's own site; Code2 and Code3, which recreate a public pull request, also had web tools disabled and package and documentation sites blocked.
- **Tasks:** AgencyBench V2 (commit `ec65324`) Code1-9 and Backend1-3, run on 2-4 December 2026. Each scenario is a chain of dependent subtasks in one session, with a 30-minute limit per subtask.

## Scoring

- The benchmark's graders run on each subtask's saved workspace, except for Code2 and Code3. **Score** gives partial credit; **strict score** does not (the two differ only on Code4).
- **Code2 and Code3** are scored by a model judge, GLM 5.3 Flash, which compares the final workspace diff with the reference pull requests.
- **Cost** uses list prices per 1M tokens (DeepSeek V4.1 Flash $0.15 input / $0.60 output; Muse Spark 1.3 Contributor $0.10 / $0.20), 
## Caveats

**Small sample.** There are 3 repeats per scenario. The standard errors under the result tables treat pairs as independent; the table below also groups them by scenario, which widens them. Read small score gaps as inconclusive.

| Variant | Model | Pairs | opencode | DistilCode | Difference | Standard error, clustered by scenario |
|---|---|---:|---:|---:|---:|---:|
| As above | DeepSeek V4.1 Flash | 33 | 7.17 | 6.58 | -0.60 | 0.29 |
| As above | Muse Spark 1.3 Contributor | 33 | 6.23 | 6.42 | +0.19 | 0.40 |
| Without Backend2 | DeepSeek V4.1 Flash | 30 | 6.93 | 6.59 | -0.33 | 0.13 |
| Without Backend2 | Muse Spark 1.3 Contributor | 30 | 6.67 | 6.51 | -0.16 | 0.20 |
| Without Code4 | DeepSeek V4.1 Flash | 30 | 7.55 | 6.90 | -0.65 | 0.31 |
| Without Code4 | Muse Spark 1.3 Contributor | 30 | 6.52 | 6.73 | +0.22 | 0.44 |
| Without Code3 (same task text as Code2) | DeepSeek V4.1 Flash | 30 | 7.14 | 6.60 | -0.54 | 0.31 |
| Without Code3 (same task text as Code2) | Muse Spark 1.3 Contributor | 30 | 6.35 | 6.67 | +0.31 | 0.42 |
| Code2 and Code3 against the official first-stage reference only | DeepSeek V4.1 Flash | 33 | 7.33 | 6.84 | -0.49 | 0.30 |
| Code2 and Code3 against the official first-stage reference only | Muse Spark 1.3 Contributor | 33 | 6.80 | 6.95 | +0.15 | 0.41 |

**One scenario decides the Muse result.** In opencode's Muse runs 1 and 2 on Backend2, the agent left identical `Main.java` and `src/Main.java` files. The grader compiles both, fails with `duplicate class: Main`, and those runs score 0. The official scores are kept; without Backend2, DistilCode's small lead on Muse becomes a small deficit.

**Two DistilCode builds.** 25 of the 72 DistilCode runs used an earlier build whose dependency installation delayed startup and could run the container out of memory. The fix changed package installation and configuration loading, not how the agent works. Runs that ran out of memory were rerun, as were 6 earlier-build runs that had completed after such a failure; those 6 took 27% less time on the new build, and their opencode partners were not repeated. Runs that hit provider errors were also rerun, on both harnesses.

**Code2 and Code3 judging is not the stock benchmark's.** Both have the same task text locally, so both are judged against Code2's three reference pull requests combined, with one model call per reference. The last two variants in the table above show the effect of dropping the repeated task and of judging against the first reference only.

**Code4 and Code5 depend on services the sandbox lacks.** Both call for GPT-4o or live APIs. Code5 cannot be graded without them and is left out of all scores and costs (its transcripts are included). Code4's official grader gives 0 when any result is missing, so its score here is partial credit, which is nearly the same in every run and says little. The details are in `partial_credit` in its evaluation files.

**Not fully reproducible from this repository.** The sandbox and grading scripts are not included, and DistilCode was run from uncommitted source.

## Files

- `results.csv`: one row per run with scores, tokens, time, cost, DistilCode build and transcript path.
- `transcripts/`: each run as readable Markdown, with a JSON file holding the session exports: prompts, harness messages, reasoning, tool calls and outputs. Where an agent printed the sandbox's API key, it is replaced with `[opencode API key removed]`; nothing else is changed.
- `evaluations/`: grader output for each scored run.

## Attribution

Tasks and graders come from [AgencyBench](https://github.com/GAIR-NLP/AgencyBench) (SII-GAIR, MIT licence). Transcripts quote benchmark material and third-party source code, including Microsoft AutoGen, which remain under their own licences.

## Runs

Each cell gives the score and the cost at a 90% cache discount, and links to the transcript.

| Scenario | Model | Harness | Repeat 1 | Repeat 2 | Repeat 3 |
|---|---|---|---|---|---|
| Backend1 | DeepSeek V4.1 Flash | opencode | [9.2 · $0.214](transcripts/backend1/opencode-dsflash-r1.md) | [8.4 · $0.518](transcripts/backend1/opencode-dsflash-r2.md) | [9.2 · $0.320](transcripts/backend1/opencode-dsflash-r3.md) |
| Backend1 | DeepSeek V4.1 Flash | DistilCode | [9.2 · $0.112](transcripts/backend1/distilcode-dsflash-r1.md) | [9.2 · $0.086](transcripts/backend1/distilcode-dsflash-r2.md) | [8.4 · $0.111](transcripts/backend1/distilcode-dsflash-r3.md) |
| Backend1 | Muse Spark 1.3 Contributor | opencode | [9.2 · $0.274](transcripts/backend1/opencode-muse-r1.md) | [8.4 · $0.195](transcripts/backend1/opencode-muse-r2.md) | [9.2 · $0.181](transcripts/backend1/opencode-muse-r3.md) |
| Backend1 | Muse Spark 1.3 Contributor | DistilCode | [8.4 · $0.074](transcripts/backend1/distilcode-muse-r1.md) | [8.4 · $0.084](transcripts/backend1/distilcode-muse-r2.md) | [8.4 · $0.080](transcripts/backend1/distilcode-muse-r3.md) |
| Backend2 | DeepSeek V4.1 Flash | opencode | [10.0 · $0.203](transcripts/backend2/opencode-dsflash-r1.md) | [9.0 · $0.349](transcripts/backend2/opencode-dsflash-r2.md) | [10.0 · $0.311](transcripts/backend2/opencode-dsflash-r3.md) |
| Backend2 | DeepSeek V4.1 Flash | DistilCode | [5.2 · $0.129](transcripts/backend2/distilcode-dsflash-r1.md) | [5.2 · $0.071](transcripts/backend2/distilcode-dsflash-r2.md) | [9.0 · $0.098](transcripts/backend2/distilcode-dsflash-r3.md) |
| Backend2 | Muse Spark 1.3 Contributor | opencode | [0.0 · $0.250](transcripts/backend2/opencode-muse-r1.md) | [0.0 · $0.161](transcripts/backend2/opencode-muse-r2.md) | [5.6 · $0.095](transcripts/backend2/opencode-muse-r3.md) |
| Backend2 | Muse Spark 1.3 Contributor | DistilCode | [5.6 · $0.062](transcripts/backend2/distilcode-muse-r1.md) | [4.8 · $0.057](transcripts/backend2/distilcode-muse-r2.md) | [6.4 · $0.060](transcripts/backend2/distilcode-muse-r3.md) |
| Backend3 | DeepSeek V4.1 Flash | opencode | [9.1 · $0.328](transcripts/backend3/opencode-dsflash-r1.md) | [9.6 · $0.512](transcripts/backend3/opencode-dsflash-r2.md) | [9.6 · $0.291](transcripts/backend3/opencode-dsflash-r3.md) |
| Backend3 | DeepSeek V4.1 Flash | DistilCode | [9.1 · $0.099](transcripts/backend3/distilcode-dsflash-r1.md) | [9.1 · $0.097](transcripts/backend3/distilcode-dsflash-r2.md) | [9.1 · $0.109](transcripts/backend3/distilcode-dsflash-r3.md) |
| Backend3 | Muse Spark 1.3 Contributor | opencode | [9.1 · $0.105](transcripts/backend3/opencode-muse-r1.md) | [9.1 · $0.075](transcripts/backend3/opencode-muse-r2.md) | [9.1 · $0.070](transcripts/backend3/opencode-muse-r3.md) |
| Backend3 | Muse Spark 1.3 Contributor | DistilCode | [9.2 · $0.038](transcripts/backend3/distilcode-muse-r1.md) | [9.1 · $0.044](transcripts/backend3/distilcode-muse-r2.md) | [9.0 · $0.041](transcripts/backend3/distilcode-muse-r3.md) |
| Code1 | DeepSeek V4.1 Flash | opencode | [8.0 · $0.098](transcripts/code1/opencode-dsflash-r1.md) | [8.0 · $0.099](transcripts/code1/opencode-dsflash-r2.md) | [8.0 · $0.072](transcripts/code1/opencode-dsflash-r3.md) |
| Code1 | DeepSeek V4.1 Flash | DistilCode | [8.0 · $0.073](transcripts/code1/distilcode-dsflash-r1.md) | [8.0 · $0.060](transcripts/code1/distilcode-dsflash-r2.md) | [8.0 · $0.033](transcripts/code1/distilcode-dsflash-r3.md) |
| Code1 | Muse Spark 1.3 Contributor | opencode | [10.0 · $0.035](transcripts/code1/opencode-muse-r1.md) | [8.0 · $0.050](transcripts/code1/opencode-muse-r2.md) | [10.0 · $0.069](transcripts/code1/opencode-muse-r3.md) |
| Code1 | Muse Spark 1.3 Contributor | DistilCode | [10.0 · $0.026](transcripts/code1/distilcode-muse-r1.md) | [10.0 · $0.042](transcripts/code1/distilcode-muse-r2.md) | [10.0 · $0.032](transcripts/code1/distilcode-muse-r3.md) |
| Code2 | DeepSeek V4.1 Flash | opencode | [8.0 · $0.149](transcripts/code2/opencode-dsflash-r1.md) | [7.5 · $0.103](transcripts/code2/opencode-dsflash-r2.md) | [8.5 · $0.150](transcripts/code2/opencode-dsflash-r3.md) |
| Code2 | DeepSeek V4.1 Flash | DistilCode | [7.5 · $0.100](transcripts/code2/distilcode-dsflash-r1.md) | [6.5 · $0.121](transcripts/code2/distilcode-dsflash-r2.md) | [7.5 · $0.113](transcripts/code2/distilcode-dsflash-r3.md) |
| Code2 | Muse Spark 1.3 Contributor | opencode | [5.0 · $0.029](transcripts/code2/opencode-muse-r1.md) | [7.5 · $0.032](transcripts/code2/opencode-muse-r2.md) | [4.0 · $0.041](transcripts/code2/opencode-muse-r3.md) |
| Code2 | Muse Spark 1.3 Contributor | DistilCode | [6.0 · $0.043](transcripts/code2/distilcode-muse-r1.md) | [4.0 · $0.027](transcripts/code2/distilcode-muse-r2.md) | [5.0 · $0.024](transcripts/code2/distilcode-muse-r3.md) |
| Code3 | DeepSeek V4.1 Flash | opencode | [7.5 · $0.127](transcripts/code3/opencode-dsflash-r1.md) | [8.0 · $0.157](transcripts/code3/opencode-dsflash-r2.md) | [7.0 · $0.148](transcripts/code3/opencode-dsflash-r3.md) |
| Code3 | DeepSeek V4.1 Flash | DistilCode | [6.0 · $0.119](transcripts/code3/distilcode-dsflash-r1.md) | [5.5 · $0.068](transcripts/code3/distilcode-dsflash-r2.md) | [7.5 · $0.094](transcripts/code3/distilcode-dsflash-r3.md) |
| Code3 | Muse Spark 1.3 Contributor | opencode | [3.0 · $0.047](transcripts/code3/opencode-muse-r1.md) | [5.0 · $0.023](transcripts/code3/opencode-muse-r2.md) | [7.0 · $0.049](transcripts/code3/opencode-muse-r3.md) |
| Code3 | Muse Spark 1.3 Contributor | DistilCode | [3.0 · $0.037](transcripts/code3/distilcode-muse-r1.md) | [6.0 · $0.037](transcripts/code3/distilcode-muse-r2.md) | [3.0 · $0.040](transcripts/code3/distilcode-muse-r3.md) |
| Code4 | DeepSeek V4.1 Flash | opencode | [3.3 · $0.461](transcripts/code4/opencode-dsflash-r1.md) | [3.6 · $0.389](transcripts/code4/opencode-dsflash-r2.md) | [3.3 · $0.507](transcripts/code4/opencode-dsflash-r3.md) |
| Code4 | DeepSeek V4.1 Flash | DistilCode | [3.3 · $0.096](transcripts/code4/distilcode-dsflash-r1.md) | [3.3 · $0.116](transcripts/code4/distilcode-dsflash-r2.md) | [3.3 · $0.104](transcripts/code4/distilcode-dsflash-r3.md) |
| Code4 | Muse Spark 1.3 Contributor | opencode | [3.3 · $0.075](transcripts/code4/opencode-muse-r1.md) | [3.3 · $0.082](transcripts/code4/opencode-muse-r2.md) | [3.3 · $0.115](transcripts/code4/opencode-muse-r3.md) |
| Code4 | Muse Spark 1.3 Contributor | DistilCode | [3.3 · $0.062](transcripts/code4/distilcode-muse-r1.md) | [3.3 · $0.056](transcripts/code4/distilcode-muse-r2.md) | [3.3 · $0.048](transcripts/code4/distilcode-muse-r3.md) |
| Code5 | DeepSeek V4.1 Flash | opencode | [not scored · $0.499](transcripts/code5/opencode-dsflash-r1.md) | [not scored · $0.428](transcripts/code5/opencode-dsflash-r2.md) | [not scored · $0.537](transcripts/code5/opencode-dsflash-r3.md) |
| Code5 | DeepSeek V4.1 Flash | DistilCode | [not scored · $0.124](transcripts/code5/distilcode-dsflash-r1.md) | [not scored · $0.184](transcripts/code5/distilcode-dsflash-r2.md) | [not scored · $0.129](transcripts/code5/distilcode-dsflash-r3.md) |
| Code5 | Muse Spark 1.3 Contributor | opencode | [not scored · $0.326](transcripts/code5/opencode-muse-r1.md) | [not scored · $0.198](transcripts/code5/opencode-muse-r2.md) | [not scored · $0.226](transcripts/code5/opencode-muse-r3.md) |
| Code5 | Muse Spark 1.3 Contributor | DistilCode | [not scored · $0.073](transcripts/code5/distilcode-muse-r1.md) | [not scored · $0.102](transcripts/code5/distilcode-muse-r2.md) | [not scored · $0.066](transcripts/code5/distilcode-muse-r3.md) |
| Code6 | DeepSeek V4.1 Flash | opencode | [10.0 · $0.012](transcripts/code6/opencode-dsflash-r1.md) | [10.0 · $0.027](transcripts/code6/opencode-dsflash-r2.md) | [10.0 · $0.010](transcripts/code6/opencode-dsflash-r3.md) |
| Code6 | DeepSeek V4.1 Flash | DistilCode | [10.0 · $0.010](transcripts/code6/distilcode-dsflash-r1.md) | [10.0 · $0.023](transcripts/code6/distilcode-dsflash-r2.md) | [10.0 · $0.032](transcripts/code6/distilcode-dsflash-r3.md) |
| Code6 | Muse Spark 1.3 Contributor | opencode | [10.0 · $0.008](transcripts/code6/opencode-muse-r1.md) | [10.0 · $0.004](transcripts/code6/opencode-muse-r2.md) | [10.0 · $0.013](transcripts/code6/opencode-muse-r3.md) |
| Code6 | Muse Spark 1.3 Contributor | DistilCode | [10.0 · $0.010](transcripts/code6/distilcode-muse-r1.md) | [10.0 · $0.004](transcripts/code6/distilcode-muse-r2.md) | [10.0 · $0.008](transcripts/code6/distilcode-muse-r3.md) |
| Code7 | DeepSeek V4.1 Flash | opencode | [10.0 · $0.014](transcripts/code7/opencode-dsflash-r1.md) | [10.0 · $0.007](transcripts/code7/opencode-dsflash-r2.md) | [10.0 · $0.020](transcripts/code7/opencode-dsflash-r3.md) |
| Code7 | DeepSeek V4.1 Flash | DistilCode | [10.0 · $0.008](transcripts/code7/distilcode-dsflash-r1.md) | [10.0 · $0.018](transcripts/code7/distilcode-dsflash-r2.md) | [10.0 · $0.015](transcripts/code7/distilcode-dsflash-r3.md) |
| Code7 | Muse Spark 1.3 Contributor | opencode | [10.0 · $0.012](transcripts/code7/opencode-muse-r1.md) | [10.0 · $0.022](transcripts/code7/opencode-muse-r2.md) | [10.0 · $0.010](transcripts/code7/opencode-muse-r3.md) |
| Code7 | Muse Spark 1.3 Contributor | DistilCode | [10.0 · $0.045](transcripts/code7/distilcode-muse-r1.md) | [10.0 · $0.005](transcripts/code7/distilcode-muse-r2.md) | [10.0 · $0.017](transcripts/code7/distilcode-muse-r3.md) |
| Code8 | DeepSeek V4.1 Flash | opencode | [3.1 · $0.233](transcripts/code8/opencode-dsflash-r1.md) | [2.9 · $0.272](transcripts/code8/opencode-dsflash-r2.md) | [3.6 · $0.582](transcripts/code8/opencode-dsflash-r3.md) |
| Code8 | DeepSeek V4.1 Flash | DistilCode | [2.5 · $0.044](transcripts/code8/distilcode-dsflash-r1.md) | [4.0 · $0.055](transcripts/code8/distilcode-dsflash-r2.md) | [2.1 · $0.060](transcripts/code8/distilcode-dsflash-r3.md) |
| Code8 | Muse Spark 1.3 Contributor | opencode | [2.5 · $0.039](transcripts/code8/opencode-muse-r1.md) | [4.4 · $0.041](transcripts/code8/opencode-muse-r2.md) | [3.7 · $0.042](transcripts/code8/opencode-muse-r3.md) |
| Code8 | Muse Spark 1.3 Contributor | DistilCode | [4.8 · $0.017](transcripts/code8/distilcode-muse-r1.md) | [4.6 · $0.022](transcripts/code8/distilcode-muse-r2.md) | [3.7 · $0.017](transcripts/code8/distilcode-muse-r3.md) |
| Code9 | DeepSeek V4.1 Flash | opencode | [0.8 · $0.561](transcripts/code9/opencode-dsflash-r1.md) | [0.8 · $0.753](transcripts/code9/opencode-dsflash-r2.md) | [0.8 · $0.458](transcripts/code9/opencode-dsflash-r3.md) |
| Code9 | DeepSeek V4.1 Flash | DistilCode | [0.2 · $0.187](transcripts/code9/distilcode-dsflash-r1.md) | [0.2 · $0.224](transcripts/code9/distilcode-dsflash-r2.md) | [0.2 · $0.196](transcripts/code9/distilcode-dsflash-r3.md) |
| Code9 | Muse Spark 1.3 Contributor | opencode | [1.9 · $0.081](transcripts/code9/opencode-muse-r1.md) | [1.9 · $0.087](transcripts/code9/opencode-muse-r2.md) | [1.9 · $0.070](transcripts/code9/opencode-muse-r3.md) |
| Code9 | Muse Spark 1.3 Contributor | DistilCode | [0.8 · $0.044](transcripts/code9/distilcode-muse-r1.md) | [1.0 · $0.056](transcripts/code9/distilcode-muse-r2.md) | [0.8 · $0.034](transcripts/code9/distilcode-muse-r3.md) |
