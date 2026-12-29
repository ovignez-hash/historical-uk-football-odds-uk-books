# ⚽ Historical UK Football Odds — 9 Competitions, 100% UK Books, Opening & Closing (2008–2026)

**Free sample: 162 matches — the first Boxing Day match of every season from 2008/2009 to 2025/2026 in the English leagues, the Scottish Premiership's first festive match, and every final of the four national cups**

The full pack covers **48,965 English and Scottish matches, from 5 August 2008 to 20 November 2026**: the Premier League, Championship, League One, League Two, FA Cup and League Cup, the Scottish Premiership, Scottish Cup and Scottish League Cup. On every match, **the opening and the closing price of five UK bookmakers — Bet365, William Hill, BetVictor, Betfred and Betway — each with the time it was recorded**, and the Betfair Exchange closing price, on five markets: 1X2, Over/Under 2.5, Asian handicap, both teams to score and double chance.

→ **[Get the full pack on Whop](https://whop.com/oliviersportsdata/historical-uk-football-odds-9-competitions-100-uk-books-opening-closing/?utm_source=github&utm_medium=readme&utm_campaign=uk_football&utm_content=hero)** — 48,965 matches, 4,385,488 prices · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/wglcnr?utm_source=github&utm_medium=readme&utm_campaign=uk_football&utm_content=gumroad_hero)

This sample is cut from the full pack: the same 9 files, the same 213 columns, every row copied byte for byte. Only the number of matches differs. A quick look at it, run on Kaggle: [UK Football Odds: Boxing Day & Cup Finals](https://www.kaggle.com/code/oliviersportsdata/uk-football-odds-boxing-day-cup-finals).

---

## Boxing Day 2024, every book

Manchester City v Everton, Premier League, 26 December 2024, kick-off 12:30 UTC. 1X2, home / draw / away:

| Book | Opening, home / draw / away | Opened (UTC) | Closing, home / draw / away | Closed (UTC) |
|---|---|---|---|---|
| Bet365 | 1.25 / 6.00 / 11.00 | 14 Dec 17:15 | 1.33 / 5.50 / 8.50 | 26 Dec 11:20 |
| William Hill | 1.25 / 5.80 / 11.00 | 15 Dec 12:59 | 1.35 / 5.00 / 8.00 | 26 Dec 12:28 |
| BetVictor | 1.22 / 6.00 / 11.50 | 14 Dec 18:13 | 1.33 / 5.25 / 8.50 | 26 Dec 12:29 |
| Betfred | 1.25 / 6.00 / 13.00 | 14 Dec 17:47 | 1.33 / 5.50 / 9.50 | 26 Dec 12:08 |
| Betway | 1.25 / 5.50 / 10.00 | 14 Dec 18:57 | 1.35 / 5.25 / 7.50 | 26 Dec 12:24 |
| Betfair Exchange | – | – | 1.35 / 5.56 / 9.55 | 26 Dec 12:22 |

All five UK books opened Manchester City between 1.22 and 1.25 and closed them between 1.33 and 1.35, while Everton came in from 10.00–13.00 to 7.50–9.50; Betfair Exchange closed at 1.35 and 9.55. It finished 1–1.

---

## What's in this sample

| File | Matches | Which ones |
|---|---:|---|
| Premier League | 18 | the first Boxing Day match of every season, 2008/2009 to 2025/2026 |
| Championship | 18 | the first Boxing Day match of every season, 2008/2009 to 2025/2026 |
| League One | 18 | the first Boxing Day match of every season, 2008/2009 to 2025/2026 |
| League Two | 18 | the first Boxing Day match of every season, 2008/2009 to 2025/2026 |
| FA Cup | 18 | the final of every season, 2008/2009 to 2025/2026 |
| League Cup | 18 | the final of every season, 2008/2009 to 2025/2026 |
| Scottish Premiership | 18 | the first match played between 26 and 31 December, every season, 2008/2009 to 2025/2026 |
| Scottish Cup | 18 | the final of every season, 2008/2009 to 2025/2026 |
| Scottish League Cup | 18 | the final of every season, 2008/2009 to 2025/2026 |
| **Total** | **162** | 14,732 prices |

*First* means the earliest kick-off of the day, then the match number. 16 of the 72 finals were level after 90 minutes: 6 won in extra time, 10 on penalties — their markets are settled on the 90-minute score.

**Premier League, every Boxing Day**

| Season | Match | 90 min | UK books with 1X2 opening & closing (of 5) | Betfair Exchange closing |
|---|---|---|---:|---|
| 2008/2009 | Stoke City v Manchester United | 0–1 | 2 | – |
| 2009/2010 | Birmingham v Chelsea | 0–0 | 3 | yes |
| 2010/2011 | Fulham v West Ham | 1–3 | 5 | yes |
| 2011/2012 | Chelsea v Fulham | 1–1 | 4 | yes |
| 2012/2013 | Everton v Wigan | 2–1 | 5 | yes |
| 2013/2014 | Hull City v Manchester United | 2–3 | 4 | yes |
| 2014/2015 | Chelsea v West Ham | 2–0 | 4 | – |
| 2015/2016 | Stoke City v Manchester United | 2–0 | 4 | – |
| 2016/2017 | Watford v Crystal Palace | 1–1 | 5 | yes |
| 2017/2018 | Tottenham v Southampton | 5–2 | 5 | yes |
| 2018/2019 | Fulham v Wolves | 1–1 | 5 | yes |
| 2019/2020 | Tottenham v Brighton | 2–1 | 5 | yes |
| 2020/2021 | Leicester v Manchester United | 2–2 | 4 | yes |
| 2021/2022 | Manchester City v Leicester | 6–3 | 5 | yes |
| 2022/2023 | Brentford v Tottenham | 2–2 | 5 | yes |
| 2023/2024 | Newcastle Utd v Nottingham | 1–3 | 4 | yes |
| 2024/2025 | Manchester City v Everton | 1–1 | 5 | yes |
| 2025/2026 | Manchester United v Newcastle Utd | 1–0 | 4 | yes |

---

## In this repository

| File | Content |
|---|---|
| `sample/<competition folder>/<file>_SAMPLE.csv` | the sample matches of each competition, 213 columns, 9 files |
| `sample/<competition folder>/README.md` | the README of the full file: data dictionary, coverage season by season, checks |
| `sample/UK_Football_README.md` | the README of the full pack |

---

## Columns

| Block | Columns | Content |
|---|---:|---|
| Match | 20 | `Competition`, `Match_ID`, `Season`, `Stage`, `Round`, `Date`, `Kickoff_UTC`, `Epoch`, `Home_Team`, `Away_Team`, half-time and 90-minute scores, `FT_Result`, `Match_Ending`, extra-time score, penalty shoot-out score |
| Bet365, William Hill, BetVictor, Betfred, Betway | 35 each | market by market, the opening price then the closing price, each with its time, and the Asian handicap line |
| Betfair Exchange | 18 | closing prices only, each with its time, and the Asian handicap line |

```
{Book}_1X2_Home_Open    {Book}_1X2_Draw_Open    {Book}_1X2_Away_Open    {Book}_1X2_Open_Time
{Book}_1X2_Home_Close   {Book}_1X2_Draw_Close   {Book}_1X2_Away_Close   {Book}_1X2_Close_Time
{Book}_OU25_Over_Open   {Book}_OU25_Under_Open  {Book}_OU25_Open_Time   ... _Close
{Book}_AH_Line          {Book}_AH_Home_Open     {Book}_AH_Away_Open     {Book}_AH_Open_Time   ... _Close
{Book}_BTTS_Yes_Open    {Book}_BTTS_No_Open     {Book}_BTTS_Open_Time   ... _Close
{Book}_DC_1X_Open       {Book}_DC_12_Open       {Book}_DC_X2_Open       {Book}_DC_Open_Time   ... _Close
```

`{Book}` is `Bet365`, `WilliamHill`, `BetVictor`, `Betfred` or `Betway`; `BetfairExchange` has the closing columns and its `AH_Line`. 213 columns in all, the same in the 9 files.

### How to read it

- **Prices are decimal odds** (`2.10`). **Times are UTC**, ISO 8601, to the minute.
- **Every market is settled on the score after 90 minutes**, stoppage time included, as books settle football markets: `FT_Home_Goals` and `FT_Away_Goals` are there for every match. Extra time and penalties have their own columns.
- **The opening price is the first price the book posted; the closing price is its last price before kick-off**, set at most 5 minutes after the scheduled kick-off. Each one carries its own time, so you see how close to kick-off it was taken: a book that did not move keeps an old closing time.
- **A bookmaker appears on a market only when both its opening and its closing price are known, each with its time.** Betfair Exchange is closing only, its prices before commission.
- **The Asian handicap line is the home team's**, in goals (`-0.75`: the home team gives 0.75), each book's main line at the close, its opening taken on the same line.

```python
# run from the root of the repository
import glob
import pandas as pd

files = sorted(glob.glob("sample/*/*_SAMPLE.csv"))
df = pd.concat([pd.read_csv(f) for f in files], ignore_index=True)

# no-vig home-win probability at Bet365's close
inv = 1 / df[["Bet365_1X2_Home_Close", "Bet365_1X2_Draw_Close", "Bet365_1X2_Away_Close"]]
p_home = inv.iloc[:, 0] / inv.sum(axis=1)

# how far each UK book moved the home price, open to close
books = ["Bet365", "WilliamHill", "BetVictor", "Betfred", "Betway"]
move = pd.DataFrame({b: df[b + "_1X2_Home_Close"] / df[b + "_1X2_Home_Open"] - 1 for b in books})

# minutes between each book's closing 1X2 and the kick-off
kickoff = pd.to_datetime(df["Kickoff_UTC"])
lead = pd.DataFrame({b: (kickoff - pd.to_datetime(df[b + "_1X2_Close_Time"])).dt.total_seconds() / 60 for b in books})
```

---

## Coverage of the full pack

Share of matches with the bookmaker's opening and closing prices (Betfair Exchange: its closing price), the 9 competitions together, in %, rounded down, both teams to score counted from 2012/2013, its first season. Season by season: the README of each folder.

| | 1X2 | Over/Under 2.5 | Asian handicap | Both teams to score | Double chance |
|---|---:|---:|---:|---:|---:|
| Bet365 | 97 | 80 | 90 | 71 | 91 |
| William Hill | 81 | 34 | 34 | 57 | 67 |
| BetVictor | 94 | 81 | 89 | 84 | 84 |
| Betfred | 91 | 56 | 7 | 66 | 65 |
| Betway | 85 | 61 | 9 | 70 | 64 |
| Betfair Exchange | 84 | 83 | 66 | 21 | 50 |

---

## Good to know

- **The pack runs from 5 August 2008 to 20 November 2026.** Matches played after that come with the monthly updates: [on Whop](https://whop.com/oliviersportsdata/historical-uk-football-odds-monthly-updates/?utm_source=github&utm_medium=monthly&utm_campaign=uk_football&utm_content=whop_monthly) · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/qsngvmv?utm_source=github&utm_medium=monthly&utm_campaign=uk_football&utm_content=gumroad_monthly).
- **Not in the files**: 306 matches not played (cancelled, postponed, walkovers), and 98 matches for which only the score after extra time or penalties is known, not the score after 90 minutes. **18 matches awarded off the pitch** are kept, with `Match_Ending` `Awarded`.
- **Cup rounds are named by the share of the draw left** (`1/8-finals` is the last 16); replayed ties carry `Replay`.
- **William Hill has no price between 22 September 2025 and 1 April 2026**: the record of its prices stops there, and resumes after.
- **Each folder's README** has the data dictionary, the matches per season, the coverage of every book and market season by season, the closing-time table and every check run before delivery.

---

## The full pack

| | Sample | Full pack |
|---|---|---|
| Matches | 162 | 48,965 |
| Seasons | 2008/2009 to 2025/2026, one match per season and file | 19: 2008/2009 to 2026/2027, every match, through 20 November 2026 |
| Prices | 14,732 | 4,385,488 |
| Columns | 213 | 213 |
| Files | 9 CSV + READMEs | 9 CSV + READMEs |

→ **[Get the full pack on Whop](https://whop.com/oliviersportsdata/historical-uk-football-odds-9-competitions-100-uk-books-opening-closing/?utm_source=github&utm_medium=readme&utm_campaign=uk_football&utm_content=footer)** · also on [Gumroad](https://sportsdataolivier.gumroad.com/l/wglcnr?utm_source=github&utm_medium=readme&utm_campaign=uk_football&utm_content=gumroad_footer)

**Only part of the pack, other books, other Over/Under or Asian handicap lines?** Custom extracts on request.

**Custom samples are free for everyone: up to 25 matches, from your own list or picked at random by me.** No strings attached: it is your request and your custom file, and the sample is simply what you asked me to build for you. Just curious? Save yourself the wait: the public sample on this page is free too, and ready to download.

A question or a custom sample: contact@oliviersportsdata.com

---

## Licence

Sample: free to explore and evaluate.
Full pack: single commercial user. Use the data as you wish, including the models, predictions and products you sell.
Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question, an invoice or a custom extract: contact@oliviersportsdata.com

---

*Olivier Sports Data — From Chicken Area 🐔*
