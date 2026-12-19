# Scottish Premiership Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 4,154 Scottish Premiership matches from 9 August 2008 to 8 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 8 November 2026 (75 matches). Regular season, the split into a Championship Group and a Relegation Group, and the Premiership play-off final (two legs).

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 4,154 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 375,237 |
| Columns | 213 |
| File | `Scotland_Premiership_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Regular Season | Championship Group | Relegation Group | Play-offs | Total |
|---|---:|---:|---:|---:|---:|
| 2008/2009 | 198 | 15 | 15 | – | 228 |
| 2009/2010 | 198 | 15 | 15 | – | 228 |
| 2010/2011 | 198 | 15 | 15 | – | 228 |
| 2011/2012 | 198 | 15 | 15 | – | 228 |
| 2012/2013 | 198 | 15 | 15 | – | 228 |
| 2013/2014 | 198 | 15 | 15 | 2 | 230 |
| 2014/2015 | 198 | 15 | 15 | 2 | 230 |
| 2015/2016 | 198 | 15 | 15 | 2 | 230 |
| 2016/2017 | 198 | 15 | 15 | 2 | 230 |
| 2017/2018 | 198 | 15 | 15 | 2 | 230 |
| 2018/2019 | 198 | 15 | 15 | 2 | 230 |
| 2019/2020 | 179 | – | – | – | 179 |
| 2020/2021 | 198 | 15 | 15 | 2 | 230 |
| 2021/2022 | 198 | 15 | 15 | 2 | 230 |
| 2022/2023 | 198 | 15 | 15 | 2 | 230 |
| 2023/2024 | 198 | 15 | 15 | 2 | 230 |
| 2024/2025 | 198 | 15 | 15 | 2 | 230 |
| 2025/2026 | 198 | 15 | 15 | 2 | 230 |
| 2026/2027 | 75 | – | – | – | 75 |

Every season from 2008/2009 to 2025/2026 has its 12 clubs and their 38 league matches each, except:
- **2019/2020**: 12 clubs, 29 to 30 league matches each — the season was stopped in March 2020 and not played to the end.

The Premiership play-off final is played over two legs by the club 11th in the Premiership and a Championship club; the earlier play-off rounds, played between Championship clubs only, are not in the file (48 matches).

Match endings: 4,151 in 90 minutes, 3 penalties.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | Scottish Premiership |
| `Match_ID` | `SPL_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Regular Season`, `Championship Group`, `Relegation Group`, `Play-offs` |
| `Round` | `Round 1` to `Round 38` for league matches; play-off final `Final 1st Leg`, `Final 2nd Leg` |
| `Date` | match day, UK date (`2008-08-09`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-09T11:30:00Z`) |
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
| 2008/2009 | 19 | 13 | 35 | 49 | 23 | 10 |
| 2009/2010 | 42 | 24 | 14 | 78 | 53 | 9 |
| 2010/2011 | 27 | 30 | 0 | 64 | 38 | 49 |
| 2011/2012 | 21 | 24 | 0 | 67 | 35 | 20 |
| 2012/2013 | 13 | 18 | – | 65 | 21 | 1 |
| 2013/2014 | 9 | 25 | – | 59 | 38 | 4 |
| 2014/2015 | 13 | 34 | 2 | 47 | 30 | – |
| 2015/2016 | 15 | 36 | 0 | 42 | 22 | – |
| 2016/2017 | 18 | 40 | 1 | 34 | 18 | 0 |
| 2017/2018 | 14 | 28 | 0 | 1 | 7 | 6 |
| 2018/2019 | 16 | 1 | – | 1 | 7 | – |
| 2019/2020 | 14 | – | – | 2 | 7 | 1 |
| 2020/2021 | 5 | 0 | – | – | 4 | 1 |
| 2021/2022 | – | 4 | – | 0 | 2 | – |
| 2022/2023 | 2 | 2 | – | 5 | 2 | 2 |
| 2023/2024 | 0 | 7 | 0 | 7 | 1 | – |
| 2024/2025 | – | 0 | – | 0 | 4 | – |
| 2025/2026 | 0 | 5 | – | 1 | – | – |
| 2026/2027 | – | – | – | 5 | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 90 | 35 | 56 | 41 | 47 | 73 |
| 2009/2010 | 98 | 89 | 71 | 93 | 50 | 61 |
| 2010/2011 | 98 | 100 | 99 | 96 | 66 | 100 |
| 2011/2012 | 94 | 100 | 100 | 100 | 61 | 98 |
| 2012/2013 | 97 | 92 | 100 | 99 | 48 | 95 |
| 2013/2014 | 96 | 49 | 95 | 97 | 76 | 94 |
| 2014/2015 | 97 | 45 | 96 | 97 | 80 | – |
| 2015/2016 | 95 | 88 | 98 | 98 | 92 | 26 |
| 2016/2017 | 99 | 95 | 99 | 87 | 95 | 100 |
| 2017/2018 | 99 | 95 | 99 | 90 | 96 | 82 |
| 2018/2019 | 98 | 94 | 100 | 98 | 96 | 98 |
| 2019/2020 | 92 | 98 | 100 | 97 | 93 | 99 |
| 2020/2021 | 99 | 98 | 100 | 99 | 93 | 100 |
| 2021/2022 | 96 | 86 | 99 | 99 | 96 | 100 |
| 2022/2023 | 94 | 97 | 98 | 95 | 99 | 100 |
| 2023/2024 | 99 | 98 | 99 | 96 | 99 | 100 |
| 2024/2025 | 99 | 95 | 100 | 98 | 92 | 99 |
| 2025/2026 | 98 | 30 | 100 | 95 | 97 | 100 |
| 2026/2027 | 100 | 97 | 100 | 96 | 94 | 100 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 36 | – | – | 2 | 1 | 42 |
| 2009/2010 | 50 | – | 37 | 5 | 4 | 89 |
| 2010/2011 | 72 | 15 | 75 | 11 | 4 | 100 |
| 2011/2012 | 88 | 37 | 88 | 14 | 18 | 97 |
| 2012/2013 | 86 | 67 | 96 | 7 | 21 | 96 |
| 2013/2014 | 84 | 38 | 76 | 66 | 46 | 94 |
| 2014/2015 | 86 | 30 | 89 | 71 | 57 | – |
| 2015/2016 | 94 | 16 | 94 | 80 | 80 | 29 |
| 2016/2017 | 89 | – | 89 | 67 | 82 | 100 |
| 2017/2018 | 94 | – | 93 | 75 | 89 | 82 |
| 2018/2019 | 88 | 53 | 91 | 81 | 89 | 98 |
| 2019/2020 | 83 | 56 | 90 | 74 | 84 | 100 |
| 2020/2021 | 82 | 69 | 92 | 78 | 87 | 100 |
| 2021/2022 | 87 | 79 | 93 | 83 | 92 | 100 |
| 2022/2023 | 80 | 83 | 87 | 78 | 83 | 100 |
| 2023/2024 | 94 | 79 | 94 | 81 | 94 | 100 |
| 2024/2025 | 90 | – | 91 | 85 | 82 | 99 |
| 2025/2026 | 87 | 16 | 89 | 72 | 81 | 100 |
| 2026/2027 | 76 | 93 | 90 | 73 | 92 | 100 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 50 | – | 14 | – | 6 | 33 |
| 2009/2010 | 87 | – | 75 | – | – | 38 |
| 2010/2011 | 94 | – | 98 | – | – | 82 |
| 2011/2012 | 97 | – | 97 | – | – | 23 |
| 2012/2013 | 97 | – | 98 | – | – | 68 |
| 2013/2014 | 95 | – | 92 | – | – | 81 |
| 2014/2015 | 95 | – | 92 | – | – | – |
| 2015/2016 | 96 | – | 98 | – | – | – |
| 2016/2017 | 96 | – | 97 | – | – | 8 |
| 2017/2018 | 89 | – | 97 | – | – | 80 |
| 2018/2019 | 97 | 56 | 96 | – | – | 98 |
| 2019/2020 | 95 | 93 | 98 | – | – | 100 |
| 2020/2021 | 95 | 96 | 98 | – | 44 | 100 |
| 2021/2022 | 91 | 85 | 99 | – | 79 | 99 |
| 2022/2023 | 90 | 98 | 99 | – | 0 | 98 |
| 2023/2024 | 94 | 96 | 96 | – | – | 98 |
| 2024/2025 | 96 | 97 | 99 | – | – | 99 |
| 2025/2026 | 96 | 30 | 98 | – | – | 90 |
| 2026/2027 | 96 | 82 | 98 | – | – | 94 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 3 | 25 | 34 | – | 3 | 41 |
| 2013/2014 | 72 | 34 | 90 | 59 | 23 | 94 |
| 2014/2015 | 80 | 30 | 89 | 67 | 57 | – |
| 2015/2016 | 85 | 64 | 91 | 73 | 83 | 29 |
| 2016/2017 | 82 | 72 | 88 | 58 | 81 | 100 |
| 2017/2018 | 82 | 78 | 93 | 74 | 85 | 25 |
| 2018/2019 | 82 | 75 | 93 | 80 | 85 | – |
| 2019/2020 | 82 | 74 | 94 | 75 | 86 | – |
| 2020/2021 | 80 | 78 | 93 | 82 | 87 | – |
| 2021/2022 | 83 | 76 | 93 | 79 | 89 | – |
| 2022/2023 | 74 | 79 | 86 | 73 | 83 | – |
| 2023/2024 | 81 | 80 | 90 | 79 | 86 | – |
| 2024/2025 | 82 | 83 | 92 | 79 | 79 | – |
| 2025/2026 | 75 | 20 | 88 | 74 | 82 | – |
| 2026/2027 | 77 | 72 | 88 | 72 | 90 | 74 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 31 | – | – | – | 27 | – |
| 2009/2010 | 82 | – | 46 | – | 42 | – |
| 2010/2011 | 98 | 85 | 82 | 1 | 60 | – |
| 2011/2012 | 92 | 88 | 88 | 3 | 57 | – |
| 2012/2013 | 93 | 82 | 94 | 3 | 46 | 11 |
| 2013/2014 | 95 | 42 | 94 | 90 | 72 | 83 |
| 2014/2015 | 96 | 36 | 92 | 85 | 75 | – |
| 2015/2016 | 94 | 79 | 97 | 90 | 88 | 26 |
| 2016/2017 | 96 | 81 | 93 | 80 | 89 | 96 |
| 2017/2018 | 97 | 87 | 97 | 88 | 95 | 38 |
| 2018/2019 | 98 | 91 | 96 | 90 | 56 | 44 |
| 2019/2020 | 89 | 94 | 95 | 91 | – | 100 |
| 2020/2021 | 96 | 96 | 97 | 95 | 0 | 99 |
| 2021/2022 | 93 | 84 | 93 | 97 | 20 | 100 |
| 2022/2023 | 92 | 96 | 78 | 90 | 92 | 99 |
| 2023/2024 | 97 | 93 | 83 | 91 | 91 | 100 |
| 2024/2025 | 96 | 93 | 82 | 95 | 83 | 99 |
| 2025/2026 | 97 | 28 | 89 | 92 | 91 | 43 |
| 2026/2027 | 98 | 94 | 88 | 93 | 93 | – |

