# SPEC 01 — MVP jugable de Arkanoid

> **Estado:** Aprobado
> **Depende de:** ninguna
> **Fecha:** 2026-11-30
> **Objetivo:** Un Arkanoid de un solo nivel jugable en el navegador, con pala, bola, pared de bloques, vidas, puntuación, pausa y pantallas de inicio, victoria y game over.

## Por qué existe esta spec

Es la primera pieza de código del proyecto. Fija la estructura de archivos, el bucle del juego y el modelo de estado sobre los que se construirán las specs siguientes (niveles, récords, power-ups…). Por eso conviene que sea pequeña pero completa: una partida debe poder empezar, ganarse, perderse y reiniciarse.

## Alcance

**Dentro:**

- `index.html` en la raíz del repositorio con un `<canvas>` de resolución lógica fija de 800×600, escalado por CSS sin deformarse.
- Bucle con `requestAnimationFrame`, velocidades en px/s y `dt` limitado a 1/30 s.
- Pala controlada con flechas ←/→, con A/D y con el ratón.
- Bola que espera pegada a la pala y se lanza con Espacio o con clic.
- Rebote en las paredes izquierda, derecha y superior (el borde inferior del HUD).
- Rebote en la pala con un ángulo que depende del punto de impacto (máximo 60° respecto a la vertical) y velocidad constante.
- Pared de 6 filas × 13 columnas de bloques de 1 golpe, con un color por fila y puntos por fila.
- Puntuación y 3 vidas, dibujadas en un HUD dentro del canvas.
- Fases de juego: pantalla de inicio, saque, en juego, pausa, victoria y game over.
- Pausa y reanudación con P o Esc.
- Reinicio de la partida con Espacio desde las pantallas de victoria y game over.
- Sonidos: `ball-bounce.mp3` al rebotar en la pala y en las paredes, y `break-sound.mp3` al romper un bloque.
- Explosión animada (4 frames, 150 ms) al romper un bloque, con `EXPLOSION_FRAMES`.

**Fuera de alcance (para futuras specs):**

- Varios niveles o niveles con otras disposiciones.
- Bloques de varios golpes (incluido `gray`).
- Aceleración de la bola durante la partida.
- Récord o cualquier persistencia (localStorage u otra).
- Botón o tecla de silencio.
- Controles táctiles y adaptación a móvil.
- Power-ups, enemigos y varias bolas.
- Pausa automática al cambiar de pestaña.

## Modelo de datos

Todo vive en `game.js` como script global (sin módulos ES), igual que `assets/spritesheet.js`.

```js
// Constantes (ajustables)
const CANVAS_W = 800;
const CANVAS_H = 600;
const HUD_H = 40;               // franja superior del marcador; la bola rebota en y = HUD_H
const MAX_DT = 1 / 30;          // s

const PADDLE_W = 120;
const PADDLE_H = 16;
const PADDLE_Y = 560;           // borde superior de la pala
const PADDLE_SPEED = 480;       // px/s con teclado

const BALL_SIZE = 12;
const BALL_SPEED = 360;         // px/s, constante
const MAX_BOUNCE_ANGLE = Math.PI / 3; // 60° respecto a la vertical

const BRICK_COLS = 13;
const BRICK_W = 56;
const BRICK_H = 24;
const BRICK_OFFSET_X = 36;      // (800 - 13 * 56) / 2
const BRICK_OFFSET_Y = 80;
const BRICK_ROWS = [            // de arriba abajo
  { color: 'red',     points: 60 },
  { color: 'yellow',  points: 50 },
  { color: 'cyan',    points: 40 },
  { color: 'magenta', points: 30 },
  { color: 'hotpink', points: 20 },
  { color: 'green',   points: 10 },
];

const START_LIVES = 3;

// Estado mutable
const state = {
  phase: 'start',   // 'start' | 'serve' | 'playing' | 'paused' | 'won' | 'gameover'
  score: 0,
  lives: START_LIVES,
  paddle: { x: 340, y: PADDLE_Y, w: PADDLE_W, h: PADDLE_H },
  ball: { x: 0, y: 0, size: BALL_SIZE, vx: 0, vy: 0 },
  bricks: [ /* { x, y, w, h, color, points, alive } × 78 */ ],
  explosions: [ /* { x, y, w, h, color, start } — start en ms (performance.now) */ ],
  input: { left: false, right: false, mouseX: null }, // mouseX en coordenadas lógicas del canvas
};
```

