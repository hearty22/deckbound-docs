# Roadmap

## Estado actual

- [x] Fase 0: tres repos, CI y contratos.
- [x] Fase 1: cartas, RNG, evaluador de póker y puntaje.
- [x] Fase 2: combate, mazo como vida, enemigos y run state.
- [x] Fase 3: UI de combate, mapa, selección, proyección y resultados.
- [x] Fase 4: tienda, recompensas, descanso, jefe y primera pasada de balance.
- [x] Fase 5: sesión, runs, replay y leaderboard local.
- [x] Fase 5b: API en Vercel con Neon y leaderboard de producción.
- [x] Fase 5c: mapa ramificado de 9 pisos, enemigos por rango y eventos.
- [x] Fase 5d: run infinita, jefes de 3 fases, armadura, mazo de 24 y escena 3D.
- [x] Fase 5e: pivote a blackjack por rondas, mazo como shoe y crítico por seed (motor v0.7.0).
- [x] Fase 5f: mapas aleatorios con niebla, HUD en vivo y 14 eventos balanceados (motor v0.8.0).
- [ ] Fase 6: CI, ProdReady y staging. Falta el staging en un VPS o servidor dedicado y conectar el deploy automático de la API.
- [ ] Fase 7: Docker, Tauri y Capacitor.

## Fases

| Fase | Entregable | Repo |
|---|---|---|
| 0 | Tres repos, CI y contratos | Todos |
| 1 | Cartas, RNG, evaluador de póker, puntaje y tests | Engine |
| 2 | Combate, mazo como vida, debilidades y eventos | Engine |
| 3 | UI de combate, mapa, tienda y reliquias | Web |
| 4 | Contenido, jefe y balance | Engine + Web |
| 5 | Sesión, runs, replay y leaderboard | API |
| 5c | Mapa ramificado, eventos y enemigos por rango | Engine + Web + API |
| 5d | Run infinita, jefes de 3 fases, armadura y 3D | Engine + Web + API |
| 5e | Blackjack por rondas, mazo como shoe y crítico por seed | Engine + Web + API |
| 5f | Mapas aleatorios, niebla y eventos balanceados | Engine + Web + API |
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
- Run completa de 8-9 salas, con rutas y eventos.
- Leaderboard que rechaza puntajes inválidos por replay.
- Deploy en Netlify y Vercel.
- CI en verde y ProdReady sobre los repos.
- Documentación suficiente para levantar el proyecto.
- Caso de estudio en el portfolio.
