---
name: generative-p5-brush
description: 'Arte generativo y motion con p5.js + p5.brush: pinceladas orgánicas animadas, campos de flujo, y exportación a MP4 vía HyperFrames. Usar para piezas de marca animadas, portadas generativas o reels donde el canvas se ''pinta solo''.'
estado: verificada
origen: claude
temas:
- frontend
- media
- ia
roles: []
version: 2
---

# Arte generativo con p5.js + p5.brush

Herramienta del reel viral de `withian.t`: trazos que imitan pincel físico (grosor,
textura, ruido) generados por código, no vector limpio. Ideal para logos que se pintan
solos, portadas de campaña reproducibles y motion de marca.

## Librerías (CDN, sin build)

```html
<script src="https://cdn.jsdelivr.net/npm/p5@1.11.3/lib/p5.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/p5.brush@0.3.0/dist/p5.brush.min.js"></script>
```

- p5.js = canvas + loop `draw()`. p5.brush (repo `acamposuribe/p5.brush`, MIT) = brochas
  naturales: `brush.noStroke()`, `brush.stroke(col, {minWeight, maxWeight, roundness,
  straightness})` y `brush.point(x, y, pressure)`.
- Documentación y Brush Maker interactivo: web de la librería (ejemplos watercolor,
  charcoal, hatch, flow fields).

## Receta mínima (pincelada con campo de flujo)

```js
let pts = [];
function setup() {
  createCanvas(1080, 1080);
  background(250);
  brush.noStroke();
  for (let i = 0; i < 40; i++) pts.push({ x: random(width), y: random(height) });
}
function draw() {
  for (const p of pts) {
    const a = noise(p.x * 0.002, p.y * 0.002) * TWO_PI * 2;   // campo de flujo
    brush.stroke(color(20, 60, 200, 30), { minWeight: 1, maxWeight: 12, roundness: 1 });
    brush.lineContour([p.x, p.y], [p.x + cos(a) * 6, p.y + sin(a) * 6]);
    p.x += cos(a) * 2; p.y += sin(a) * 2;
  }
  if (frameCount > 600) noLoop();
}
```

## Patrones útiles

- **Logo que se pinta solo**: muestrear píxeles del logo (PNG en `createGraphics` +
  `get()`), lanzar partículas solo donde hay tinta, y trazar con p5.brush encima.
- **Portada reproducible**: fijar `randomSeed()`/`noiseSeed()` → misma semilla = misma obra.
- **Campo de logos/dots**: distribuir iconos (SVG) como partículas en un flow field;
  escalar por "importancia" y animar entrada con easing. Es el efecto viral de logos
  open source esparcidos por la pantalla.

## Exportar a MP4

Renderizar el canvas frame a frame y grabar con **HyperFrames** (skill `hyperframes`):
HTML + GSAP es a la vez la fuente del vídeo y la animación web viva. `npx hyperframes
render .` → MP4. Para alta resolución, `pixelDensity(2)` o exportar PNGs por frame y
ensamblar con ffmpeg.

## Dónde vive cada cosa

- Sketches sueltos / demos: carpeta del encargo, un `index.html` autocontenido.
- Piezas de marca: canvas `.dc.html` del handoff del diseñador.
- Verificar siempre abriendo el HTML servido por HTTP (los módulos/CDN no cargan en
  `file://`).
