# EnergySim

**EnergySim** is a desktop energy-management simulation game where you act as Chief Energy Engineer for an industrial factory. Balance six power sources, complete a production work order, control costs, and minimize CO₂ emissions — all within a compressed 8-hour shift played in about 30 seconds of real time.

Built for laboratory deployment and educational use. Stack: **Tauri** (Rust) + **React** + **TypeScript** + **Vite**.

![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Stack](https://img.shields.io/badge/stack-Tauri%20%7C%20React%20%7C%20TypeScript-61dafb)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Features

- **Real-time energy dispatch** — Solar, wind, battery (EV storage), heavy/light generators, and city grid
- **Dynamic pricing** — Source costs change with weather and grid conditions
- **Production simulation** — Power level drives washing-machine output toward a 1,000-unit work order
- **Financial tracking** — Revenue, energy cost, penalties, and profit
- **Environmental metrics** — CO₂ emissions by source mix
- **Rich industrial UI** — Animated factory, turbines, generators, EV charging, and statistics dashboard
- **Plug-and-play Windows installer** — End users install a single `.exe`; no Node.js or Rust required

---

## Screenshots

_Add screenshots from your laboratory deployment here (e.g. `docs/images/dashboard.png`)._

---

## Quick start (developers)

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [Rust](https://rustup.rs/) (stable)
- **Windows:** Microsoft Visual C++ Build Tools

### Install and run

```bash
git clone https://github.com/YOUR_USERNAME/EnergySim.git
cd EnergySim
npm install
npm run tauri:dev
```

### Build Windows installer

```bash
npm run release:win
```

Installer output: `src-tauri/target/release/bundle/nsis/`

Full setup, icons, and troubleshooting: **[docs/SETUP.md](docs/SETUP.md)**

---

## How to play

1. Log in with your gamer profile.
2. Press **Start** to begin the 8-hour shift (≈30 seconds real time).
3. Toggle energy sources to meet factory demand while managing cost and emissions.
4. Complete **1,000 washing machines** before time runs out for the best score.

Detailed mechanics, scoring, and formulas: **[docs/GAME_LOGIC_DOCUMENTATION.md](docs/GAME_LOGIC_DOCUMENTATION.md)**

---

## Project structure

```
EnergySim/
├── src/                 # React UI and game logic
│   ├── components/      # Visual components (factory, turbines, panels, …)
│   ├── game/            # State, constants, update loop
│   └── types/
├── src-tauri/           # Tauri / Rust desktop shell
├── public/Images/       # Game media (GIF, PNG, WebP, MP4)
├── scripts/             # Icon generation utilities
├── docs/                # Architecture, game design, academic reports
└── GITHUB_PUBLISHING.md # Steps to push this repo to GitHub
```

Architecture overview: **[docs/TECHNICAL_ARCHITECTURE.md](docs/TECHNICAL_ARCHITECTURE.md)**

---

## Documentation

| Topic | File |
|-------|------|
| Install & build | [docs/SETUP.md](docs/SETUP.md) |
| Game logic | [docs/GAME_LOGIC_DOCUMENTATION.md](docs/GAME_LOGIC_DOCUMENTATION.md) |
| Technical architecture | [docs/TECHNICAL_ARCHITECTURE.md](docs/TECHNICAL_ARCHITECTURE.md) |
| Academic reports | [docs/reports/](docs/reports/) |
| Publish to GitHub | [GITHUB_PUBLISHING.md](GITHUB_PUBLISHING.md) |

---

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Vite dev server only |
| `npm run tauri:dev` | Desktop app (development) |
| `npm run tauri:build` | Production desktop build |
| `npm run release:win` | Windows NSIS installer |
| `npm run lint` | ESLint |

---

## Publishing to GitHub

If you received this project as the `GitHub-EnergySim` folder inside a larger workspace, see **[GITHUB_PUBLISHING.md](GITHUB_PUBLISHING.md)** for `git init`, remote setup, and release tips.

---

## License

This project is licensed under the [MIT License](LICENSE). Update the copyright holder name in `LICENSE` before publishing if needed.

---

## Acknowledgements

Developed as an academic / laboratory energy-management simulation. Built with [Tauri](https://tauri.app/), [React](https://react.dev/), and [Vite](https://vitejs.dev/).
