# NBA defender distance investigation

## Databricks Agent Mode

Use the raw NBA shot log as the attached dataset or table. Give the agent these prompts in order and preserve the returned code, chart, and table with the run. The live agent session is pending workspace access.

1. Inspect the columns and explain how to identify a three-point attempt, its result, shot distance, and nearest-defender distance. Check missing values, impossible distances, and duplicate shot records.
2. For recorded three-point attempts taken from 23 through 26 feet inclusive, compare shooting percentage for nearest-defender distances of [0, 2), [2, 4), [4, 6), and [6, infinity) feet. Report attempts, makes, and shooting percentage for each group. Plot the percentages and label the sample sizes. Show the code or query.
3. Check an attempt exactly four feet from its defender. Explain where it belongs. Does the comparison demonstrate that moving a defender causes the observed change? Identify a plausible confounding factor and explain how to check it.

## Independent pandas check

The final cell of the NBA notebook computes these values directly from the Kaggle snapshot. Use them to verify the live agent output.

| Defender distance | Attempts | Makes | Make percentage |
|---|---:|---:|---:|
| 0 to under 2 ft | 318 | 76 | 23.90% |
| 2 to under 4 ft | 4,008 | 1,257 | 31.36% |
| 4 to under 6 ft | 10,102 | 3,476 | 34.41% |
| 6 ft or more | 9,701 | 3,772 | 38.88% |

The widest and tightest groups differ by about 15 percentage points. The tightest group is also the smallest. Player identity, shot creation, and clock pressure can differ between groups.
