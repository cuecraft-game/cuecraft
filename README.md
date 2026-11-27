# CueCraft Billiards

3D browser billiards: 8/9/10-ball + practice, AI and online multiplayer (matchmaking, private rooms, tournaments), accounts, friends, chat, shop, frames, missions, leaderboards.

Single-service deploy: `server.mjs` is a bundled Node server (Express + Socket.IO + game engine + the whole web client embedded). Node >= 20.

- Build: `npm install`
- Run: `npm start` (PORT env, default 3001)
- Health: `GET /api/health`

Persistence: JSON file store (DB_FILE env, default apps/server/data/db.json).
