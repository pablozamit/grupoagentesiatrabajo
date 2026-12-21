# Formatos de Shorts con agentes

¿Cómo eliges entre una serie con un vídeo de dos millones de vistas y otra que consigue unas 50.000 en casi todos sus episodios? Si buscas regularidad, empieza por comparar los resultados habituales de cada serie. Después comprueba cuánto te cuesta producir un episodio original y qué ocurre cuando lo ve tu propia audiencia.

El agente entrega una **comparativa de formatos**, una **ficha visual** y una **propuesta de experimento**. Tú eliges la pregunta, compruebas las fuentes y decides qué publicar.

## 1. Comparar tres canales

Escoge canales con idioma, audiencia y temas parecidos. Si un canal mezcla tutoriales, entrevistas y animaciones, identifica el formato de cada vídeo antes de agrupar los resultados.

Pide al agente que lea los metadatos de los 25 Shorts más recientes de cada canal. Puede usar un archivo de datos que le entregues o, cuando tenga permiso para consultarlos, [yt-dlp](https://github.com/yt-dlp/yt-dlp#video-selection). Este ejemplo guarda los metadatos de un canal sin descargar los vídeos. Sustituye el marcador por la dirección de su pestaña de Shorts y usa un archivo distinto para cada canal.

```sh
yt-dlp --ignore-config --skip-download --no-flat-playlist -I 1:25 --print "%(.{id,channel,timestamp,upload_date,duration,view_count})j" "URL_DE_LA_PESTAÑA_DE_SHORTS" > canal-a.jsonl
```

1. Anota el momento de la consulta en UTC. Elimina duplicados por identificador y ordena por fecha de publicación.
2. Descarta los vídeos con menos de 72 horas. Si solo tienes el día de publicación, deja fuera los casos en el límite. Señala las fechas o recuentos ausentes sin convertirlos en ceros.
3. Conserva los 10 vídeos válidos más recientes de cada canal y comprueba que la muestra compara formatos semejantes. Indica cuántos quedan por formato y qué antigüedad tienen.
4. Calcula mínimo, primer cuartil (P25), mediana y máximo. Para obtener el P25 con interpolación lineal, ordena los datos de menor a mayor y usa la posición **1 + 0,25 × (n − 1)**. Con diez datos queda a un cuarto del camino entre el tercero y el cuarto.

**Ejemplo ficticio** con diez vídeos por formato y antigüedades similares.

| Formato | Mínimo | P25 | Mediana | Máximo |
| --- | ---: | ---: | ---: | ---: |
| Mapa animado | 500 | 2.000 | 9.000 | 2.400.000 |
| Mecanismo ilustrado | 24.000 | 32.000 | 48.000 | 150.000 |

Para un primer piloto de alcance regular elegiría el mecanismo ilustrado. Su mediana y su P25 son mayores. El mínimo sirve de aviso, aunque una sola publicación puede alterarlo mucho.

Las vistas públicas se acumulan con el tiempo. Si una serie tiene cuatro días y la otra tres meses, separa las muestras por antigüedad o aplaza la comparación. Los recuentos actuales no permiten reconstruir las primeras 24 horas. Con muestras pequeñas, la elección sigue siendo provisional.

## 2. Identificar qué se repite

Analiza dos episodios del mismo formato con material autorizado. Usa [[Claude Video]] para localizar escenas, [[Reelbench skills]] para medir los planos o [[REA-Video]] para estudiar cómo se produjo cada uno.

Extrae seis fotogramas repartidos por episodio y revisa además la apertura en movimiento. Para los primeros tres segundos, compara capturas en los instantes 0, 1, 2 y 3. Comprueba tus conclusiones con un tercer episodio que hayas reservado.

| Aspecto | Qué debe anotar el agente |
| --- | --- |
| Apertura | Primera imagen, pregunta y momento en que aparece la primera demostración |
| Encuadre | Tamaño y posición del elemento principal como porcentaje del ancho y el alto |
| Texto | Palabras simultáneas, contraste, posición y tiempo en pantalla |
| Ritmo | Duración de cada plano y relación entre movimiento, voz y cambios de escena |
| Variación | Qué se repite, qué cambia y qué pertenece a una historia concreta |

Guarda cada observación con el minuto y segundo que la respaldan. Si el tercer episodio contradice una regla, márcala como variante. Crea tus propios personajes, imágenes, guion y diseño.

## 3. Producir un episodio original

Empieza con una pregunta que pueda resolverse visualmente. Prueba una versión de 45 a 70 segundos con una idea por frase. La apertura plantea la pregunta y muestra por qué sorprende. El cierre la responde.

- **Guion.** Para cada afirmación guarda la frase, la fuente, el fragmento que la respalda y la acción que aparecerá en pantalla. Abre cada fuente antes de grabar. Ante discrepancias, limita la frase a lo comprobable o explica la incertidumbre.
- **Plantilla.** Separa tipografía, colores y zonas seguras de los datos propios de cada episodio. Puedes practicar con [[Mapas animados para Shorts]] o seguir el [[Formato cartoon 65s (Dumble)|flujo de animación 2.5D]].
- **Voz y montaje.** Alinea la narración con [[WhisperX]]. Comprueba nombres, cifras y unidades contra la grabación. Si lo dicho cambia el sentido, corrige el montaje o repite la toma.
- **Revisión.** Comprueba a tamaño móvil la apertura, el plano más cargado y el desenlace. Sigue el [[Flujo de edición de vídeo con Claude Code]] o la guía de [[Create Blender Story Video]] para escenas en 3D. Registra el tiempo de producción y las correcciones manuales.

## 4. Medir el rendimiento del canal propio

Abre el [modo avanzado de YouTube Studio](https://support.google.com/youtube/answer/9717005?hl=es) y compara los vídeos durante sus primeras 24 horas. Registra por separado las [visualizaciones interesadas, la permanencia inicial y el porcentaje medio visto](https://support.google.com/youtubecreatorstudio/answer/12220281?hl=es). Las visualizaciones interesadas cuentan las ocasiones en las que el espectador superó los primeros segundos, sin contar los bucles. Usa la misma métrica en todo el cálculo.

**Rendimiento relativo = visualizaciones interesadas del episodio ÷ mediana de los episodios anteriores comparables.**

Al llegar al séptimo episodio, puedes hacer una primera lectura exploratoria comparándolo con los seis anteriores. Cuando haya historial, usa los últimos 10 a 20 del mismo formato y canal. Excluye siempre la pieza evaluada. Si la mediana es cero o faltan datos comparables, deja la razón sin calcular y explica el motivo.

Por ejemplo, con 4.000 de mediana, 22.000 equivalen a **5,5×** y 1.600 a **0,4×**. Los siguientes umbrales sirven para decidir qué investigar. Ajústalos según el historial de la serie.

| Resultado | Siguiente prueba |
| --- | --- |
| 5× o más | Propón tres variaciones originales. Elige una que cambie solo la apertura o solo el tema. |
| Menos de 0,5× | Compara los primeros tres segundos con los de un episodio fuerte. Busca diferencias en la primera imagen, la claridad de la pregunta y la espera hasta la demostración. |
| Entre 0,5× y 5×, sin incluir 5× | Revisa el coste por episodio y la estabilidad. Una pieza que lleva la mitad de tiempo puede justificar otra prueba. |

Si cae la permanencia inicial, prueba otra apertura. Si la apertura funciona y baja el porcentaje medio visto, localiza el tramo de abandono antes de reescribir todo el guion. Una diferencia entre dos vídeos sugiere una hipótesis y por sí sola no demuestra causalidad.

## 5. Organizar un ciclo de 30 días

| Cuándo | Entrega |
| --- | --- |
| Día 1 | Tabla de canales, selección razonada del formato y ficha visual contrastada. |
| Día 2 | Plantilla propia y tres fotogramas de prueba revisados en móvil. |
| Día 3 | Piloto con fuentes comprobadas, narración sincronizada y coste de producción anotado. |
| Días 4 a 30 | Publicación al ritmo que permita mantener la calidad. Revisión semanal de los siete vídeos más recientes con una ventana completa. |
| Día 30 | Decisión de continuar, modificar o archivar la serie. Si faltan episodios comparables, detalla qué datos necesitas antes de decidir. |

### Instrucción para el agente

> Lee los datos que te entrego. Separa el análisis público de canales del análisis privado de mi serie. Indica fechas, tamaño de muestra, exclusiones y datos ausentes. Para cada episodio propio registra tema, apertura, duración, ventana de medición, visualizaciones interesadas, mediana anterior, rendimiento relativo y tiempo de producción. Compara los casos extremos con fotogramas de sus aperturas cuando tengas acceso autorizado. Distingue lo observado de tus hipótesis. Termina con un único cambio para el siguiente episodio, la métrica que evaluarás y la fecha de revisión. Deja la publicación en mis manos.

#tipo/guia #tema/video #tema/agentes #tema/marketing/redes-y-distribucion
