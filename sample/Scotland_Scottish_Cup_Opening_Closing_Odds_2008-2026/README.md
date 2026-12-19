# Scottish Cup Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 1,789 Scottish Cup matches from 27 September 2008 to 31 October 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 31 October 2026 (50 matches). Every round the source covers, from the early rounds to the final, replays included.

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 1,789 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 86,890 |
| Columns | 213 |
| File | `Scotland_Scottish_Cup_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Qualifying | Knockout | Total | of which replays |
|---|---:|---:|---:|---:|
| 2008/2009 | – | 90 | 90 | 9 |
| 2009/2010 | – | 98 | 98 | 18 |
| 2010/2011 | – | 103 | 103 | 23 |
| 2011/2012 | – | 95 | 95 | 15 |
| 2012/2013 | 2 | 98 | 100 | 17 |
| 2013/2014 | – | 98 | 98 | 17 |
| 2014/2015 | – | 95 | 95 | 14 |
| 2015/2016 | – | 101 | 101 | 20 |
| 2016/2017 | – | 99 | 99 | 18 |
| 2017/2018 | – | 86 | 86 | 5 |
| 2018/2019 | – | 92 | 92 | 12 |
| 2019/2020 | – | 94 | 94 | 13 |
| 2020/2021 | – | 71 | 71 | – |
| 2021/2022 | – | 115 | 115 | 14 |
| 2022/2023 | – | 100 | 100 | – |
| 2023/2024 | – | 101 | 101 | – |
| 2024/2025 | – | 100 | 100 | – |
| 2025/2026 | – | 101 | 101 | – |
| 2026/2027 | – | 50 | 50 | – |

Stage `Qualifying` holds 2 preliminary-round matches of 2012/2013. The number of early-round matches changes from season to season with the rounds the source covers.

Match endings: 1,659 in 90 minutes, 69 extra time, 59 penalties, 2 awarded.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | Scottish Cup |
| `Match_ID` | `SC_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Qualifying`, `Knockout` |
| `Round` | the round, named by the share of the draw left: `1/8-finals` is the last 16, `1/16-finals` the last 32, and so on back to the early rounds, then `Quarter-finals`, `Semi-finals`, `Final`; a replayed tie adds `Replay`; `Qualifying Round` or `Preliminary Round` before the first round |
| `Date` | match day, UK date (`2008-09-27`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-09-27T13:30:00Z`) |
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
| 2008/2009 | 4 | 11 | 16 | 17 | – | 5 |
| 2009/2010 | 25 | 5 | 3 | 59 | 34 | 1 |
| 2010/2011 | 29 | 26 | 1 | 62 | 30 | 1 |
| 2011/2012 | 26 | 39 | 2 | 51 | 39 | 24 |
| 2012/2013 | 9 | 36 | 10 | 24 | 41 | – |
| 2013/2014 | 23 | 60 | 10 | 36 | 47 | – |
| 2014/2015 | 16 | 28 | 7 | 46 | 22 | – |
| 2015/2016 | 15 | 33 | 15 | 12 | 10 | – |
| 2016/2017 | 25 | 44 | 13 | 12 | 9 | – |
| 2017/2018 | 20 | 45 | 10 | 4 | 10 | – |
| 2018/2019 | 20 | 25 | 12 | 11 | 12 | – |
| 2019/2020 | 15 | – | 7 | 6 | 6 | – |
| 2020/2021 | 1 | – | – | 3 | 1 | 1 |
| 2021/2022 | 9 | – | – | 1 | 2 | – |
| 2022/2023 | 6 | – | 3 | 4 | – | – |
| 2023/2024 | 7 | – | 1 | 16 | 1 | – |
| 2024/2025 | – | – | 4 | 2 | – | – |
| 2025/2026 | 3 | – | 1 | 10 | 1 | – |
| 2026/2027 | 15 | – | 10 | – | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 54 | 18 | 26 | 18 | 28 | 43 |
| 2009/2010 | 61 | 53 | 29 | 32 | 29 | 52 |
| 2010/2011 | 53 | 63 | 62 | 35 | 40 | 56 |
| 2011/2012 | 66 | 90 | 80 | 49 | 50 | 52 |
| 2012/2013 | 53 | 61 | 75 | 37 | 29 | 64 |
| 2013/2014 | 64 | 54 | 95 | 72 | 40 | 83 |
| 2014/2015 | 52 | 26 | 66 | 72 | 32 | – |
| 2015/2016 | 56 | 59 | 94 | 90 | 49 | 3 |
| 2016/2017 | 55 | 74 | 61 | 71 | 53 | 54 |
| 2017/2018 | 61 | 72 | 77 | 72 | 58 | 37 |
| 2018/2019 | 65 | 51 | 84 | 73 | 60 | 56 |
| 2019/2020 | 80 | 2 | 90 | 88 | 67 | 60 |
| 2020/2021 | 88 | 38 | 95 | 92 | 78 | 88 |
| 2021/2022 | 62 | 4 | 23 | 64 | 40 | 50 |
| 2022/2023 | 72 | 3 | 60 | 74 | 43 | 60 |
| 2023/2024 | 68 | 0 | 70 | 66 | 50 | 50 |
| 2024/2025 | 72 | – | 50 | 67 | 67 | 62 |
| 2025/2026 | 61 | – | 62 | 63 | 54 | 49 |
| 2026/2027 | 26 | – | 20 | 30 | – | 8 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 32 | – | – | 4 | 1 | 24 |
| 2009/2010 | 32 | – | 16 | 2 | 5 | 50 |
| 2010/2011 | 34 | 6 | 35 | 9 | 2 | 45 |
| 2011/2012 | 49 | 30 | 53 | 7 | 11 | 44 |
| 2012/2013 | 38 | 25 | 70 | 17 | 15 | 54 |
| 2013/2014 | 36 | 9 | 21 | 36 | 18 | 48 |
| 2014/2015 | 49 | 6 | 48 | 35 | 16 | – |
| 2015/2016 | 57 | 0 | 69 | 47 | 40 | 7 |
| 2016/2017 | 57 | – | 48 | 54 | 39 | 62 |
| 2017/2018 | 52 | – | 55 | 45 | 51 | 34 |
| 2018/2019 | 61 | 19 | 64 | 60 | 44 | 56 |
| 2019/2020 | 75 | 1 | 71 | 56 | 57 | 71 |
| 2020/2021 | 85 | 19 | 76 | 73 | 67 | 91 |
| 2021/2022 | 53 | 3 | 21 | 40 | 33 | 59 |
| 2022/2023 | 57 | 3 | 53 | 36 | 38 | 64 |
| 2023/2024 | 61 | 0 | 66 | 49 | 41 | 53 |
| 2024/2025 | 68 | – | 48 | 63 | 63 | 62 |
| 2025/2026 | 53 | – | 57 | 48 | 47 | 50 |
| 2026/2027 | 10 | – | 12 | 16 | – | 8 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 41 | – | 1 | – | – | 8 |
| 2009/2010 | 52 | – | 22 | – | – | 5 |
| 2010/2011 | 39 | – | 35 | – | – | 24 |
| 2011/2012 | 52 | – | 56 | – | – | 12 |
| 2012/2013 | 42 | – | 41 | – | – | 22 |
| 2013/2014 | 43 | – | 40 | – | – | 28 |
| 2014/2015 | 46 | – | 36 | – | – | – |
| 2015/2016 | 45 | – | 52 | – | – | – |
| 2016/2017 | 45 | – | 36 | – | – | 2 |
| 2017/2018 | 47 | – | 58 | – | – | 34 |
| 2018/2019 | 53 | 16 | 73 | – | – | 46 |
| 2019/2020 | 54 | 2 | 71 | 15 | – | 46 |
| 2020/2021 | 81 | 29 | 83 | – | 57 | 80 |
| 2021/2022 | 51 | 3 | 23 | – | 37 | 40 |
| 2022/2023 | 60 | 3 | 62 | – | 9 | 52 |
| 2023/2024 | 56 | 0 | 69 | – | – | 41 |
| 2024/2025 | 68 | 1 | 49 | – | – | 57 |
| 2025/2026 | 60 | – | 62 | – | – | 21 |
| 2026/2027 | 26 | – | 22 | – | – | 4 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 1 | 11 | 7 | – | 3 | 15 |
| 2013/2014 | 36 | 12 | 47 | 43 | 12 | 31 |
| 2014/2015 | 40 | 12 | 51 | 40 | 20 | – |
| 2015/2016 | 43 | 26 | 64 | 53 | 44 | 7 |
| 2016/2017 | 29 | 31 | 52 | 53 | 44 | 56 |
| 2017/2018 | 51 | 34 | 53 | 52 | 51 | – |
| 2018/2019 | 63 | 22 | 66 | 65 | 57 | – |
| 2019/2020 | 59 | 1 | 72 | 65 | 57 | – |
| 2020/2021 | 69 | 22 | 85 | 84 | 76 | – |
| 2021/2022 | 42 | 3 | 3 | 47 | 32 | – |
| 2022/2023 | 36 | 3 | 4 | 54 | 34 | – |
| 2023/2024 | 46 | 0 | 64 | 47 | 39 | – |
| 2024/2025 | 47 | – | 47 | 65 | 64 | – |
| 2025/2026 | 47 | – | 59 | 43 | 48 | – |
| 2026/2027 | 10 | – | 16 | 14 | – | 8 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 10 | – | – | – | – | – |
| 2009/2010 | 45 | – | 24 | – | 17 | – |
| 2010/2011 | 50 | 42 | 35 | – | – | – |
| 2011/2012 | 54 | 47 | 50 | 4 | 32 | – |
| 2012/2013 | 48 | 31 | 39 | 23 | 24 | 3 |
| 2013/2014 | 60 | 19 | 47 | – | 27 | 16 |
| 2014/2015 | 48 | 20 | 38 | 1 | 25 | – |
| 2015/2016 | 51 | 36 | 60 | 61 | 43 | 3 |
| 2016/2017 | 48 | 38 | 53 | 53 | 51 | 49 |
| 2017/2018 | 54 | 43 | 58 | 56 | 48 | 12 |
| 2018/2019 | 56 | 42 | 67 | 68 | 38 | 34 |
| 2019/2020 | 79 | 1 | 71 | 77 | – | 53 |
| 2020/2021 | 85 | 23 | 90 | 85 | 15 | 77 |
| 2021/2022 | 57 | 1 | 21 | 57 | 13 | 51 |
| 2022/2023 | 68 | 3 | 46 | 54 | 30 | 64 |
| 2023/2024 | 66 | 0 | 54 | 59 | 43 | 52 |
| 2024/2025 | 71 | 1 | 35 | 64 | 60 | 52 |
| 2025/2026 | 56 | – | 49 | 53 | 51 | 20 |
| 2026/2027 | 26 | – | 18 | 28 | – | – |

