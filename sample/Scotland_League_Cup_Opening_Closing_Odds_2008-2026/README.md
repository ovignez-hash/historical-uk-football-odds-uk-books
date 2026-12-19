# Scottish League Cup Opening & Closing Odds — 5 UK bookmakers and Betfair Exchange

One row per match. 1,349 Scottish League Cup matches from 5 August 2008 to 1 November 2026: seasons 2008/2009 to 2025/2026, and 2026/2027 through 1 November 2026 (94 matches). Knockout rounds, and from 2016/2017 the group stage.

For every bookmaker and every market, the opening price and the closing price, each with the time it was recorded: a bookmaker appears on a market only when both prices and both times are known. Betfair Exchange carries closing prices only, each with its time.

| | |
|---|---|
| Matches | 1,349 |
| Seasons | 2008/2009 to 2026/2027 (19) |
| Books | Bet365 · William Hill · BetVictor · Betfred · Betway · Betfair Exchange (closing only) |
| Markets | 1X2 · Over/Under 2.5 · Asian handicap (main line) · Both teams to score · Double chance |
| Prices | 118,130 |
| Columns | 213 |
| File | `Scotland_League_Cup_Opening_Closing_Odds_2008-2026.csv` (UTF-8, comma-separated) |

## Matches

| Season | Group Stage | Knockout | Total |
|---|---:|---:|---:|
| 2008/2009 | – | 30 | 30 |
| 2009/2010 | – | 37 | 37 |
| 2010/2011 | – | 37 | 37 |
| 2011/2012 | – | 37 | 37 |
| 2012/2013 | – | 41 | 41 |
| 2013/2014 | – | 41 | 41 |
| 2014/2015 | – | 41 | 41 |
| 2015/2016 | – | 41 | 41 |
| 2016/2017 | 80 | 15 | 95 |
| 2017/2018 | 80 | 15 | 95 |
| 2018/2019 | 80 | 15 | 95 |
| 2019/2020 | 80 | 15 | 95 |
| 2020/2021 | 80 | 15 | 95 |
| 2021/2022 | 80 | 15 | 95 |
| 2022/2023 | 80 | 15 | 95 |
| 2023/2024 | 80 | 15 | 95 |
| 2024/2025 | 80 | 15 | 95 |
| 2025/2026 | 80 | 15 | 95 |
| 2026/2027 | 80 | 14 | 94 |

To 2015/2016: knockout rounds only. From 2016/2017: eight groups of five clubs, then knockout rounds from the last 16. A group match level after 90 minutes goes straight to a penalty shoot-out.

Match endings: 1,116 in 90 minutes, 177 penalties, 42 extra time, 14 awarded.

## Columns

**Match — 20 columns**

| Column | Content |
|---|---|
| `Competition` | Scottish League Cup |
| `Match_ID` | `SLC_2008_0001`: competition, first year of the season, match number in kick-off order |
| `Season` | `2008/2009` |
| `Stage` | `Group Stage`, `Knockout` |
| `Round` | the round, named by the share of the draw left: `1/8-finals` is the last 16, `1/16-finals` the last 32, and so on back to the early rounds, then `Quarter-finals`, `Semi-finals`, `Final`; group matches `Group A` to `Group H` |
| `Date` | match day, UK date (`2008-08-05`) |
| `Kickoff_UTC` | kick-off, ISO 8601 in UTC (`2008-08-05T18:30:00Z`) |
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
| 2008/2009 | 28 | – | – | – | 11 | 12 |
| 2009/2010 | 24 | 33 | 33 | 92 | – | – |
| 2010/2011 | 23 | 23 | 4 | 45 | 29 | – |
| 2011/2012 | 8 | 8 | – | 47 | 17 | – |
| 2012/2013 | 17 | 7 | 4 | 37 | 23 | 2 |
| 2013/2014 | 7 | 22 | – | 44 | 31 | – |
| 2014/2015 | 25 | 77 | – | 43 | 40 | – |
| 2015/2016 | 7 | 33 | – | 8 | 7 | – |
| 2016/2017 | 17 | 34 | 2 | 19 | 12 | – |
| 2017/2018 | 30 | 35 | 2 | – | 12 | – |
| 2018/2019 | 13 | 13 | 2 | – | 3 | – |
| 2019/2020 | 9 | 1 | – | 2 | 5 | – |
| 2020/2021 | 2 | – | 1 | 2 | 3 | – |
| 2021/2022 | 5 | 4 | 3 | 4 | 8 | – |
| 2022/2023 | 6 | 3 | 1 | 2 | 4 | – |
| 2023/2024 | 8 | 20 | 2 | 19 | 23 | – |
| 2024/2025 | 1 | 1 | – | 4 | 1 | – |
| 2025/2026 | – | – | – | – | – | – |
| 2026/2027 | 5 | 1 | – | 7 | – | – |

