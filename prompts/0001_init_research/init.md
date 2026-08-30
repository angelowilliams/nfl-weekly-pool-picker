# NFL WEEKLY POOL PICKER
## Background
I am in a NFL pool. Each week, you predict teams to win each game. Every correct prediction is 1 point. Whoever racks up the most points by the end of the season wins a huge prize pool. Each week, the player with the most points for that week gets a smaller prize pool.

The core assumption underlying this project is that the majority of players are probably trying to balance the overall season contest with the weekly contest. This means that a player focusing exclusively on the weekly prize may be about to eke out extra EV.

## Goal
Given:
* Data on all of last season's picks.
* Access to a betting market's lines to calculate each team's odds of winning each week.

We can:
* Determine clusters/archetypes of players.
* Use those clusters alongside real moneyline odds to stochastically model future behavior.
* Use the stochastic model to determine which set of picks has the highest EV through a Monte Carlo simulation.
* Ultimately, have a plus EV strategy.

First, we need to evaluate this idea itself and build a foundation of knowledge to reference.

## First task
1. Identify 10 categories/perspectives/angles for researching this project. Present the categories to the user for feedback and refinement, only continue after getting approval. Every step after this can be handled autonomously.
2. For each category, spawn 5 Luna subagents. Have it research and formulate opinions on how to best approach/implement that theme to maximize Ev and the health of the project and output its opinion in prompts/0001_init_research/luna/{theme-title}-{subagent-number}.md
3. Once the Luna subagents finish, for each theme, spawn a Terra subagent to synthesis the 5 Luna docs into one summary doc. The terra subagent should keep the best ideas and remove the worst, synthesizing all the information into a final report on the theme. Each Terra agent will output its summary to prompts/0001_init_research/terra/{theme-title}.md
4. Once the Terra subagents finish, a final Sol agent synthesis each theme into a final Markdown document for my consumption. Present the final report in prompts/0001_init_research/output.md.

## Other info
* Last year, the entry fee was x, with 155 entries. Each weekly winner received 7x.
* This will likely be a set of Python scripts, but we could take a different approach.
* There is a sample of the full dataset in datasets/2025-2026/week1.xlsx
* At the start of the week when players submit their picks, each player also picks the final score of the last game of the week. If players tie with their point totals for a week, the tiebreaker is determined by whose guess for the final score was closer to the true final score.
* We'd like to be able to backtest our approach on some of the 2025-2026 dataset.
* While doing research, don't execute any actual code or change anything on this system.
* Cite sources in reports.
