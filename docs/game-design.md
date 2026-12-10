# Diseño de juego

## Pitch

Un roguelite de blackjack donde construís un mazo que es tu vida y tu shoe. Pedís, te plantás o doblás contra el dealer, administrás rondas y cambios de mano, y elegís un camino por un dungeon de mesas con reglas raras. Cada run dura entre 15 y 20 minutos.

## Pilares

1. **Decisiones cortas y frecuentes.** Pedir, plantarse o doblar: cada acción tiene riesgo inmediato.
2. **Riesgo acumulado.** Cada carta que pedís sale del mazo que también es tu vida.
3. **Lectura del dealer.** Su carta visible y el palo débil del enemigo se entienden de un vistazo.
4. **Rejugabilidad.** Seeds, salas, reliquias y enemigos distintos.
5. **Claridad.** El jugador entiende por qué ganó o perdió la ronda.

## Loop

1. Elegís una sala en el mapa.
2. El dealer reparte dos cartas al jugador y una visible más una oculta para él.
3. El jugador pide, se planta o dobla.
4. El dealer revela y pide hasta 17.
5. Ganar la ronda hace daño; empatar no hace nada; perder hace que el dealer ataque el mazo.
6. Tenés 6 rondas y 2 cambios de mano por combate, y el dealer revela antes de repartir la siguiente.
7. Ganás fichas, cartas o reliquias.
8. Avanzás hasta el jefe del acto.

## Rondas y puntaje

- Cada mano vale su total de blackjack: las figuras 10 y el as 1 u 11 según no se pase.
- El dealer se planta en todo 17.
- Un 21 natural con las dos primeras cartas paga un crítico aleatorio entre 1.5 y 3.0, derivado del seed.
- Chips: total de la mano + 2 por carta del palo débil + chips de reliquias.
- Mult: (apuesta + mult de reliquias) × mesa del acto × crítico.
- Daño = chips × mult, redondeado.
- La apuesta base es 1. Doblar la lleva a 2, roba una carta y obliga a plantarse.
- Un empate es push: no hay daño ni ataque.

## Mazo como vida y shoe

- El mazo del jugador persiste durante la run.
- Es el shoe del jugador: cada carta que pide sale de ahí.
- Un ataque del dealer descarta cartas del mazo.
- Si el mazo se vacía, la run termina.
- Curarse significa agregar cartas al mazo.
- El dealer juega con su propio shoe, así el mazo del jugador sigue siendo su barra de vida.

## Enemigos

- HP, ataque y palo débil.
- Los enemigos se agrupan por rango y se eligen al azar con el seed.
- Rango 1 (pisos 1-2): The Intern, Legacy Monolith, Coffee Run.
- Rango 2 (pisos 3-5): Traffic Spike, Merge Conflict, Blackout.
- Rango 3 (pisos 6-7): The Auditor, Overtime, The Consultant.
- Élite (pisos 2-7): The Auditor, Blackout, The Consultant.
- Jefe: The House.
- Cada enemigo debe tener una intención legible y una debilidad clara.

## Jefes

- Generados por arquetipo, acto y seed.
- Tres fases con umbrales en 66% y 33% de HP.
- Modificadores: armored, enraged, taxing, regenerating, shuffler, suit-shift y greedy.
- Las fases cambian el ataque, la debilidad o la armadura.

## Salas y mapa

- 7-10 capas por acto: Lobby, capas intermedias de 1-3 salas y The House.
- La run visita 8-9 salas; el jugador elige la ruta.
- Tipos: combate, élite, tienda, evento, descanso, jefe.
- Los pisos 1-2 no tienen élite, tienda ni descanso.
- El mapa se genera con el seed y se reproduce en el servidor. Cada acto garantiza al menos una tienda, un descanso y un evento.
- La niebla muestra solo lo recorrido, la sala actual, las opciones y una capa de siluetas.

## Eventos

- 14 eventos con 2-3 opciones que intercambian fichas, vida, armadura o reliquias.
- Los efectos pueden dar fichas, curar cartas, agregar o quitar cartas, o dar una reliquia.
- Las opciones pagas requieren fichas.
- El efecto se recalcula con el seed; el log solo guarda la opción elegida.
- Los eventos no inician combate en esta versión.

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
- Arte final de todas las cartas.
