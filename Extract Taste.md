# Extract Taste

**Extract Taste** es una skill para agentes de IA de [Ibelick](https://x.com/Ibelick) que toma una referencia visual (web, imagen, vídeo, app, PDF u objeto) y recrea su lenguaje de diseño en un lienzo: tipografía, colores, componentes, layouts y movimiento, reconstruidos en código real.

Publicada el 4-dic-2026 (781k visualizaciones). Ibelick la probó con las webs del iPhone Duo y de SpaceX, y con la portada del disco *The Life of Pablo*.

## Qué genera

- Una carpeta `taste/<fuente>/` con `index.html` (valores en `:root`, reglas en la cabecera y una pieza por elemento) y `canvas.js`.
- **Valores**: de 4 a 12 variables por rol (`--taste-ground`, `--taste-ink`, `--taste-accent`, `--taste-sans`...).
- **Reglas**: de 3 a 6, una línea cada una y con números (grosor, tracking, opacidad de líneas, tiempos).
- **Piezas** (de 6 a 14): Palette, Fonts, Type scale, una Signature (el momento que se recuerda de la fuente), elementos con sus estados, movimiento si lo hay, y una Application (el estilo aplicado a algo que la fuente no tiene).
- Guarda el lenguaje de diseño en un fichero que se puede reutilizar en builds posteriores (respuesta de Ibelick a una pregunta en el hilo).

## Cómo se usa

- Instalación: `npx skills add ibelick/skills` (repo [ibelick/skills](https://github.com/ibelick/skills), MIT).
- Se pide al agente, por ejemplo: «extrae el taste de esta web». Mide con un script de Node 18+ y Chromium; sin Chrome funciona, pero los valores se estiman a ojo y lo avisa.
- Después se construye con «usa el taste de `taste/...` para hacer...». El agente lee los valores y las reglas y no copia nombres, textos ni imágenes de la fuente.
- Sirve para estudiar cómo están diseñadas las cosas que te gustan, o para que el agente las estudie.

## Relacionado

Forma parte del repo de skills de Ibelick junto a `create-canvas`, `device-frames`, `filming-software`, `photographing-software` y `session-reels`. En el mismo repositorio está [[find-references]], que reúne referencias con enlace a su fuente antes de extraer un lenguaje visual. Ver [[UI Skills]] y [[Impeccable]].

La lista de skills de diseño publicada el 21-dic-2026 agrupa esta skill con [[find-references]], [[Stageshow]] y [[Design Hub]]: [publicación en X](https://x.com/i/status/2135034097663954949).


#tipo/herramienta #tema/agentes #tema/diseno/inspiracion
