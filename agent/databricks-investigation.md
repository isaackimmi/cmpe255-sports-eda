# NBA defender distance investigation

## Databricks Agent Mode

The draft Databricks dashboard shows the shooting-percentage chart and the attempt count for each defender-distance group. The table below reproduces the counts independently from the shot log. All four attempt counts match. Exact makes and percentages come from the notebook. The screenshot shows the bar heights and attempt counts.

![Genie dashboard with four shooting-percentage bars, attempt counts, and follow-up explanation](genie-dashboard.png)

The investigation asked Genie to group three-pointers taken from 23 through 26 feet by nearest-defender distance, report shooting percentages, and visualize the comparison. In the follow-up, Genie placed an exactly four-foot observation in the four-to-under-six group. It identified shot selection, shooter skill, clock pressure, and tracking precision as limits on interpretation. The underlying SQL is not visible in this capture.

## Independent pandas check

The defender-distance section of the NBA notebook computes these values from the Kaggle snapshot.

| Defender distance | Attempts | Makes | Make percentage |
|---|---:|---:|---:|
| 0 to under 2 ft | 318 | 76 | 23.90% |
| 2 to under 4 ft | 4,008 | 1,257 | 31.36% |
| 4 to under 6 ft | 10,102 | 3,476 | 34.41% |
| 6 ft or more | 9,701 | 3,772 | 38.88% |

The widest and tightest groups differ by about 15 percentage points. The tightest group is also the smallest. Player identity, shot creation, and clock pressure can differ between groups.
