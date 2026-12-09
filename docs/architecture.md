# Arquitectura

## Repos

| Repo | Responsabilidad | Deploy |
|---|---|---|
| `deckbound-engine` | Motor determinístico, cartas, póker, combate, contenido, tests. | GitHub tags + `dist` commiteado |
| `deckbound` | Vite + React + TypeScript + Tailwind. UI y cliente API. | Netlify static |
| `deckbound-api` | Fastify + Drizzle + Neon. Sesión, runs, replay, leaderboard. | Vercel serverless |

No hay monorepo. Cada repo tiene su package.json, CI y deploy.

## Motor compartido

```json
"@hearty22/deckbound-engine": "github:hearty22/deckbound-engine#v0.4.0"
```

Se pinea por tag. `dist/` se commitea porque pnpm 12 bloquea `prepare` en dependencias git. El CI del motor construye y verifica que `dist` esté actualizado antes de taggear.

Desarrollo local:

```bash
cd deckbound-engine && pnpm link --global
cd ../deckbound && pnpm link --global @hearty22/deckbound-engine
```

## Contrato del motor

```ts
createRun({ seed, deckId, engineVersion }): RunState
chooseRoom(run, roomId): RunState
startCombat(run, enemyId): CombatState
playHand(combat, cardIds): { combat, events }
discardCards(combat, cardIds): { combat, events }
finishCombat(combat): RunState
```

TypeScript puro, sin DOM ni APIs de Node. Devuelve eventos para la UI.

## Run log

```ts
type RunLog = {
  seed: string;
  engineVersion: string;
  deckId: string;
  choices: Array<
    | { type: "room"; roomId: string }
    | { type: "play"; cardIds: string[] }
    | { type: "discard"; cardIds: string[] }
    | { type: "buy"; itemId: string }
    | { type: "reward"; itemId: string }
  >;
};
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

- Web: `https://deckbound-game.netlify.app`, deploy automático desde GitHub Actions.
- API: `https://deckbound-api.vercel.app`, Fastify en una función de Vercel.
- Base: Neon Postgres, migraciones de Drizzle.
- CORS: solo el origen de Netlify.
- Vercel Authentication desactivada para que la API sea pública.
- El deploy de la API es manual por ahora; la conexión Git de Vercel falló.

## Futuro

- Docker: API con Dockerfile, web con nginx, `deckbound-infra` con Compose, Caddy y Cloudflare Tunnel.
- Escritorio: Tauri envuelve el build estático.
- Mobile: Capacitor envuelve el mismo build.
- Nativo: React Native puede reutilizar el motor.
