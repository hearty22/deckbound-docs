# Registro de decisiones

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