Convenciones:

- Coordenadas con origen arriba a la izquierda, en unidades lógicas del canvas (800×600).
- `x, y` de pala, bola y bloques indican la esquina superior izquierda.
- Velocidades en px/s; cada actualización avanza `v * dt`.
- La posición del ratón se convierte a coordenadas lógicas con `getBoundingClientRect()` para compensar el escalado CSS.

Transiciones de `phase`:

| Desde      | Evento                               | Hacia                                       |
| ---------- | ------------------------------------ | ------------------------------------------- |
| `start`    | Espacio o clic                       | `serve`                                     |
| `serve`    | Espacio o clic                       | `playing` (lanza la bola)                   |
| `playing`  | P o Esc                              | `paused`                                    |
| `paused`   | P o Esc                              | `playing`                                   |
| `playing`  | la bola cruza el borde inferior      | `serve` si quedan vidas; si no, `gameover`  |
| `playing`  | no queda ningún bloque con `alive`   | `won`                                       |
| `won`      | Espacio                              | `serve` (con la partida reiniciada)         |
| `gameover` | Espacio                              | `serve` (con la partida reiniciada)         |

## Plan de implementación

1. **Esqueleto.** Crear `index.html` (canvas `800×600`, `<script src="assets/spritesheet.js">` y luego `<script src="game.js">`), `style.css` (fondo oscuro, canvas centrado y escalado con `max-width: 100vw; max-height: 100vh; aspect-ratio: 4 / 3`) y `game.js` con las constantes, el objeto `state` y un bucle rAF que calcula `dt` (limitado a `MAX_DT`) y limpia el canvas. El bucle arranca dentro del callback de `loadSpritesheet`. Prueba manual: servir con `python3 -m http.server 8000`, se ve un canvas oscuro que escala con la ventana y la consola no muestra errores.
2. **Pared de bloques.** Función `buildBricks()` que genera los 78 bloques a partir de `BRICK_ROWS` y las constantes de rejilla, y dibujado con `drawSprite(ctx, 'block_' + color, ...)` de los que tienen `alive`. Prueba manual: se ven 6 filas de 13 bloques en el orden de colores especificado.
3. **Pala e input.** Listeners de `keydown`/`keyup` (flechas y A/D) y de `mousemove` sobre el canvas. La pala se mueve a `PADDLE_SPEED` con el teclado, se centra en `mouseX` con el ratón y queda limitada a `[0, CANVAS_W - PADDLE_W]`. Se dibuja con `drawSprite(ctx, 'paddle', ...)`. Prueba manual: la pala se mueve con las dos formas de control y nunca sale del canvas.
4. **Bola, saque y paredes.** En `serve`, la bola se mantiene centrada sobre la pala. Espacio o clic la lanzan hacia arriba con un ángulo aleatorio de ±30° respecto a la vertical, a `BALL_SPEED`. Rebota en `x = 0`, en `x = CANVAS_W` y en `y = HUD_H`. Si cruza `y = CANVAS_H`, vuelve a `serve`. De momento, la fase inicial es `serve`. Prueba manual: la bola se lanza, rebota en tres paredes y vuelve a la pala al caer.
5. **Rebote en la pala.** Colisión AABB solo cuando `vy > 0`. Se calcula `offset = (centroBola - centroPala) / (PADDLE_W / 2)`, limitado a `[-1, 1]`, y luego `ángulo = offset * MAX_BOUNCE_ANGLE`, `vx = BALL_SPEED * sin(ángulo)` y `vy = -BALL_SPEED * cos(ángulo)`. La bola se recoloca encima de la pala. Prueba manual: al golpear con el centro sale casi vertical y con los bordes sale inclinada hacia ese lado.
6. **Colisión con bloques y puntuación.** Colisión AABB contra los bloques con `alive`, como máximo un bloque por actualización. Se invierte `vx` o `vy` según el eje de menor solapamiento, se marca `alive = false` y se suma `points` a `state.score`. Prueba manual: los bloques desaparecen al tocarlos, la bola rebota de forma coherente y la puntuación sube (comprobable con `state.score` en la consola).
7. **Vidas, fases y HUD.** Implementar las fases `start`, `won` y `gameover` con las transiciones de la tabla, y `resetGame()` (puntuación a 0, `START_LIVES`, pared reconstruida). El HUD se dibuja con `fillText` en la franja `HUD_H` ("PUNTOS: N" a la izquierda y "VIDAS: N" a la derecha). Los mensajes van centrados sobre una capa semitransparente: "Pulsa Espacio para empezar", "¡Has ganado! Pulsa Espacio para reiniciar" y "Game over. Pulsa Espacio para reiniciar". En `serve` se muestra el texto "Espacio o clic para lanzar". Prueba manual: una partida completa se puede empezar, perder y reiniciar.
8. **Pausa.** P o Esc alternan entre `playing` y `paused`. En `paused` no se actualiza nada, se dibuja la escena congelada y aparece el mensaje "Pausa. Pulsa P para continuar". Prueba manual: la bola se congela y retoma la misma trayectoria al reanudar.
9. **Sonidos.** Precargar los dos audios con `new Audio(...)`. Para reproducir: `currentTime = 0` y luego `play()`, capturando el rechazo de la promesa para que un bloqueo de autoplay no rompa el juego. `ball-bounce` suena en la pala y en las paredes; `break-sound` suena al romper un bloque. Prueba manual: se oye cada sonido en su evento y la consola no muestra errores sin capturar.
10. **Explosiones.** Al romper un bloque se añade `{ x, y, w, h, color, start: performance.now() }` a `state.explosions`. Se dibuja el frame `floor(transcurrido / (EXPLOSION_DURATION / 4))` con `drawFrame(ctx, EXPLOSION_FRAMES[color][i], ...)` y se elimina al superar `EXPLOSION_DURATION`. Las explosiones no colisionan. Prueba manual: cada bloque roto muestra una animación breve de su color.

