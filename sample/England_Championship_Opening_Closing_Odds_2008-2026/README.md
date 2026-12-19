# Championship Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 10,206 Championship matches from 9 August 2008 to 7 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 7 November 2026 (180 matches). Regular season and play-offs (two-legged semi-finals, then the final).

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 10,206 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 945,381 |
| Columns | 213 |
| File | `England_Championship_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Regular Season | Play-offs | Total |
|---|---:|---:|---:|
| 2008/2009 | 552 | 5 | 557 |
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
| 2019/2020 | 552 | 5 | 557 |
| 2020/2021 | 552 | 5 | 557 |
| 2021/2022 | 552 | 5 | 557 |
| 2022/2023 | 552 | 5 | 557 |
| 2023/2024 | 552 | 5 | 557 |
| 2024/2025 | 552 | 5 | 557 |
| 2025/2026 | 552 | 5 | 557 |
| 2026/2027 | 180 | – | 180 |

Every season from 2008/2009 to 2025/2026 has its 24 clubs and their 46 league matches each.

Match endings: 10,194 in 90 minutes, 6 penalties, 5 extra time, 1 awarded.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | Championship |
| `Match_ID` | `CH_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Regular Season`, `Play-offs` |
| `Round` | `Round 1` to `Round 46` for league matches; play-off matches `Semi-finals 1st Leg`, `Semi-finals 2nd Leg`, `Final` |
| `Date` | match day, UK date (`2008-08-09`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-09T11:45:00Z`) |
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
| 2008/2009 | 19 | 14 | 45 | 37 | 23 | 6 |
| 2009/2010 | 40 | 19 | 18 | 66 | 43 | 30 |
| 2010/2011 | 24 | 23 | 0 | 65 | 40 | 28 |
| 2011/2012 | 13 | 10 | 0 | 57 | 26 | 13 |
| 2012/2013 | 7 | 14 | 0 | 66 | 24 | 0 |
| 2013/2014 | 5 | 14 | 0 | 57 | 37 | 2 |
| 2014/2015 | 7 | 30 | 2 | 38 | 25 | 100 |
| 2015/2016 | 6 | 26 | 0 | 28 | 21 | – |
| 2016/2017 | 6 | 29 | 0 | 23 | 11 | – |
| 2017/2018 | 3 | 18 | – | 17 | 4 | 5 |
| 2018/2019 | 10 | 1 | 0 | 18 | 9 | 0 |
| 2019/2020 | 10 | 0 | 0 | 21 | 9 | – |
| 2020/2021 | 6 | 1 | – | 4 | 4 | 1 |
| 2021/2022 | 2 | 2 | – | 0 | 3 | 2 |
| 2022/2023 | 3 | 1 | – | 4 | 2 | 1 |
| 2023/2024 | 2 | 7 | – | 6 | 1 | – |
| 2024/2025 | 0 | 1 | – | 4 | 2 | 0 |
| 2025/2026 | 0 | 4 | – | 2 | 0 | – |
| 2026/2027 | 0 | 1 | – | 4 | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 94 | 50 | 67 | 41 | 61 | 79 |
| 2009/2010 | 99 | 91 | 75 | 87 | 63 | 47 |
| 2010/2011 | 100 | 98 | 99 | 99 | 75 | 99 |
| 2011/2012 | 97 | 100 | 99 | 100 | 75 | 99 |
| 2012/2013 | 99 | 95 | 100 | 100 | 57 | 99 |
| 2013/2014 | 100 | 45 | 97 | 99 | 89 | 97 |
| 2014/2015 | 99 | 42 | 91 | 97 | 88 | 2 |
| 2015/2016 | 100 | 89 | 99 | 99 | 95 | 25 |
| 2016/2017 | 100 | 98 | 100 | 94 | 94 | 100 |
| 2017/2018 | 100 | 96 | 99 | 93 | 97 | 82 |
| 2018/2019 | 99 | 97 | 99 | 99 | 97 | 100 |
| 2019/2020 | 100 | 96 | 100 | 99 | 97 | 100 |
| 2020/2021 | 99 | 98 | 99 | 98 | 97 | 100 |
| 2021/2022 | 95 | 86 | 99 | 98 | 98 | 100 |
| 2022/2023 | 96 | 97 | 99 | 97 | 98 | 99 |
| 2023/2024 | 99 | 98 | 100 | 97 | 100 | 100 |
| 2024/2025 | 99 | 98 | 100 | 96 | 94 | 100 |
| 2025/2026 | 99 | 25 | 99 | 96 | 98 | 100 |
| 2026/2027 | 100 | 98 | 100 | 95 | 100 | 100 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 41 | – | – | 0 | 1 | 43 |
| 2009/2010 | 62 | – | 37 | 3 | 2 | 83 |
| 2010/2011 | 73 | 13 | 75 | 6 | 5 | 99 |
| 2011/2012 | 82 | 39 | 89 | 9 | 19 | 98 |
| 2012/2013 | 81 | 68 | 97 | 9 | 24 | 99 |
| 2013/2014 | 82 | 35 | 73 | 69 | 46 | 98 |
| 2014/2015 | 87 | 25 | 87 | 67 | 54 | 0 |
| 2015/2016 | 91 | 17 | 93 | 82 | 82 | 27 |
| 2016/2017 | 91 | – | 94 | 75 | 85 | 100 |
| 2017/2018 | 92 | – | 96 | 77 | 87 | 80 |
| 2018/2019 | 78 | 50 | 99 | 70 | 86 | 100 |
| 2019/2020 | 77 | 75 | 100 | 75 | 86 | 100 |
| 2020/2021 | 81 | 77 | 99 | 78 | 86 | 99 |
| 2021/2022 | 83 | 77 | 99 | 81 | 90 | 98 |
| 2022/2023 | 84 | 82 | 93 | 76 | 87 | 100 |
| 2023/2024 | 94 | 84 | 95 | 81 | 89 | 100 |
| 2024/2025 | 90 | – | 97 | 81 | 83 | 100 |
| 2025/2026 | 84 | 14 | 91 | 83 | 84 | 100 |
| 2026/2027 | 85 | 92 | 97 | 82 | 96 | 100 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 49 | – | 12 | – | 8 | 31 |
| 2009/2010 | 90 | – | 70 | – | – | 37 |
| 2010/2011 | 93 | – | 95 | – | – | 84 |
| 2011/2012 | 96 | – | 97 | – | – | 29 |
| 2012/2013 | 95 | – | 97 | 0 | – | 81 |
| 2013/2014 | 93 | – | 95 | – | – | 95 |
| 2014/2015 | 94 | – | 87 | – | – | – |
| 2015/2016 | 95 | – | 98 | – | – | – |
| 2016/2017 | 97 | – | 98 | – | – | 0 |
| 2017/2018 | 90 | – | 98 | – | – | 81 |
| 2018/2019 | 97 | 53 | 98 | – | – | 100 |
| 2019/2020 | 97 | 94 | 98 | 81 | – | 100 |
| 2020/2021 | 97 | 97 | 97 | 76 | 61 | 99 |
| 2021/2022 | 94 | 84 | 99 | 73 | 92 | 98 |
| 2022/2023 | 95 | 96 | 99 | 35 | 43 | 100 |
| 2023/2024 | 98 | 97 | 98 | – | – | 100 |
| 2024/2025 | 98 | 97 | 96 | – | – | 100 |
| 2025/2026 | 94 | 24 | 98 | – | – | 99 |
| 2026/2027 | 95 | 80 | 98 | – | – | 99 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 0 | 28 | 35 | – | 3 | 41 |
| 2013/2014 | 78 | 32 | 89 | 56 | 33 | 97 |
| 2014/2015 | 82 | 33 | 84 | 68 | 53 | – |
| 2015/2016 | 77 | 69 | 93 | 78 | 74 | 27 |
| 2016/2017 | 78 | 73 | 92 | 72 | 77 | 100 |
| 2017/2018 | 77 | 77 | 92 | 73 | 85 | 25 |
| 2018/2019 | 73 | 68 | 90 | 69 | 81 | – |
| 2019/2020 | 68 | 74 | 90 | 72 | 83 | – |
| 2020/2021 | 75 | 75 | 92 | 74 | 84 | – |
| 2021/2022 | 77 | 72 | 93 | 75 | 85 | – |
| 2022/2023 | 74 | 77 | 92 | 75 | 85 | – |
| 2023/2024 | 78 | 82 | 90 | 77 | 83 | – |
| 2024/2025 | 82 | 75 | 92 | 79 | 81 | – |
| 2025/2026 | 72 | 18 | 89 | 78 | 82 | – |
| 2026/2027 | 73 | 70 | 87 | 71 | 98 | 80 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 27 | – | – | – | 35 | – |
| 2009/2010 | 86 | – | 45 | – | 52 | – |
| 2010/2011 | 99 | 88 | 98 | 0 | 68 | – |
| 2011/2012 | 97 | 89 | 98 | 1 | 72 | – |
| 2012/2013 | 97 | 84 | 98 | 0 | 56 | 18 |
| 2013/2014 | 99 | 40 | 92 | 92 | 78 | 96 |
| 2014/2015 | 99 | 37 | 89 | 91 | 79 | – |
| 2015/2016 | 100 | 81 | 96 | 91 | 89 | 25 |
| 2016/2017 | 100 | 89 | 95 | 86 | 91 | 96 |
| 2017/2018 | 100 | 92 | 96 | 88 | 91 | 38 |
| 2018/2019 | 99 | 93 | 97 | 91 | 61 | 43 |
| 2019/2020 | 96 | 93 | 96 | 94 | – | 100 |
| 2020/2021 | 95 | 93 | 94 | 93 | 32 | 99 |
| 2021/2022 | 93 | 84 | 97 | 94 | 54 | 98 |
| 2022/2023 | 93 | 94 | 94 | 93 | 92 | 99 |
| 2023/2024 | 97 | 91 | 94 | 94 | 91 | 100 |
| 2024/2025 | 97 | 92 | 93 | 94 | 88 | 100 |
| 2025/2026 | 97 | 24 | 93 | 93 | 90 | 45 |
| 2026/2027 | 98 | 95 | 95 | 92 | 100 | – |

