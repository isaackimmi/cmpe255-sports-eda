# Sports EDA · recording script

Target 10–15 minutes combined. Stage directions are silent. Part 1 is ready to rehearse after checking the saved outputs. Finish Part 2 against the live agent session before recording its demonstration.

## 0:00–0:45 · Two predictions

*Show the README. Open the NBA notebook at “Inspect the raw attempts.”*

I’m looking at two moments in sports where we can ask a prediction question before we know the answer. The first is the instant a basketball leaves a player’s hands. Given what we know about the shot, what chance does it have of going in? The second is the moment a Formula 1 driver crosses the line. Given the lap they just finished, how long will the next one take? In both cases the moment matters. The data files contain information from after the shot or after the lap. If I let the model see that information, the evaluation would give it credit for knowing the future.

## 0:45–2:15 · Follow one shot through the audit

*Find raw.head(3). Point to the first row, then the third row. Scroll to “Clean tracking values and partition complete games.”*

The first attempt here is a useful example. Brian Roberts is about eight feet from the basket. The nearest defender is just over a foot away and the shot goes in. Shot distance and defender distance measure two different relationships. A player can be close to the basket and tightly defended at the same time. I can use both distances to estimate the probability. The field called FGM already says whether the shot went in, so using that field alongside the target would give the answer away. The points scored on this shot would also give the answer away. The final margin of the game comes later.

The third row shows a different problem. The game clock has reached zero and the shot clock is blank. A blank value does not tell me the shot clock read zero. There are 5,567 missing shot-clock entries across the file. I keep an indicator for missing values, and use a typical value calculated from the training games to fill the numeric field. I also check for negative touch times. There are 312. A player cannot possess the ball for negative seconds. I replace those measurements while keeping the shots and their observed outcomes.

I split by game date. If I scattered shots from a single game across training and testing, both sets would share the same matchup and conditions. The final test here contains 17,928 attempts from later games.

## 2:15–4:30 · Shot profiles and model quality

*Find “Four common shot profiles,” then “AutoViML model comparison.” Pause on the calibration table.*

For clustering, I start with four measurements: shot distance, defender distance, dribbles, and touch time. I scale them so a variable measured in feet does not dominate simply because its numbers are larger. The algorithm groups attempts with similar measurements. I look at the shooting percentage after the groups are formed. One group averages about five feet from the hoop and makes about 53 percent. A different group averages almost 22 feet from the hoop with about five feet of space and makes about 37 percent. These are descriptions of the groups in this sample. A group number by itself has no basketball meaning.

AutoViML then fits three different families to the same training sample. I choose the family using later validation games and save the newest games for the final comparison. My simple baseline gives everyone the same probability, the overall make rate in training. Log loss rewards probabilities that assign more weight to what actually happens. A confident wrong prediction hurts more than a cautious wrong prediction. Lower is better. The forest improves on the constant baseline, from roughly 0.69 to 0.66 on the test games.

Here’s what those probabilities mean in practice. Look at the row for predictions between 60 and 70 percent. There are 2,448 shots. The average prediction is about 64 percent and the observed make rate is about 62 percent. I can check whether the predictions are sensible for a group even though I cannot say for certain whether any one of those shots will drop.

## 4:30–6:30 · Build one next-lap example

*Open the Formula 1 notebook. Show the race plot, then find “Clean timings and construct the next-lap forecast.” Point to the first two rows of the example table.*

This dataset records completed laps in milliseconds. I convert them to seconds so an error is easy to interpret. Each example belongs to a race and a driver. I sort the laps within those boundaries. If a driver retires or a record is missing, I cannot treat the next row in the file as the next lap. I only build a target when the lap number advances by exactly one for that driver in that race.

Follow the first example on screen. The opening lap took 94.233 seconds. At that point I know the opening lap time, but there is no previous lap to use. I initialize that feature with the current value and record that this is the start of a sequence. The following lap took 90.265 seconds. That becomes the target for the first row. On the second row, those 90.265 seconds are now observable and I can use them to predict the third lap. The same number changes roles because the prediction moment has moved.

Across seven seasons, 162,448 recorded laps produce 159,544 usable consecutive pairs. I train using the earlier seasons, compare the models on 2023, and evaluate the selected model on 2024. The test is an entire later season. The training sample is capped at 3,000 examples per model family to keep the notebooks practical to rerun. The test still includes every eligible pair in 2024.

## 6:30–8:50 · When a simpler forecast wins

*Show the cluster table, the model comparison, and the next-pit breakdown. End on the lap trace.*

A very long lap can mean that something unusual happened during a race. Race timing alone is not enough to identify the reason. The cluster table shows two small groups with very large timing changes, including the transition back toward ordinary pace. Removing every slow lap would make the analysis easier, but it would also remove exactly the conditions where a forecast can surprise you.

My baseline is what a viewer might guess while watching: use the lap just completed as the forecast for the next lap. The forest had the lowest validation error among the three AutoViML families. On the 2024 test, however, its mean absolute error was 8.81 seconds, compared with 7.97 seconds for repeating the last lap. Mean absolute error is the average size of a miss in seconds, regardless of which direction it went. For this overall test I would keep the simpler forecast.

The breakdown underneath gives a more interesting answer. There were 785 examples where the upcoming lap included a pit stop. On those examples the forest averaged about 21.66 seconds of error and the simple forecast about 29.28 seconds. I used the future pit-stop label only after producing the predictions, to understand the errors. A pit stop that already happened can be an input. The next pit stop cannot. Looking at both groups explains how a model can do better on a rare situation and still lose overall.

## 8:50–12:30 · Agent walkthrough and independent check

*Begin the second video in the live Databricks workspace. Show the actual prompt, generated query, result, and chart. Verify the filter and output before using this section. Describe any discrepancy you actually observe.*

For the agent investigation, I narrowed the basketball question. If I compared every shot in the file, a layup and a long three could end up in the same defender-distance group. Here I ask for three-pointers from 23 through 26 feet. Within that range I divide attempts according to how far away the closest defender was. I ask the agent to give me both makes and attempts so I can check the percentages myself.

*Show the agent’s filtering and grouping code. Trace where a defender exactly four feet away is counted. Open the final NBA notebook section.*

My independent pandas calculation gives me a way to test the agent’s answer. For the tightest group, I count 76 makes in 318 attempts. That works out to 23.90 percent. For the widest group, I count 3,772 makes in 9,701 attempts, or 38.88 percent. I also check the two middle groups. An exact four-foot observation belongs in the four-to-under-six group. A difference in that boundary could change the counts even if the percentages looked almost identical.

*Compare each displayed count with the independent table. State which counts match. If any differ, show the responsible filter or the unresolved difference.*

There are about fifteen percentage points between the endpoints in this sample. But the tightest group has only 318 attempts, and shooters do not take equally difficult shots in every situation. The shooter, the shot clock, and how the player created the shot could all differ between groups. This evidence tells me what happened on the recorded attempts. A useful follow-up would compare similar shots by the same player and check how much of the gap remains.

*Return to the README and point to the two executed notebooks and the agent evidence.*
