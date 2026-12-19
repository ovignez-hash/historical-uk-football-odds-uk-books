# League One Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 10,036 League One matches from 9 August 2008 to 20 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 20 November 2026 (164 matches). Regular season and play-offs (two-legged semi-finals, then the final).

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 10,036 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 909,593 |
| Columns | 213 |
| File | `England_League_One_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Regular Season | Play-offs | Total |
|---|---:|---:|---:|
| 2008/2009 | 552 | 4 | 556 |
| 2009/2010 | 552 | 4 | 556 |
| 2010/2011 | 552 | 5 | 557 |
| 2011/2012 | 552 | 5 | 557 |
| 2012/2013 | 552 | 5 | 557 |
| 2013/2014 | 552 | 5 | 557 |
| 2014/2015 | 552 | 5 | 557 |
| 2015/2016 | 552 | 5 | 557 |
| 2016/2017 | 552 | 5 | 557 |
| 2017/2018 | 552 | 5 | 557 |
| 2018/2019 | 552 | 5 | 557 |
| 2019/2020 | 400 | 5 | 405 |
| 2020/2021 | 552 | 5 | 557 |
| 2021/2022 | 552 | 5 | 557 |
| 2022/2023 | 552 | 5 | 557 |
| 2023/2024 | 552 | 5 | 557 |
| 2024/2025 | 552 | 5 | 557 |
| 2025/2026 | 552 | 5 | 557 |
| 2026/2027 | 164 | – | 164 |

Every season from 2008/2009 to 2025/2026 has its 24 clubs and their 46 league matches each, except:
- **2019/2020**: 23 clubs, 34 to 36 league matches each — the season was stopped in March 2020 and not played to the end.

Match endings: 10,026 in 90 minutes, 8 penalties, 2 extra time.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | League One |
| `Match_ID` | `L1_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Regular Season`, `Play-offs` |
| `Round` | `Round 1` to `Round 46` for league matches; play-off matches `Semi-finals 1st Leg`, `Semi-finals 2nd Leg`, `Final` |
| `Date` | match day, UK date (`2008-08-09`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-09T11:00:00Z`) |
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
| 2008/2009 | 20 | 13 | 20 | 38 | 26 | 9 |
| 2009/2010 | 47 | 13 | 15 | 79 | 47 | 3 |
| 2010/2011 | 28 | 21 | 0 | – | 45 | 69 |
| 2011/2012 | 17 | 8 | 0 | 66 | 28 | 18 |
| 2012/2013 | 8 | 15 | 0 | 67 | 31 | 1 |
| 2013/2014 | 6 | 21 | – | 64 | 35 | 2 |
| 2014/2015 | 8 | 35 | 2 | 45 | 27 | 100 |
| 2015/2016 | 5 | 30 | 0 | 34 | 15 | – |
| 2016/2017 | 5 | 35 | 0 | 19 | 9 | – |
| 2017/2018 | 4 | 22 | 0 | 0 | 5 | 5 |
| 2018/2019 | 16 | 1 | 0 | 0 | 9 | – |
| 2019/2020 | 14 | 0 | 0 | 2 | 7 | 0 |
| 2020/2021 | 3 | 0 | – | 1 | 3 | 1 |
| 2021/2022 | 4 | 2 | 0 | 1 | 3 | 1 |
| 2022/2023 | 4 | 3 | 0 | 5 | 1 | 1 |
| 2023/2024 | 3 | 11 | 0 | 8 | 0 | – |
| 2024/2025 | – | 2 | 0 | 3 | 2 | – |
| 2025/2026 | 0 | 2 | 0 | 4 | 0 | – |
| 2026/2027 | – | 1 | 0 | 5 | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 94 | 54 | 58 | 45 | 57 | 79 |
| 2009/2010 | 99 | 93 | 74 | 88 | 51 | 61 |
| 2010/2011 | 100 | 96 | 99 | – | 73 | 99 |
| 2011/2012 | 99 | 100 | 99 | 100 | 66 | 99 |
| 2012/2013 | 99 | 95 | 100 | 99 | 53 | 97 |
| 2013/2014 | 100 | 43 | 97 | 99 | 80 | 98 |
| 2014/2015 | 99 | 45 | 88 | 98 | 80 | 2 |
| 2015/2016 | 100 | 92 | 98 | 98 | 94 | 26 |
| 2016/2017 | 100 | 97 | 100 | 97 | 92 | 100 |
| 2017/2018 | 100 | 98 | 99 | 93 | 97 | 84 |
| 2018/2019 | 100 | 96 | 100 | 99 | 95 | 97 |
| 2019/2020 | 100 | 98 | 99 | 97 | 95 | 99 |
| 2020/2021 | 100 | 98 | 99 | 98 | 95 | 99 |
| 2021/2022 | 97 | 91 | 100 | 98 | 95 | 98 |
| 2022/2023 | 97 | 97 | 99 | 97 | 99 | 99 |
| 2023/2024 | 99 | 96 | 100 | 97 | 99 | 100 |
| 2024/2025 | 100 | 98 | 100 | 96 | 97 | 100 |
| 2025/2026 | 100 | 28 | 100 | 98 | 97 | 100 |
| 2026/2027 | 100 | 98 | 100 | 93 | 100 | 99 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 35 | – | – | 0 | 2 | 47 |
| 2009/2010 | 48 | – | 30 | 1 | 1 | 85 |
| 2010/2011 | 69 | 15 | 76 | – | 5 | 99 |
| 2011/2012 | 80 | 38 | 85 | 7 | 12 | 99 |
| 2012/2013 | 81 | 66 | 91 | 9 | 21 | 97 |
| 2013/2014 | 77 | 28 | 76 | 65 | 40 | 98 |
| 2014/2015 | 83 | 24 | 90 | 70 | 47 | – |
| 2015/2016 | 91 | 15 | 93 | 80 | 74 | 29 |
| 2016/2017 | 89 | – | 94 | 75 | 80 | 100 |
| 2017/2018 | 91 | – | 96 | 72 | 85 | 84 |
| 2018/2019 | 87 | 43 | 95 | 74 | 84 | 100 |
| 2019/2020 | 89 | 69 | 99 | 73 | 85 | 99 |
| 2020/2021 | 92 | 64 | 99 | 77 | 84 | 98 |
| 2021/2022 | 94 | 75 | 97 | 81 | 86 | 98 |
| 2022/2023 | 92 | 83 | 94 | 80 | 89 | 100 |
| 2023/2024 | 95 | 77 | 91 | 78 | 83 | 100 |
| 2024/2025 | 92 | – | 92 | 80 | 84 | 100 |
| 2025/2026 | 90 | 15 | 83 | 80 | 84 | 100 |
| 2026/2027 | 89 | 89 | 89 | 70 | 98 | 99 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 56 | – | 14 | – | – | 35 |
| 2009/2010 | 89 | – | 71 | – | – | 33 |
| 2010/2011 | 91 | – | 96 | – | – | 86 |
| 2011/2012 | 94 | – | 94 | – | – | 24 |
| 2012/2013 | 95 | – | 97 | – | – | 77 |
| 2013/2014 | 93 | – | 96 | – | – | 80 |
| 2014/2015 | 95 | – | 87 | – | – | – |
| 2015/2016 | 94 | – | 97 | – | – | – |
| 2016/2017 | 95 | – | 98 | – | – | 0 |
| 2017/2018 | 90 | – | 98 | – | – | 84 |
| 2018/2019 | 95 | 54 | 98 | – | – | 100 |
| 2019/2020 | 93 | 95 | 98 | 81 | – | 100 |
| 2020/2021 | 95 | 95 | 97 | 12 | 54 | 98 |
| 2021/2022 | 95 | 89 | 98 | – | 95 | 98 |
| 2022/2023 | 93 | 97 | 99 | – | 4 | 99 |
| 2023/2024 | 92 | 96 | 96 | – | – | 98 |
| 2024/2025 | 95 | 98 | 98 | – | – | 99 |
| 2025/2026 | 94 | 27 | 97 | – | – | 95 |
| 2026/2027 | 95 | 88 | 99 | – | – | 98 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 0 | 24 | 35 | – | 4 | 40 |
| 2013/2014 | 74 | 31 | 87 | 54 | 21 | 97 |
| 2014/2015 | 75 | 33 | 85 | 65 | 50 | – |
| 2015/2016 | 80 | 63 | 92 | 73 | 74 | 29 |
| 2016/2017 | 78 | 73 | 91 | 73 | 78 | 100 |
| 2017/2018 | 80 | 74 | 90 | 76 | 84 | 29 |
| 2018/2019 | 75 | 65 | 88 | 70 | 82 | – |
| 2019/2020 | 74 | 66 | 93 | 74 | 82 | – |
| 2020/2021 | 77 | 65 | 88 | 75 | 83 | – |
| 2021/2022 | 83 | 74 | 93 | 77 | 87 | – |
| 2022/2023 | 78 | 81 | 94 | 78 | 86 | – |
| 2023/2024 | 81 | 73 | 91 | 72 | 84 | – |
| 2024/2025 | 79 | 75 | 91 | 78 | 83 | – |
| 2025/2026 | 74 | 22 | 87 | 74 | 80 | – |
| 2026/2027 | 73 | 63 | 81 | 62 | 96 | 78 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 32 | – | – | – | 34 | – |
| 2009/2010 | 85 | – | 42 | – | 42 | – |
| 2010/2011 | 99 | 86 | 98 | – | 7 | – |
| 2011/2012 | 98 | 87 | 99 | 1 | 35 | – |
| 2012/2013 | 99 | 84 | 98 | 1 | 52 | 15 |
| 2013/2014 | 100 | 38 | 96 | 90 | 73 | 91 |
| 2014/2015 | 100 | 39 | 89 | 88 | 75 | – |
| 2015/2016 | 99 | 82 | 94 | 92 | 92 | 27 |
| 2016/2017 | 100 | 88 | 96 | 87 | 89 | 96 |
| 2017/2018 | 100 | 89 | 98 | 88 | 92 | 44 |
| 2018/2019 | 98 | 94 | 97 | 91 | 59 | 44 |
| 2019/2020 | 98 | 94 | 95 | 92 | – | 99 |
| 2020/2021 | 95 | 93 | 96 | 91 | 31 | 98 |
| 2021/2022 | 95 | 88 | 96 | 96 | 56 | 98 |
| 2022/2023 | 95 | 96 | 95 | 94 | 94 | 100 |
| 2023/2024 | 97 | 88 | 95 | 91 | 93 | 100 |
| 2024/2025 | 98 | 91 | 94 | 92 | 91 | 99 |
| 2025/2026 | 98 | 28 | 92 | 94 | 93 | 42 |
| 2026/2027 | 96 | 96 | 92 | 90 | 99 | – |