## Said plainly

- **The 2026/2027 season stops on 7 November 2026**, 180 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill Over/Under 2.5: 2015/2016, 2016/2017, 2017/2018, 2024/2025, 2025/2026; William Hill Both teams to score: 2025/2026; Betway Double chance: 2019/2020; Betfair Exchange 1X2: 2014/2015; Betfair Exchange Over/Under 2.5: 2014/2015; Betfair Exchange Asian handicap: 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2018/2019, 2019/2020, 2020/2021, 2021/2022, 2022/2023, 2023/2024, 2024/2025, 2025/2026; Betfair Exchange Double chance: 2014/2015.
- **The half-time score is empty when the source gives none: 1,109 matches**, mostly in 2008/2009 (99%), 2009/2010 (99%), and 1 in other seasons. The score after 90 minutes is there for every match.
- **1 match was awarded off the pitch** (`Match_Ending` `Awarded`): the score columns hold the awarded result, which may not be a score played on the pitch. Leave it out when you settle bets.
- **Matches not played are not in the file**: 1 cancelled.
- **Closing prices left out**: 76 far from the other books' closing prices, 665 with an impossible margin (mostly Betfair Exchange), 1,147 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 750 with closing prices outside 1.40–3.50, not a main line (695 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 1 far from the line the 1X2 implies; 9 William Hill lines that are not quarter lines (2019/2020).
- **6,237 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 28,381 had a closing price but no opening price with its time; 717 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 43,958 prices that never moved take their closing price as opening price, at the time the book opened the market; 8 openings far from the other books' openings and 2 with an impossible margin were left out, and 7 dated after kick-off.
- **Team names are short names**, as the source writes them (`Aston Villa`, `Barnsley`, `Birmingham`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("England_Championship_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
