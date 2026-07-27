# Multiplayer Online Chess

A real-time chess platform that separates the web client, authentication API, game socket server, database package, and experimental mobile client inside one TypeScript monorepo.

[View the project showcase](https://dhruviturakhia.github.io/multiplayer-online-chess/) · [Explore the source](https://github.com/DhruviTurakhia/multiplayer-online-chess)

![A wooden chessboard used by the project interface](docs/assets/chessboard.jpeg)

## What it demonstrates

- Real-time matchmaking and move delivery over WebSockets
- Server-side move validation with `chess.js`
- Google, GitHub, and guest authentication flows
- Persistent users, games, move history, board positions, clocks, and results with Prisma and PostgreSQL
- Move history, captured-piece tracking, board themes, and responsive play controls
- Shared packages for database access, state, UI, linting, TypeScript, and Tailwind configuration
- Web and React Native clients backed by the same game protocol

## Architecture

```mermaid
flowchart LR
    W[React web client] -->|REST / OAuth| A[Express authentication API]
    W -->|Authenticated WebSocket| G[Game server]
    M[React Native client] -->|Authenticated WebSocket| G
    A --> P[(PostgreSQL)]
    G --> P
    P --- R[Prisma schema and migrations]
```

| Area | Purpose | Main technology |
| --- | --- | --- |
| `apps/frontend` | Responsive browser experience | React, Vite, Recoil, Tailwind CSS |
| `apps/backend` | Authentication and session API | Express, Passport, JWT |
| `apps/ws` | Matchmaking and live game lifecycle | Node.js, WebSocket, chess.js |
| `apps/native` | Mobile chess client prototype | Expo, React Native |
| `packages/db` | Data model and migrations | Prisma, PostgreSQL |
| `packages/store` | Shared client state | Recoil |

## Engineering focus

The WebSocket service is authoritative for turn order and legal moves. It validates each move with
`chess.js`, persists the move and latest board state in one database transaction, and reconstructs
in-progress games from PostgreSQL after a player reconnects. This keeps the browser responsible for
interaction and presentation while the server owns game integrity.

## Run locally

### Requirements

- Node.js 18 or newer
- Yarn 1.22
- PostgreSQL

### Setup

1. Install workspace dependencies:

   ```bash
   yarn install
   ```

2. Copy each committed `.env.example` file to `.env` and provide your own database and OAuth credentials.
3. Generate the Prisma client and apply the schema:

   ```bash
   yarn workspace @repo/db db:generate
   yarn workspace @repo/db db:push
   ```

4. Start the workspace:

   ```bash
   yarn dev
   ```

The browser client defaults to `http://localhost:5173`, the authentication API to `http://localhost:3000`, and the game socket server to `ws://localhost:8080`.

## Project status

This repository is presented as a portfolio implementation. The static showcase runs on GitHub Pages; live multiplayer gameplay requires the API, WebSocket service, PostgreSQL database, and OAuth credentials to be running separately.

### Current limitations

- Matchmaking and active socket state are held in one server process; horizontal scaling would
  require shared coordination through Redis or another broker.
- The database models a player rating, but rating calculation and competitive ladders are not yet
  implemented.
- The repository does not yet include an automated test suite or a hosted end-to-end environment.
- A production deployment should add rate limiting, structured observability, managed secrets, and
  stronger abuse controls.

## Background

This implementation follows the open Code100x chess project architecture and extends it as a hands-on full-stack systems project. Upstream references remain visible in the source where they informed the implementation.

## Author

Portfolio repository maintained by [Dhruvi Turakhia](https://github.com/DhruviTurakhia).
