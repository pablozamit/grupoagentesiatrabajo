# Mubit

**Mubit** ([mubit.ai](https://mubit.ai), beta abierta 10-dic-2026) crea **modelos de IA especializados a partir de una descripción y ejemplos**: describes lo que quieres que haga el modelo, aportas ejemplos y recibes en minutos un modelo propio que puedes evaluar, refinar y desplegar detrás de una API.

## Weight Space Programming (WSP)

- En lugar de system prompts cada vez más elaborados, Mubit **modifica directamente los pesos del modelo** para introducir conocimiento, capacidades y comportamientos
- Un kernel determinista hace cambios dirigidos en los pesos preservando las capacidades existentes
- El resultado es un **checkpoint independiente**: sin adaptadores, sin hooks en runtime y sin depender de Mubit para ejecutarlo
- Probado en modelos de lenguaje, voz, visión y series temporales; decenas de modelos open-weight, experimentos y benchmarks publicados en [huggingface.co/MubitLabs](https://huggingface.co/MubitLabs)

## Resultados anunciados

Cifras del anuncio, sin verificación independiente:

- Cohere Transcribe 2 Nano enseñado a reconocer 100 términos especializados de sector: recall de vocabulario 11,5% → 81%; WER de dominio 20,54% → 3,69%; sin deriva de timestamps medida (voces y frases held-out)
- Qwen3-8B Swarm Base (open-weight): 99,97% de adherencia estricta a JSON y −94,3% de longitud de system prompt en su benchmark multiagente
- Exploran ejecutar 1.000 agentes especialistas en una sola GPU

## Visión

Los modelos como infraestructura programable: un agente orquestador identifica las capacidades que necesita, crea modelos especialistas y organiza equipos de subagentes con el trabajo repartido; inteligencia aprovisionada bajo demanda para la tarea concreta.

## Recursos

- Web y solicitud de beta: [mubit.ai](https://mubit.ai) · Modelos publicados: [huggingface.co/MubitLabs](https://huggingface.co/MubitLabs)
- Anuncio (hilo con demos): [@MubitLabs en X](https://x.com/MubitLabs/status/2131138178610549239)

## Relacionado

- La alternativa clásica para especializar modelos: [[Fine-tuning]]
- Adaptar un modelo local sin mutar los pesos base: [[Soma]]
- Ejecutar modelos en local: [[Ollama]]


#tipo/herramienta #tema/modelos/entrenamiento #tema/modelos/ejecucion-local
