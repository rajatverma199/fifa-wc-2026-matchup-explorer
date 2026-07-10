# World Cup 26 Matchup Explorer

An interactive tournament companion for exploring the 2026 FIFA World Cup knockout bracket, Golden Boot race, and standout players by position.

[View the live site](https://world-cup-26-matchups.rajver.chatgpt.site)

![World Cup 26 Matchup Explorer preview](public/og-light.png)

## About the project

The World Cup 26 Matchup Explorer makes it easy to follow how teams progressed through the expanded 48-team tournament. It combines a complete knockout bracket with a player-focused statistics experience in one responsive website.

The visual direction takes inspiration from printed tournament guides and collectible football trading cards. It uses a warm editorial palette, large player photography, compact match cards, national flags, and role-specific statistics.

## Features

### Knockout bracket

- Tournament-stage tracker from the 48-team group stage to the final
- All Round-of-32 and Round-of-16 results
- Quarterfinal, semifinal, and final pathways
- Winner, upcoming-match, venue, and timing indicators
- Horizontally scrollable bracket for smaller screens

### Player explorer

- Dedicated Golden Boot podium and top-10 leaderboard
- Active and eliminated contender indicators
- National team, flag, position, and club affiliation
- Separate sections for attackers, midfielders, and defenders
- Role-specific statistics:
  - Attackers: goals, assists, and goal contributions
  - Midfielders: assists, chances created, and creative output
  - Defenders: interceptions, duels, clean sheets, key passes, and distribution
- Vertical trading-card layouts with player photography

## Tech stack

- [Next.js](https://nextjs.org/) and [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Vite](https://vite.dev/) with [vinext](https://github.com/cloudflare/vinext)
- Cloudflare Workers-compatible deployment output

## Run locally

### Requirements

- Node.js 22.13 or newer
- npm

### Setup

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production build

```bash
npm run build
```

## Project structure

```text
app/
  globals.css       Global theme, bracket, and trading-card styles
  layout.tsx        Metadata and social-sharing configuration
  page.tsx          Bracket data, player data, components, and interactions
public/
  players/          Player photography used by the trading cards
  og-light.png      Social-sharing preview image
```

## Data and photography

Tournament data is compiled from publicly available competition reporting and statistics, including:

- [FIFA World Cup 2026 schedule and results](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/articles/match-schedule-fixtures-results-teams-stadiums)
- [FIFA player statistics](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/statistics/player-statistics)
- [FIFA assist leaders](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/articles/most-assists-top-assisters)

Player photographs are sourced from [Wikimedia Commons](https://commons.wikimedia.org/). Individual file credits are available in the expandable photography-credits section on the Players page.

Statistics are presented as a snapshot of the tournament and may change as matches are completed.

## Roadmap

- Individual player detail views
- Head-to-head player comparisons
- Live data updates
- Team pages and squad exploration
- Match predictions and bracket scenarios

## Disclaimer

This is an independent fan-built project. It is not affiliated with, endorsed by, or sponsored by FIFA. Team names, competition references, and player information are used for informational and editorial purposes.

This repository does not currently include an open-source license.
