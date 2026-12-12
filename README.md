# dynasty-edge

**A weekly desk for eleven fantasy football leagues: lineups, waiver bids, and trade ideas that win on the rankings I trust and stay fair on the market's numbers.**

![Dashboard](docs/dashboard.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> NFL players, teams and public rankings are real. Every league name, league ID, fantasy team and manager name in
> the screenshots is replaced with a synthetic one.

## The problem

Eleven leagues, two platforms, three paid ranking sources, and a market (KeepTradeCut) that says what players are
"worth". Each week means setting lineups around injuries and byes, bidding on waivers with a finite budget, and
finding trades the other manager will actually accept. Doing that by hand meant doing it badly in most leagues.
Most trade calculators also lie a little: they ignore the package adjustment the market applies to 2-for-1 deals.

## What it does

- **One dashboard, every league.** Record, playoff odds, rank by position, roster strength on three sources, and
  what to do this week, grouped into Contender, Fringe and Rebuilder.
- **Playoff odds and a call.** Simulates the rest of each season (10,000 runs) and turns the odds into a plan:
  compete, hold or tank. The call drives which trades get suggested.
- **Trade ideas that can close.** Each idea wins for me on my ranking sources and stays within ±20% of fair on
  *both* KTC's crowd values and its real-trade values, using KTC's own package formula ported line by line
  (checked against their calculator on 20,000 random trades, zero mismatches). Ideas only use pieces the partner's
  needs and trade history say they'd take; declined offers and "keep this player" marks stay out.
- **Waivers.** A FAAB plan per league from the week's waiver articles, with a reason for every add and drop.
- **Pickups and rankings.** Every free agent across all leagues in one table; every player with nine source
  columns side by side.
- **A Chrome extension inside Sleeper.** The panel shows the plan next to the real roster, builds the trade offer
  or waiver claims, and sends them only after a confirm. Nothing is sent from the server.

## How it works

```mermaid
flowchart TD
    subgraph IN[Inputs]
      direction LR
      SL[Sleeper + Yahoo<br/>rosters · trades · waivers] ~~~ KTC[KeepTradeCut<br/>crowd + trade values] ~~~ RK[Paid rankings + articles<br/>pulled with my own logins]
    end

    IN --> PY[Python models<br/>KTC formula · playoff odds · partner demand · waivers]
    PY --> RP[Weekly reports + board.json]
    RP --> SITE[Static site on Cloudflare<br/>dashboard · league pages · pickups · rankings]
    RP --> EXT[Chrome extension in Sleeper<br/>build lineup / claims / offer]
    EXT -->|confirm, then send| SLW[Sleeper]
    SITE -->|mode change, refresh| GH[GitHub Actions<br/>scheduled runs, Claude Code weekly desk]
    GH --> PY
```

**Port the formula, don't approximate it.** The first version guessed KTC's package adjustment and was 21–34% off
on real ideas. Reading their calculator's JavaScript and porting it exactly fixed every fairness call downstream.

**Two value sets, one band.** Crowd votes say what people think; real trades say what people do. An idea has to be
fair on both, which kills most of the "technically fair" ideas nobody accepts.

**Logins stay in the browser.** The paid sources are pulled by the extension in my own Chrome session, so no
cookies or passwords live in the repo or in CI.

**Scheduled, not babysat.** GitHub Actions run the pulls, the weekly Claude Code desk run, the reports and the
deploy. The site behind SSO has one button that refreshes everything and shows progress.

## Screenshots

| | |
|---|---|
| ![League plan](docs/league-plan.png) | ![Trade ideas](docs/trade-ideas.png) |
| A league page: the plan, weakest starting spots, and the numbers behind the call | Trade ideas: what you give and get, value on three scales, and where it sits in the fairness band |
| ![Pickups](docs/pickups.png) | ![Rankings](docs/rankings.png) |
| Pickups: every free agent worth a look, by league, with each source's rank | Rankings: nine source columns, which of my leagues own the player, compare up to five |
| ![Playoff odds](docs/playoff-odds.png) | ![Sleeper panel](docs/sleeper-panel.png) |
| Playoff odds: 10,000 simulations turned into a call, with every team's odds and draft slot | The extension panel inside Sleeper: lineup, waiver plan with bids, and a trade ready to build |

## Stack

| Layer | Tools |
|---|---|
| Models | Python (trade fairness, playoff simulation, lineup optimizer, waiver plans), pytest with frozen fixtures |
| Data | Sleeper and Yahoo APIs, KeepTradeCut, paid ranking sources pulled through the extension |
| Automation | GitHub Actions on a schedule, Claude Code for the weekly desk run |
| Site | Static HTML + vanilla JS, Cloudflare Workers behind SSO |
| Extension | Chrome extension (Manifest V3) that reads and writes Sleeper and Yahoo from my own session |

## What I learned

- **Check the market's math, not just your own.** The biggest improvement came from reverse-engineering how the
  market itself values packages, not from a smarter model of my own.
- **A suggestion is only useful if it can be accepted.** Filtering ideas by what each partner needs and has
  actually traded for cut the list to fewer ideas that are worth sending.
- **Put the button where the work happens.** Moving actions into a panel inside Sleeper, with the plan beside
  the real roster, is what turned reports I read into moves I made.
