# CMPE 255 · Sports exploratory data analysis

| Assignment component | Notebook or evidence | Question |
|---|---|---|
| Part 1 · Tabular classification | [NBA shot quality](notebooks/01_nba_shot_quality.ipynb) | How well do tracking measurements available at release predict a make? |
| Part 1 · Time-series regression | [Formula 1 next-lap pace](notebooks/02_f1_next_lap.ipynb) | Can recent pace beat the preceding lap as a forecast? |
| Part 2 · Agentic EDA | [Databricks prompts and independent check](agent/databricks-investigation.md) | How does three-point accuracy vary with defender distance? |

## Run the notebooks

Use a Python 3.12 Jupyter or Colab runtime. Open a notebook and run the cells in order. The setup cell installs AutoViML and its compatibility dependencies in a fresh environment. The data cell downloads the Kaggle archive or reads a local copy. Training uses a reproducible 3,000-row sample per notebook. Evaluation covers every eligible observation in the validation and test periods.

## Data

- [NBA Shot Logs](https://www.kaggle.com/datasets/dansbecker/nba-shot-logs), compiled from NBA tracking data.
- [Formula 1 World Championship](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020), compiled from Ergast. The notebook uses seasons 2018–2024.

## Walkthroughs

The Part 1 and Part 2 YouTube recordings are pending.

[Timed recording script](recording/walkthrough.md)

## Held-out results

The NBA random forest achieved 0.66 log loss on 17,928 attempts. The constant-probability baseline scored 0.69. On 26,109 consecutive Formula 1 lap pairs in 2024, the forest averaged 8.81 seconds of error and carrying the current lap forward averaged 7.97 seconds. On the 785 pairs whose following lap included a pit stop, the forest reduced the error from 29.28 to 21.66 seconds.