**The opening price is the first price the book posted.** The source keeps an opening record only for a price that moved (no opening record equals its closing price): a price with no opening record never moved, so its opening is its closing price, at the time the book opened the market (all the prices of a market open at the same minute). When no price of the market moved at all, the opening time is not known: that bookmaker's market is left out, closing price included.

**Prices were checked before being kept.** Closing 1X2, double chance, over/under and both-teams-to-score prices were compared with the other books' closing prices on the same match and left out when more than 0.08 (1X2, double chance) or 0.10 (over/under, both teams to score) away in no-vig implied probability; opening prices likewise against the other books' openings (0.15 and 0.20). Prices adding up to an impossible margin were not used. An Asian handicap line was left out, opening included, when it was not a quarter line, when its two closing prices were not both between 1.40 and 3.50, when it was far from the line the 1X2 market implies, or when it gave the goals to the side the book's own 1X2 makes the favourite. A bookmaker's market that lost its closing price to these checks lost its opening price too. Counts are under *Said plainly*.

## Coverage

Share of matches where the bookmaker has its opening and closing prices (Betfair Exchange: its closing price), in %, rounded down (`–` means none, `0` means less than 1%).

**1X2**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 46 | 33 | 23 | 10 | 30 | 53 |
| 2009/2010 | 89 | 48 | 32 | 37 | 16 | 70 |
| 2010/2011 | 91 | 81 | 64 | 54 | 45 | 78 |
| 2011/2012 | 100 | 100 | 100 | 51 | 78 | 100 |
| 2012/2013 | 95 | 97 | 100 | 85 | 51 | 97 |
| 2013/2014 | 95 | 97 | 95 | 65 | 53 | 90 |
| 2014/2015 | 97 | 21 | 80 | 90 | 73 | – |
| 2015/2016 | 100 | 65 | 100 | 60 | 65 | 2 |
| 2016/2017 | 90 | 78 | 100 | 92 | 91 | 100 |
| 2017/2018 | 96 | 89 | 100 | 6 | 91 | 96 |
| 2018/2019 | 96 | 95 | 100 | 81 | 94 | 88 |
| 2019/2020 | 96 | 91 | 98 | 98 | 95 | 22 |
| 2020/2021 | 95 | 55 | 92 | 97 | 91 | 97 |
| 2021/2022 | 93 | 76 | 94 | 91 | 88 | 96 |
| 2022/2023 | 97 | 32 | 98 | 97 | 91 | 100 |
| 2023/2024 | 100 | 35 | 100 | 97 | 62 | 100 |
| 2024/2025 | 98 | 65 | 94 | 98 | 91 | 100 |
| 2025/2026 | 97 | 83 | 94 | 100 | 88 | 100 |
| 2026/2027 | 94 | 69 | 97 | 97 | 97 | 97 |

