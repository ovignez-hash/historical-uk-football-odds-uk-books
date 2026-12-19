# Premier League Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 6,940 Premier League matches from 16 August 2008 to 8 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 8 November 2026 (100 matches). Regular season only: the Premier League has no play-offs.

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 6,940 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 653,048 |
| Columns | 213 |
| File | `England_Premier_League_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Regular Season | Total |
|---|---:|---:|
| 2008/2009 | 380 | 380 |
| 2009/2010 | 380 | 380 |
| 2010/2011 | 380 | 380 |
| 2011/2012 | 380 | 380 |
| 2012/2013 | 380 | 380 |
| 2013/2014 | 380 | 380 |
| 2014/2015 | 380 | 380 |
| 2015/2016 | 380 | 380 |
| 2016/2017 | 380 | 380 |
| 2017/2018 | 380 | 380 |
| 2018/2019 | 380 | 380 |
| 2019/2020 | 380 | 380 |
| 2020/2021 | 380 | 380 |
| 2021/2022 | 380 | 380 |
| 2022/2023 | 380 | 380 |
| 2023/2024 | 380 | 380 |
| 2024/2025 | 380 | 380 |
| 2025/2026 | 380 | 380 |
| 2026/2027 | 100 | 100 |

Every season from 2008/2009 to 2025/2026 has its 20 clubs and their 38 league matches each.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | Premier League |
| `Match_ID` | `PL_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Regular Season` |
| `Round` | `Round 1` to `Round 38` for league matches |
| `Date` | match day, UK date (`2008-08-16`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-16T11:45:00Z`) |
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
| 2008/2009 | 17 | 42 | 22 | 46 | 25 | 8 |
| 2009/2010 | 29 | 30 | 14 | 53 | 36 | 3 |
| 2010/2011 | 14 | 25 | – | 38 | 25 | 5 |
| 2011/2012 | 11 | 20 | – | 34 | 22 | 10 |
| 2012/2013 | 7 | 11 | – | 34 | 13 | – |
| 2013/2014 | 4 | 9 | 0 | 19 | 6 | 2 |
| 2014/2015 | 5 | 18 | 2 | 25 | 13 | 100 |
| 2015/2016 | 3 | 14 | 0 | 12 | 12 | – |
| 2016/2017 | 4 | 15 | 0 | 14 | 6 | – |
| 2017/2018 | 3 | 8 | – | 16 | 3 | 9 |
| 2018/2019 | 4 | 0 | – | 10 | 2 | – |
| 2019/2020 | 5 | – | – | 10 | 1 | – |
| 2020/2021 | 1 | 0 | – | – | 0 | 2 |
| 2021/2022 | 2 | 3 | 0 | 1 | 1 | 2 |
| 2022/2023 | 0 | 1 | – | 4 | 0 | 2 |
| 2023/2024 | 0 | 6 | – | 2 | 0 | – |
| 2024/2025 | 0 | 0 | 0 | 1 | 4 | – |
| 2025/2026 | 0 | 16 | 0 | 3 | 1 | – |
| 2026/2027 | 1 | – | – | 1 | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 95 | 48 | 85 | 49 | 46 | 63 |
| 2009/2010 | 100 | 95 | 82 | 94 | 77 | 88 |
| 2010/2011 | 99 | 96 | 100 | 99 | 83 | 100 |
| 2011/2012 | 99 | 100 | 99 | 100 | 82 | 99 |
| 2012/2013 | 99 | 94 | 99 | 100 | 89 | 98 |
| 2013/2014 | 100 | 54 | 95 | 99 | 99 | 100 |
| 2014/2015 | 100 | 55 | 97 | 99 | 99 | 2 |
| 2015/2016 | 90 | 79 | 90 | 90 | 87 | 25 |
| 2016/2017 | 100 | 99 | 98 | 91 | 100 | 100 |
| 2017/2018 | 100 | 98 | 99 | 99 | 99 | 83 |
| 2018/2019 | 100 | 95 | 99 | 99 | 100 | 100 |
| 2019/2020 | 99 | 95 | 99 | 99 | 97 | 100 |
| 2020/2021 | 99 | 98 | 99 | 97 | 97 | 100 |
| 2021/2022 | 95 | 79 | 99 | 98 | 95 | 100 |
| 2022/2023 | 95 | 98 | 97 | 97 | 98 | 100 |
| 2023/2024 | 99 | 98 | 100 | 98 | 100 | 100 |
| 2024/2025 | 99 | 99 | 99 | 97 | 100 | 100 |
| 2025/2026 | 100 | 31 | 99 | 98 | 97 | 99 |
| 2026/2027 | 100 | 99 | 96 | 96 | 100 | 100 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 56 | – | – | 4 | 7 | 32 |
| 2009/2010 | 81 | – | 36 | 11 | 15 | 88 |
| 2010/2011 | 86 | 14 | 80 | 12 | 16 | 100 |
| 2011/2012 | 85 | 45 | 90 | 14 | 36 | 98 |
| 2012/2013 | 83 | 75 | 92 | 11 | 45 | 98 |
| 2013/2014 | 86 | 48 | 70 | 70 | 51 | 100 |
| 2014/2015 | 86 | 40 | 91 | 67 | 65 | 2 |
| 2015/2016 | 78 | 14 | 83 | 58 | 78 | 29 |
| 2016/2017 | 89 | – | 94 | 66 | 100 | 100 |
| 2017/2018 | 90 | – | 93 | 76 | 99 | 81 |
| 2018/2019 | 83 | 55 | 94 | 75 | 99 | 100 |
| 2019/2020 | 81 | 65 | 96 | 79 | 92 | 100 |
| 2020/2021 | 85 | 81 | 97 | 78 | 88 | 100 |
| 2021/2022 | 81 | 68 | 93 | 75 | 87 | 100 |
| 2022/2023 | 83 | 81 | 92 | 77 | 90 | 100 |
| 2023/2024 | 89 | 83 | 96 | 86 | 100 | 100 |
| 2024/2025 | 86 | – | 99 | 87 | 100 | 100 |
| 2025/2026 | 81 | 18 | 99 | 89 | 95 | 99 |
| 2026/2027 | 84 | 90 | 100 | 85 | 100 | 100 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 61 | – | 17 | – | 6 | 28 |
| 2009/2010 | 98 | – | 70 | – | – | 54 |
| 2010/2011 | 98 | – | 96 | – | – | 91 |
| 2011/2012 | 99 | – | 97 | – | – | 33 |
| 2012/2013 | 98 | – | 98 | 14 | – | 78 |
| 2013/2014 | 97 | – | 93 | 0 | – | 93 |
| 2014/2015 | 100 | – | 97 | – | – | – |
| 2015/2016 | 90 | – | 90 | – | – | – |
| 2016/2017 | 100 | – | 99 | – | – | 6 |
| 2017/2018 | 93 | – | 98 | – | – | 81 |
| 2018/2019 | 98 | 58 | 98 | – | – | 100 |
| 2019/2020 | 98 | 96 | 99 | 83 | – | 100 |
| 2020/2021 | 99 | 97 | 98 | 82 | 51 | 99 |
| 2021/2022 | 94 | 79 | 99 | 76 | 92 | 100 |
| 2022/2023 | 96 | 97 | 99 | 25 | 20 | 100 |
| 2023/2024 | 99 | 98 | 98 | – | – | 100 |
| 2024/2025 | 99 | 99 | 98 | – | – | 100 |
| 2025/2026 | 96 | 28 | 97 | – | – | 98 |
| 2026/2027 | 96 | 82 | 99 | – | – | 98 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | 3 | 28 | 39 | 0 | 8 | 41 |
| 2013/2014 | 75 | 46 | 88 | 63 | 39 | 100 |
| 2014/2015 | 75 | 44 | 87 | 62 | 63 | 2 |
| 2015/2016 | 67 | 61 | 85 | 49 | 74 | 29 |
| 2016/2017 | 81 | 86 | 91 | 58 | 83 | 100 |
| 2017/2018 | 80 | 79 | 92 | 63 | 86 | 22 |
| 2018/2019 | 82 | 76 | 92 | 67 | 94 | – |
| 2019/2020 | 70 | 83 | 92 | 72 | 89 | – |
| 2020/2021 | 84 | 82 | 91 | 76 | 89 | – |
| 2021/2022 | 75 | 65 | 90 | 71 | 87 | – |
| 2022/2023 | 77 | 78 | 89 | 75 | 88 | – |
| 2023/2024 | 85 | 87 | 90 | 82 | 91 | – |
| 2024/2025 | 85 | 85 | 92 | 85 | 86 | – |
| 2025/2026 | 79 | 26 | 92 | 87 | 83 | – |
| 2026/2027 | 85 | 82 | 88 | 87 | 98 | 80 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 30 | – | – | – | 31 | – |
| 2009/2010 | 93 | – | 46 | – | 60 | – |
| 2010/2011 | 99 | 87 | 92 | 8 | 72 | – |
| 2011/2012 | 96 | 89 | 85 | 20 | 79 | – |
| 2012/2013 | 98 | 89 | 94 | 12 | 81 | 20 |
| 2013/2014 | 100 | 52 | 91 | 91 | 89 | 93 |
| 2014/2015 | 100 | 52 | 93 | 91 | 90 | – |
| 2015/2016 | 90 | 74 | 86 | 84 | 84 | 25 |
| 2016/2017 | 100 | 90 | 96 | 85 | 92 | 100 |
| 2017/2018 | 99 | 86 | 97 | 88 | 92 | 40 |
| 2018/2019 | 97 | 93 | 97 | 89 | 62 | 45 |
| 2019/2020 | 94 | 95 | 96 | 92 | – | 100 |
| 2020/2021 | 95 | 97 | 98 | 92 | 29 | 99 |
| 2021/2022 | 90 | 78 | 93 | 90 | 43 | 97 |
| 2022/2023 | 92 | 97 | 89 | 92 | 91 | 99 |
| 2023/2024 | 97 | 96 | 87 | 93 | 93 | 100 |
| 2024/2025 | 96 | 96 | 88 | 95 | 93 | 100 |
| 2025/2026 | 98 | 30 | 95 | 92 | 91 | 42 |
| 2026/2027 | 99 | 90 | 95 | 92 | 100 | – |

## Said plainly

- **The 2026/2027 season stops on 8 November 2026**, 100 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill Over/Under 2.5: 2015/2016, 2016/2017, 2017/2018, 2024/2025, 2025/2026; Betway Double chance: 2019/2020; Betfair Exchange 1X2: 2014/2015; Betfair Exchange Over/Under 2.5: 2014/2015; Betfair Exchange Asian handicap: 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2018/2019, 2019/2020, 2020/2021, 2021/2022, 2022/2023, 2023/2024, 2024/2025, 2025/2026; Betfair Exchange Double chance: 2014/2015.
- **Closing prices left out**: 171 far from the other books' closing prices, 474 with an impossible margin (mostly Betfair Exchange), 747 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 509 with closing prices outside 1.40–3.50, not a main line (470 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 16 far from the line the 1X2 implies (9 of them William Hill's).
- **4,909 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 18,062 had a closing price but no opening price with its time; 426 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 30,041 prices that never moved take their closing price as opening price, at the time the book opened the market; 10 openings far from the other books' openings and 6 with an impossible margin were left out, and 34 dated after kick-off.
- **Team names are short names**, as the source writes them (`Arsenal`, `Aston Villa`, `Birmingham`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("England_Premier_League_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
