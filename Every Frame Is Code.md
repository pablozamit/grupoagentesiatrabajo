# Every Frame Is Code

[Every Frame Is Code](https://github.com/kiselas/every-frame-is-code) reúne instrucciones y ejemplos para que un agente dibuje una animación en HTML y JavaScript y la exporte fotograma a fotograma a MP4. Puedes usar Canvas 2D para líneas y texto, o WebGL, Three.js y sombreadores para escenas con profundidad.

## Cuándo merece la pena

Es útil cuando una figura debe responder a un dato exacto. En una explicación musical, cada trazo puede aparecer en el instante en que entra un instrumento. Si cambias el fragmento, puedes recalcular el movimiento conservando la composición.

## Prueba de seis segundos

1. Prepara dos pistas propias y apunta tres ataques reconocibles de cada una.
2. Pide al agente que dibuje dos líneas, una por instrumento, y calcule la posición del cursor a partir del número de fotograma y la frecuencia de imagen. A 25 fotogramas por segundo, el segundo 2 corresponde al fotograma 50 contando desde cero.
3. Silencia una pista y comprueba que la actividad de la otra se mantiene. Vuelve a exportar el fotograma 50 por separado y compáralo con el del vídeo.

Si ambas líneas reaccionan igual al volumen de la mezcla, la animación puede resultar vistosa y enseñar algo falso. Para explicar pulsos, contrasta previamente las marcas con la interpretación.

En [[Motion Lab]] puedes comparar otros motores para la misma escena. [[El vídeo es código]] explica cómo revisar un plano mediante cambios pequeños y repetibles.

#tipo/skill #tema/video/generacion #tema/imagen-3d/animacion-3d
