# Cubs Batting Order Optimizer

*Completed as part of statistics coursework at the University of Illinois.*

I wanted to know if batting order actually matters or if managers are just moving pieces around for no reason. Conventional wisdom says it doesn't matter much as long as you have the right players. The results here are more nuanced than I expected.

## What it does

Builds a Markov chain model of each Cubs batter from their real Statcast at-bats, then uses simulated annealing to find the batting order that produces the most runs. Ran it for 2023, 2024, and 2025, and compared the model's recommendations against what the manager actually ran each season.

Baseball has 24 game states — every combination of which bases are occupied and how many outs there are. For each player I built a 24×25 transition matrix from their at-bats: rows are current states, columns are probabilities of transitioning to each next state, plus a 25th absorbing state for when the inning ends. The run expectancy table comes from 182k+ real at-bats (sanity check: bases loaded nobody out = 1.43, empty bases two outs = 0.07).

The optimizer randomly swaps players in the lineup, accepts improvements immediately, and occasionally accepts worse options to avoid getting stuck in a local optimum. Each candidate lineup gets evaluated across 500 simulated games.

## What I found

The actual vs. optimal comparison, with 95% bootstrap confidence intervals on the delta:

| Season | Actual (R/G) | Optimal (R/G) | Delta | 95% CI |
|--------|-------------|---------------|-------|--------|
| 2023   | ~5.27       | ~5.10         | −0.17 | see notebook |
| 2024   | ~4.76       | ~4.80         | +0.04 | see notebook |
| 2025   | ~4.76       | ~5.56         | +0.80 | see notebook |

For 2023 and 2024, the confidence intervals include zero — the manager's ordering is statistically indistinguishable from the model's optimal. For 2025 there's a large gap, but that data was pulled mid-season and several players have sparse matrices, so that result is less reliable.

The 2023 result is worth flagging: the model's "optimal" actually scores slightly fewer runs than the actual lineup when re-evaluated fresh. With 300 SA iterations and 500 simulations per candidate, the best lineup found during search has a score that's partly luck. Evaluated independently, it regresses toward the mean. The manager's 2023 ordering was close enough to optimal that the optimizer couldn't reliably beat it.

Shuffling the same 9 players randomly 200 times gives a standard deviation of about 0.33 runs per game. The variance decomposition (see cell 12 of multi_season_analysis.ipynb) shows most of that total variance is game-to-game randomness, not lineup ordering — meaning lineup choice is a real but small lever relative to player quality.

Hoerner comes out well every season despite middling traditional stats. His value is in what he doesn't do: low strikeout rate, makes contact, doesn't kill rallies. That shows up in his per-state transition probabilities even when wOBA misses it.

## How the analysis was built

### Transition matrices and thin data

The first version of the matrix builder just used raw proportions: divide counts by row totals. The problem is that some (player, base-out state) combinations barely ever occur in a season. Runners on 2nd and 3rd with 2 outs comes up maybe 5 times for a given batter — if one of those ends in a double, the matrix says the player hits doubles 20% of the time from that state, which is noise.

The fix: shrink each row toward the league average using sample size as the weight.

```
P_final = w * P_player + (1-w) * P_league
w = n_row / (n_row + k),  k = 200
```

A player with 200 at-bats from a given state gets 50% weight on their own data, 50% on the league average. A player with 5 at-bats from that state gets 2.5% weight — basically the league average. This is James-Stein shrinkage applied to each row independently. The k=200 pseudocount isn't derived from anything principled, but varying it between 100 and 500 doesn't change the final results much (see sensitivity cell). Players affected most: Shaw and Wisdom, who had the thinnest data in their respective seasons.

### The simulation bug

The first version of the simulation reset to the top of the lineup at the start of every inning. That's not how baseball works — if the 6-hole hitter makes the last out of the 3rd, the 7-hole hitter leads off the 4th. Because the optimizer puts the best hitters at the top, they were getting more plate appearances per game than in a real game, which inflated the delta between actual and optimal. The original version was showing +0.55 to +0.69 R/G across all seasons, about 6–10× larger than the literature says batting order effects should be.

The fix was one change: `simulate_half_inning` takes a `start_pos` argument and returns the ending position, and `simulate_game` carries that forward across all 9 innings. After the fix, results align with Tango, Lichtman, and Dolphin (*The Book*), which puts batting order effects at roughly 5–15 runs per season between a well-ordered and poorly-ordered lineup with the same players. The commented-out original is still in the notebook.

### Significance testing

The original test was an independent 2-sample t-test: simulate 500 games with the actual lineup, simulate 500 games with the optimal lineup, test whether the means differ. That's technically valid, but misses that both lineups use the same player matrices, so the game-to-game noise is correlated. If it's a "hard to score" day for the matrices (which happens w/ Monte Carlo variance), it's hard to score for both lineups. Running both with matched random seeds turns this into a paired test, which has lower variance in the estimated difference and tighter standard errors.

The replaced code is commented out in cell 9 of multi_season_analysis.ipynb.

Beyond the paired test, bootstrapping the transition matrices themselves (resampling each player's at-bats and rebuilding from scratch 200 times) propagates matrix uncertainty into the CI. If the bootstrap CI agrees with the paired-simulation CI, it means the results aren't being driven by overfitting to thin-data rows. They agree.

### What "not significant" means

For 2023 and 2024, the appropriate framing isn't "p=0.41, no effect." It's that the estimated effect is small and the confidence interval is wide enough to include zero. The effect could plausibly be anywhere from saving ~0.1 runs per game to costing ~0.2 runs per game, and we don't have enough resolution to distinguish. That's a different statement than "no effect exists." It means: this model, with one season of data per player and 500 simulations per test, doesn't have the precision to detect batting order effects smaller than a few tenths of a run per game. Given that the literature says effects are 5–15 runs per season (~0.03–0.09 R/G), that precision gap is real and worth noting.

## Limitations

- Transition matrices are built from however many at-bats each player had that season. Bench players or guys who were traded mid-year have thinner data. Shrinkage helps but doesn't eliminate the problem.
- The model doesn't account for pitcher matchups, platoon splits, or lineup protection. It treats every plate appearance as the same regardless of context. This is probably the biggest remaining gap.
- Simulated annealing won't necessarily find the global optimum. 300 iterations gets you in the right neighborhood — the top and bottom of the lineup were stable across runs, but middle spots moved around. A simple quality-sorted heuristic gets most of the way there; the marginal gain from SA is real but small.
- 2025 data was pulled mid-season, so those results reflect partial-year matrices for several players.

## Notebooks

Run in this order:

1. `exploration.ipynb` — Statcast download, run expectancy table, player ID validation
2. `markov_model.ipynb` — 5-player 2023 prototype, includes the original buggy simulation and the fix
3. `multi_season_analysis.ipynb` — full 3-season analysis: smoothed matrices, SA optimization, paired simulation, bootstrap CIs, variance decomposition, heuristic baseline comparison, sensitivity analysis
4. `visualizations.ipynb` — charts

## Setup

```
pip install -r requirements.txt
```

Statcast downloads take about 2 minutes per season. Data files aren't in the repo. they get generated when you run `exploration.ipynb`. Run the notebooks in order.