## Criterios de aceptación

- [ ] Al servir la carpeta con `python3 -m http.server 8000` y abrir `http://localhost:8000`, el juego carga sin errores en la consola.
- [ ] El canvas mantiene la proporción 4:3 y cabe entero en la ventana al redimensionarla.
- [ ] Al cargar se muestra "Pulsa Espacio para empezar" y nada se mueve hasta pulsar Espacio o hacer clic.
- [ ] La pared tiene 78 bloques: 6 filas (red, yellow, cyan, magenta, hotpink, green, de arriba abajo) × 13 columnas.
- [ ] Las flechas ←/→ y las teclas A/D mueven la pala, y la pala sigue al ratón.
- [ ] La pala nunca sale de los límites del canvas.
- [ ] En la fase de saque la bola sigue a la pala, y Espacio o clic la lanzan.
- [ ] La bola rebota en las paredes izquierda, derecha y superior (borde inferior del HUD).
- [ ] Golpear la bola con el centro de la pala la devuelve casi vertical, y golpearla con un extremo la devuelve inclinada hacia ese lado (hasta 60°).
- [ ] La velocidad de la bola es la misma durante toda la partida.
- [ ] Un bloque desaparece al primer impacto y suma los puntos de su fila (red 60, yellow 50, cyan 40, magenta 30, hotpink 20, green 10).
- [ ] El HUD muestra la puntuación y las vidas actualizadas en todo momento.
- [ ] La partida empieza con 3 vidas, y perder la bola resta exactamente 1 vida y vuelve a la fase de saque sin reiniciar los bloques.
- [ ] Perder la tercera vida muestra la pantalla de game over.
- [ ] Romper el último bloque muestra la pantalla de victoria.
- [ ] Pulsar Espacio en las pantallas de victoria y de game over reinicia la partida con 0 puntos, 3 vidas y los 78 bloques.
- [ ] P o Esc pausan la partida (todo se congela y aparece el mensaje de pausa), y volver a pulsarlas la reanuda con la misma trayectoria.
- [ ] Suena `ball-bounce.mp3` en cada rebote contra la pala o las paredes.
- [ ] Suena `break-sound.mp3` en cada bloque roto.
- [ ] Cada bloque roto muestra una animación de explosión de su color de unos 150 ms.
- [ ] El juego se mueve a la misma velocidad en monitores de 60 Hz y de 120/144 Hz.
- [ ] Volver a una pestaña después de un rato no hace que la bola atraviese bloques ni la pala.
- [ ] El proyecto sigue sin dependencias: solo `index.html`, `style.css`, `game.js` y los `assets/` existentes.

## Decisiones

