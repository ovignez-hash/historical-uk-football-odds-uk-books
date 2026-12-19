# League Cup Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 1,710 League Cup matches from 12 August 2008 to 29 October 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 29 October 2026 (84 matches). Every round from the first round to the final.

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 1,710 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 149,136 |
| Columns | 213 |
| File | `England_League_Cup_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Qualifying | Knockout | Total |
|---|---:|---:|---:|
| 2008/2009 | – | 83 | 83 |
| 2009/2010 | – | 84 | 84 |
| 2010/2011 | – | 77 | 77 |
| 2011/2012 | – | 85 | 85 |
| 2012/2013 | – | 93 | 93 |
| 2013/2014 | – | 93 | 93 |
| 2014/2015 | – | 93 | 93 |
| 2015/2016 | – | 93 | 93 |
| 2016/2017 | – | 93 | 93 |
| 2017/2018 | – | 93 | 93 |
| 2018/2019 | – | 93 | 93 |
| 2019/2020 | – | 92 | 92 |
| 2020/2021 | – | 90 | 90 |
| 2021/2022 | – | 92 | 92 |
| 2022/2023 | – | 93 | 93 |
| 2023/2024 | – | 93 | 93 |
| 2024/2025 | – | 93 | 93 |
| 2025/2026 | 2 | 91 | 93 |
| 2026/2027 | 2 | 82 | 84 |

Stage `Qualifying` holds 4 preliminary-round matches (2025/2026, 2026/2027), whose winners went on to the first round. The semi-finals are two-legged, except in 2020/2021 (single matches).

Match endings: 1,361 in 90 minutes, 258 penalties, 91 extra time.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | League Cup |
| `Match_ID` | `ELC_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Qualifying`, `Knockout` |
| `Round` | the round, named by the share of the draw left: `1/8-finals` is the last 16, `1/16-finals` the last 32, and so on back to the early rounds, then `Quarter-finals`, `Semi-finals`, `Final`; `Semi-finals 1st Leg`, `Semi-finals 2nd Leg`; `Qualifying Round` or `Preliminary Round` before the first round |
| `Date` | match day, UK date (`2008-08-12`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-12T18:45:00Z`) |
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
| 2008/2009 | 6 | 11 | 8 | – | 20 | – |
| 2009/2010 | 9 | 8 | 10 | 19 | 10 | – |
| 2010/2011 | 18 | 29 | – | 41 | 27 | 29 |
| 2011/2012 | 8 | 9 | – | 43 | 26 | 2 |
| 2012/2013 | 4 | 12 | – | 30 | 4 | 3 |
| 2013/2014 | 8 | 11 | – | 24 | 6 | – |
| 2014/2015 | 5 | 90 | – | 34 | 16 | – |
| 2015/2016 | 8 | 14 | – | 6 | 8 | – |
| 2016/2017 | 2 | 8 | – | 23 | 2 | – |
| 2017/2018 | 1 | 9 | – | 5 | 3 | – |
| 2018/2019 | 5 | – | – | 3 | 2 | – |
| 2019/2020 | 4 | – | – | – | 4 | 14 |
| 2020/2021 | 4 | – | – | – | 3 | – |
| 2021/2022 | 1 | – | – | – | 1 | – |
| 2022/2023 | – | 4 | – | – | – | – |
| 2023/2024 | 2 | – | – | 2 | – | – |
| 2024/2025 | 1 | – | – | 2 | – | – |
| 2025/2026 | – | – | – | – | – | – |
| 2026/2027 | 2 | – | 1 | 8 | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 56 | 61 | 57 | 4 | 36 | 86 |
| 2009/2010 | 88 | 57 | 47 | 50 | 35 | 75 |
| 2010/2011 | 100 | 100 | 94 | 71 | 96 | 79 |
| 2011/2012 | 100 | 100 | 100 | 100 | 96 | 100 |
| 2012/2013 | 100 | 100 | 100 | 98 | 88 | 100 |
| 2013/2014 | 100 | 93 | 100 | 100 | 97 | 89 |
| 2014/2015 | 100 | 10 | 100 | 98 | 97 | – |
| 2015/2016 | 100 | 88 | 100 | 100 | 96 | – |
| 2016/2017 | 98 | 97 | 100 | 100 | 100 | 100 |
| 2017/2018 | 100 | 98 | 100 | 63 | 100 | 91 |
| 2018/2019 | 100 | 100 | 100 | 100 | 97 | 100 |
| 2019/2020 | 98 | 72 | 100 | 98 | 96 | 100 |
| 2020/2021 | 100 | 40 | 100 | 98 | 95 | 100 |
| 2021/2022 | 100 | 38 | 96 | 97 | 97 | 98 |
| 2022/2023 | 94 | 25 | 97 | 97 | 97 | 100 |
| 2023/2024 | 98 | 8 | 100 | 97 | 100 | 100 |
| 2024/2025 | 98 | 6 | 98 | 98 | 100 | 100 |
| 2025/2026 | 100 | 1 | 97 | 98 | 100 | 100 |
| 2026/2027 | 100 | – | 100 | 98 | 98 | 100 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 8 | – | – | 1 | 1 | 7 |
| 2009/2010 | 72 | – | 4 | 9 | 10 | 75 |
| 2010/2011 | 71 | 2 | 61 | 5 | 10 | 94 |
| 2011/2012 | 94 | 5 | 96 | 16 | 23 | 100 |
| 2012/2013 | 84 | 86 | 91 | 24 | 68 | 98 |
| 2013/2014 | 90 | 79 | 87 | 75 | 48 | 89 |
| 2014/2015 | 90 | 4 | 89 | 70 | 61 | – |
| 2015/2016 | 89 | 46 | 94 | 79 | 78 | – |
| 2016/2017 | 94 | – | 95 | 68 | 95 | 100 |
| 2017/2018 | 89 | – | 93 | 80 | 84 | 91 |
| 2018/2019 | 90 | 9 | 95 | 74 | 93 | 100 |
| 2019/2020 | 89 | 50 | 93 | 78 | 84 | 90 |
| 2020/2021 | 88 | 4 | 87 | 73 | 87 | 100 |
| 2021/2022 | 95 | 34 | 88 | 83 | 91 | 98 |
| 2022/2023 | 93 | 21 | 93 | 75 | 86 | 100 |
| 2023/2024 | 97 | 7 | 100 | 89 | 97 | 100 |
| 2024/2025 | 96 | – | 96 | 87 | 92 | 100 |
| 2025/2026 | 93 | – | 66 | 95 | 92 | 100 |
| 2026/2027 | 91 | – | 92 | 75 | 96 | 100 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 10 | – | – | – | 1 | 1 |
| 2009/2010 | 90 | – | 35 | – | – | 71 |
| 2010/2011 | 92 | – | 93 | – | – | 44 |
| 2011/2012 | 96 | – | 97 | – | – | 41 |
| 2012/2013 | 98 | – | 100 | – | – | 19 |
| 2013/2014 | 95 | – | 95 | – | – | 84 |
| 2014/2015 | 100 | – | 100 | – | – | – |
| 2015/2016 | 95 | – | 97 | – | – | – |
| 2016/2017 | 98 | – | 96 | – | – | – |
| 2017/2018 | 97 | – | 98 | – | – | 89 |
| 2018/2019 | 100 | 9 | 98 | – | – | 100 |
| 2019/2020 | 98 | 72 | 100 | 90 | – | 100 |
| 2020/2021 | 98 | 41 | 98 | – | – | 100 |
| 2021/2022 | 97 | 35 | 97 | – | 94 | 98 |
| 2022/2023 | 94 | 24 | 100 | – | 95 | 100 |
| 2023/2024 | 98 | 8 | 100 | – | 46 | 98 |
| 2024/2025 | 97 | 6 | 100 | – | – | 100 |
| 2025/2026 | 97 | 1 | 100 | – | – | 96 |
| 2026/2027 | 97 | – | 97 | – | – | 95 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | – | 3 | 2 | – | 1 | 3 |
| 2013/2014 | 78 | 78 | 93 | 24 | 33 | 88 |
| 2014/2015 | 81 | 5 | 93 | 68 | 59 | – |
| 2015/2016 | 80 | 64 | 90 | 76 | 86 | – |
| 2016/2017 | 84 | 76 | 93 | 67 | 92 | 100 |
| 2017/2018 | 82 | 80 | 95 | 76 | 88 | 81 |
| 2018/2019 | 87 | 76 | 93 | 80 | 82 | – |
| 2019/2020 | 86 | 58 | 91 | 77 | 83 | – |
| 2020/2021 | 78 | 28 | 93 | 82 | 80 | – |
| 2021/2022 | 83 | 35 | 90 | 83 | 86 | – |
| 2022/2023 | 76 | 24 | 88 | 76 | 93 | – |
| 2023/2024 | 84 | 8 | 90 | 76 | 86 | – |
| 2024/2025 | 82 | 6 | 90 | 80 | 86 | – |
| 2025/2026 | 82 | 1 | 83 | 91 | 84 | – |
| 2026/2027 | 80 | – | 86 | 69 | 100 | 28 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 1 | – | – | – | 2 | – |
| 2009/2010 | 76 | – | 5 | – | 34 | – |
| 2010/2011 | 100 | 92 | 89 | – | 1 | – |
| 2011/2012 | 98 | 91 | 92 | 4 | 14 | – |
| 2012/2013 | 100 | 89 | 88 | 2 | 86 | – |
| 2013/2014 | 100 | 90 | 100 | 94 | 91 | 52 |
| 2014/2015 | 100 | 4 | 96 | 95 | 89 | – |
| 2015/2016 | 98 | 86 | 97 | 97 | 96 | – |
| 2016/2017 | 98 | 89 | 98 | 95 | 95 | 100 |
| 2017/2018 | 96 | 90 | 97 | 94 | 91 | 74 |
| 2018/2019 | 96 | 94 | 96 | 93 | 91 | 5 |
| 2019/2020 | 98 | 71 | 97 | 95 | – | 100 |
| 2020/2021 | 95 | 38 | 95 | 95 | 3 | 100 |
| 2021/2022 | 98 | 36 | 94 | 98 | 39 | 98 |
| 2022/2023 | 94 | 24 | 87 | 94 | 97 | 100 |
| 2023/2024 | 97 | 8 | 91 | 98 | 95 | 100 |
| 2024/2025 | 96 | 6 | 83 | 95 | 91 | 100 |
| 2025/2026 | 98 | 1 | 86 | 95 | 93 | 91 |
| 2026/2027 | 97 | – | 89 | 94 | 98 | – |

