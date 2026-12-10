# Registro de decisiones

## 2026-12-10 — Mapas aleatorios, niebla y eventos balanceados (v0.8.0)

- `createActMap` deja de usar filas fijas: genera 7-10 capas, 1-3 salas por capa, tipos ponderados y conexiones aleatorias.
- Cada acto garantiza al menos una tienda, un descanso y un evento; toda rama llega al jefe.
- El rango del enemigo se calcula por profundidad, no por fila.
- El panel del mapa aplica niebla: se ve lo recorrido, la sala actual, las opciones y una capa de siluetas.
- Los 8 eventos se reescribieron para eliminar opciones dominadas y se agregaron 6 nuevos de casino.
- El HUD de combate lee `combat.deck` en vez de `run.deck`, muestra la vida numérica, la armadura y el HP del jefe.
- Al terminar un combate, la mesa queda montada y bloqueada durante la animación de derrota; el modal de victoria aparece después.
- `ENGINE_VERSION` sube a `0.8.0`; las runs de `0.7.0` quedan archivadas por el filtro del leaderboard.

## 2026-12-09 — Pivote de póker a blackjack (v0.7.0)

- La capa de decisión del combate deja de ser póker y pasa a ser blackjack: el jugador pide, se planta o dobla contra el dealer.
- El motor reemplaza `poker.ts` y `scoring.ts` por `blackjack.ts` y un scorer de totales; `combat.ts` cambia el loop de manos por rondas.
- El mazo del jugador es a la vez su vida y su shoe. El dealer juega con un shoe propio para que el mazo siga siendo la barra de vida.
- Cada ronda se resuelve antes de repartir la siguiente: el dealer revela su carta y el jugador decide cuándo pedir la próxima mano.
- Acciones nuevas del run log: `hit`, `stand`, `double`, `mulligan` y `deal`.
- Un 21 natural paga un crítico aleatorio entre 1.5 y 3.0, derivado del seed para no romper el replay.
- `ENGINE_VERSION` sube a `0.7.0`. El leaderboard filtra por versión: las runs de póker quedan archivadas y solo se rankean las mesas de blackjack.
- `v0.6.0` queda tageado como respaldo del juego de póker.

## 2026-12-09 — Run infinita, jefes de 3 fases y armadura

- La run normal se reemplaza por una run infinita: al ganar un jefe, `act += 1` y se genera un acto nuevo.
- El mazo inicial pasa de 20 a 24 cartas (rangos 2-7).
- La armadura es un stack de hasta 5 cartas translúcidas que absorbe descartes enemigos antes del mazo.
- Los jefes se generan con `createBoss(seed, act)`: 6 arquetipos, 7 modificadores y 3 fases.
- La UI de combate usa React Three Fiber para una escena 2.5D con jugador y jefe low-poly procedurales; cartas y HUD siguen en 2D.
- El leaderboard ordena por acto y después por score. Las runs viejas salen por `ENGINE_VERSION`.
- No se usa WebSocket ni shuffle en tiempo real: la mezcla es visual o por turno/fase para preservar el replay.

## 2026-12-09 — Migración de la web y el portfolio a Vercel

- Netlify bloqueó los deploys por créditos agotados (`Account credit usage exceeded`).
- La web del juego se desplegó en `https://deckbound-game.vercel.app`.
- El portfolio se desplegó en `https://escalantefacundo-portfolio.vercel.app` con `NITRO_PRESET=vercel`.
- La API actualizó `CORS_ORIGIN` para aceptar los orígenes de Vercel y mantener los de Netlify durante la transición.
- Se eliminaron `netlify.toml` y el workflow de deploy a Netlify. El deploy queda manual con `vercel --prod` hasta conectar Git o configurar un token de CI.
- El portfolio se construye con preset `vercel`; el juego sigue siendo un sitio estático de Vite.

## 2026-12-09 — Mapa ramificado y eventos

- El motor `v0.5.0` reemplaza el acto lineal por un grafo de 9 filas: Lobby, 7 filas de 2-3 salas y The House.
- La run visita 8-9 salas y el jugador elige la ruta. `RunState` agrega `pendingChoice`, `visitedRoomIds`, `clearedRoomIds` y `currentEvent`.
- `createActMap(seed)` genera layout, tipos, enemigos por rango y eventos de forma determinística.
- Los enemigos se agrupan por rango 1, 2, 3, élite y jefe, y se eligen al azar con el seed.
- Se agregaron Coffee Run, Merge Conflict, Overtime y The Consultant.
- Se agregaron 8 eventos con 2-3 opciones y efectos sobre fichas, mazo y reliquias.
- El run log agrega `choose` y `event`. La API reproduce la ruta y las decisiones.
- `v0.5.1` corrige nombres duplicados de salas y limpia los resultados de eventos; `v0.5.2` elimina screenshots accidentales del paquete. Web y API consumen `v0.5.2`.
- Las runs de `v0.4.0` dejan de aparecer en el leaderboard actual por versión del motor.

