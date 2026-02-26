# Cubs Batting Order Optimizer

I wanted to know if batting order actually matters or if managers are just 
moving pieces around for no reason. Conventional wisdom says it doesn't matter 
much as long as you have the right players. This model says otherwise.

## What it does

Builds a Markov chain model of each Cubs batter from their real Statcast 
at-bats, then uses simulated annealing to find the batting order that produces 
the most runs. Ran it for 2023, 2024, and 2025, and compared the model's 
recommendations against what the manager actually ran each season.

Baseball has 24 game states, every combination of which bases are occupied and 
how many outs there are. For each player I built a 24x25 transition matrix from 
their at-bats: rows are current states, columns are probabilities of moving to 
each next state, plus a 25th absorbing state for when the inning ends. The run 
expectancy table comes from 182k+ real at-bats and calibrates against published 
RE24 numbers (bases loaded nobody out = 1.43, empty bases two outs = 0.07).

The optimizer randomly swaps players in the lineup, accepts improvements 
immediately, and occasionally accepts worse options to avoid getting stuck in a 
local optimum. Each candidate lineup gets evaluated across 500 simulated games.

One thing to know before looking at the numbers: the optimizer runs the same 9 
players through every inning of every simulated game, which inflates the optimal 
run totals relative to the actual lineup simulations. The number that matters is 
the delta between actual and optimal, not the optimal score in isolation. The 
actual lineup simulations come out at 4.8 to 5.1 runs per game, which is in line 
with real MLB team averages. That's the sign the model is calibrated correctly.

## What I found

Shuffling the same 9 players randomly 200 times gives a standard deviation of 
about 0.7 runs per game and a 4+ run spread between the best and worst orderings. 
Bigger effect than I expected.

Hoerner comes out well every season despite middling traditional stats. His value 
is in what he doesn't do -- low strikeout rate, makes contact, doesn't kill 
rallies. That shows up in his per-state transition probabilities even when wOBA 
misses it.

The roster changed a lot from 2023 to 2025. Tauchman gone after 2023, Bellinger
left after 2024, Tucker and Shaw and Kelly new in 2025. The optimal lineup shifts
accordingly.

## Notebooks

Run in this order:

1. `exploration.ipynb` -- Statcast download, run expectancy table, player ID validation
2. `markov_model.ipynb` -- 5-player 2023 prototype
3. `multi_season_analysis.ipynb` -- full 3-season comparison, actual vs optimal, significance testing, sensitivity analysis
4. `visualizations.ipynb` -- charts

## Setup

pip install -r requirements.txt

Statcast downloads take about 2 minutes per season. Data files aren't included 
in the repo -- they get generated when you run exploration.ipynb. Run notebooks 
in order.