# Estilo Gemini — Motion Design obligatorio

Estas instrucciones aplican a todos los vídeos de `videos-hyperframes/`. Sustituyen cualquier plantilla anterior de carrusel, diapositiva o lista de fotos fijas.

## 1. Aislamiento total de producción

- Trabaja exclusivamente dentro de `videos-hyperframes/`.
- No toques `index.html`, `styles.css`, `app.js`, `/reservar`, `/admin.html`, `api/*.js` ni ninguna configuración fuera de `videos-hyperframes/`.

## 2. Purga de fotos predefinidas y regla de assets

Elimina cualquier uso automático o referencia por defecto a:

- `fachada-el-puerto.webp`
- `parrillada-real.jpg`
- `hero-piedra.webp`
- `web-movil.jpg`

En cada vídeo solo puedes usar:

a) El logo que se adjunte explícitamente en el prompt. Es obligatorio en el 100% de los vídeos, visible y animado.
b) Los vídeos (`.mp4` / `.webm` / `.mov`) o fotos que se adjunten explícitamente en ese turno.

Si se indica que no hay vídeo y se adjunta una foto: no la pongas como fondo plano de diapositiva. Intégala en un contenedor con máscara animada, perspectiva 3D, viñeta cálida dinámica e iluminación en movimiento.

Si no se adjunta ni vídeo ni foto (solo logo y datos): construye una pieza 100% Motion Graphics generativa: capas vectoriales, tarjetas de cristal/carbón 3D, luces térmicas y tipografía cinética.

## 3. Prohibido el carrusel de fotos — movimiento continuo en cada frame

Formato: `1080x1920`, `30fps`.

Ningún elemento en pantalla puede quedarse congelado esperando al siguiente corte. Vincula todas las animaciones de forma determinista al tiempo/frame de Hyperframes (`t` / `frame`).

- Atmósfera viva permanente: fondo `#1C1613` con halos térmicos (`radial-gradient` en deriva sinusoidal continua) y sistema de partículas/chispas (`#D89A52`, `#C4491D`) en 3 planos de profundidad: fondo lento, plano medio nítido, primer plano rápido con `blur`.
- Logo vivo obligatorio: entrada animada con destello cálido, flotación suave continua (`Math.sin`) dentro de safe zone durante el desarrollo y cierre protagonista con barrido de brillo especular (gold shimmer).
- Objetos y tarjetas flotantes 3D: `perspective: 1000px` con micro-rotación continua (`rotateX`, `rotateY`), deriva vertical suave desfasada entre tarjetas, bordes `#D89A52` que se dibujan progresivamente (`scaleX` / `stroke-dashoffset`) y badges `#C4491D` con pulso y barrido luminoso diagonal.
- Tipografía cinética: entradas por palabras o líneas con máscara `clip-path`, física `cubic-bezier(0.16, 1, 0.3, 1)` y micro-deriva continua de escala para que el texto respire mientras está en pantalla. No animes `letter-spacing`: Hyperframes lo marca como movimiento que salta a píxeles enteros. Si hace falta abrir el tracking, separa glifos y anima su `x`.
- Vídeo sincronizado, cuando se adjunte vídeo: `<video>` controlado exactamente por el reloj de frames de Hyperframes, integrado con máscaras dinámicas y capas gráficas flotando con parallax encima.
- Transiciones fluidas, cero cortes de diapositiva: solapa salida y entrada (`0.35s`–`0.5s`) mediante barridos de máscara, zoom-through espacial o transformación continua de contenedores.

## 4. Sistema visual y safe zones estrictas

- Paleta: carbón `#1C1613`, brasa `#C4491D`, oro viejo `#D89A52`, crema `#FAF3E8`.
- Fuentes: `Fraunces` o `Playfair Display` (700–800) en titulares y `Plus Jakarta Sans` o `Inter` (500–700) en datos y precios.
- Safe zone obligatoria Reels/TikTok: `padding: 230px 140px 350px 70px`. Ningún logo, texto ni chip puede salir de esa zona.
