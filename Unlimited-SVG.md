# Unlimited-SVG

**Unlimited-SVG** («Unlimited SVG Works», Baidu ERNIE, anunciado el 1-dic-2026) es un modelo multimodal open source (licencia MIT) que redibuja cualquier imagen como un **SVG estructurado y editable**, trazo a trazo y por capas. Pesos en [huggingface.co/baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG), código en [github.com/baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) y página del proyecto en [unlimited-svg.github.io](https://unlimited-svg.github.io/).

## Claves técnicas

- Construido sobre DeepSeek-OCR: su DeepEncoder comprime una imagen de 2048×2048 en 1024 tokens de visión conservando texto pequeño, trazos finos y coordenadas exactas.
- Arquitectura MoE de ~3B parámetros con solo **~0,5B activados por token**: genera SVGs de más de 10.000 tokens en tiempo real en un modelo desplegable en local, sin depender de APIs frontera (la comparación con GPT-6.2 Astra y Claude Fable 5.2 es afirmación de Baidu; no hay informe técnico ni benchmarks independientes).
- Pesos en BF16; entrada preparada con `ImageOps.pad` a lienzo gris 2048×2048 (el alfa se compone sobre blanco).

## Cómo se ejecuta

- Requiere **Linux x86-64 con GPU NVIDIA con BF16** y `uv`. Sin GPU NVIDIA no hay vía oficial.
- Dos caminos en el README: Transformers (`torch 2.6.0`, `transformers 4.46.3`, script `infer_hf.py` que genera `output.svg`) o servidor **vLLM 0.33.0** (requiere parchear a mano el procesador de DeepSeek-OCR de vLLM).
- Temperatura: determinista por defecto; 0-0,3 para CAD, diagramas y gráficos que exigen geometría y texto exactos.

## Lanzador local de 1 clic (Pinokio)

- @cocktailpeanut (creador de [Pinokio](https://pinokio.co), que ejecuta apps de IA en local gratis) publicó el 1-dic-2026 un **lanzador de 1 clic** de Unlimited-SVG para Pinokio.
- Según él, funciona en **Mac, Linux y Windows** con unos **8 GB de VRAM en GPU NVIDIA**. Esto amplía el camino oficial del README (solo Linux x86-64 con NVIDIA y BF16) a otros sistemas, sin montar a mano Transformers ni vLLM (dato del autor del lanzador, no verificado).
- El vídeo del post muestra al modelo dibujando la imagen en el lienzo como SVG.

## Relacionado

- [[Unlimited-OCR]] - OCR de Baidu de documentos largos, misma familia de lanzamientos
- [[Universal-DeepSeek-OCR-2]] - Versión portable del modelo base (DeepSeek-OCR)
- [[Mixfont SVG-1]] - Generación de SVG editable desde prompt o imagen de referencia
- [[Arrow 2]] - Vectorizar una imagen rasterizada a SVG


#tipo/modelo #tema/modelos #tema/imagen-3d/imagen
