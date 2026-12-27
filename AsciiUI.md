# AsciiUI

[AsciiUI](https://asciiui.site/) es una biblioteca gratuita de componentes de interfaz y animaciones dibujados con caracteres ASCII. La portada ofrece **100 componentes** y **105 animaciones** (más de 200 piezas), más 22 plantillas de hero con navegación, titular y escena. El código se publica con licencia MIT, para uso personal y comercial, sin atribución obligatoria.

Los componentes cubren loaders, botones, tarjetas, divisores, estados vacíos, gráficos y lettering. Las animaciones son escenas en canvas para fondos de hero, marca, transiciones, loaders e interacción. Cada pieza de React es un archivo; las animaciones comparten un runtime (`core.ts` y `ascii-stage.tsx`) que se instala una vez.

## Cómo se usa con un agente

Cada ficha tiene un botón para copiar un prompt que **incluye el código fuente completo**. Al pegarlo en una herramienta de programación con IA, el agente debe crear esos archivos tal cual, sin reescribirlos, y colocar la pieza en el proyecto.

También hay registro shadcn para proyectos React:

```bash
npx shadcn@latest add https://asciiui.site/r/line-spinner.json
```

En sitios sin paso de build (HTML, Webflow, Framer, WordPress) se puede cargar la misma pieza con la etiqueta de script de AsciiUI. Las guías están en [asciiui.site/install](https://asciiui.site/install/). Cada página existe también en Markdown añadiendo `.md` a la URL.

La biblioteca recomienda una fuente monoespaciada (JetBrains Mono) enlazada a la variable `--ascii-font`. Sin ella, el dibujo usa la monoespaciada del sistema y cambia de aspecto. Las animaciones conservan póster para `prefers-reduced-motion`, control de pausa y pausa cuando salen de pantalla.

Hay además dos herramientas en el navegador: [imagen a ASCII](https://asciiui.site/tools/image-to-ascii/) y [texto a ASCII](https://asciiui.site/tools/text-to-ascii/). El archivo no sale del dispositivo.

## Fuente

- [Sitio](https://asciiui.site/)
- [Catálogo para agentes (llms.txt)](https://asciiui.site/llms.txt)
- [Publicación de referencia en X](https://x.com/i/status/2137194890220216514)

## Relacionado

- Estética ASCII y dithering: [[Dithered ASCII]], [[ASCII-Magic]]
- Componentes copiables: [[Uiverse]], [[21st.dev]], [[Rare UI y ObsidianUI]]

#tipo/herramienta #tema/diseno/componentes #tema/programacion/web
