# Cookie Cats: should the first gate move from level 30 to level 40?

An A/B test analysis of a mobile puzzle game, using a public dataset of 90,189 players. I did not design or run the experiment.

**Answer:** keep the gate at level 30 for now. Level 40 improved neither day-1 nor day-7 retention. The evidence that it hurts is weaker than it looks: my best estimate is that the gate explains only 0.33 of the 0.82 percentage points (pp) lost on day 7.

[Read the 3-page report](Cookie_Cats_Product_Analysis.pdf) · [Open the notebook](Cookie_Cats_AB_Testing.ipynb)

## The headline result

| Metric | Gate 30 | Gate 40 | Difference (95% CI) | p-value |
|---|---:|---:|---:|---:|
| Players | 44,700 | 45,489 | | |
| D1 retention | 44.82% | 44.23% | −0.59 pp (−1.24 to +0.06) | 0.074 |
| D7 retention | 19.02% | 18.20% | −0.82 pp (−1.33 to −0.31) | 0.0016 |

Read on its own, this says level 40 costs 8,200 returning players per million installs.

## Why that number is too high

63% of the players stopped before 30 rounds. They could not have reached level 30, so the gate cannot have changed anything for them. They still differ between the groups: Gate 40 has 832 more of them, and they come back less often on day 7.

![The D7 gap split into the part from players who could have met a gate, 0.33 pp, and two parts the gate cannot explain, 0.21 and 0.29 pp](figures/d7_gap_parts.png)

Only the blue part can be an effect of the gate. It is 0.33 pp, or 3,300 players per million installs, with a 95% confidence interval from −7,200 to +700.

## The level 30 gate has a cost too

![Share of remaining players who stop at each point: the two groups match from 20 to 34 rounds, then more Gate 30 players stop at 35 to 44 rounds](figures/stop_rate.png)

The groups stop at the same rate from 20 to 34 rounds. At 35 to 44 rounds, when players arrive at level 30, 18.3% of Gate 30 players stop and 15.1% of Gate 40 players.

## What I would do next

1. Find out why the groups are unbalanced (p = 0.009 under a 50/50 split).
2. Run the test again, but assign players when they reach level 30 instead of at install. Early quitters then cannot unbalance the groups.
3. Plan for at least 38,555 players per group who reach level 30, which is enough to detect a 1 pp gap on day 7.
4. Track payer conversion and revenue per daily active user. This dataset has no revenue.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Cookie_Cats_AB_Testing.ipynb
```

The notebook reads the data from the Excel file in this repository, so nothing else needs to be downloaded.

## Files

- `Cookie_Cats_Product_Analysis.pdf`: the report
- `Cookie_Cats_AB_Testing.ipynb`: every calculation and both charts
- `Cookie_Cats_Analysis.xlsx`: the data and a first pass in Excel

Data: [Mobile Games: A/B Testing (Kaggle)](https://www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing). Independent project, not affiliated with the developer of Cookie Cats.
