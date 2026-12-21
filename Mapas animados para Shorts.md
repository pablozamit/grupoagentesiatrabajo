# Mapas animados para Shorts

**Ejercicio.** Crea un vídeo vertical de 45 segundos que responda a una pregunta con un mapa y una comparación visual. Después cambia los datos para comprobar que puedes reutilizar la plantilla sin arrastrar la conclusión del episodio anterior.

## El reto de las dos rutas

¿Puede llegar antes el barco que recorre más kilómetros? Dibuja dos rutas entre el puerto Faro y la isla Sur. Los lugares y los tiempos son ficticios. El trayecto corto incluye una espera. Ambos barcos salen a la misma hora y navegan a 30 km/h.

| Ruta | Distancia | Espera | Navegación | Total |
| --- | ---: | ---: | ---: | ---: |
| Canal | 12 km | 18 min | 24 min | 42 min |
| Mar abierto | 18 km | 0 min | 36 min | 36 min |

El agente debe calcular cada total en minutos con la fórmula **60 × distancia en km ÷ velocidad en km/h + espera en minutos**. La ruta larga gana por seis minutos. Con 12 minutos de espera, ambas empatan. Usa ese caso para comprobar que la plantilla también sabe mostrar un empate.

## Separar el diseño de los datos

Usa un lienzo vertical de 1080 × 1920 píxeles. Dibuja un mapa esquemático original y muestra la indicación «Ejemplo ficticio · mapa sin escala». Identifica las rutas con nombres y trazos distintos para que se entiendan incluso en blanco y negro.

Guarda la paleta, las posiciones, las tipografías, las capas y los movimientos de cámara en la plantilla. Reserva un archivo por episodio para la pregunta, los puntos del recorrido, las unidades, la narración y los datos. El agente debe calcular el ganador y la diferencia a partir de esos datos.

```json
{
  "pregunta": "¿Puede llegar antes el barco que recorre más kilómetros?",
  "origen": "Puerto Faro",
  "destino": "Isla Sur",
  "rutas": [
    {"nombre": "Canal", "km": 12, "km_h": 30, "espera_min": 18},
    {"nombre": "Mar abierto", "km": 18, "km_h": 30, "espera_min": 0}
  ]
}
```

Para animar líneas, rótulos y contadores puedes usar [[Remotion]] o [[HyperFrames]]. Si necesitas relieve o una cámara en tres dimensiones, consulta [[Create Blender Story Video]]. Para un caso real, sustituye el esquema por cartografía que puedas reutilizar, conserva la atribución exigida y comprueba el trazado, la fecha y las unidades de cada dato.

## Guion gráfico de 45 segundos

| Tiempo | Narración orientativa | Acción visible |
| --- | --- | --- |
| 0–3 s | ¿Gana la ruta más larga? | Se ven los dos puertos, las rutas y las distancias. |
| 3–10 s | Los dos barcos salen a la vez y viajan a la misma velocidad. | Aparecen dos relojes y una etiqueta de 30 km/h. |
| 10–20 s | El canal mide 12 kilómetros. Cruzarlo lleva 24 minutos de navegación. | Se ilumina la línea corta y aparece el cálculo. |
| 20–29 s | Pero el barco debe esperar 18 minutos para pasar. En total tarda 42. | El barco se detiene mientras el contador de espera avanza. |
| 29–38 s | Por mar abierto son 18 kilómetros. El viaje dura 36 minutos y no hay esperas. | La segunda ruta se completa y quedan ambos tiempos a la vista. |
| 38–45 s | El barco que recorre seis kilómetros más llega seis minutos antes. | Se destacan los 36 y 42 minutos y se muestra la diferencia. |

Graba la voz, alinéala con [[WhisperX]] y ajusta la duración de cada plano a la lectura real. Distingue los segundos del vídeo de los minutos del viaje. Si animas ambas rutas a la vez, usa un único reloj de viaje para las dos.

## Prueba de reutilización

> Genera una vista previa de la apertura, la espera y el resultado. Revisa si las etiquetas se leen a tamaño móvil y si la voz coincide con las cifras. Cambia la espera del canal a ocho minutos. Vuelve a calcular los tiempos, adapta la pregunta y la conclusión y marca las frases que hay que volver a grabar. Conserva el proyecto anterior en una carpeta separada.

El segundo episodio debe dar **32 minutos por el canal y 36 por mar abierto**. Gana el trayecto corto por cuatro minutos. Comprueba los rótulos, la ruta destacada, los subtítulos y la locución. Si queda alguna referencia a la victoria de la ruta larga, la plantilla aún conserva datos del episodio anterior.

**Entrega final.** Dos versiones con datos separados, una vista previa del empate y una lista de cambios manuales. Para evaluar la apertura después de publicar, sigue [[Formatos de Shorts con agentes]].

#tipo/ejercicio #tema/video/generacion #tema/agentes
