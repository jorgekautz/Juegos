# AGENTS.md

Guía para agentes de código que trabajen en este repositorio.

## Descripción del proyecto

Colección de 4 juegos arcade clásicos implementados como páginas web independientes. Cada juego es un **archivo `index.html` autocontenido** (HTML + CSS + JavaScript vanilla en un solo archivo). No hay dependencias npm, frameworks, bundlers ni procesos de build.

## Estructura del repositorio

```
Juegos/
├── 4-en-linea/       # Conecta 4 — DOM-based, modo 2 jugadores local e IA (minimax)
│   └── index.html
├── brick_breaker/    # "NEON BREAKER" — Breakout con canvas, niveles y power-ups
│   └── index.html
├── snake/            # "Retro Snake" — Snake con canvas, partículas y récords
│   └── index.html
└── tetris/           # Tetris clásico — canvas, wall-kicks estilo SRS, pieza fantasma
    └── index.html
```

Cada juego vive aislado en su propio directorio. **No crear dependencias cruzadas entre juegos ni mover lógica entre archivos**; cada `index.html` debe seguir funcionando por sí solo.

## Cómo ejecutar los juegos

No hay build. Basta con abrir el archivo en un navegador:

```bash
# Opción 1: abrir directamente
xdg-open snake/index.html

# Opción 2: servidor estático (recomendado para probar)
python3 -m http.server 8000
# luego visitar http://localhost:8000/snake/
```

No hay tests, linters ni formateadores configurados. Verificar cambios manualmente en el navegador.

## Convenciones de código

### Estructura de cada archivo `index.html`
- `<head>` con `<meta charset="UTF-8">`, viewport y `<title>` con emoji descriptivo.
- Todo el CSS dentro de una etiqueta `<style>` en el `<head>`.
- Todo el JavaScript dentro de una etiqueta `<script>` al final del `<body>`.
- Estilos con clases kebab-case (`.game-container`, `.overlay-title`) y comentarios de sección en mayúsculas tipo `/* ---------- HUD ---------- */`.
- Idioma: `<html lang="es">` en 4-en-linea, snake y brick_breaker; tetris usa `lang="en"`. La UI de los tres primeros está en español; tetris en inglés. **Mantener el idioma existente de cada juego.**

### Renderizado
- **Canvas 2D** con `requestAnimationFrame`: snake, brick_breaker y tetris. El bucle usa `dt` (delta time) acotado (`Math.min(dt, 0.1)`) para ser estable.
- **DOM puro**: 4-en-linea construye el tablero con `document.createElement` y capas superpuestas (`slot-layer`, `drop-layer`, `board-plate`).
- Estética común: tema oscuro/neón retro, `image-rendering: pixelated`, sombras con `box-shadow`/`text-shadow` con glow, fuente "Press Start 2P" (Google Fonts en snake y tetris).

### Patrones compartidos
- **Estados del juego** con overlays (`#startScreen`, `#deathScreen`, `.overlay.hidden`) gestionados por `classList`.
- **Sonido** generado con Web Audio API (osciladores), nunca archivos de audio. En brick_breaker la función central es `sfx(freq, dur, type, vol, slide)`; el `AudioContext` se inicializa con el primer input del usuario (`initAudio()`).
- **Récords en localStorage**: snake usa la clave `snakeHigh`; brick_breaker usa `neonBreakerRecord`. Si se añade persistencia a un juego nuevo, usar claves camelCase descriptivas.
- **Partículas y efectos**: arrays de partículas simples con posición, velocidad, vida y color (presentes en snake, brick_breaker y tetris).
- **Controles de teclado** con `keydown`/`keyup` y un mapa de teclas (flechas + WASD). Soporte táctil/mouse en brick_breaker (`touchmove`, `mousemove`). Pausa con `P`/`Escape` según el juego; reinicio con `Enter`/`R` o botones.
- **Física propia** donde aplica: caída de fichas con rebote en 4-en-linea (objeto `PHYSICS`), rebote de pelota según posición en la paleta en brick_breaker (`paddleBounce`), wall-kicks en tetris.

### IA (solo 4-en-linea)
- Minimax con poda alfa-beta, profundidad 4; dificultad fácil/normal/difícil filtra la calidad del movimiento. La IA juega como `PLAYER2` y se ejecuta con `setTimeout(makeAIMove, 600)`.

## Notas importantes

- **Sin git**: el directorio no es un repositorio git. No asumir que existe versionado ni crear `.gitignore` salvo petición explícita.
- **Sin red**: los únicos recursos externos son Google Fonts (opcional; los juegos deben verse bien sin conexión thanks a los fallbacks `monospace`/`sans-serif`).
- Al modificar un juego, **probar el flujo completo**: menú/configuración → partida → pausa → game over → reinicio, y verificar que el récord persiste (si aplica).
- No introducir módulos ES ni `import`; el código debe seguir siendo un solo archivo ejecutable con doble clic, sin consola ni errores en el navegador.
- Mantener el estilo visual retro/neón existente; no migrar a frameworks de UI.