## 2026-12-09 — Deploy de la API a Vercel + Neon

- La API se desplegó en `https://deckbound-api.vercel.app`.
- La base está en Neon. Las migraciones se aplicaron con `drizzle-kit migrate`.
- Variables de producción: `DATABASE_URL`, `JWT_SECRET` y `CORS_ORIGIN`.
- Se desactivó Vercel Authentication con `vercel project protection disable deckbound-api --sso`.
- La web usa `VITE_API_URL=https://deckbound-api.vercel.app` desde `.env.production`.
- El leaderboard de producción se probó con una run real: Facundo, 156 puntos.
- El deploy de la API es manual. La conexión Git de Vercel falló y queda pendiente.

## 2026-12-09 — Run log, replay y leaderboard

- El motor `v0.4.0` agrega `RunLog`, `RunAction`, `replayRun`, `scoreRun` y `ENGINE_VERSION`.
- Cada run se registra como seed más una lista ordenada de acciones.
- La API reproduce la run con el mismo motor y rechaza runs activas, logs inválidos, versiones distintas y puntajes que no coinciden.
- El puntaje combina fichas ganadas, cartas restantes, salas y reliquias.
- La sesión es un nickname sin contraseña que devuelve un JWT de 30 días.
- El leaderboard muestra el top 20 de la versión actual del motor.
- La API local usa Postgres en Docker; producción usará Neon y Vercel.

## 2026-12-09 — Tienda, recompensas y descanso

- El motor `v0.3.1` agrega tiendas, recompensas post-combate y descanso.
- La tienda tiene dos cartas, una reliquia y un vendaje, con inventario determinístico por seed y sala.
- Las cartas compradas o elegidas como recompensa se agregan al mazo con un id único.
- Ganar un combate normal abre tres cartas de recompensa; el jugador elige una o la saltea.
- El descanso cura una vez y agrega tres cartas al mazo.
- `chips` es la moneda actual; `totalChipsEarned` queda para el puntaje.
- Se ajustó el HP y ataque de los enemigos del acto 1.

## 2026-12-09 — Deploy web en Netlify

- La web se desplegó en `https://deckbound-game.netlify.app`.
- El sitio `deckbound` estaba tomado; se usó `deckbound-game`.
- Netlify creó el sitio con SSO activado. Se desactivó con `PATCH /sites/{id}` y `sso_login: false`, `account_sso_login: false`.
- El deploy continuo corre en GitHub Actions con `NETLIFY_AUTH_TOKEN` y `NETLIFY_SITE_ID`.
- El workflow `Deploy` construye con pnpm y publica `dist` en producción.

## 2026-12-09 — UI de combate

- La web usa el motor `v0.2.0` como dependencia de GitHub.
- La pantalla de combate muestra mapa, enemigo, HP, debilidad, manos, descartes, mazo, fichas, mano de cartas, proyección de daño, registro y resultado.
- El jugador elige entre una y cinco cartas. La proyección usa el mismo evaluador y scorer que el motor.
- Al terminar un combate, un overlay muestra el resultado antes de volver al mapa.
- Tienda y descanso quedan como pantallas placeholder hasta la fase 4.
- Se agregó una captura real del combate en `deckbound/docs/combat.png`.

## 2026-12-09 — Motor v0.2.0

- El evaluador de póker acepta de una a cinco cartas. Las manos de escalera, color, full y escalera de color requieren cinco.
- El combate usa el mazo como vida: cada ataque enemigo remueve cartas del mazo persistente.
- Se agregaron manos, descartes, retirada y eventos de combate.
- El run state tiene 8 salas, 5 enemigos comunes, 1 jefe y recompensas en fichas.
- El motor pasó a 61 tests y la web y la API quedaron pineadas a `v0.2.0`.

## 2026-12-09 — Proyecto y arquitectura inicial

- **Proyecto:** Deckbound, roguelite de póker.
- **Identidad:** mazo como vida, palos como debilidades, salas con reglas.
- **Repos:** tres separados, sin monorepo.
  - `deckbound-engine`: motor determinístico y paquete compartido.
  - `deckbound`: Vite + React + TypeScript + Tailwind.
  - `deckbound-api`: Fastify + Drizzle + Neon.
- **Motor:** dependencia de GitHub pineada por tag, no publicación en npm.
- **Build del motor:** `dist/` commiteado porque pnpm 12 bloquea `prepare` en dependencias git.
- **Deploy:** web en Netlify, API en Vercel, base en Neon.
- **Futuro:** Docker, Tauri y Capacitor.

## Decisiones abiertas

- Nombre final de cartas especiales y reliquias.
- Arte final de enemigos y cartas.
- Desafío diario en MVP o fase 2.
- Driver de Neon: HTTP o `postgres.js` con pooling.
- Contenido del leaderboard: solo puntaje o también mazo.