## Said plainly

- **The 2026/2027 season stops on 8 November 2026**, 75 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill Over/Under 2.5: 2015/2016, 2016/2017, 2017/2018, 2024/2025, 2025/2026; Betway Double chance: 2019/2020, 2020/2021; Betfair Exchange 1X2: 2014/2015; Betfair Exchange Over/Under 2.5: 2014/2015; Betfair Exchange Asian handicap: 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2018/2019, 2019/2020, 2020/2021, 2021/2022, 2022/2023, 2023/2024, 2024/2025, 2025/2026; Betfair Exchange Double chance: 2014/2015.
- **Matches not played are not in the file**: 19 cancelled.
- **Closing prices left out**: 62 far from the other books' closing prices, 375 with an impossible margin (mostly Betfair Exchange), 534 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 278 with closing prices outside 1.40–3.50, not a main line (261 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 3 far from the line the 1X2 implies (2 of them William Hill's); 6 William Hill lines that are not quarter lines (2019/2020).
- **2,674 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 11,958 had a closing price but no opening price with its time; 294 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 16,371 prices that never moved take their closing price as opening price, at the time the book opened the market; 7 openings far from the other books' openings and 2 with an impossible margin were left out.
- **Team names are short names**, as the source writes them (`Aberdeen`, `Celtic`, `Dundee FC`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("Scotland_Premiership_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
