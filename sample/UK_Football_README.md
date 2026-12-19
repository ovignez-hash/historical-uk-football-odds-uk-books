# Historical UK Football Odds — 9 Competitions · 100% UK Bookmakers · Opening & Closing

48,965 matches of English and Scottish football, from 5 August 2008 to 20 November 2026: the four English leagues, the Scottish Premiership and the four national cups, every season from 2008/2009 to 2025/2026, and 2026/2027 through 20 November 2026.

For every match, the opening and the closing prices of five UK bookmakers — Bet365, William Hill, BetVictor, Betfred and Betway — on five markets, each price with the time it was recorded, and the Betfair Exchange closing prices.

| | |
|---|---|
| Matches | 48,965 |
| Competitions | 9: Premier League, Championship, League One, League Two, FA Cup, League Cup, Scottish Premiership, Scottish Cup, Scottish League Cup |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Bookmakers | Bet365 · William Hill · BetVictor · Betfred · Betway — opening and closing |
| Exchange | Betfair Exchange — closing |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 4,385,488 |
| Files | 9 CSV files (UTF-8, comma-separated), one per competition, the same 213 columns in each |

## The 9 files

| Competition | Folder | Matches | Stages |
|---|---|---:|---|
| Premier League | `England_Premier_League_Opening_Closing_Odds_2008-2026` | 6,940 | Regular Season |
| Championship | `England_Championship_Opening_Closing_Odds_2008-2026` | 10,206 | Regular Season, Play-offs |
| League One | `England_League_One_Opening_Closing_Odds_2008-2026` | 10,036 | Regular Season, Play-offs |
| League Two | `England_League_Two_Opening_Closing_Odds_2008-2026` | 10,087 | Regular Season, Play-offs |
| FA Cup | `England_FA_Cup_Opening_Closing_Odds_2008-2026` | 2,694 | Qualifying, Knockout |
| League Cup | `England_League_Cup_Opening_Closing_Odds_2008-2026` | 1,710 | Qualifying, Knockout |
| Scottish Premiership | `Scotland_Premiership_Opening_Closing_Odds_2008-2026` | 4,154 | Regular Season, Championship Group, Relegation Group, Play-offs |
| Scottish Cup | `Scotland_Scottish_Cup_Opening_Closing_Odds_2008-2026` | 1,789 | Qualifying, Knockout |
| Scottish League Cup | `Scotland_League_Cup_Opening_Closing_Odds_2008-2026` | 1,349 | Group Stage, Knockout |

Each folder holds the CSV file and its own README: the data dictionary, the matches per season, the coverage of every bookmaker and market season by season, the closing-time table and every check run before delivery.

## Coverage

Share of matches with the bookmaker's opening and closing prices (Betfair Exchange: its closing price), the 9 competitions together, in %, rounded down, counted from the first season of each market (1X2, Over/Under 2.5, Asian handicap, Double chance from 2008/2009; Both teams to score from 2012/2013).

| | 1X2 | Over/Under 2.5 | Asian handicap | Both teams to score | Double chance |
|---|---:|---:|---:|---:|---:|
| Bet365 | 97 | 80 | 90 | 71 | 91 |
| William Hill | 81 | 34 | 34 | 57 | 67 |
| BetVictor | 94 | 81 | 89 | 84 | 84 |
| Betfred | 91 | 56 | 7 | 66 | 65 |
| Betway | 85 | 61 | 9 | 70 | 64 |
| Betfair Exchange | 84 | 83 | 66 | 21 | 50 |

## Good to know

- **Every market is settled on the score after 90 minutes**, stoppage time included, as books settle football markets: `FT_Home_Goals` and `FT_Away_Goals` are there for every match.
- **Every price has its time, and every bookmaker market has both its opening and its closing price.** A price that never moved opens at its closing price, at the time the book opened the market; when no price of a market moved at all, the opening time is not known and that bookmaker's market is left out.
- **The closing price is the last price before kick-off**, set at most 5 minutes after the scheduled kick-off. Its time is the moment the price was set, which can be hours or days before kick-off when the book did not move.
- **Not in the files**: 306 matches not played (cancelled, postponed, walkovers), and 98 matches for which the source gives only the final score after extra time or penalties, not the score after 90 minutes.
- **18 matches were awarded off the pitch** (`Match_Ending` `Awarded`): kept, with their awarded result.
- **Cup rounds are named by the share of the draw left** (`1/8-finals` is the last 16), and replayed ties carry `Replay`.
- **The 9 files share the same columns**, so they stack into one table (see below).
- **The 2026/2027 season stops on 20 November 2026.** Later matches come with the monthly update.

## Quick start

```python
import glob
import pandas as pd

files = sorted(glob.glob("*/*_Opening_Closing_Odds_2008-2026.csv"))
df = pd.concat([pd.read_csv(f, low_memory=False) for f in files], ignore_index=True)

# matches per competition and season
df.groupby(["Competition", "Season"]).size()

# no-vig home-win probability at Bet365's close
inv = 1 / df[["Bet365_1X2_Home_Close", "Bet365_1X2_Draw_Close", "Bet365_1X2_Away_Close"]]
p_home = inv.iloc[:, 0] / inv.sum(axis=1)
```

## Licence

Single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question: contact@oliviersportsdata.com

*Olivier Sports Data — From Chicken Area 🐔*
