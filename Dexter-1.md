# Dexter-1

**Dexter-1** (Steelman Labs, 10-dic-2026, 168k views) es un **modelo open-weight de 0.8B para computer y browser use que corre en local**: en lugar de predecir texto, predice **acciones de ratón** directamente.

## Cómo funciona

- Recibe una instrucción corta ("arrastra este slider al 75%"), la imagen de pantalla, un recorte alrededor del cursor y el historial reciente del ratón; en una sola pasada devuelve la siguiente acción y si la tarea está completada
- Actúa como un ratón sobre los píxeles de pantalla, sin DOM ni árbol de accesibilidad
- Se combina con un LLM planificador (Sol 6.2, de Steelman) para planificación y recuperación de errores: el planificador controla el ratón de extremo a extremo a través de Dexter

## Benchmarks anunciados

Cifras del anuncio, sin verificación independiente:

- **ComponentBench**: 98,9% de acierto con 9,1 s de media por tarea (SOTA en interacciones UI y tareas de navegador, según Steelman)
- **HardBench**: 92,1% a 120 s por tarea, al nivel de Claude Fable 5.2 pero más de 3× más rápido y más barato que sistemas de precisión comparable

## Recursos

- Anuncio y demos en vídeo: [@SteelmanLabs en X](https://x.com/SteelmanLabs/status/2131104407936815426)
- Están entrenando un modelo más capaz; acceso anticipado por DM a Steelman Labs

## Relacionado

- SDK para browser agents: [[Stagehand]]
- Agente navegador open source: [[Browser Use]]


#tipo/modelo #tema/agentes/navegacion-y-control #tema/modelos/ejecucion-local
