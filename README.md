# Deckbound

Un roguelite de blackjack donde tu mazo es tu vida y tu shoe. Pedís, te plantás o doblás contra el dealer, y cuando perdés una ronda el dealer descarta cartas de tu mazo.

## Estado

Fase 5 completa. Motor `v0.6.0` con run infinita, jefes de 3 fases, armadura, escena 3D y replay determinístico. La API está en producción con Neon y el leaderboard funciona en la demo.

**Demo:** [deckbound-game.vercel.app](https://deckbound-game.vercel.app)

**API:** [deckbound-api.vercel.app](https://deckbound-api.vercel.app)

<p align="center">
  <img src="https://raw.githubusercontent.com/hearty22/deckbound/main/docs/combat.png" alt="Combate de Deckbound" width="360" />
  <img src="https://raw.githubusercontent.com/hearty22/deckbound/main/docs/shop.png" alt="Tienda de Deckbound" width="360" />
</p>

## Repositorios

| Repo | Qué hace |
|---|---|
| [`deckbound-engine`](https://github.com/hearty22/deckbound-engine) | Motor determinístico, cartas, blackjack, combate y contenido. Paquete `@hearty22/deckbound-engine`. |
| [`deckbound`](https://github.com/hearty22/deckbound) | Cliente Vite + React + TypeScript + Tailwind. |
| [`deckbound-api`](https://github.com/hearty22/deckbound-api) | API Fastify + Drizzle + Neon. Sesión, replay y leaderboard. |

## Documentación

- [PROJECT.md](./PROJECT.md) — documento completo del proyecto.
- [docs/game-design.md](./docs/game-design.md) — pilares, loop y sistemas.
- [docs/architecture.md](./docs/architecture.md) — repos, motor compartido, API y deploy.
- [docs/roadmap.md](./docs/roadmap.md) — fases y primera sesión.
- [docs/decisions.md](./docs/decisions.md) — registro de decisiones.

## Identidad

- **El mazo es la vida.** Los ataques enemigos descartan cartas. Si el mazo se vacía, perdés.
- **Los palos son debilidades.** Cada enemigo tiene un palo débil.
- **La run no termina.** Cada acto tiene un mapa aleatorio de 7-10 capas y un jefe procedural; al ganarlo, sube el acto.
- **El mapa se abre.** Cada acto tiene 7-10 capas y 1-3 salas por capa; la ruta se elige con una capa de niebla por delante.
- **Las salas cambian las reglas.** El dungeon es una serie de mesas con modificadores.
- **Los eventos pesan.** Algunas salas ofrecen decisiones con efectos permanentes en el mazo o las fichas.

## Stack

- Motor: TypeScript puro, tsup, Vitest.
- Web: Vite, React, Tailwind.
- API: Fastify, Drizzle, Neon Postgres.
- Deploy: Vercel para la web y la API.
- Futuro: Docker, Tauri, Capacitor.

## Cómo se comparte el motor

El motor se consume como dependencia de GitHub, pineada por tag:

```json
"@hearty22/deckbound-engine": "github:hearty22/deckbound-engine#v0.6.0"
```

`dist/` se commitea porque pnpm 12 bloquea `prepare` en dependencias git. El CI del motor verifica que `dist` esté actualizado.

## Licencia

MIT.