## Said plainly

- **The 2026/2027 season stops on 20 November 2026**, 164 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill Over/Under 2.5: 2015/2016, 2016/2017, 2017/2018, 2024/2025, 2025/2026; Betfred 1X2: 2010/2011; Betway Double chance: 2019/2020; Betfair Exchange 1X2: 2014/2015; Betfair Exchange Over/Under 2.5: 2014/2015; Betfair Exchange Asian handicap: 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2018/2019, 2019/2020, 2020/2021, 2021/2022, 2022/2023, 2023/2024, 2024/2025, 2025/2026; Betfair Exchange Double chance: 2014/2015.
- **2 matches are not in the file because the source gives only their final score after extra time or penalties**, between 2008/2009 and 2009/2010, not the score after 90 minutes on which every market is settled.
- **The half-time score is empty when the source gives none: 2,224 matches**, mostly in 2008/2009 (100%), 2009/2010 (100%), 2010/2011 (99%), 2011/2012 (99%). The score after 90 minutes is there for every match.
- **Matches not played are not in the file**: 152 cancelled, 6 postponed and not yet played.
- **Closing prices left out**: 94 far from the other books' closing prices, 964 with an impossible margin (mostly Betfair Exchange), 1,104 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 598 with closing prices outside 1.40–3.50, not a main line (598 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 3 far from the line the 1X2 implies; 5 William Hill lines that are not quarter lines (2019/2020).
- **5,809 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 28,142 had a closing price but no opening price with its time; 673 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 42,854 prices that never moved take their closing price as opening price, at the time the book opened the market; 7 openings far from the other books' openings and 6 with an impossible margin were left out.
- **Team names are short names**, as the source writes them (`AFC Wimbledon`, `Accrington`, `Barnsley`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("England_League_One_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
