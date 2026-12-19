# FA Cup Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 2,694 FA Cup matches from 25 October 2008 to 9 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 9 November 2026 (40 matches). Every round from the first round proper to the final, replays included.

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 2,694 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 235,384 |
| Columns | 213 |
| File | `England_FA_Cup_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Qualifying | Knockout | Total | of which replays |
|---|---:|---:|---:|---:|
| 2008/2009 | 41 | 158 | 199 | 44 |
| 2009/2010 | – | 149 | 149 | 26 |
| 2010/2011 | – | 144 | 144 | 21 |
| 2011/2012 | – | 146 | 146 | 23 |
| 2012/2013 | – | 156 | 156 | 33 |
| 2013/2014 | – | 149 | 149 | 26 |
| 2014/2015 | – | 154 | 154 | 30 |
| 2015/2016 | – | 149 | 149 | 26 |
| 2016/2017 | – | 156 | 156 | 33 |
| 2017/2018 | – | 149 | 149 | 26 |
| 2018/2019 | – | 150 | 150 | 27 |
| 2019/2020 | – | 156 | 156 | 34 |
| 2020/2021 | – | 123 | 123 | – |
| 2021/2022 | – | 136 | 136 | 13 |
| 2022/2023 | – | 144 | 144 | 21 |
| 2023/2024 | – | 148 | 148 | 25 |
| 2024/2025 | – | 123 | 123 | – |
| 2025/2026 | – | 123 | 123 | – |
| 2026/2027 | – | 40 | 40 | – |

Stage `Qualifying` holds the final qualifying round, played before the first round proper: 41 matches, replays included, in 2008/2009 only. The other seasons start with the first round proper.

Match endings: 2,480 in 90 minutes, 129 extra time, 84 penalties, 1 awarded.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | FA Cup |
| `Match_ID` | `FAC_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Qualifying`, `Knockout` |
| `Round` | the round, named by the share of the draw left: `1/8-finals` is the last 16, `1/16-finals` the last 32, and so on back to the early rounds, then `Quarter-finals`, `Semi-finals`, `Final`; a replayed tie adds `Replay`; `Qualifying Round` or `Preliminary Round` before the first round |
| `Date` | match day, UK date (`2008-10-25`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-10-25T14:00:00Z`) |
| `Epoch` | the same instant in Unix seconds |
| `Home_Team`, `Away_Team` | club names |
| `HT_Home_Goals`, `HT_Away_Goals` | half-time score, empty when the source gives none |
| `FT_Home_Goals`, `FT_Away_Goals` | score after 90 minutes, stoppage time included, extra time excluded |
| `FT_Result` | `H`, `D` or `A` after 90 minutes |
| `Match_Ending` | `Full Time`, `Extra Time`, `Penalties` or `Awarded` |
| `AET_Home_Goals`, `AET_Away_Goals` | score after extra time, when extra time was played |
| `Penalties_Home`, `Penalties_Away` | penalty shoot-out score |

**Odds — 35 columns per bookmaker**, opening first, then closing, market by market:

```
{Book}_1X2_Home_Open    {Book}_1X2_Draw_Open    {Book}_1X2_Away_Open    {Book}_1X2_Open_Time
{Book}_1X2_Home_Close   {Book}_1X2_Draw_Close   {Book}_1X2_Away_Close   {Book}_1X2_Close_Time
{Book}_OU25_Over_Open   {Book}_OU25_Under_Open  {Book}_OU25_Open_Time
{Book}_OU25_Over_Close  {Book}_OU25_Under_Close {Book}_OU25_Close_Time
{Book}_AH_Line
{Book}_AH_Home_Open     {Book}_AH_Away_Open     {Book}_AH_Open_Time
{Book}_AH_Home_Close    {Book}_AH_Away_Close    {Book}_AH_Close_Time
{Book}_BTTS_Yes_Open    {Book}_BTTS_No_Open     {Book}_BTTS_Open_Time
{Book}_BTTS_Yes_Close   {Book}_BTTS_No_Close    {Book}_BTTS_Close_Time
{Book}_DC_1X_Open       {Book}_DC_12_Open       {Book}_DC_X2_Open       {Book}_DC_Open_Time
{Book}_DC_1X_Close      {Book}_DC_12_Close      {Book}_DC_X2_Close      {Book}_DC_Close_Time
```

`{Book}` is `Bet365`, `WilliamHill`, `BetVictor`, `Betfred` or `Betway`. `BetfairExchange` has the closing columns and its `AH_Line` only, 18 columns.