- **Sí:** el MVP incluye vidas, puntuación y pantallas de inicio, victoria y game over. Sin ellas no hay una partida completa que probar.
- **No:** varios niveles. Quedan para otra spec y así el MVP sigue siendo pequeño.
- **Sí:** tres archivos (`index.html`, `style.css`, `game.js`) sin módulos ES. Sigue el estilo de `spritesheet.js` y no necesita build; `game.js` se puede dividir más adelante.
- **No:** varios scripts en `js/` o todo en línea en el HTML. El primero añade coordinación innecesaria para un MVP y el segundo es difícil de mantener.
- **Sí:** resolución lógica fija de 800×600 escalada por CSS. La física y el layout son constantes en cualquier pantalla.
- **No:** canvas a pantalla completa. Obligaría a recalcular el layout y las velocidades según el tamaño.
- **Sí:** teclado (flechas y A/D) y ratón. Cubre a casi cualquier jugador de escritorio con poco coste.
- **No:** control táctil. Queda fuera junto con la adaptación a móvil.
- **Sí:** rebote en la pala con ángulo según el punto de impacto. Da control al jugador.
- **No:** rebote especular simple, porque no permite apuntar.
- **Sí:** velocidad de la bola constante. Es predecible y fácil de verificar.
- **No:** aceleración progresiva. Requiere ajuste fino y se puede añadir después.
- **Sí:** bloques de 1 golpe con puntos por fila, usando 6 de los colores disponibles.
- **No:** bloques `gray` de 2 golpes. Complican el estado del bloque.
- **Sí:** `requestAnimationFrame` con `dt` en segundos limitado a 1/30 s. Mantiene el mismo ritmo en monitores de distinta frecuencia y evita saltos al volver a la pestaña.
- **No:** px/frame, porque el juego iría más rápido en monitores de 144 Hz.
- **No:** paso fijo con acumulador. Es más robusto, pero excesivo para estas velocidades (máximo 12 px por actualización frente a bloques de 24 px de alto).
- **Sí:** HUD y mensajes dibujados dentro del canvas. Están en una sola capa y escalan con el canvas.
- **No:** HUD en el DOM, porque obliga a sincronizar dos capas.
- **Sí:** pantalla de inicio y bola pegada a la pala hasta Espacio o clic, también tras perder una vida. El jugador decide cuándo empieza cada saque.
- **Sí:** pausa con P o Esc, solo desde `playing`.
- **No:** persistencia o récord. Queda para otra spec.
- **Sí:** sonidos y explosiones animadas. Los assets ya existen y la API (`drawFrame`, `EXPLOSION_FRAMES`) también.
- **No:** tecla de silencio. Queda fuera del MVP.
- **Sí:** el saque sale con un ángulo aleatorio de ±30° respecto a la vertical. Evita que la bola suba y baje siempre por la misma columna. Es un detalle de ajuste que no se discutió y puede cambiarse.
- **Sí:** como máximo un bloque destruido por actualización. Evita dobles inversiones de velocidad cuando la bola toca dos bloques a la vez.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Abrir `index.html` con `file://` bloquea la carga del spritesheet o del audio. | Documentado: hay que servir por HTTP. `loadSpritesheet` ya muestra un error en consola si la carga falla. |
| El navegador bloquea `audio.play()` por la política de autoplay. | El primer sonido llega después de un gesto del usuario (Espacio o clic). Además, se captura el rechazo de la promesa para que el juego siga funcionando sin sonido. |
| La bola atraviesa un bloque o la pala si `dt` es grande. | `dt` limitado a 1/30 s: como máximo 12 px por paso, menos que el alto de un bloque (24 px) y similar al tamaño de la bola. |
| La bola queda atrapada dentro de la pala y rebota varias veces. | Solo se colisiona con la pala cuando `vy > 0`, y la bola se recoloca encima de la pala tras el rebote. |
| Los sprites de bloque (32×16) se dibujan a 56×24, con una ligera deformación horizontal. | Se acepta para el MVP. Las constantes `BRICK_W` y `BRICK_H` permiten ajustarlo. |
| `EXPLOSION_FRAMES.gray` apunta a los mismos frames que `red`. | No afecta a esta spec porque no se usan bloques `gray`. Hay que tenerlo en cuenta si una spec futura los introduce. |

## Lo que **no** entra en esta spec

- Varios niveles.
- Bloques de varios golpes.
- Aceleración de la bola.
- Récord o persistencia.
- Tecla de silencio.
- Controles táctiles o versión móvil.
- Power-ups, enemigos o varias bolas.
- Pausa automática al cambiar de pestaña.

Cada una de estas funcionalidades, si llega, irá en su propia spec.
