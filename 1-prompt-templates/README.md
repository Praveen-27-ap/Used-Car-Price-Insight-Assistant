# Prompt templates

Five prompts, each tested before and after improvement.

| # | Template | Original score | Improved score |
|---|---|---|---|
| 1 | [Explaining a concept](prompt1.md) | 16/25 | 24/25 |
| 2 | [Generating code](prompt2.md) | 15/25 | 24/25 |
| 3 | [Debugging](prompt3.md) | 16/25 | 24/25 |
| 4 | [Summarizing](prompt4.md) | 18/25 | 24/25 |
| 5 | [Planning and writing a message](prompt5.md) | 14/25 | 24/25 |

## How this was tested

- **Model:** Claude Haiku, on 24 December 2026. Each prompt ran in its own fresh session, so neither version could see the other. The sessions were Claude sub-agents told to reply directly without tools, so a normal chat app may answer somewhat differently.
- **Outputs:** copied in full, including mistakes. Code claims used in the comparisons were checked by running the code.
- **Scoring:** five criteria, 1 to 5 each, for a total out of 25: relevance, completeness, correctness, fit for the audience, and format. The scoring was AI-assisted and is a judgement, not a measurement.
- **One run each:** another run or another model can give different results.

## Pattern

**Role + Task + Context + Constraints + Output format.**

## Re-check of code results (24 December 2026)
The saved code from prompts 2 and 3 was run again: the scores 60.1, 75.0, 57.1, 42.9, 60.0, 50.0 and 85.71 matched. AI answers themselves may differ on a new run. Quality scores are judgements, and prompts 1, 4 and 5 were not re-run.