### How to read it

**Prices are decimal odds** (`2.10`).

**Every market is settled on the score after 90 minutes**, stoppage time included: extra time and penalties do not count, as books settle football markets. Compare them with `FT_Home_Goals` and `FT_Away_Goals`.

**1X2**: home win, draw, away win. **Double chance**: `1X` home or draw, `12` home or away, `X2` draw or away. **Over/Under 2.5**: total goals, the 2.5 line for every book. **Both teams to score**: `Yes` or `No`.

**Asian handicap: the line is the home team's**, in goals. `-0.75` means the home team gives 0.75 goals; the away team's line is the opposite. A quarter line (`-0.25`, `-0.75`, `+1.25`…) splits the stake between the two half lines around it. Each book's line is its main line: of the lines it priced, the one with the two closest prices at the close. The opening price is that book's opening on the same line.

**Betfair Exchange prices are exchange prices**, before commission, and closing only: its opening prices are not kept, the market being often empty or thin when it opens.

**One time per book, market and phase.** The `_Time` columns are ISO 8601 in UTC, to the minute.

**Every price has its time, and every bookmaker market has both its opening and its closing.** A bookmaker's market is in the file only when its opening price and its closing price are both known, each with its time; otherwise that bookmaker has no price on that market for that match. Betfair Exchange has closing prices only, each with its time.

