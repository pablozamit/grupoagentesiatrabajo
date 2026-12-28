# Soma (.soma)

**Soma** ([github.com/xirtus/soma](https://github.com/xirtus/soma), creado el 5-dic-2026) es un formato de paquete (`.soma`), un verificador y un kit local en Rust para **adaptar modelos de pesos abiertos ya existentes** sin mutar los pesos base. El núcleo es Rust puro y no depende de un runtime de Python. El 28-dic-2026 el repositorio tenía unas 220 estrellas y 29 forks.

Se apoya en un servidor de modelo que ya sepas ejecutar: [[llama.cpp]], [[Ollama]], vLLM, `mlx_lm`, zebra o cualquier servidor compatible con la API de OpenAI. Todo el flujo de adaptación puede correr **completamente offline**.

## Qué es y qué no es

Soma no encoge un modelo base. Sigues necesitando un modelo local con sus pesos. Lo que aporta es otra capa: empaquetar **varios comportamientos o skills modulares** encima de un mismo modelo pequeño, de forma ligera, comprobable, reversible y offline.

Eso encaja en apps, juegos y agentes locales que quieren cambiar de capacidad sin reentrenar ni sobrescribir el checkpoint. El modelo base se comparte; cada paquete `.soma` apunta a él.

El [post de lanzamiento](https://x.com/andreasxirtus/status/2137228875688014142) presenta `.Soma` como «Intraintelligence» y afirma que va a trastocar la civilización. En la práctica, a 28-dic-2026, es un kit temprano de empaquetado y adaptación segura de modelos locales: algo parecido a Git o Docker para modelos de pesos abiertos que corren en tu máquina.

## Arquitectura de un paquete `.soma`

Un paquete separa el despliegue en piezas direccionadas por contenido:

- **Modelo base inmutable.** Los pesos quedan en solo lectura, fuera del paquete, y se referencian por un hash de árbol BLAKE3. Varios paquetes pueden compartir la misma copia en disco.
- **Adaptadores modulares sin fusionar (`.craft` / `.lobe`).** Directorios pequeños de `safetensors` + JSON, sin código ejecutable, fijados criptográficamente al hash exacto de un único modelo base.
- **Tablas de consulta exactas (`.handbook`).** Archivos de datos verificados con BLAKE3 para especificaciones, esquemas y hechos exactos, en lugar de meterlos en los pesos neuronales.
- **Épocas filtradas por verificador y rollback atómico.** El historial es de solo anexado (`epochs/epoch_NNNN.toml`) detrás de un único `manifest.toml` mutable. Un adaptador nuevo solo se activa después de pasar verificadores externos deterministas (por ejemplo un compilador y una suite de tests). `soma rollback` vuelve de forma atómica a cualquier época anterior.

## Uso práctico

1. Tienes un modelo de pesos abiertos corriendo en local (Ollama, llama.cpp, vLLM u otro servidor compatible).
2. Creas o cargas un paquete `.soma` que apunta a ese modelo por su hash.
3. Añades adaptadores `.craft` / `.lobe` para comportamientos concretos y, si hace falta, handbooks con hechos o esquemas que no conviene memorizar en los pesos.
4. Un candidato solo entra en una época nueva si el verificador externo lo acepta. Si el cambio empeora el sistema, `soma rollback` restaura la época anterior sin reescribir el modelo base.

Para ejecutar el modelo en sí, sigue haciendo falta el runtime local: ver [[Ollama]], [[LM Studio]] y [[llama.cpp]]. Para especializar pesos de la forma clásica, ver [[Fine-tuning]]. Soma adapta el modelo dejando el checkpoint base intacto.

## Recursos

- Repositorio: [github.com/xirtus/soma](https://github.com/xirtus/soma)
- Difusión en X: [post de lanzamiento](https://x.com/andreasxirtus/status/2137228875688014142)

## Relacionado

- Ejecutar el modelo base: [[Ollama]], [[LM Studio]], [[llama.cpp]]
- Flujo de modelos locales: [[Ecosistema de modelos]], [[Estrategia 90-10 Local]], [[Laboratorio de IA local (2 GPU)]]
- Especializar un modelo: [[Fine-tuning]], [[Mubit]]

#tipo/herramienta #tema/modelos/ejecucion-local #tema/modelos/entrenamiento #tema/agentes/fiabilidad
