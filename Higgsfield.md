# Higgsfield

**Higgsfield** es una plataforma de generación de imágenes y vídeo con IA que reúne varios modelos en un solo sitio y funciona con créditos. Se usa para crear los assets (imágenes, recortes y vídeos) de webs animadas hechas con [[Claude Code]]. Tiene un servidor MCP que permite a Claude trabajar con ella directamente.

## Modelos que se usan dentro

- **Nano Banana Pro**: imágenes. Sirve para combinar la pose de una foto con la cara de otra, y para editar con una sola instrucción por generación ("construye la casa en la colina", "quita la casa").
- **Seedance 2.0**: vídeo a partir de un primer y un último fotograma.
- **Kling 3.0**: vídeo, por ejemplo el de la pantalla de carga de una web.
- **GPT Image 2**: imágenes, por ejemplo una silueta sobre fondo blanco.

## Servidor MCP

Conectado a Claude, permite pedirle tareas sobre los assets, como recortar solo el interior de una puerta o decir el color exacto de una zona de una captura.

## Coste y truco de ahorro

Un vídeo de 9 segundos en 480p con Seedance 2.0 cuesta 27 créditos. Se prueba primero en 480p y, cuando el resultado es el bueno, se escala a 1080p o se mejora con el upscale.

## Relacionado

[[scroll-world]], [[Fotogramas encadenados]], [[Assets para webs animadas]], [[GSAP]]

#tipo/herramienta #tema/diseno/interfaces #tema/video