**The closing price is the last price before kick-off; its time is the moment that price was set.** A price set more than 5 minutes after the scheduled kick-off is an in-play price: it is left out, and the bookmaker's opening on that market with it. A book that did not move for hours or days keeps an old closing time: the table counts, per season, the share of matches (in %) where the book's closing 1X2 was set more than 12 hours before kick-off.

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 14 | 23 | 21 | 2 | 14 | 6 |
| 2009/2010 | 29 | 20 | 3 | 60 | 35 | 8 |
| 2010/2011 | 17 | 13 | 0 | 50 | 40 | 7 |
| 2011/2012 | 9 | 11 | 2 | 52 | 23 | 4 |
| 2012/2013 | 5 | 18 | 0 | 49 | 18 | 0 |
| 2013/2014 | 9 | 25 | 7 | 45 | 22 | – |
| 2014/2015 | 13 | 49 | 1 | 55 | 30 | – |
| 2015/2016 | 8 | 23 | 0 | 25 | 7 | – |
| 2016/2017 | 9 | 28 | 1 | 26 | 16 | – |
| 2017/2018 | 11 | 24 | 1 | 15 | 7 | – |
| 2018/2019 | 12 | – | – | 6 | 9 | – |
| 2019/2020 | 9 | 0 | – | 1 | 5 | – |
| 2020/2021 | 1 | 0 | – | 2 | 4 | – |
| 2021/2022 | 2 | 1 | – | – | 2 | – |
| 2022/2023 | 0 | 1 | – | 2 | 2 | – |
| 2023/2024 | 2 | 0 | – | 9 | – | – |
| 2024/2025 | 1 | 2 | 3 | 2 | 1 | 1 |
| 2025/2026 | 1 | – | 0 | 4 | – | – |
| 2026/2027 | 2 | 2 | – | 10 | 2 | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 70 | 19 | 44 | 17 | 47 | 57 |
| 2009/2010 | 97 | 91 | 42 | 70 | 76 | 88 |
| 2010/2011 | 98 | 89 | 100 | 95 | 81 | 98 |
| 2011/2012 | 99 | 98 | 100 | 100 | 90 | 98 |
| 2012/2013 | 98 | 99 | 100 | 99 | 59 | 99 |
| 2013/2014 | 95 | 75 | 98 | 100 | 94 | 93 |
| 2014/2015 | 98 | 38 | 98 | 100 | 81 | – |
| 2015/2016 | 95 | 95 | 99 | 99 | 92 | 6 |
| 2016/2017 | 98 | 97 | 98 | 98 | 96 | 99 |
| 2017/2018 | 97 | 95 | 99 | 98 | 97 | 56 |
| 2018/2019 | 100 | 98 | 100 | 98 | 95 | 100 |
| 2019/2020 | 98 | 100 | 100 | 96 | 92 | 100 |
| 2020/2021 | 99 | 99 | 99 | 95 | 95 | 99 |
| 2021/2022 | 69 | 89 | 99 | 99 | 97 | 100 |
| 2022/2023 | 95 | 99 | 98 | 97 | 99 | 100 |
| 2023/2024 | 100 | 99 | 99 | 99 | 99 | 100 |
| 2024/2025 | 99 | 99 | 98 | 97 | 99 | 100 |
| 2025/2026 | 99 | 5 | 100 | 100 | 100 | 100 |
| 2026/2027 | 100 | 100 | 100 | 97 | 100 | 100 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 37 | – | – | 2 | 2 | 24 |
| 2009/2010 | 62 | – | 15 | 4 | 4 | 89 |
| 2010/2011 | 58 | 18 | 63 | 6 | 4 | 97 |
| 2011/2012 | 82 | 41 | 82 | 13 | 30 | 97 |
| 2012/2013 | 79 | 57 | 84 | 11 | 33 | 95 |
| 2013/2014 | 79 | 45 | 53 | 52 | 39 | 93 |
| 2014/2015 | 78 | 17 | 90 | 62 | 46 | – |
| 2015/2016 | 87 | – | 86 | 70 | 72 | 6 |
| 2016/2017 | 87 | – | 89 | 69 | 83 | 95 |
| 2017/2018 | 93 | – | 94 | 76 | 81 | 56 |
| 2018/2019 | 90 | 66 | 98 | 65 | 82 | 100 |
| 2019/2020 | 84 | 60 | 97 | 64 | 81 | 100 |
| 2020/2021 | 83 | 73 | 100 | 69 | 81 | 99 |
| 2021/2022 | 66 | 75 | 91 | 76 | 86 | 100 |
| 2022/2023 | 84 | 84 | 94 | 70 | 83 | 100 |
| 2023/2024 | 95 | 95 | 93 | 88 | 89 | 100 |
| 2024/2025 | 88 | – | 89 | 75 | 89 | 100 |
| 2025/2026 | 85 | 5 | 83 | 89 | 90 | 99 |
| 2026/2027 | 87 | 100 | 87 | 92 | 100 | 100 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 51 | – | 1 | – | 15 | 8 |
| 2009/2010 | 95 | – | 49 | – | – | 72 |
| 2010/2011 | 91 | – | 94 | – | – | 59 |
| 2011/2012 | 93 | – | 89 | – | – | 42 |
| 2012/2013 | 89 | – | 93 | 1 | – | 87 |
| 2013/2014 | 92 | – | 93 | – | – | 67 |
| 2014/2015 | 91 | – | 91 | – | – | – |
| 2015/2016 | 97 | – | 94 | – | – | – |
| 2016/2017 | 94 | – | 96 | – | – | 0 |
| 2017/2018 | 98 | – | 97 | – | – | 56 |
| 2018/2019 | 96 | 50 | 98 | – | – | 99 |
| 2019/2020 | 97 | 96 | 97 | 91 | – | 100 |
| 2020/2021 | 92 | 95 | 98 | – | 11 | 95 |
| 2021/2022 | 69 | 86 | 94 | – | 94 | 98 |
| 2022/2023 | 94 | 97 | 100 | – | 1 | 100 |
| 2023/2024 | 100 | 95 | 98 | – | – | 97 |
| 2024/2025 | 99 | 95 | 99 | – | – | 99 |
| 2025/2026 | 95 | 4 | 93 | – | – | 73 |
| 2026/2027 | 95 | 95 | 95 | – | – | 100 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 0 | 24 | 27 | – | 10 | 30 |
| 2013/2014 | 73 | 50 | 87 | 52 | 31 | 85 |
| 2014/2015 | 66 | 24 | 87 | 62 | 53 | – |
| 2015/2016 | 77 | 72 | 87 | 69 | 81 | 6 |
| 2016/2017 | 78 | 62 | 89 | 69 | 77 | 99 |
| 2017/2018 | 83 | 77 | 91 | 75 | 83 | – |
| 2018/2019 | 79 | 71 | 93 | 70 | 82 | – |
| 2019/2020 | 71 | 64 | 85 | 66 | 79 | – |
| 2020/2021 | 79 | 73 | 92 | 78 | 79 | – |
| 2021/2022 | 58 | 75 | 85 | 72 | 86 | – |
| 2022/2023 | 80 | 83 | 89 | 68 | 82 | – |
| 2023/2024 | 86 | 87 | 93 | 80 | 91 | – |
| 2024/2025 | 80 | 79 | 90 | 83 | 85 | – |
| 2025/2026 | 82 | 4 | 93 | 76 | 82 | – |
| 2026/2027 | 82 | 100 | 90 | 82 | 100 | 100 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 6 | – | – | – | 33 | – |
| 2009/2010 | 83 | – | 16 | – | 67 | – |
| 2010/2011 | 99 | 86 | 87 | 4 | 11 | – |
| 2011/2012 | 99 | 82 | 88 | 6 | 82 | – |
| 2012/2013 | 98 | 80 | 92 | 5 | 51 | 2 |
| 2013/2014 | 95 | 60 | 94 | 2 | 80 | 60 |
| 2014/2015 | 98 | 24 | 92 | 88 | 79 | – |
| 2015/2016 | 93 | 84 | 96 | 93 | 87 | 6 |
| 2016/2017 | 98 | 82 | 93 | 89 | 89 | 98 |
| 2017/2018 | 95 | 83 | 97 | 95 | 87 | 29 |
| 2018/2019 | 97 | 92 | 97 | 93 | 78 | 48 |
| 2019/2020 | 96 | 93 | 94 | 92 | – | 100 |
| 2020/2021 | 95 | 94 | 94 | 96 | 16 | 95 |
| 2021/2022 | 65 | 86 | 91 | 91 | 42 | 96 |
| 2022/2023 | 95 | 97 | 81 | 93 | 90 | 99 |
| 2023/2024 | 97 | 95 | 83 | 90 | 93 | 99 |
| 2024/2025 | 96 | 94 | 52 | 90 | 91 | 99 |
| 2025/2026 | 97 | 4 | 84 | 93 | 90 | 47 |
| 2026/2027 | 100 | 100 | 87 | 90 | 100 | – |

