# Deckbound

Un roguelite de póker donde tu mazo es tu vida. Jugás manos para atacar, los enemigos descartan cartas de tu mazo cuando fallás y cada sala del dungeon cambia las reglas.

## Estado

Fase 5 completa. Motor `v0.5.2` con mapa ramificado, eventos y replay determinístico. La API está en producción con Neon y el leaderboard funciona en la demo.

**Demo:** [deckbound-game.netlify.app](https://deckbound-game.netlify.app)

**API:** [deckbound-api.vercel.app](https://deckbound-api.vercel.app)

<p align="center">
  <img src="https://raw.githubusercontent.com/hearty22/deckbound/main/docs/combat.png" alt="Combate de Deckbound" width="360" />
  <img src="https://raw.githubusercontent.com/hearty22/deckbound/main/docs/shop.png" alt="Tienda de Deckbound" width="360" />
</p>

## Repositorios

| Repo | Qué hace |
|---|---|
| [`deckbound-engine`](https://github.com/hearty22/deckbound-engine) | Motor determinístico, cartas, evaluador de póker, combate y contenido. Paquete `@hearty22/deckbound-engine`. |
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
- **El mapa se abre.** Cada acto tiene 9 pisos y 2-3 salas por piso; la ruta se elige.
- **Las salas cambian las reglas.** El dungeon es una serie de mesas con modificadores.
- **Los eventos pesan.** Algunas salas ofrecen decisiones con efectos permanentes en el mazo o las fichas.

## Stack

- Motor: TypeScript puro, tsup, Vitest.
- Web: Vite, React, Tailwind.
- API: Fastify, Drizzle, Neon Postgres.
- Deploy: Netlify para la web, Vercel para la API.
- Futuro: Docker, Tauri, Capacitor.

## Cómo se comparte el motor

El motor se consume como dependencia de GitHub, pineada por tag:

```json
"@hearty22/deckbound-engine": "github:hearty22/deckbound-engine#v0.5.2"
```

`dist/` se commitea porque pnpm 12 bloquea `prepare` en dependencias git. El CI del motor verifica que `dist` esté actualizado.

## Licencia

MIT.
