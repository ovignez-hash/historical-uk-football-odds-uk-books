# League Two Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 10,087 League Two matches from 9 August 2008 to 14 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 14 November 2026 (174 matches). Regular season and play-offs (two-legged semi-finals, then the final).

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 10,087 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 912,689 |
| Columns | 213 |
| File | `England_League_Two_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Regular Season | Play-offs | Total |
|---|---:|---:|---:|
| 2008/2009 | 552 | 4 | 556 |
| 2009/2010 | 552 | 5 | 557 |
| 2010/2011 | 552 | 5 | 557 |
| 2011/2012 | 552 | 5 | 557 |
| 2012/2013 | 552 | 5 | 557 |
| 2013/2014 | 552 | 5 | 557 |
| 2014/2015 | 552 | 5 | 557 |
| 2015/2016 | 552 | 5 | 557 |
| 2016/2017 | 552 | 5 | 557 |
| 2017/2018 | 552 | 5 | 557 |
| 2018/2019 | 552 | 5 | 557 |
| 2019/2020 | 440 | 5 | 445 |
| 2020/2021 | 552 | 5 | 557 |
| 2021/2022 | 552 | 5 | 557 |
| 2022/2023 | 552 | 5 | 557 |
| 2023/2024 | 552 | 5 | 557 |
| 2024/2025 | 552 | 5 | 557 |
| 2025/2026 | 552 | 5 | 557 |
| 2026/2027 | 174 | – | 174 |

Every season from 2008/2009 to 2025/2026 has its 24 clubs and their 46 league matches each, except:
- **2019/2020**: 24 clubs, 36 to 37 league matches each — the season was stopped in March 2020 and not played to the end.

Match endings: 10,073 in 90 minutes, 8 extra time, 6 penalties.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | League Two |
| `Match_ID` | `L2_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Regular Season`, `Play-offs` |
| `Round` | `Round 1` to `Round 46` for league matches; play-off matches `Semi-finals 1st Leg`, `Semi-finals 2nd Leg`, `Final` |
| `Date` | match day, UK date (`2008-08-09`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-09T14:00:00Z`) |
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
| 2008/2009 | 21 | 12 | 20 | 41 | 23 | 8 |
| 2009/2010 | 49 | 14 | 17 | 77 | 46 | 2 |
| 2010/2011 | 29 | 21 | 1 | 69 | 43 | 6 |
| 2011/2012 | 17 | 12 | 0 | 68 | 33 | 12 |
| 2012/2013 | 8 | 17 | 0 | 70 | 33 | 26 |
| 2013/2014 | 5 | 26 | 0 | 66 | 34 | 2 |
| 2014/2015 | 8 | 45 | 2 | 50 | 28 | 100 |
| 2015/2016 | 10 | 34 | 1 | 39 | 19 | 1 |
| 2016/2017 | 9 | 37 | 0 | 19 | 13 | 0 |
| 2017/2018 | 12 | 29 | 0 | 2 | 11 | 5 |
| 2018/2019 | 19 | 1 | 0 | 1 | 14 | – |
| 2019/2020 | 14 | 1 | 0 | 0 | 6 | 1 |
| 2020/2021 | 4 | 1 | 0 | 1 | 3 | 1 |
| 2021/2022 | 7 | 5 | – | 1 | 4 | 0 |
| 2022/2023 | 4 | 5 | 0 | 8 | 2 | 2 |
| 2023/2024 | 9 | 15 | 0 | 14 | 0 | – |
| 2024/2025 | 0 | 3 | 0 | 7 | 2 | – |
| 2025/2026 | 0 | 5 | 0 | 6 | 0 | – |
| 2026/2027 | 0 | 1 | – | 9 | 1 | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 95 | 52 | 52 | 43 | 57 | 77 |
| 2009/2010 | 100 | 91 | 73 | 89 | 53 | 84 |
| 2010/2011 | 100 | 98 | 99 | 97 | 73 | 99 |
| 2011/2012 | 100 | 98 | 99 | 99 | 66 | 100 |
| 2012/2013 | 99 | 95 | 99 | 99 | 50 | 98 |
| 2013/2014 | 100 | 43 | 95 | 98 | 80 | 95 |
| 2014/2015 | 99 | 45 | 88 | 98 | 80 | 2 |
| 2015/2016 | 100 | 91 | 98 | 99 | 95 | 27 |
| 2016/2017 | 99 | 97 | 99 | 95 | 93 | 100 |
| 2017/2018 | 100 | 96 | 100 | 94 | 96 | 84 |
| 2018/2019 | 100 | 97 | 100 | 99 | 96 | 100 |
| 2019/2020 | 100 | 96 | 99 | 96 | 95 | 100 |
| 2020/2021 | 99 | 97 | 100 | 98 | 96 | 99 |
| 2021/2022 | 99 | 91 | 100 | 98 | 96 | 98 |
| 2022/2023 | 96 | 99 | 97 | 98 | 98 | 99 |
| 2023/2024 | 99 | 98 | 100 | 98 | 99 | 100 |
| 2024/2025 | 100 | 98 | 99 | 97 | 97 | 100 |
| 2025/2026 | 100 | 28 | 100 | 96 | 97 | 100 |
| 2026/2027 | 99 | 98 | 100 | 93 | 100 | 100 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 31 | – | – | 1 | 2 | 46 |
| 2009/2010 | 44 | – | 31 | 1 | 2 | 84 |
| 2010/2011 | 63 | 14 | 72 | 7 | 6 | 99 |
| 2011/2012 | 80 | 39 | 85 | 8 | 16 | 100 |
| 2012/2013 | 76 | 59 | 92 | 8 | 21 | 96 |
| 2013/2014 | 76 | 23 | 70 | 56 | 39 | 96 |
| 2014/2015 | 81 | 16 | 81 | 57 | 44 | – |
| 2015/2016 | 89 | 11 | 93 | 82 | 76 | 30 |
| 2016/2017 | 90 | – | 98 | 75 | 82 | 100 |
| 2017/2018 | 89 | – | 98 | 71 | 83 | 84 |
| 2018/2019 | 91 | 44 | 96 | 69 | 83 | 100 |
| 2019/2020 | 89 | 61 | 97 | 70 | 82 | 99 |
| 2020/2021 | 92 | 67 | 97 | 77 | 85 | 99 |
| 2021/2022 | 91 | 75 | 95 | 78 | 86 | 98 |
| 2022/2023 | 87 | 80 | 91 | 76 | 86 | 100 |
| 2023/2024 | 93 | 78 | 91 | 77 | 84 | 100 |
| 2024/2025 | 93 | – | 91 | 81 | 82 | 100 |
| 2025/2026 | 89 | 13 | 84 | 80 | 83 | 100 |
| 2026/2027 | 91 | 86 | 84 | 77 | 98 | 100 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 52 | – | 11 | – | – | 34 |
| 2009/2010 | 91 | – | 72 | – | – | 31 |
| 2010/2011 | 92 | – | 95 | – | – | 87 |
| 2011/2012 | 94 | – | 94 | – | – | 70 |
| 2012/2013 | 94 | – | 94 | – | – | 78 |
| 2013/2014 | 94 | – | 93 | – | – | 74 |
| 2014/2015 | 93 | – | 87 | – | – | – |
| 2015/2016 | 92 | – | 98 | – | – | – |
| 2016/2017 | 94 | – | 99 | – | – | 0 |
| 2017/2018 | 88 | – | 99 | – | – | 84 |
| 2018/2019 | 92 | 54 | 98 | – | – | 100 |
| 2019/2020 | 93 | 95 | 98 | 79 | – | 99 |
| 2020/2021 | 92 | 94 | 99 | 13 | 54 | 99 |
| 2021/2022 | 95 | 90 | 99 | – | 94 | 97 |
| 2022/2023 | 92 | 97 | 99 | – | 2 | 100 |
| 2023/2024 | 94 | 97 | 96 | – | – | 99 |
| 2024/2025 | 94 | 95 | 98 | – | – | 99 |
| 2025/2026 | 94 | 26 | 97 | – | – | 95 |
| 2026/2027 | 91 | 76 | 96 | – | – | 99 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 0 | 26 | 33 | – | 5 | 31 |
| 2013/2014 | 68 | 28 | 88 | 57 | 19 | 90 |
| 2014/2015 | 73 | 26 | 82 | 57 | 47 | – |
| 2015/2016 | 77 | 67 | 91 | 76 | 77 | 30 |
| 2016/2017 | 78 | 73 | 92 | 75 | 82 | 100 |
| 2017/2018 | 76 | 73 | 89 | 71 | 80 | 30 |
| 2018/2019 | 71 | 64 | 88 | 68 | 82 | – |
| 2019/2020 | 69 | 63 | 90 | 71 | 79 | – |
| 2020/2021 | 78 | 66 | 89 | 74 | 78 | – |
| 2021/2022 | 76 | 70 | 91 | 76 | 80 | – |
| 2022/2023 | 76 | 73 | 91 | 78 | 82 | – |
| 2023/2024 | 79 | 71 | 89 | 77 | 81 | – |
| 2024/2025 | 79 | 69 | 90 | 78 | 81 | – |
| 2025/2026 | 73 | 19 | 89 | 75 | 80 | – |
| 2026/2027 | 64 | 56 | 85 | 66 | 99 | 79 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 33 | – | – | – | 35 | – |
| 2009/2010 | 87 | – | 45 | – | 45 | – |
| 2010/2011 | 99 | 87 | 98 | – | 8 | – |
| 2011/2012 | 98 | 91 | 99 | 0 | 34 | – |
| 2012/2013 | 99 | 83 | 97 | 0 | 49 | 3 |
| 2013/2014 | 100 | 38 | 91 | 91 | 73 | 82 |
| 2014/2015 | 99 | 38 | 87 | 91 | 75 | – |
| 2015/2016 | 100 | 84 | 96 | 92 | 90 | 27 |
| 2016/2017 | 99 | 89 | 97 | 86 | 92 | 98 |
| 2017/2018 | 100 | 86 | 95 | 87 | 89 | 40 |
| 2018/2019 | 100 | 92 | 96 | 89 | 58 | 43 |
| 2019/2020 | 98 | 92 | 95 | 87 | – | 100 |
| 2020/2021 | 95 | 92 | 95 | 92 | 43 | 98 |
| 2021/2022 | 96 | 88 | 96 | 96 | 67 | 98 |
| 2022/2023 | 95 | 97 | 96 | 91 | 94 | 100 |
| 2023/2024 | 97 | 90 | 96 | 94 | 92 | 100 |
| 2024/2025 | 97 | 89 | 95 | 92 | 92 | 100 |
| 2025/2026 | 98 | 26 | 92 | 92 | 91 | 43 |
| 2026/2027 | 98 | 91 | 93 | 89 | 99 | – |

