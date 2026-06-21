# Lol Smart Builder

**LSB** is a SaaS that analyzes League of Legends matches in real time and dynamically recommends builds (items), considering:

- Current farm (CS)
- Team composition (yours and the enemy's)
- Game time
- Available gold
- Items already purchased
- Other contextual factors (level, kills/deaths, objectives captured)

The **data source** is Riot Games' **Live Client Data API**, which exposes the game state on `localhost:2999` while the game is active. A desktop app reads this data, sends it to a custom backend, which, along with an AI model, generates the recommendation and displays it back to the player.

## 🚧 Important restriction from Riot

Riot Games' policies prohibit using information that is not visible to the player in the game client and that provides an unfair competitive advantage (e.g., automatically tracking enemy ultimate cooldowns). Recommending builds based on on-screen data (composition, time, farm) is permitted it's the same thing that **Mobafire, U.GG, Blitz.gg, etc.**, do.

## 📂 Repository structure (monorepo)

```
lol-smart-builder/
├── apps/
│   ├── desktop/              ← App Tauri + React
│   │   ├── src/               (React code)
│   │   ├── src-tauri/         (Rust tauri code)
│   │   └── package.json
│   └── landing/               ← Landing page
│
├── backend/
│   ├── cmd/api/main.go        (entry point)
│   ├── internal/
│   │   ├── handlers/          (endpoints HTTP)
│   │   ├── models/            (DB structs)
│   │   ├── db/                (PostgreSQL connection)
│   │   ├── ai/                (logic of calls to the AI ​​model)
│   │   └── middleware/        (auth, logging, etc.)
│   ├── go.mod / go.sum
│   └── Dockerfile
│
├── infra/
│   ├── docker-compose.yml     (local Postgres + backend)
│   └── migrations/            (Table creation SQL)
│
├── .github/workflows/
│   ├── ci.yml                 (tests in each PR)
│   └── deploy.yml             (deploy from merge to main)
│
├── docs/                      (architectural notes, technical decisions)
├── .gitignore
└── README.md
```