**Over/Under 2.5**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 3 | – | – | – | – | – |
| 2009/2010 | 45 | – | 2 | 2 | 2 | 70 |
| 2010/2011 | 72 | 5 | 40 | 5 | 8 | 81 |
| 2011/2012 | 97 | 2 | 97 | – | 2 | 83 |
| 2012/2013 | 87 | 68 | 97 | 2 | 34 | 97 |
| 2013/2014 | 92 | 53 | 87 | 68 | 19 | 90 |
| 2014/2015 | 85 | 2 | 65 | 68 | 43 | – |
| 2015/2016 | 97 | 36 | 90 | 70 | 43 | 2 |
| 2016/2017 | 89 | – | 91 | 82 | 76 | 96 |
| 2017/2018 | 93 | – | 92 | 6 | 78 | 96 |
| 2018/2019 | 77 | 1 | 87 | 56 | 81 | 97 |
| 2019/2020 | 96 | 72 | 93 | 83 | 85 | 41 |
| 2020/2021 | 88 | 36 | 78 | 74 | 76 | 98 |
| 2021/2022 | 74 | 50 | 82 | 56 | 66 | 96 |
| 2022/2023 | 91 | 27 | 93 | 74 | 84 | 100 |
| 2023/2024 | 82 | 27 | 87 | 75 | 57 | 98 |
| 2024/2025 | 94 | – | 88 | 83 | 86 | 100 |
| 2025/2026 | 92 | – | 87 | 89 | 86 | 100 |
| 2026/2027 | 84 | 63 | 92 | 78 | 81 | 97 |

**Asian handicap**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 6 | – | – | – | – | – |
| 2009/2010 | 78 | – | 13 | – | – | 10 |
| 2010/2011 | 83 | – | 35 | – | – | 32 |
| 2011/2012 | 97 | – | 97 | – | – | 10 |
| 2012/2013 | 92 | – | 92 | – | – | 17 |
| 2013/2014 | 87 | – | 90 | – | – | 46 |
| 2014/2015 | 95 | – | 82 | – | – | – |
| 2015/2016 | 97 | – | 92 | – | – | – |
| 2016/2017 | 86 | – | 86 | – | – | – |
| 2017/2018 | 86 | – | 97 | – | – | 91 |
| 2018/2019 | 91 | – | 96 | – | – | 97 |
| 2019/2020 | 93 | 90 | 94 | – | – | 21 |
| 2020/2021 | 94 | 56 | 84 | – | 7 | 98 |
| 2021/2022 | 90 | 75 | 90 | – | 73 | 96 |
| 2022/2023 | 93 | 32 | 98 | – | 78 | 92 |
| 2023/2024 | 94 | 31 | 98 | – | 45 | 96 |
| 2024/2025 | 100 | 64 | 97 | – | – | 96 |
| 2025/2026 | 96 | 80 | 97 | – | – | 91 |
| 2026/2027 | 96 | 61 | 98 | – | – | 60 |

**Both teams to score**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | – | – | – | – | – | – |
| 2009/2010 | – | – | – | – | – | – |
| 2010/2011 | – | – | – | – | – | – |
| 2011/2012 | – | – | – | – | – | – |
| 2012/2013 | – | 4 | 7 | – | 2 | 7 |
| 2013/2014 | 43 | 56 | 85 | – | 14 | 53 |
| 2014/2015 | 48 | 4 | 75 | 2 | 34 | – |
| 2015/2016 | 73 | 58 | 85 | 68 | 63 | 2 |
| 2016/2017 | 75 | 63 | 92 | 72 | 73 | 94 |
| 2017/2018 | 75 | 57 | 89 | 6 | 78 | 96 |
| 2018/2019 | 82 | 65 | 90 | 60 | 89 | – |
| 2019/2020 | 87 | 77 | 91 | 78 | 84 | – |
| 2020/2021 | 81 | 43 | 85 | 72 | 78 | – |
| 2021/2022 | 85 | 65 | 85 | 77 | 76 | – |
| 2022/2023 | 82 | 25 | 94 | 77 | 82 | – |
| 2023/2024 | 82 | 28 | 83 | 77 | 55 | – |
| 2024/2025 | 72 | 50 | 86 | 82 | 80 | – |
| 2025/2026 | 87 | 66 | 91 | 91 | 86 | – |
| 2026/2027 | 84 | 58 | 97 | 78 | 91 | 6 |

**Double chance**

