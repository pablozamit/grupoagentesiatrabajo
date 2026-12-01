# Fotogramas encadenados

**Fotogramas encadenados** es la técnica de hacer que el último fotograma de un vídeo sea idéntico, píxel por píxel, al primero de lo siguiente (otro vídeo, una imagen o la propia web), de modo que al pasar de uno a otro no se ve ningún corte.

## Cómo se aplica

- **Vídeo a vídeo**: se genera el segundo vídeo con ese fotograma como primer fotograma. En Seedance se pide la regla en mayúsculas: el último fotograma debe ser fiel a la imagen 2 píxel por píxel.
- **Vídeo a imagen fija**: el vídeo termina en una imagen que se entrega también como archivo, sin letras. Los vídeos de IA no saben escribir texto, así que la web toma el relevo en ese mismo fotograma y escribe el texto con código, siempre nítido.
- **Vídeo a web (truco de la puerta)**: el último fotograma del vídeo se reconstruye en dos capas, un recorte de la puerta con el interior quitado y un color plano igual al del interior. Apiladas son idénticas al fotograma final. Al acabar el vídeo se cambia por las capas, se hace zoom por la puerta, el color se desvanece y la web ya está detrás.

## Reglas

- El color de relleno debe ser exactamente el del vídeo. Se saca pegando una captura en Claude y preguntándole qué color es.
- Un vídeo es plano: no hay interior detrás de los píxeles, por eso hace falta la capa de recorte para poder hacer zoom a través.
- Si un vídeo sigue el ratón, elegir una sola dirección antes de generarlo.

## Relacionado

[[scroll-world]] (usa conectores frame-idénticos entre escenas), [[Higgsfield]], [[Assets para webs animadas]]

#tipo/concepto #tema/diseno/interfaces #tema/programacion/web
