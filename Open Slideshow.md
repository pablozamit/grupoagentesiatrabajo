# Open Slideshow

[open-slideshow](https://github.com/appeeky/open-slideshow) (`appeeky/open-slideshow`) es una herramienta open source y gratuita que convierte al agente de código que ya usas (Claude Code, Codex, Cursor) en un generador de **slideshows de fotos para TikTok y carruseles para Instagram**: el agente escribe los textos y open-slideshow renderiza las diapositivas en tu máquina, las revisa y las lleva a tu móvil o a tus cuentas. No llama a ningún modelo, no necesita cuenta y no cuesta nada ejecutarlo.

## Qué incluye

- **Escritura**: contexto de marca (qué hace tu app, para quién es, tono, afirmaciones prohibidas y hooks ya usados), brand kit (colores con contraste comprobado, fuentes y logo sacados de tu web), **14 plantillas** (tips, errores, historia, antes/después, ranking, citas, checklist, mito vs realidad, how-to, comparación, POV, hot takes...) y una cola de ideas sacada de preguntas en comentarios, reseñas y características de tu ficha.
- **Diseño**: **10 temas** (del caption delineado estilo TikTok a páginas editoriales), búsqueda e importación de fotos libres con licencia y autor guardados (Openverse sin clave, Unsplash, Pexels o archivos propios), capturas de tu propia app dentro de un teléfono, preview del deck deslizable con los botones de TikTok y exportación de las diapositivas como MP4 para Reels y Shorts (necesita ffmpeg).
- **Revisión antes de publicar**: lint del deck (texto que no cabe, glifos que faltan, límites de plataforma, frases que suenan a máquina, hooks repetidos), zonas seguras (palabras tapadas por los botones y el caption de TikTok, texto pequeño, fotos demasiado cargadas detrás del texto) y control de licencias: una imagen sin permiso claro bloquea la publicación.
- **Publicación**: exporta imágenes + caption + créditos, las manda a un álbum de Fotos para publicar desde el móvil (macOS) o publica y programa directamente en TikTok e Instagram (con clave de Appeeky o de Postiz); calendario de publicación por canales con ventanas horarias y husos, y ejecución semanal en GitHub Actions.
- **Aprendizaje**: views, likes, comentarios, shares y guardados vuelven a cada deck; insights de qué plantillas, temas, tipos de hook y horas baten a tu publicación habitual; tests de hook (el mismo deck con hasta 5 portadas, en días distintos), series (parte 2 con el mismo look), traducciones del mismo deck con las mismas fotos y reposts a los 30 días con un hook nuevo.
- **Idiomas**: latín, cirílico, griego y vietnamita integrados; japonés, chino, coreano, árabe, hebreo, tailandés e hindi se descargan una vez (corta las líneas entre frases, no dentro de palabras).

## Cómo se instala

Son dos piezas para el agente: un **servidor MCP** (las herramientas) y una **skill** (cómo usarlas bien, con 14 guías que solo se leen cuando hacen falta). Se instala con `npx skills add appeeky/open-slideshow` o con `npx @appeeky/open-slideshow agent claude` (también `codex` o `cursor`); en Claude Code existe además como plugin. Todo corre en local y hay CLI para terminal o CI (`open-slideshow help`).

## A tener en cuenta

- Proyecto muy nuevo (anunciado el 6-dic-2026); madurez por comprobar.
- El núcleo (escritura, render y revisión) es 100% local y gratis, pero varias funciones necesitan clave externa: publicar/programar y sincronizar resultados automáticamente (Appeeky o Postiz), búsqueda de los slideshows virales de tu tema (~$0,01 por búsqueda, clave de Appeeky), fotos de Unsplash/Pexels (opcional) y ffmpeg para el vídeo.

## Relacionado

- [[OpenMontage]]: producción de vídeo completa con agentes, también open source.
- [[Lightreel AI]]: research de hooks y creadores a partir de TikToks y Meta ads reales.
- [[MoneyPrinterTurbo]]: generación automática de shorts.
- [[Agente de clipping (Hermes + Vugola + Postiz)]]: publicación programada en redes con Postiz.

#tipo/herramienta #tema/video/generacion #tema/marketing/redes-y-distribucion
