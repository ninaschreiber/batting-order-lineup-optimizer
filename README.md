# Cubs Batting Order Optimizer

I built this to answer a question I was genuinely curious about. Does batting order actually matter, and can a statistical model do better than what a manager decides?

## What it does

Uses Markov chains and Monte Carlo simulation to find the optimal batting order for the Chicago Cubs across three seasons (2023, 2024, 2025), then compares the model's recommendations against what the manager actually ran.

## How it works

**The Markov Chain**
Baseball has exactly 24 possible game states, every combination of which bases are occupied (8 possibilities) and how many outs there are (0, 1, or 2). For each player I built a 25x24 transition matrix from their real at bats, where each cell represents the probability of moving from one game state to another, including a 25th "inning over" absorbing state to handle the third out correctly.

**Run Expectancy**
I calculated a run expectancy table from 182,000+ real at bats, the average runs scored from each of the 24 states to the end of the inning. This matches published RE24 values, which validates the model is working correctly. Bases loaded nobody out = 1.43 expected runs. Bases empty two outs = 0.07.

**The Optimizer**
I used simulated annealing to search for the optimal batting order. It works by randomly swapping players in the lineup, accepting improvements immediately and occasionally accepting worse lineups to avoid getting stuck in local optima. Each candidate lineup is evaluated by simulating 500 games and averaging the runs per game.

**Multi-Season Comparison**
I pulled Statcast data for 2023, 2024, and 2025 (starting from Opening Day each season through October), about 695k-715k pitches per season. For each season I identified the top 9 Cubs batters by plate appearances, built their individual transition matrices, and ran the optimizer. This lets me track how the optimal lineup evolved as the roster changed.

**Actual vs Optimal**
I reconstructed the most common lineup the Cubs actually used each season from the Statcast data and simulated it head-to-head against the model's recommendation (500 simulated games each). Actual lineup simulations produced 4.8-5.1 runs per game, which matches real MLB team averages and is a strong sign the model is well-calibrated on absolute run production.

**A note on interpreting the optimal scores**: The optimizer runs the same 9-player roster through every inning of every simulated game. In reality, opposing pitchers change, pinch-hitters are used, and lineups turn over differently. This causes the optimizer's absolute run totals to be inflated relative to the actual lineup simulations. The meaningful finding is the delta between actual and optimal, not the optimal score in isolation. The actual lineup scores are the reliable benchmark.

## What I found

**Roster evolution**
The optimal lineup changed significantly across seasons. In 2023 Tauchman led off and the Cubs had a thinner roster with limited depth. By 2025 Tucker and Busch had joined, completely changing the top of the order. The model's optimal lineup reflects these roster changes directly.

**Hoerner**
Hoerner consistently ranks as a high-value bat despite modest traditional stats like wOBA. The Markov model captures that he avoids killing rallies and keeps innings alive better than aggregate stats reflect. His low strikeout rate and contact quality show up in his per-state transition probabilities.

**Sensitivity**
Actual lineup simulations across all three seasons came out within 0.3 runs per game of each other (4.81 to 5.07). I went into the sensitivity analysis expecting ordering not to matter much once you have the right players, that's the conventional wisdom. The shuffle results disagreed. std of ~0.7 runs/game across 200 random orderings of the same 9 players, with a 4+ run spread between worst and best. The optimizer is finding something real.

**Limitation**
The optimizer's run totals are inflated because the same 9 batters cycle through identically every inning. The actual lineup simulations are the more reliable numbers for judging absolute run production. Worth noting that the delta between actual and optimal is also inflated by this same artifact, since the optimizer finds orderings that exploit the cycling more aggressively than the actual lineup does. The head-to-head delta is still the most meaningful number in the project, just not a literal "runs left on the table" figure.

## Notebooks

Run in this order:

1. `exploration.ipynb` -- pulls Statcast data for all three seasons, builds the run expectancy table from 182k at bats, identifies the top 9 Cubs batters per season by plate appearances, and validates MLBAM player IDs
2. `markov_model.ipynb` -- builds per-player transition matrices and runs the optimizer for the 2023 five-player prototype
3. `multi_season_analysis.ipynb` -- full three-season comparison, actual vs optimal head-to-head with statistical significance testing, sensitivity analysis
4. `visualizations.ipynb` -- run expectancy heatmap, player RE comparison chart, lineup position chart

## Tools

Python, pandas, numpy, pybaseball, matplotlib, seaborn, scipy

## To run

```
pip install pybaseball pandas numpy matplotlib seaborn scipy jupyter
```

Run notebooks in the order listed above. Downloading Statcast data takes about 2 minutes per season via pybaseball. Data files are not included in the repo due to size, they are generated when you run `exploration.ipynb`. All intermediate data is saved to `data/` and loaded by subsequent notebooks.
