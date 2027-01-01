# Karthik's Pit Wall

Interactive Formula 1 dashboard styled after Mercedes-AMG Petronas, featuring live standings, constructor progression, championship simulations, tyre strategy modeling, and a hidden team archive terminal.

**[Live Demo](https://karthik-pit-wall.vercel.app/)** · **[How it works](https://karthikbachu.vercel.app/work/pit-wall)**

Based on the original Pit Wall by Anirudh Goel. This is my own version of it.

---

## Features

### Race Control & Standings
- **Live Standings:** Driver and constructor rankings fetched from the Jolpica/Ergast API with team branding and hover states.
- **Constructor Progression:** Visual tracking of team points across the season.
- **Next Race Countdown:** Lights-out timer with automated session state transitions.

### The Strategy Room
- **Champion Predictor:** Simulates point distributions and championship probabilities.
- **Teammate Battles:** Head-to-head qualifying and race differentials between teammates.
- **Tyre Strategy & Degradation Simulator:** Models Soft, Medium, and Hard compounds and traces lap-time drop-off.
- **Overtaking & Specialization Indices:** Compares driver overtake stats and track-type performance (street vs. high-speed circuits).

### Classified Archives (Easter Egg)
1. Scroll to the footer and click the dim `Classified` lock badge.
2. Solve the Level 1 decryption riddle on the Scuderia vs. Silver Arrows rivalry.
3. Follow the unlocked elements to open the **Classified Records** terminal.

---

## Tech Stack

- **Framework:** React 18, TypeScript, Vite
- **Routing:** `wouter`
- **Data Fetching & Caching:** TanStack Query (`@tanstack/react-query`)
- **Styling:** CSS design tokens with CSS variables (light & dark mode)
- **Hosting & Analytics:** Vercel & Vercel Web Analytics
- **Code Quality:** SonarCloud CI

---

## Getting Started

### Prerequisites
- Node.js 18+
- npm

### Local Setup

```bash
git clone https://github.com/Karthik99880/Karthik-s-Pit-Wall.git
cd Karthik-s-Pit-Wall
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### Production Build

```bash
npm run build
```

---

## License

Open-source project built for F1 fans and developers.
