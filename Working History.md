# Working History

[Working History](https://github.com/gokayfem/working-history) es un pipeline local para hacer vídeos verticales narrados a partir de un storyboard, piezas 3D animadas, fotos y clips. El autor lo publicó el 25-dic-2026 como pipeline de explicativos 3D narrados con [[Shader Skills (gokayfem)]] y [[GLSL Studies]]; el render ocurre en local.

Incluye diez lecciones de ingeniería histórica (entre ellas un elevador de piedra romano, una junta de cajón, un qanat persa y un arbotante gótico). Cada lección plantea una pregunta, abre el mecanismo y muestra qué cambia cuando se mueven las piezas. Licencia MIT para el proyecto original. Los mapas descargados de Poly Haven son CC0.

## Cómo funciona

Python construye las mallas una vez por escena y actualiza una tabla de transformaciones en GPU en cada fotograma. GLSL sombrea la geometría; un segundo pase añade sombreado de contacto, desenfoque y rótulos. [[FFmpeg]] codifica a 1080 × 1920 y 30 fps. Una pasada de audio mezcla narración, música y efectos.

La narración es opcional: grabación propia o un modelo Kokoro local. Los diez ejemplos incluyen 60 clips de voz sintética; no hace falta clave de API ni modelo de voz para renderizarlos. La primera vista previa 3D descarga unos 72 MiB de materiales y mapas de entorno; con la caché, el render es offline.

Requisitos: Python 3.12, FFmpeg y un contexto OpenGL 3.3. En Ubuntu: `ffmpeg libegl1 libgl1-mesa-dri fonts-dejavu-core`.

```bash
git clone https://github.com/gokayfem/working-history.git
cd working-history
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python history.py new projects/mine
python history.py project preview projects/mine/story.json
python history.py project build projects/mine/story.json
```

También se puede pedir a Claude Code o Codex que escriba el storyboard a partir de un tema. La subida a fal es opcional y va aparte del render.

Los cortes, el movimiento de fluidos y las trayectorias de fuerza son aproximaciones didácticas. El README pide al menos 3 GB libres para generar la serie completa.

## Fuente

- [Repositorio](https://github.com/gokayfem/working-history)
- [Anuncio en X](https://x.com/i/status/2136610560019980559)

## Relacionado

- Shaders de base: [[Shader Skills (gokayfem)]], [[GLSL Studies]]
- Otros pipelines de vídeo: [[fframes]], [[El vídeo es código]], [[Mapas animados para Shorts]]
- Otros trabajos de gokayfem: [[Castle Editor]], [[Conceptual Smooth Rigging]]

#tipo/herramienta #tema/video/generacion #tema/imagen-3d/animacion-3d