## Said plainly

- **The 2026/2027 season stops on 29 October 2026**, 84 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill 1X2: 2014/2015; William Hill Over/Under 2.5: 2014/2015, 2016/2017, 2017/2018, 2018/2019; William Hill Both teams to score: 2014/2015; William Hill Double chance: 2014/2015; Betway Double chance: 2019/2020, 2020/2021; Betfair Exchange 1X2: 2014/2015, 2015/2016; Betfair Exchange Over/Under 2.5: 2014/2015, 2015/2016; Betfair Exchange Asian handicap: 2012/2013, 2014/2015, 2015/2016, 2016/2017; Betfair Exchange Both teams to score: 2014/2015, 2015/2016; Betfair Exchange Double chance: 2014/2015, 2015/2016, 2018/2019.
- **42 matches are not in the file because the source gives only their final score after extra time or penalties**, between 2008/2009 and 2011/2012, not the score after 90 minutes on which every market is settled.
- **The half-time score is empty when the source gives none: 157 matches**, mostly in 2008/2009 (45%), 2009/2010 (47%), 2010/2011 (61%), 2011/2012 (37%). The score after 90 minutes is there for every match.
- **Matches not played are not in the file**: 3 walkovers.
- **Closing prices left out**: 128 far from the other books' closing prices, 212 with an impossible margin (mostly Betfair Exchange), 156 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 84 with closing prices outside 1.40–3.50, not a main line (81 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 3 far from the line the 1X2 implies.
- **976 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 5,389 had a closing price but no opening price with its time; 59 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 5,115 prices that never moved take their closing price as opening price, at the time the book opened the market; 8 openings far from the other books' openings and 0 with an impossible margin were left out, and 1 dated after kick-off.
- **Team names are short names**, as the source writes them (`AFC Wimbledon`, `Accrington`, `Aldershot`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("England_League_Cup_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
