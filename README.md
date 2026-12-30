# PARALLAX — The City That Forks

**Don't read my résumé. Walk through my probability city.**

An original, zero-dependency interactive universe by **Bhargav Patel**: every decision forks into **2,000 simulated futures**, and those futures grow into a living city — bright towers for thriving timelines, dark ruins for collapsed ones.

## What it does
- 🎛️ **Decision Console** — launch a product, change career, invest, master a skill, or create something public
- 🏙️ **Living probability city** — 110 buildings sampled across the full outcome distribution; height = timeline value, colour = thriving / surviving / collapsed
- 🕰️ **Time machine** — scrub or play through up to 15 years while the skyline grows
- 🦋 **Butterfly effect** — one tiny slider that re-routes reality
- 📊 **Real math** — seeded Monte Carlo (reproducible), geometric Brownian motion, expected value, median, P(thriving), VaR 95%
- 📡 **Honest live data** — real Leamington weather from the free Open-Meteo API drives rain/snow in the city, labelled with source + timestamp; if the API fails, weather is clearly marked **simulated**, never fake-live
- 👥 Moving citizens, fork lines, stars — all canvas, no libraries, no build step

## Honest labelling
Simulation ≠ prediction. This is an exploration toy for thinking about uncertainty, effort, and risk — not financial advice.

## Run it
Open `index.html` in any browser. That's it.

## Author
Bhargav Patel — full-stack engineer (React, TypeScript, Node.js, .NET/C#), M.Eng University of Windsor.
Portfolio: https://bharg-patel.vercel.app/ · GitHub: https://github.com/BhargavA09

## ✨ V2 — More creative
- 🔗 **Shareable universe seed URL** — every setting + seed encoded in the link (`?d=learn&e=90&u=30&r=40&y=10&b=20&s=…`); anyone opening it sees your exact city. Copy-link button + visible seed code, URL updates live as you play
- 🎲 **Random universe** generator with its own seed salt
- 🌗 **Day/night cycle** — auto dawn→noon→dusk→night (or lock day/night): sun & moon arc, sky gradient, twinkling stars, aurora, shooting stars, drifting clouds, windows that light up at night
- 👥 **36 citizens** who walk with bobbing legs, plus rotating speech bubbles
- 👆 **Universe inspector** — tap/click any building for its percentile, final index and fate
- 🏆 **8 achievements** (First Fork, Multiverse Explorer, Butterfly Whisperer, Skyline Optimist, Ruin Walker, Long Game, Universe Sharer, Timeline Inspector) with toast unlocks, persisted in localStorage
- 🎆 Animations everywhere: staggered building growth, pulsing fork lines, beacon lights on mega-towers, celebration particles, animated gradient title, stat pop-ins — all 🔇 sound-free and `prefers-reduced-motion` respected
- 📱 Mobile polish: touch-friendly sliders/buttons, tap-to-inspect, safe-area toast, responsive stats/achievements
- 🧪 14 in-page self-tests, result shown in the header

## 🔮 V3 — Live Polymarket Probability District
- **API used:** Polymarket Gamma API (free, public, no key/account): `GET https://gamma-api.polymarket.com/markets?active=true&closed=false&order=volume24hr&ascending=false&limit=12`
- Shows top 6 active markets by 24h volume with split probability bars (outcome prices normalized to %), 24h volume, liquidity, end date
- **Entropy visualization:** binary entropy in bits per market (1.00 = coin-flip, near 0 = market confident); "Fork city at this uncertainty" sets Parallax uncertainty from entropy and butterfly from the leading probability
- **Honest labelling:** LIVE/STALE badge with fetch timestamp + age, auto-refresh every 60s, stale after 90s; on API failure it shows no markets (or the last real fetch marked STALE) — never fake data
- Market-implied probabilities are not guarantees and not financial advice
- Self-tests now 20, including Polymarket parsing, entropy, bad-data rejection, and stale logic