## Said plainly

- **The 2026/2027 season stops on 14 November 2026**, 174 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill Over/Under 2.5: 2014/2015, 2015/2016, 2016/2017, 2017/2018, 2024/2025, 2025/2026; William Hill Both teams to score: 2025/2026; Betway Double chance: 2019/2020; Betfair Exchange 1X2: 2014/2015; Betfair Exchange Over/Under 2.5: 2014/2015; Betfair Exchange Asian handicap: 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2018/2019, 2019/2020, 2020/2021, 2021/2022, 2022/2023, 2023/2024, 2024/2025, 2025/2026; Betfair Exchange Double chance: 2014/2015.
- **1 matches are not in the file because the source gives only their final score after extra time or penalties**, in 2008/2009, not the score after 90 minutes on which every market is settled.
- **The half-time score is empty when the source gives none: 2,227 matches**, mostly in 2008/2009 (100%), 2009/2010 (100%), 2010/2011 (100%), 2011/2012 (100%). The score after 90 minutes is there for every match.
- **Matches not played are not in the file**: 112 cancelled, 2 postponed and not yet played.
- **Closing prices left out**: 92 far from the other books' closing prices, 858 with an impossible margin (mostly Betfair Exchange), 1,190 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 509 with closing prices outside 1.40–3.50, not a main line (506 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 9 William Hill lines that are not quarter lines (2019/2020).
- **5,051 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 30,423 had a closing price but no opening price with its time; 741 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 44,488 prices that never moved take their closing price as opening price, at the time the book opened the market; 11 openings far from the other books' openings and 4 with an impossible margin were left out.
- **Team names are short names**, as the source writes them (`AFC Wimbledon`, `Accrington`, `Aldershot`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("England_League_Two_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