## Said plainly

- **The 2026/2027 season stops on 31 October 2026**, 50 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: BetVictor Both teams to score: 2021/2022, 2022/2023; Betway Double chance: 2019/2020, 2020/2021, 2021/2022; Betfair Exchange 1X2: 2014/2015, 2015/2016; Betfair Exchange Over/Under 2.5: 2014/2015, 2015/2016.
- **12 matches are not in the file because the source gives only their final score after extra time or penalties**, between 2008/2009 and 2024/2025, not the score after 90 minutes on which every market is settled.
- **The half-time score is empty when the source gives none: 433 matches**, mostly in 2008/2009 (87%), 2009/2010 (85%), 2010/2011 (82%), 2011/2012 (46%), 2013/2014 (32%), 2014/2015 (16%), 2015/2016 (19%), 2016/2017 (20%), 2017/2018 (19%), 2021/2022 (21%), and 11 in other seasons. The score after 90 minutes is there for every match.
- **2 matches were awarded off the pitch** (`Match_Ending` `Awarded`): the score columns hold the awarded result, which may not be a score played on the pitch. Leave them out when you settle bets.
- **Matches not played are not in the file**: 6 cancelled.
- **195 replays are marked `Replay`**: the second meeting of the same two clubs in the same round, after a draw or when the source calls it a replay.
- **Closing prices left out**: 69 far from the other books' closing prices, 703 with an impossible margin (mostly Betfair Exchange), 183 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 47 with closing prices outside 1.40–3.50, not a main line (44 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 1 far from the line the 1X2 implies.
- **475 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 6,167 had a closing price but no opening price with its time; 79 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 3,598 prices that never moved take their closing price as opening price, at the time the book opened the market; 13 openings far from the other books' openings and 0 with an impossible margin were left out.
- **Team names are short names**, as the source writes them (`Aberdeen`, `Airdrieonians`, `Albion Rovers`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("Scotland_Scottish_Cup_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
