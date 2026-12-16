# MotionSites Web Builder

[MotionSites Web Builder](https://github.com/Motionsites-AI/claude-skill) es una skill gratuita de MotionSites para que Claude construya landing pages cinematográficas de nivel «award» en vez de los layouts genéricos de la IA. En vez de partir de una idea vaga sin medios reales, la skill parte de un diseño real ya terminado: Claude elige el diseño de MotionSites que mejor encaja con el brief, lo hace propio (textos, colores y medios), lo construye y después mira una captura y corrige lo que no cuadre.

## Qué incluye

- 16 diseños escogidos a mano de MotionSites (de un portfolio estantería VHS y un lookbook de pasarela a un hero SaaS de isla flotante y una librería 3D), cada uno con una línea de «qué es y cómo se siente» para que Claude elija rápido.
- Una estantería de medios: 76 vídeos gratuitos de fondo para heroes de motionsites.ai/backgrounds descritos por mood, más los vídeos, recortes transparentes e imágenes que usan los diseños, mostrados en hojas de contacto numeradas para elegir a ojo.
- Más de 55 recetas de técnicas con código funcional: bucles de vídeo seamless, liquid glass, titulares con blur palabra a palabra, vídeo controlado con el ratón, carruseles con profundidad, scroll stories y 3D real con Three.js.
- Reglas de gusto con números reales: escala tipográfica, tracking, espaciado, color, timing del movimiento y copy.
- Un paso de «mirar y corregir»: script de captura + QA y una checklist corta, una sola ronda.
- Funciona dentro de un proyecto React/Next/Vite existente o como un único index.html, y tiene un modo prompt que genera el prompt para Lovable, Bolt, v0, Cursor, Manus, Google AI Studio o Kimi en vez de código.
- Con el MCP de MotionSites conectado, Claude elige de la biblioteca completa en vez de la muestra gratuita.

## Instalación

- Claude.ai y Claude desktop: descargar `motionsites-web-builder.zip` de la última release y subirlo en Customize → Skills → + → Create skill → Upload a skill (hace falta code execution activado en Settings → Capabilities).
- Claude Code (plugin): `/plugin marketplace add Motionsites-AI/claude-skill` y después `/plugin install motionsites-web-builder@motionsites`.
- Claude Code (manual): copiar `plugins/motionsites-web-builder/skills/motionsites-web-builder` en `~/.claude/skills/`.
- Para el bucle de mirar y corregir conviene Playwright: `pip install playwright && python -m playwright install chromium`.

Los diseños y medios incluidos son una muestra gratuita: MotionSites Unlimited (de pago) abre los más de 500 prompts premium, fondos de hero animados, prompts de secciones, más de 40 plantillas de Lovable y el MCP de MotionSites. Licencia: las instrucciones y el código de la skill son MIT; los prompts de ejemplo y los medios siguen siendo © MotionSites y se pueden usar en las webs construidas con la skill.

#tipo/skill #tema/programacion/desarrollo-con-ia #tema/diseno/interfaces
