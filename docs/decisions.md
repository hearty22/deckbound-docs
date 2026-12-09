# Registro de decisiones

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
