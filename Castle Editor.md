# Castle Editor

[Castle Editor](https://github.com/gokayfem/castle-editor) es un editor 3D de castillos que funciona en el navegador. Eliges una pieza, apuntas al castillo y el editor calcula el encaje, muestra la vista previa y añade o talla al hacer clic. Un mismo castillo puede verse en **40 estilos**. El autor lo publicó como código abierto el 27-dic-2026: se puede esculpir el terreno, construir el castillo y cambiar de estilo en tiempo real; todo se renderiza en el navegador.

La demo está en [gokayfem.github.io/castle-editor](https://gokayfem.github.io/castle-editor/). El repositorio no declara una licencia en GitHub (consulta del 27-dic-2026); conviene revisarlo antes de reutilizar el código.

## Qué se puede hacer

- Piezas: torre, muralla, puerta, puente, ventana, edificio, contrafuerte, extensión (escaleras, balcón, muelle) y terreno.
- Un muro une dos torres; un puente sale de una puerta; una ventana se talla en la mampostería.
- Los edificios incluyen salón, capilla, torre del homenaje, casa, mansión, campanario, molino y rotonda.
- El punto de partida **Crown Harbour** abre la isla del vídeo de presentación.

El motor de render usa WebGL2: sombras, reflejos, oclusión ambiental, líneas de tinta, bloom y un acabado por estilo. Cada estilo vive en `src/styles/` y puede cambiar paleta, luz, geometría y shaders. El README indica que las funciones de hash y ruido siguen a [[Shader Skills (gokayfem)]] y que varias recetas de material se adaptan de [[GLSL Studies]]. El render se apoya en [[Three.js]].

Para probarlo en local hace falta Node, `npm ci`, `node build.mjs` y un servidor estático sobre `dist/`. La prueba interactiva recomienda Chrome con WebGL 2.

## Fuente

- [Repositorio](https://github.com/gokayfem/castle-editor)
- [Editor en el navegador](https://gokayfem.github.io/castle-editor/)
- [Anuncio en X](https://x.com/i/status/2137141128227152256)

## Relacionado

- Shaders y estudios GLSL del mismo autor: [[Shader Skills (gokayfem)]], [[GLSL Studies]]
- Stack 3D en la web: [[Stack 3D en web]]
- Otros trabajos de gokayfem: [[Working History]], [[Conceptual Smooth Rigging]]

#tipo/herramienta #tema/imagen-3d/modelado-3d #tema/programacion/web
