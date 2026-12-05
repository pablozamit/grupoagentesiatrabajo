# ui-wireframe-reveal

[ui-wireframe-reveal](https://github.com/willdphan/willphan-skills) es una skill de agente (MIT, de Will Phan) que convierte **una sola interfaz** (un panel, modal, tarjeta o ventana) en un clip de presentación de 8 segundos: primero el wireframe se dibuja solo con la cámara inclinada, después algunas piezas se elevan como cristal y aterrizan, y al final la interfaz terminada queda en pantalla con un loader o una barra de progreso en movimiento.

## Cómo funciona

- **Entrada**: un frame de Figma (el mismo frame da siempre el mismo clip) o una imagen fija de la interfaz (captura, PNG o JPG), que el agente reconstruye a mano.
- **Salida**: MP4 H.264 de 1920x1080 a 60 fps, 8 s, sin audio. La página es una función pura del tiempo, así que cada fotograma es exacto y el render sale igual en cada ejecución; no se graba la pantalla.
- **Flujo**: antes de renderizar (unos 7 minutos) genera cuatro imágenes fijas para elegir el aspecto, y trae un panel de ajuste con línea de tiempo para retocar el tiempo y la intensidad.
- **Límite**: es un único plano. No sirve para un vídeo de producto de varias escenas.
- **Instalación**: `npx skills add https://github.com/willdphan/willphan-skills --skill ui-wireframe-reveal`. No se ha probado su funcionamiento.

## Fuentes

- [Repositorio](https://github.com/willdphan/willphan-skills)
- [Ficha en skills.sh](https://www.skills.sh/willdphan/willphan-skills/ui-wireframe-reveal)
- [Publicación compartida](https://x.com/lucass0x/status/2128938508203286839)

## Relacionado

- [[Remotion]]
- [[launch-video-kit]]
- [[Stitch Design Skills]]
- [[Skills]]

#tipo/herramienta #tema/diseno/interfaces #tema/video
