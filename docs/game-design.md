# Diseño de juego

## Pitch

Un roguelite de póker donde construís un mazo que también es tu vida. Jugás manos para atacar, administrás manos y descartes, y elegís un camino por un dungeon de mesas con reglas raras. Cada run dura entre 15 y 20 minutos.

## Pilares

1. **Decisiones cortas y frecuentes.** Cada mano es una elección con riesgo inmediato.
2. **Riesgo acumulado.** Las cartas que ganás son poder y salud.
3. **Lectura del enemigo.** Palo débil e intención se entienden de un vistazo.
4. **Rejugabilidad.** Seeds, salas, reliquias y enemigos distintos.
5. **Claridad.** El jugador entiende por qué ganó o perdió.

## Loop

1. Elegís una sala en el mapa.
2. Robás cinco cartas.
3. Jugás una mano de póker para atacar.
4. El enemigo tiene HP y un palo débil.
5. Tenés 3 manos y 2 descartes.
6. Si no lo matás, ataca y descartás cartas del mazo.
7. Ganás fichas, cartas o reliquias.
8. Avanzás hasta el jefe del acto.

## Manos y puntaje

- Manos: high card, par, dos pares, trío, escalera, color, full, póker, escalera de color. La escalera A-2-3-4-5 es válida.
- Chips base: 5, 10, 20, 30, 30, 35, 40, 60, 100.
- Chips por carta: 2–10 su número, J/Q/K 10, A 11.
- Mult base 1.
- Palo débil: +1 mult por carta del palo débil en la mano que puntúa.
- Daño = (chips de mano + chips de cartas) × mult.

## Mazo como vida

- El mazo del jugador persiste durante la run.
- Un ataque enemigo descarta cartas del mazo.
- Si el mazo se vacía, la run termina.
- Curarse significa agregar cartas al mazo.
- Cada carta es poder y salud al mismo tiempo.

## Enemigos

- HP, ataque y palo débil.
- Comunes: 5 en el MVP.
- Jefe: 1 en el MVP.
- Cada enemigo debe tener una intención legible y una debilidad clara.

## Salas

- 8 salas por acto.
- Tipos: combate, élite, tienda, evento, descanso, jefe.
- Dos caminos posibles después de cada combate.
- Reglas posibles: solo pares, corazones comodín, el dealer roba una carta, tréboles valen doble.

## Reliquias

- 15 en el MVP.
- Efectos simples: +chips, +mult, curar al ganar, robar una carta extra, cambiar la debilidad.
- Se compran o se eligen como recompensa.

## Economía

- Fichas como moneda.
- Se ganan al terminar combates.
- Se gastan en cartas, reliquias y curación.
- La curación agrega cartas al mazo.

## Fuera del MVP

- Multijugador.
- Dinero real o compras.
- Desafío diario.
- Tres actos.
- Arte final de todas las cartas.
