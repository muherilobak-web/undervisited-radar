# Undervisited Radar

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/competitions/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/muherilobak-web/undervisited-radar/rank.svg)](https://make.fun/competitions/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/muherilobak-web/undervisited-radar/reward.svg)](https://make.fun/competitions/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A small offline forecaster for the make.fun "Undervisited Radar" bounty. It
reads one JSON snapshot of Roblox games and writes a ranked list of at most
ten game ids expected to pass 100,000 total visits within 30 days after the
snapshot. Only games under 25,000 total visits are eligible.

## How it works

1. **Real days.** For each game, only the last up to 14 daily counts count,
   limited by the game's age in days. Zeros before release are days that did
   not exist yet, not days without visits.
2. **Platform drift.** The median, over established games, of the ratio of the
   last week's mean daily visits to the first week's mean. Drift tells the
   week type apart: below 0.905 the week is almost certainly a no-breakout
   week, so the answer is an empty list; 0.905–1.00 takes the top 3,
   1.00–1.15 the top 9, above 1.15 the top 10.
3. **Nine features per eligible game.** Coverage (log10 of the current level
   over the daily pace still needed to reach 100k), sustained slope (log
   growth between the medians of the two halves of the real days, immune to a
   single spike day), favorite ratio (capped at 0.10), session minutes
   (capped at 25), spike (log of the biggest day over the median — heavily
   penalised, weight −0.65), new-game level (only for games with five real
   days or fewer, weight 0.20), history (log of the number of real days),
   last-day direction (log of the last day over the median), and three-day
   direction (log of the mean of the last three days over the mean of the
   three before them, clamped to [−1, 1]).
4. **Logistic score.** Each feature is standardised with the means and
   standard deviations calibrated on the twelve public practice snapshots,
   weighted, summed with a bias, and passed through the logistic function.
   Games are ranked by probability, ties broken by ascending game id.

## Run

```sh
node main.ts <input.json> <output.json>
```

With no arguments it reads the single `.in` file in `/input` and writes the
same name with a `.out` extension to `/output`. Single file, no dependencies,
no network, no randomness — the same input always produces the same bytes.
