#tipo/herramienta #tema/modelos #tema/video

# H3-ncnn-vulkan

**H3-ncnn-vulkan** ([github.com/nihui/h3-ncnn-vulkan](https://github.com/nihui/h3-ncnn-vulkan), Apache-2.0, ~1,7k ⭐) es una implementación en ncnn con aceleración Vulkan de **MiniMax-H3** para generar vídeo con audio estéreo a partir de texto, fotogramas clave o referencias multimodales. Es un ejecutable portátil, sin CUDA, PyTorch, Python ni FFmpeg para la inferencia, que funciona en GPU NVIDIA, AMD, Intel y en Mac (Linux, macOS y Windows).

## Puntos clave

- **Pocos recursos**: pesos BF16 en el codificador de texto y el DiT, con streaming automático de pesos y VAE de vídeo por teselas. Según el hilo de origen corre con unos 3 GB de VRAM, sin cuantizar ni destilar; el README da ejemplos con un presupuesto de 14 GiB de RAM (832x480, 124 frames).
- **Entradas**: texto, primer y último fotograma, fotogramas intermedios para vídeos más largos y referencias multimodales. Resolución y número de frames dinámicos, adaptadores LoRA y «rough modes» opcionales para ir más rápido.
- **Salida**: WebM con pérdida o Matroska sin pérdida, con audio estéreo.
- **Velocidad**: en las pruebas del README (paso del DiT, 832x480) tarda 51 s/it en una RX 9060 XT y 101 s/it en una RTX 3060, frente a 84 y 376 s/it de stable-diffusion.cpp (Vulkan).
- **Descarga**: de GitHub Releases (ZIP para Linux x86-64, macOS universal y Windows) más la carpeta `models/` junto al ejecutable. El hilo enlaza una web de terceros (freedidi.com); mejor usar el repositorio oficial.

## Relacionado

- [[MiniMax H3 Image]] - Modelo de imagen de la misma familia H3 (con la limitación de licencia en la UE)
- [[MiniMax M3]] - LLM open-weight de la misma familia
- [[Wan (Alibaba)]] y [[Goku (ByteDance)]] - Otros modelos abiertos de generación de vídeo

*Fuente: hilo de [@lingdujiemi](https://x.com/lingdujiemi/status/2128839102015611288), 4-dic-2026, y README del repositorio.*
