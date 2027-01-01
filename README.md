# 🧳 Korea Luggage Trap Calculator

**Live tool → https://kbs982879-maker.github.io/korea-luggage-calculator/**

Leaving a bag in Seoul? Pick your suitcase size, how many hours and the date — and in 10 seconds see **all 5 Seoul luggage options sorted by the real total**, with the old-blog price trap, holiday and Wednesday closures, the midnight locker lock-in and the size limit that quietly rules out the locker — plus a **big Korean card to show the counter staff**.

A single static HTML file (no server, no CDN, no fonts, no images, no tracking) hosted free on GitHub Pages.

## What it compares

| # | Option | How it charges |
|---|---|---|
| 1 | **T-Locker (또타라커)** — unmanned subway lockers | first 3 h, then every 10 min (rounded up), 24-hour cap; open 05:00–24:00 |
| 2 | **T-Luggage (또타러기지)** — staffed subway counters | first 3 h, then every 10 min (rounded up), 24-hour cap |
| 3 | **Seoul Station City Airport Terminal (AREX Express)** | ₩13,000 Express ticket per person (free check-in, bags included) |
| 4 | **T-Luggage same-day airport delivery** | flat rate by size and weekday/weekend |
| 5 | **Easy Drop** — Incheon Airport city baggage drop | ₩35,000 per bag, closed Wednesdays and public holidays |

All T-Luggage and T-Locker rates reflect the **1 December 2026 Seoul Metro price change** (3-hour base, 10-minute overtime, new 24-hour cap). Old pre-December prices are kept only to show the "trap" difference.

## Features

- **10-second inputs**: suitcase size (S / M / L / XL), storage time 1–24 h (10-minute slider + quick chips 3h·4h·6h·8h·12h·24h), date picker with automatic **weekend / 2027 Korean public holiday** detection and Easy Drop closure warnings, and a bag counter 1–4.
- **Cheapest-first cards** with the exact arithmetic shown (e.g. T-Locker L weekday 8 h = ₩4,000 + 30 × ₩350 = ₩14,500), unavailable options greyed out at the end (XL 27″+ does not fit any T-Locker).
- **Trap badges**: old-blog price vs today (red when more expensive, green and honest when the new rate is cheaper), `24h CAP`, today closed (Wednesdays/holidays — the 2027 Seollal window 6–10 Feb is closed every day), does-not-fit, midnight lock-in, same-day departure only.
- **Korean staff cards (4 screens)**: hold this bag for 8 hours · pick-up / extra fee · airport delivery request · where is the T-Locker — big Korean text, romanised pronunciation, meaning in your language, copy button.
- **4 languages**: English (default), 日本語, 中文 (simplified), 한국어 — remembered across visits.
- **Light / dark** (system + manual toggle), mobile-first from 320px to desktop, keyboard and screen-reader friendly, zero console errors, zero external requests.

## Data & dates

- Rates and rules cross-checked on **1 January 2027** against operator notices and multiple independent sources (T-Luggage, Seoul Metro T-Locker, Incheon Airport / Easy Drop, AREX City Airport Terminal, 2027 public holidays).
- Prices and operating rules change. Treat the result as a careful estimate and check the total on the counter screen or the official app.
- Not affiliated with Seoul Metro, T-Luggage, Incheon Airport, Easy Drop or AREX. "T-Luggage", "T-Locker", "Easy Drop" and "AREX" are the names of their respective operators.

## Read the full guide

- K-Wave Guide — *Seoul Luggage Storage 2027: The 10-Minute Fee Trap*: https://kwaveguide.blogspot.com/2027/01/seoul-luggage-storage-2027-t-luggage-t-locker-fees-easy-drop.html
- K-Wave Guide — free travel tools hub (*Start Here*): https://kwaveguide.blogspot.com/p/start-here.html

## Use

Open `index.html` in any browser, or embed it. The file is fully self-contained.
