# fframes

[fframes](https://fframes.studio/) es un framework de código abierto para crear vídeos con Rust. El programa describe cada fotograma mediante SVG y puede combinar texto, gráficos, vídeo, efectos y escenas 3D. [[FFmpeg]] se ocupa de la codificación y del montaje final con el audio.

Resulta útil cuando una misma animación debe adaptarse a datos distintos. Por ejemplo, en [[Mapas animados para Shorts]] puedes calcular el avance de dos barcos a partir de sus tiempos de viaje y reutilizar el diseño aunque cambie la ruta ganadora.

## Qué herramienta elegir

| Herramienta | Cuándo la elegiría | Ejemplo |
| --- | --- | --- |
| **fframes** | Quieres definir el movimiento con Rust y SVG, generar fotogramas de prueba e inspeccionar la composición desde la terminal. | Un mapa animado en el que las rutas y los contadores dependen de los datos. |
| [[Remotion]] | Ya tienes componentes de React que puedes reutilizar en el vídeo. | Una serie de informes con el mismo gráfico y cifras diferentes cada semana. |
| [[HyperFrames]] | El equipo domina HTML, CSS y JavaScript y prefiere componer con elementos web. | Una explicación con tarjetas, rótulos animados y capturas de una interfaz. |
| [[Blender MCP]] | Necesitas que el agente controle Blender para editar geometría, materiales, iluminación o cámaras. | Un despiece en 3D con primeros planos del interior de un mecanismo. |
| [[Working History]] | Quieres un explicativo 3D narrado, renderizado en local con Python, GLSL y FFmpeg. | Una lección vertical sobre un mecanismo histórico, con piezas que se abren y se mueven. |

Blender MCP conecta al agente con Blender. Puedes usarlo para preparar una escena y combinar el resultado con rótulos y gráficos en fframes.

Si el objetivo es ahorrar tiempo, compara el mismo plano con idéntica resolución, duración y frecuencia de fotogramas. Mide por separado la compilación inicial, el tiempo que tarda una corrección en verse y la exportación final.

## Preparar el primer proyecto

La [skill oficial fframes-video](https://github.com/dmtrKovalenko/fframes/tree/v1.5.0/skills/fframes-video) explica al agente cómo crear, inspeccionar y exportar un vídeo. El [sitio del proyecto](https://fframes.studio/) ofrece este comando para añadirla a un entorno compatible.

```sh
npx skills add https://fframes.studio
```

Para compilar el vídeo necesitas Rust, Cargo y las dependencias de tu sistema. En Windows, revisa en la [guía de instalación](https://github.com/dmtrKovalenko/fframes/blob/v1.5.0/skills/fframes-video/SKILL.md) la versión de FFmpeg compartido, LLVM y las variables `FFMPEG_DIR`, `PATH` y `LIBCLANG_PATH`.

El siguiente ejemplo crea un proyecto vertical de una sola escena a 30 fotogramas por segundo. Ejecuta las órdenes de una en una y comprueba que cada paso termina correctamente.

```sh
cargo install --locked cargo-fframes --version 1.5.0
cargo fframes new dos-rutas --template single-scene --format portrait --fps 30 --yes
cd dos-rutas
cargo run --release -- timeline
```

La plantilla contiene una demostración. Sustituye su contenido por tu composición y define la duración antes de revisar los tiempos. En la versión 1.5.0, la plantilla de varias escenas admite los formatos horizontal y UHD. Para el ejemplo vertical se utiliza una sola escena.

## CPU, GPU y 3D

- **CPU.** Para crear un proyecto sin la vista previa nativa de Skia, añade `--backend cpu` al comando de creación.
- **GPU.** La plantilla con Skia usa Metal en macOS y Vulkan en Windows o Linux. Comprueba los controladores y el soporte del equipo antes de elegirla.
- **3D.** La función `3d` permite integrar escenas tridimensionales en la composición. La [documentación de Rust](https://docs.rs/fframes/1.5.0/fframes/) describe la ruta de CPU y la aceleración con `wgpu`. Activar la GPU para la composición SVG no garantiza que el 3D también se ejecute en ella.

## Qué puede comprobar el agente

El método de [[El vídeo es código]] permite revisar una corrección en un fotograma concreto antes de exportar todo el vídeo. En un clip de 45 segundos, ejecuta desde la carpeta del proyecto las comprobaciones que correspondan.

| Orden | Qué revisar |
| --- | --- |
| `cargo run --release -- timeline` | Duración, orden de escenas y pistas de audio. |
| `cargo run --release -- inspect --pops` | Avisos de composición y recursos, además de apariciones o desapariciones bruscas que conviene revisar. |
| `cargo run --release -- strip 0s..3s -n 6` | Seis muestras de la apertura en una sola imagen para comprobar si se entiende el movimiento. |
| `cargo run --release -- frame 2s --ids` | Una captura con identificadores para localizar el rótulo o la forma que hay que corregir. |
| `cargo run --release -- render -o salida.mp4` | Exportación final una vez revisadas las muestras. |

`inspect` analiza la estructura sin dibujar los píxeles. Un informe limpio puede pasar por alto una etiqueta ilegible sobre el fondo, una pausa incómoda o una cifra equivocada. Abre las imágenes a tamaño móvil, reproduce el resultado con sonido y contrasta los números con los datos originales.

### Instrucción para probar el flujo

> Usa los datos del ejercicio de las dos rutas. Genera una composición vertical de 45 segundos. Calcula el tiempo de cada barco e incluye una variante con empate. Antes de exportar, enséñame la apertura, el momento de la espera y el resultado. Identifica cada problema por su instante y, cuando exista, por el identificador del elemento. Corrige el código y vuelve a mostrar los mismos fotogramas. Comprueba que mapa, contadores y narración coincidan en cada variante. Espera mi revisión antes de generar el archivo final.

Comandos contrastados con la [versión 1.5.0](https://github.com/dmtrKovalenko/fframes/releases/tag/v1.5.0). Si usas otra versión, consulta `cargo fframes new --help` y `cargo run --release -- --help` desde el proyecto.

#tipo/herramienta #tema/video/generacion #tema/agentes/fiabilidad
