# Roadmap

## Fases

| Fase | Entregable | Repo |
|---|---|---|
| 0 | Tres repos, CI y contratos | Todos |
| 1 | Cartas, RNG, evaluador de póker, puntaje y tests | Engine |
| 2 | Combate, mazo como vida, debilidades y eventos | Engine |
| 3 | UI de combate, mapa, tienda y reliquias | Web |
| 4 | Contenido, jefe y balance | Engine + Web |
| 5 | Sesión, runs, replay y leaderboard | API |
| 6 | Deploy, CI, ProdReady, CodeQL y staging | Todos |
| 7 | Docker, Tauri y Capacitor | Infra + wrappers |

## Primera sesión

1. Crear `hearty22/deckbound-engine` con pnpm, TypeScript, tsup y Vitest.
2. Implementar `cards.ts`, `rng.ts`, `poker.ts` y `scoring.ts`.
3. Tests de todas las manos, incluida la escalera A-2-3-4-5.
4. `pnpm build`, commit de `dist`, tag `v0.1.0`.
5. Crear `hearty22/deckbound` con Vite + React + Tailwind.
6. Agregar la dependencia de GitHub y verificar que el evaluador se importe.
7. Crear `hearty22/deckbound-api` con Fastify y `/api/health`.
8. CI en los tres repos.

## Calendario estimado

| Semana | Foco |
|---|---|
| 1 | Motor y evaluador |
| 2 | Combate y mazo como vida |
| 3 | UI de combate |
| 4 | Mapa, tienda y reliquias |
| 5 | Jefe y balance |
| 6 | API, replay y deploy |
| 7 | DevOps, staging y documentación |

Ritmo: 5 a 10 horas por semana.

## Criterios de éxito

- Motor determinístico con tests de todas las manos.
- Run completa de 15 a 20 minutos.
- Leaderboard que rechaza puntajes inválidos por replay.
- Deploy en Netlify y Vercel.
- CI en verde y ProdReady sobre los repos.
- Documentación suficiente para levantar el proyecto.
- Caso de estudio en el portfolio.
