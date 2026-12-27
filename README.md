# CricSco (`scoreapp`)

A React web application for tracking live, recent, and upcoming cricket matches, complete with innings-by-innings scorecards and match details powered by the Cricbuzz Cricket API via RapidAPI.

## Features

- **Live, Upcoming & Recent Matches**: Browse matches by category (`/`, `/upcoming`, `/recent`) rendered as summary cards with team short names, scores (runs/wickets/overs), and match status.
- **Match Details View (`/detail/:id`)**: Nested tabbed interface for each match:
  - **Live**: Displays team innings totals, current match status, and active batters and bowlers tables while a match is in progress.
  - **Scorecard**: Collapsible Bootstrap accordion for each innings with full batting statistics (Runs, Balls, 4s, 6s, Strike Rate, dismissal info), extras breakdown, and bowling figures (Overs, Maidens, Runs, Wickets, Economy).
  - **Match Info**: Shows series name, toss decision, venue details, on-field umpires, third umpire, and match referee.
- **Session Caching**: Match scorecard responses are cached in `sessionStorage` by match ID to reduce redundant API calls.
- **Rate-Limit Handling**: Alerts the user if the RapidAPI request quota is exceeded (`HTTP 429`).
- **About & 404 Pages**: Dedicated `/about` page and fallback `404 | Not Found` route.

## Tech Stack

- **UI Library**: React 19 (`react`, `react-dom`)
- **Routing**: React Router v7 (`react-router-dom`)
- **Styling**: Bootstrap 5.3.8 (CDN)
- **Utilities**: `date-fns`, `web-vitals`
- **Build Tooling**: Create React App (`react-scripts`)
- **Testing**: Jest & React Testing Library
- **Data Source**: [Cricbuzz Cricket API on RapidAPI](https://rapidapi.com/cricketapilive/api/cricbuzz-cricket) (`cricbuzz-cricket.p.rapidapi.com`)

## Project Structure

```text
scoreapp/
├── public/
│   ├── download1.jpg
│   ├── favicon.ico
│   ├── index.html          # App shell with Bootstrap 5.3.8 CDN links
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── About.js        # About page
│   │   ├── Detail.js       # Match detail tabs (Live, Scorecard, MatchInfo)
│   │   ├── Errorpage.js    # 404 fallback page
│   │   ├── Hscorecard.js   # Full innings-by-innings scorecard
│   │   ├── Live.js         # Live match summary & active batters/bowlers
│   │   ├── Matchinfo.js    # Venue, toss, series, and officials info
│   │   ├── Navbar.js       # Top navigation bar
│   │   ├── ScoreCard.js    # Match summary card component
│   │   ├── Scores.js       # Match list fetcher (live, recent, upcoming)
│   │   ├── Spinner.js      # Loading indicator
│   │   └── loading.gif
│   ├── App.css
│   ├── App.js              # Route definitions
│   ├── App.test.js
│   ├── index.js
│   ├── reportWebVitals.js
│   └── setupTests.js
├── .env.local              # Local environment variables (gitignored)
└── package.json
```

## Routes

| Path | Description |
| --- | --- |
| `/` | Live cricket matches |
| `/upcoming` | Upcoming cricket matches |
| `/recent` | Recently completed cricket matches |
| `/detail/:id` | Match detail view (defaults to Live tab) |
| `/detail/:id/live/:id` | Live score and active players |
| `/detail/:id/hscorecard/:id` | Full innings scorecard |
| `/detail/:id/matchinfo/:id` | Match metadata, venue, and officials |
| `/about` | Application overview |
| `/*` | 404 Not Found page |

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- A **RapidAPI** account subscribed to the **Cricbuzz Cricket** API (`cricbuzz-cricket.p.rapidapi.com`)

### Installation

1. **Clone the repository** and navigate to the project directory:
   ```bash
   git clone <repository-url>
   cd scoreapp
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure environment variables**:
   Create a `.env.local` file in the project root and add your RapidAPI key:
   ```env
   REACT_APP_LIVESCORE_API2=your_rapidapi_key_here
   ```

4. **Start the development server**:
   ```bash
   npm start
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm start` — Runs the app in development mode at `http://localhost:3000`.
- `npm test` — Launches the Jest test runner in interactive watch mode.
- `npm run build` — Builds the production bundle into the `build/` folder.
- `npm run eject` — Ejects Create React App configuration (irreversible).
