# CLAUDE.md

Este archivo orienta a Claude Code (claude.ai/code) cuando trabaja con el código de este repositorio.

## Proyecto

Juego de navegador estilo Arkanoid/Breakout hecho con HTML, CSS y JavaScript puro: **cero dependencias**, sin paso de build y sin gestor de paquetes. El juego todavía no está implementado; por ahora solo existen los assets y el flujo de specs. La documentación del proyecto (README) está en español.

## Ejecución

No hay comandos de build, lint ni tests. Hay que servir la carpeta por HTTP (los assets se cargan por URL relativa, y con `file://` el navegador puede bloquear la carga de imágenes y audio), por ejemplo:

    python3 -m http.server 8000   # luego abrir http://localhost:8000

## Assets (`assets/`)

- `spritesheet.js`: script global (sin módulos) pensado para incluirse con una etiqueta `<script>` antes del código del juego. Expone:
  - `loadSpritesheet(cb)`: carga `assets/spritesheet-breakout.png` en un canvas fuera de pantalla y ejecuta `cb` cuando termina. La ruta es relativa a la página HTML, así que la página debe estar en la raíz del repositorio. Se puede llamar varias veces sin problema.
  - `drawSprite(ctx, name, x, y, w, h)`: nombres válidos `paddle`, `ball` y `block_<color>`.
  - `drawFrame(ctx, frame, x, y, w, h)`: dibuja un frame `{sx, sy, sw, sh}` en bruto (se usa para las explosiones).
  - `SPRITES`, `EXPLOSION_FRAMES` (4 frames por color) y `EXPLOSION_DURATION` (150 ms).
  - Colores de bloque: `gray`, `red`, `yellow`, `cyan`, `magenta`, `hotpink`, `green` (cada uno tiene sus frames de explosión).
  - Las llamadas de dibujo no hacen nada hasta que la imagen termina de cargar.
- `sounds/ball-bounce.mp3` y `sounds/break-sound.mp3`.

Reutiliza esta API en lugar de volver a recortar el spritesheet.

## Flujo spec-driven

Las funcionalidades se diseñan antes de programarlas, con las skills del proyecto en `.claude/skills/` (fijadas en `skills-lock.json`, provienen de `Klerith/fernando-skills`):

- `/spec <funcionalidad>`: sesión guiada de preguntas que escribe `specs/NN-slug.md` (numeración secuencial de dos dígitos) a partir de `.claude/skills/spec/template.md`, y crea `specs/.spec-config.yml` (`AutoCreateBranch`, `AutoCommitSteps`) si no existe. No escribe código.
- `/spec-impl <NN-nombre-spec>`: implementa una spec solo si su estado es "Approved", en una rama git con el nombre de la spec, paso a paso y con pausas para revisar los diffs. Requiere que la carpeta sea un repositorio git (todavía no lo es: ejecutar `git init` primero).
