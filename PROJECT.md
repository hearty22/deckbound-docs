# Deckbound — Documento de proyecto

**Estado:** MVP jugable en producción. Motor `v0.5.1` con mapa ramificado y eventos.
**Última actualización:** 2026-12-09.
**Dueño:** Facundo Escalante.

## 1. Objetivo

Construir un roguelite de póker llamado **Deckbound** que sea adictivo de jugar y entretenido de desarrollar. El proyecto también funciona como pieza de portfolio para roles full-stack y DevOps: motor determinístico, cliente web, API con validación de runs, leaderboard y despliegue en producción.

La meta no es clonar Balatro. La identidad propia son tres decisiones:

1. **El mazo es la vida.** Cuando un enemigo ataca, descartás cartas del mazo. Si el mazo se vacía, perdés. Curarte significa agregar cartas.
2. **Los palos son debilidades.** Cada enemigo tiene un palo débil. Las cartas de ese palo hacen daño extra.
3. **El dungeon son mesas con reglas.** Cada sala cambia una regla del póker o del combate. El jugador adapta el mazo al camino.

## 2. Pitch

Un roguelite de póker donde construís un mazo que también es tu vida. Jugás manos para atacar, administrás manos y descartes, y elegís un camino por un dungeon de mesas con reglas raras. Cada run dura entre 15 y 20 minutos.

## 3. Público

- Jugadores de roguelites y deckbuilders: Balatro, Slay the Spire, Inscryption.
- Personas que juegan runs cortas en el navegador.
- Reclutadores y equipos técnicos que evalúan el proyecto como portfolio.

## 4. Pilares de diseño

- **Decisiones cortas y frecuentes.** Cada mano es una elección con riesgo inmediato.
- **Riesgo acumulado.** Las cartas que ganás son poder y salud. Perder cartas duele.
- **Lectura del enemigo.** El palo débil y la intención del enemigo se entienden de un vistazo.
- **Rejugabilidad.** Seeds, salas, reliquias y enemigos distintos por run.
- **Claridad por encima de espectáculo.** El jugador siempre entiende por qué ganó o perdió.

## 5. Loop

1. Elegís una sala en el mapa.
2. Robás cinco cartas.
3. Jugás una mano de póker para atacar.
4. El enemigo tiene HP y una debilidad de palo.
5. Tenés manos y descartes limitados.
6. Si no lo matás, ataca y descartás cartas de tu mazo.
7. Ganás fichas, cartas o reliquias.
8. Avanzás hasta el jefe del acto.

## 6. Alcance del MVP

- 1 acto.
- 9 pisos con 2-3 salas por piso y rutas que convergen en el jefe.
- 8-9 salas visitadas por run.
- Enemigos por rango (1, 2, 3, élite) y 1 jefe.
- 8 eventos con 2-3 opciones.
- 15 reliquias.
- 10 cartas especiales además del mazo estándar.
- 1 mazo inicial.
- 3 manos y 2 descartes por combate.
- Tienda, recompensa y evento entre salas.
- Leaderboard por seed.
- Desafío diario en fase 2.
- Desktop primero. Mobile después.

## 7. Sistemas

### 7.1 Cartas

- Palo: corazones, diamantes, tréboles, picas.
- Rango: A, 2–10, J, Q, K.
- Valor de chips: 2–10 su número, J/Q/K 10, A 11.
- Modificadores posibles: palo cambiado, valor aumentado, efecto al jugarse.
- El mazo del jugador persiste durante la run.

### 7.2 Manos de póker

High card, par, dos pares, trío, escalera, color, full, póker y escalera de color. La escalera A-2-3-4-5 es válida.

### 7.3 Puntaje

- Chips base por mano: high card 5, par 10, dos pares 20, trío 30, escalera 30, color 35, full 40, póker 60, escalera de color 100.
- Chips por carta: 2–10 su número, J/Q/K 10, A 11.
- Multiplicador base 1.
- Debilidad de palo: +1 mult por carta del palo débil.
- Reliquias: suman chips, mult o efectos.
- Daño = (chips de mano + chips de cartas) × mult.

Los números son un punto de partida y se ajustan con playtesting.

### 7.4 Combate

- 3 manos y 2 descartes por combate.
- El enemigo tiene HP, ataque y palo débil.
- Si el enemigo no muere al agotar las manos, ataca y descarta cartas del mazo.
- Si el mazo se vacía, la run termina.
- Eventos del motor para animar daño, ataque y pérdida de cartas.

### 7.5 Mapa y salas

- 9 pisos por acto: Lobby, 7 pisos de 2-3 salas y The House.
- Tipos: combate, élite, tienda, evento, descanso, jefe.
- Cada sala puede tener una regla: solo pares, corazones comodín, el dealer roba una carta, tréboles valen doble.
- La ruta se elige en cada piso; todas las rutas convergen en el jefe.
- El mapa se genera con el seed y se reproduce en el servidor.

### 7.6 Reliquias

- 15 en el MVP.
- Efectos simples y legibles: +mult con color, +chips con escalera, curar al ganar, robar una carta extra, cambiar la debilidad del enemigo.
- Se compran en la tienda o se eligen como recompensa.

### 7.7 Economía

- Fichas como moneda.
- Se ganan al terminar combates.
- Se gastan en cartas, reliquias y curación.
- La curación agrega cartas al mazo, no lo reemplaza.

## 8. Arquitectura técnica

### 8.1 Repos separados