| Season | Bet365 | William Hill | BetVictor | Betfred | Betway | Betfair Exchange |
|---|---:|---:|---:|---:|---:|---:|
| 2008/2009 | 3 | – | – | – | 6 | – |
| 2009/2010 | 32 | – | – | – | – | – |
| 2010/2011 | 86 | 64 | 59 | – | 2 | – |
| 2011/2012 | 100 | 86 | 81 | – | 75 | – |
| 2012/2013 | 95 | 80 | 70 | – | 48 | – |
| 2013/2014 | 95 | 58 | 90 | – | 43 | 19 |
| 2014/2015 | 97 | 4 | 78 | 4 | 60 | – |
| 2015/2016 | 97 | 46 | 92 | 92 | 58 | 2 |
| 2016/2017 | 84 | 61 | 95 | 87 | 87 | 47 |
| 2017/2018 | 91 | 55 | 94 | 7 | 88 | 22 |
| 2018/2019 | 89 | 80 | 95 | 81 | 92 | – |
| 2019/2020 | 92 | 91 | 96 | 97 | – | 18 |
| 2020/2021 | 94 | 53 | 88 | 93 | – | 97 |
| 2021/2022 | 90 | 70 | 87 | 87 | 17 | 84 |
| 2022/2023 | 91 | 30 | 72 | 95 | 84 | 86 |
| 2023/2024 | 98 | 35 | 78 | 92 | 60 | 94 |
| 2024/2025 | 96 | 63 | 5 | 90 | 82 | 96 |
| 2025/2026 | 95 | 81 | 65 | 92 | 83 | 93 |
| 2026/2027 | 92 | 67 | 72 | 89 | 95 | – |

## Said plainly

- **The 2026/2027 season stops on 1 November 2026**, 94 matches. Later matches come with the monthly update.
- **Markets in this file: 1X2, over/under 2.5, Asian handicap and double chance from 2008/2009; both teams to score from 2012/2013** (first season with a closing price).
- **Seasons where a book has prices on less than 20% of the matches, in a market it covers the rest of the time**: William Hill Over/Under 2.5: 2014/2015, 2016/2017, 2017/2018, 2018/2019, 2024/2025, 2025/2026; William Hill Both teams to score: 2014/2015; William Hill Double chance: 2014/2015; BetVictor Double chance: 2024/2025; Betfred 1X2: 2017/2018; Betfred Over/Under 2.5: 2017/2018; Betfred Both teams to score: 2017/2018; Betfred Double chance: 2017/2018; Betway Double chance: 2019/2020, 2020/2021, 2021/2022; Betfair Exchange 1X2: 2014/2015, 2015/2016; Betfair Exchange Over/Under 2.5: 2014/2015, 2015/2016; Betfair Exchange Both teams to score: 2014/2015, 2015/2016.
- **23 matches are not in the file because the source gives only their final score after extra time or penalties**, between 2008/2009 and 2011/2012, not the score after 90 minutes on which every market is settled.
- **The half-time score is empty when the source gives none: 106 matches**, mostly in 2008/2009 (73%), 2009/2010 (75%), 2010/2011 (78%), 2011/2012 (35%), and 14 in other seasons. The score after 90 minutes is there for every match.
- **14 matches were awarded off the pitch** (`Match_Ending` `Awarded`): the score columns hold the awarded result, which may not be a score played on the pitch. Leave them out when you settle bets.
- **Closing prices left out**: 53 far from the other books' closing prices, 202 with an impossible margin (mostly Betfair Exchange), 156 set more than 5 minutes after kick-off.
- **Asian handicap lines left out**: 81 with closing prices outside 1.40–3.50, not a main line (79 of them Betfair Exchange's, which from March 2016 to May 2017 carried a single line far from evens); 3 far from the line the 1X2 implies.
- **269 closing prices are stamped in the first 5 minutes after the scheduled kick-off**: books take bets until the ball is kicked.
- **Bookmaker markets left out** (one book, one market, one match): 4,604 had a closing price but no opening price with its time; 59 had an opening price but lost their closing price to the checks above.
- **Opening prices**: 3,859 prices that never moved take their closing price as opening price, at the time the book opened the market; 7 openings far from the other books' openings and 1 with an impossible margin were left out.
- **Team names are short names**, as the source writes them (`Aberdeen`, `Airdrieonians`, `Albion Rovers`…).

## Quick start

```python
import pandas as pd

df = pd.read_csv("Scotland_League_Cup_Opening_Closing_Odds_2008-2026.csv", low_memory=False)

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
