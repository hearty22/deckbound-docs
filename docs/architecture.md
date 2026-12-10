# Arquitectura

## Repos

| Repo | Responsabilidad | Deploy |
|---|---|---|
| `deckbound-engine` | Motor determinístico, cartas, blackjack, combate, contenido, tests. | GitHub tags + `dist` commiteado |
| `deckbound` | Vite + React + TypeScript + Tailwind. UI y cliente API. | Vercel static |
| `deckbound-api` | Fastify + Drizzle + Neon. Sesión, runs, replay, leaderboard. | Vercel serverless |

No hay monorepo. Cada repo tiene su package.json, CI y deploy.

## Motor compartido

```json
"@hearty22/deckbound-engine": "github:hearty22/deckbound-engine#v0.6.0"
```

Se pinea por tag. `dist/` se commitea porque pnpm 12 bloquea `prepare` en dependencias git. El CI del motor construye y verifica que `dist` esté actualizado antes de taggear.

Desarrollo local:

```bash
cd deckbound-engine && pnpm link --global
cd ../deckbound && pnpm link --global @hearty22/deckbound-engine
```

## Contrato del motor

```ts
createRun({ seed }): RunState
startRoom(run): RunState
chooseRoom(run, roomId): RunState
hitRun(run): RunState
standRun(run): RunState
doubleRun(run): RunState
mulliganRun(run): RunState
nextRoundRun(run): RunState
retreatRun(run): RunState
chooseEventOption(run, optionId): RunState
advanceRoom(run): RunState
replayRun(log): RunScore
```

TypeScript puro, sin DOM ni APIs de Node. Devuelve eventos para la UI.

El mapa es un grafo aleatorio de 7-10 capas. `RunState` guarda `rooms`, `roomIndex`, `pendingChoice`, `visitedRoomIds`, `clearedRoomIds` y `currentEvent`. `createActMap(seed)` genera el layout, los tipos, los enemigos por rango y los eventos.

## Run log

```ts
type RunAction =
  | { type: "enter" }
  | { type: "choose"; roomId: string }
  | { type: "hit" }
  | { type: "stand" }
  | { type: "double" }
  | { type: "mulligan" }
  | { type: "deal" }
  | { type: "retreat" }
  | { type: "buy"; itemId: string }
  | { type: "rest" }
  | { type: "event"; optionId: string }
  | { type: "claim"; rewardId: string }
  | { type: "skip" }
  | { type: "advance" };
```

La API reproduce la secuencia con el mismo motor y compara el puntaje. Si no coincide, 422. Si coincide, guarda la run y el log. Rechaza runs de otra `engineVersion`.

## Web

- Vite + React + TypeScript + Tailwind.
- Sin SSR.
- Pantallas como estados: mapa, combate, tienda, recompensa, game over.
- Sin router en el MVP.
- `VITE_API_URL`.

## API

- Fastify con `@fastify/cors`, `@fastify/jwt` y `@fastify/rate-limit`.
- Drizzle + Neon.
- Vercel soporta Fastify con Fluid compute.
- Endpoints: `POST /api/session`, `POST /api/runs`, `GET /api/leaderboard`, `GET /api/health`.

## Base de datos

- `players`: id, nickname, created_at.
- `runs`: id, player_id, seed, engine_version, score, act, created_at.
- `run_logs`: run_id, log JSONB.
- `daily_challenges`: date, seed, engine_version.
- Índices por seed y score.

## Producción

- Web: `https://deckbound-game.vercel.app`, deploy con Vercel CLI.
- Motor: `v0.6.0`; web y API pineadas a esa versión.
- API: `https://deckbound-api.vercel.app`, Fastify en una función de Vercel.
- Base: Neon Postgres, migraciones de Drizzle.
- CORS: orígenes de Vercel y localhost.
- Vercel Authentication desactivada para que la API sea pública.
- El deploy de la API es manual por ahora; la conexión Git de Vercel falló.

## Futuro

- Docker: API con Dockerfile, web con nginx, `deckbound-infra` con Compose, Caddy y Cloudflare Tunnel.
- Escritorio: Tauri envuelve el build estático.
- Mobile: Capacitor envuelve el mismo build.
- Nativo: React Native puede reutilizar el motor.