| Repo | Responsabilidad | Deploy |
|---|---|---|
| `deckbound-engine` | Motor determinístico, cartas, póker, combate, contenido, tests. Paquete `@hearty22/deckbound-engine`. | GitHub tags + `dist` commiteado |
| `deckbound` | Cliente Vite + React + TypeScript + Tailwind. | Netlify static |
| `deckbound-api` | Fastify + Drizzle + Neon. Sesión, runs, replay, leaderboard. | Vercel serverless |

No hay monorepo. Cada repo tiene su package.json, su CI y su deploy.

### 8.2 Motor compartido

El motor se consume como dependencia de GitHub:

```json
"@hearty22/deckbound-engine": "github:hearty22/deckbound-engine#v0.1.0"
```

Se usa un tag, no `#main`, para builds reproducibles.

**Decisión:** pnpm 12 bloquea `prepare` en dependencias git por seguridad. Por eso `dist/` se commitea en el repo del motor. El `package.json` apunta a `dist/index.js` y `dist/index.d.ts`. El CI construye y verifica que `dist` esté actualizado antes de taggear.

Desarrollo local: `pnpm link --global` desde el motor y `pnpm link --global @hearty22/deckbound-engine` en web y API. El `package.json` queda con el tag de GitHub para producción.

### 8.3 Contrato del motor

```ts
createRun({ seed, deckId, engineVersion }): RunState
chooseRoom(run, roomId): RunState
startCombat(run, enemyId): CombatState
playHand(combat, cardIds): { combat, events }
discardCards(combat, cardIds): { combat, events }
finishCombat(combat): RunState
```

El motor es TypeScript puro, sin DOM ni APIs de Node. Devuelve eventos para la UI.

### 8.4 Run log y anti-cheat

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

La API reproduce la secuencia con el mismo motor y compara el puntaje. Si no coincide, devuelve 422. Si coincide, guarda la run y el log. La API rechaza runs de otra `engineVersion`.

### 8.5 Web

- Vite + React + TypeScript + Tailwind.
- Sin SSR.
- Pantallas como estados: mapa, combate, tienda, recompensa, game over.
- Sin router en el MVP. Query params para leaderboard y desafío diario.
- `VITE_API_URL` configurable.

### 8.6 API

- Fastify con `@fastify/cors`, `@fastify/jwt` y `@fastify/rate-limit`.
- Drizzle ORM con Neon.
- Vercel soporta Fastify con Fluid compute. El handler envuelve la instancia con `fastify.server.emit("request", req, res)`.
- Endpoints:
  - `POST /api/session`
  - `POST /api/runs`
  - `GET /api/leaderboard?seed=...`
  - `GET /api/health`
- Migraciones con `drizzle-kit`.

### 8.7 Base de datos

- `players`: id, nickname, created_at.
- `runs`: id, player_id, seed, engine_version, score, act, created_at.
- `run_logs`: run_id, log JSONB.
- `daily_challenges`: date, seed, engine_version.
- Índices por seed y score.

### 8.8 Auth

- MVP anónimo: `POST /api/session` con nickname devuelve un JWT.
- El token se guarda en localStorage.
- GitHub OAuth en fase 2.
- Rate limit por jugador.

## 9. Roadmap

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

### Primera sesión

1. Crear `hearty22/deckbound-engine` con pnpm, TypeScript, tsup y Vitest.
2. Implementar `cards.ts`, `rng.ts`, `poker.ts` y `scoring.ts`.
3. Tests de todas las manos, incluida la escalera A-2-3-4-5.
4. `pnpm build`, commit de `dist`, tag `v0.1.0`.
5. Crear `hearty22/deckbound` con Vite + React + Tailwind.
6. Agregar la dependencia de GitHub y verificar que el evaluador se importe.
7. Crear `hearty22/deckbound-api` con Fastify y `/api/health`.
8. CI en los tres repos.

## 10. Futuro

- **Docker:** `deckbound-api` con Dockerfile, `deckbound` con nginx, `deckbound-infra` con Compose, Caddy y Cloudflare Tunnel.
- **Escritorio:** Tauri envuelve el build estático de `deckbound`.
- **Mobile:** Capacitor envuelve el mismo build.
- **Nativo:** React Native puede reutilizar el motor si hace falta.

## 11. Riesgos

- **Comparación con Balatro.** Se mitiga con el mazo como vida, las debilidades de palo y las reglas de sala.
- **Volumen de contenido.** El MVP es 1 acto, 5 enemigos, 15 reliquias. La versión completa queda para después.
- **Balance.** Se ajusta con simulaciones y playtesting, no con más features.
- **Coordinación de tres repos.** Se controla con tags semver, `dist` commiteado y un CHANGELOG.
- **Alcance.** Sin multijugador, sin compras, sin dinero real.

## 12. Criterios de éxito

- Motor determinístico con tests de todas las manos.
- Run completa de 15 a 20 minutos.
- Leaderboard que rechaza puntajes inválidos por replay.
- Deploy en Netlify y Vercel.
- CI en verde y ProdReady corriendo sobre los repos.
- Documentación suficiente para que otra persona levante el proyecto.
- Caso de estudio en el portfolio.

## 13. Decisiones abiertas

- Nombre final de las cartas especiales y reliquias.
- Arte final de enemigos y cartas.
- Si el desafío diario entra en el MVP o en fase 2.
- Si la API usa Neon HTTP o `postgres.js` con connection pooling.
- Si el leaderboard muestra el mazo o solo el puntaje.

## 14. Registro de decisiones

- **2026-12-09:** se elige Deckbound como proyecto. Tres repos separados, sin monorepo. Vite + React para web, Fastify para API, motor como dependencia de GitHub con `dist` commiteado. Web en Netlify, API en Vercel, Neon para datos. Docker, Tauri y Capacitor quedan para después.