## Said plainly

- **The 2026/2027 season stops on 9 November 2026**, 40 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill 1X2: 2025/2026; William Hill Over/Under 2.5: 2014/2015, 2015/2016, 2016/2017, 2017/2018, 2024/2025, 2025/2026; William Hill Asian handicap: 2025/2026; William Hill Both teams to score: 2025/2026; William Hill Double chance: 2025/2026; Betway Double chance: 2010/2011, 2019/2020, 2020/2021; Betfair Exchange 1X2: 2014/2015, 2015/2016; Betfair Exchange Over/Under 2.5: 2014/2015, 2015/2016; Betfair Exchange Asian handicap: 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2015/2016, 2017/2018, 2018/2019, 2019/2020, 2020/2021, 2021/2022, 2022/2023, 2023/2024, 2024/2025, 2025/2026; Betfair Exchange Double chance: 2014/2015, 2015/2016.
- **18 matches are not in the file because the source gives only their final score after extra time or penalties**, between 2008/2009 and 2011/2012, not the score after 90 minutes on which every market is settled.
- **The half-time score is empty when the source gives none: 394 matches**, mostly in 2008/2009 (56%), 2009/2010 (63%), 2010/2011 (72%), 2011/2012 (55%). The score after 90 minutes is there for every match.
- **1 match was awarded off the pitch** (`Match_Ending` `Awarded`): the score columns hold the awarded result, which may not be a score played on the pitch. Leave it out when you settle bets.
- **Matches not played are not in the file**: 5 cancelled.
- **408 replays are marked `Replay`**: the second meeting of the same two clubs in the same round, after a draw or when the source calls it a replay.
- **Closing prices left out**: 41 far from the other books' closing prices, 293 with an impossible margin (mostly Betfair Exchange), 585 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 173 with closing prices outside 1.40–3.50, not a main line (142 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 25 far from the line the 1X2 implies (22 of them William Hill's).
- **1,750 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 7,599 had a closing price but no opening price with its time; 292 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 9,619 prices that never moved take their closing price as opening price, at the time the book opened the market; 9 openings far from the other books' openings and 1 with an impossible margin were left out, and 1 dated after kick-off.
- **Team names are short names**, as the source writes them (`AFC Fylde`, `AFC Wimbledon`, `Accrington`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("England_FA_Cup_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

# no-vig home-win probability at Bet365's close
inv = 1 / df[["Bet365_1X2_Home_Close", "Bet365_1X2_Draw_Close", "Bet365_1X2_Away_Close"]]
p_home = inv.iloc[:, 0] / inv.sum(axis=1)

# price movement, open to close, on the home win
move = df.Bet365_1X2_Home_Close / df.Bet365_1X2_Home_Open - 1

# a bookmaker's closing price against the exchange
edge = df.WilliamHill_1X2_Home_Close / df.BetfairExchange_1X2_Home_Close - 1

# goals after 90 minutes against the over/under 2.5
over = (df.FT_Home_Goals + df.FT_Away_Goals) > 2.5
```

## Licence

Single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question: contact@oliviersportsdata.com

*Olivier Sports Data — From Chicken Area 🐔*
