# Stack 3D en web

Cuatro notas de la enciclopedia forman el **stack típico para crear experiencias 3D en el navegador**. Esta nota explica el flujo y cómo encaja cada pieza.

## El flujo en 4 pasos

### 1. Renderizar la escena → [[Three.js]]

[[Three.js]] es la **librería base**. Abstrae WebGL y permite crear escenas 3D en el navegador con JavaScript:

- Escenas, cámaras, luces, geometrías, materiales
- Animaciones, controles, post-procesado
- Compatible con todos los navegadores modernos
- Es el estándar de facto (la usan Three.js.org,Bruno Simon, el metaverso, etc.)

### 2. Comprimir los modelos → [[Draco]]

[[Draco]] es el **compresor de mallas 3D de Google**. Se usa en la etapa final, una vez que el modelo ya está diseñado:

- Un modelo de 10 MB puede bajar a 1-2 MB sin perder calidad visible
- Acelera la carga, sobre todo en móvil
- Hay una versión 100% JavaScript (`draco.js`) sin necesidad de WebAssembly
- Se integra directamente con [[Three.js]]

### 3. Añadir efectos → [[Plume]]

[[Plume]] es una **librería moderna de partículas GPU para Three.js**:

- Sistema de partículas puramente GPU con WebGPU + TSL
- Escala a cientos de miles de partículas sin bloquear el hilo principal
- Módulos composables: gravedad, color, eventos, drag, etc.
- Ideal para fuegos artificiales, escombros, efectos compuestos

### 4. Inspirarte y aprender → [[Whitespace Experiments]]

[[Whitespace Experiments]] es una **colección de experimentos de diseño web interactivo** con código público:

- Three.js, WebGL, shaders, animaciones, partículas
- Proyectos como Code Slice Hero, Particle Phones, Mobius Strip
- Sirve para inspirarte y copiar técnicas a tus proyectos

Una alternativa más ligera es [[BroMetal]]: escribes los shaders en **TypeScript**, se compilan a **WGSL** y usan **WebGPU**. Es ~19 KB frente a los ~600 KB de [[Three.js]], y los errores salen **al compilar**, algo ideal para trabajar con agentes de IA.

## Diagrama del flujo

```
Diseño en Blender / Maya / Cinema 4D
            │
            ▼ Exportar (GLTF, OBJ, FBX)
            │
            ▼ Comprimir con [[Draco]] ← opcional pero recomendado
            │
            ▼ Cargar con [[Three.js]] ← la base
            │
            ▼ Añadir efectos con [[Plume]] ← si necesitas partículas
            │
            ▼ Publicar en web con [[Vercel]] o cualquier hosting
            │
            ▼ Inspirarte antes con [[Whitespace Experiments]]
```

## Cuándo usar cada pieza

| Necesitas… | Usa |
|------------|-----|
| Renderizar cualquier cosa 3D en la web | [[Three.js]] |
| Declarar la escena como componentes de React | [[React Three Fiber]] |
| Cargar modelos pesados rápido | [[Draco]] o [[glTF Transform]] |
| Montar y publicar una escena en un editor del navegador | [[PlayCanvas]] |
| Fuegos artificiales, humo, chispas, partículas a alta escala | [[Plume]] |
| Ideas de qué es posible y código para copiar | [[Whitespace Experiments]] |

## Combinaciones habituales

- **Visualizador de producto** (e-commerce 3D): [[Three.js]] + [[Draco]]
- **Portfolio 3D con efectos**: [[Three.js]] + [[Plume]] + ideas de [[Whitespace Experiments]]
- **Juego web**: [[Three.js]] + [[Plume]] + servidor de juego (ver [[Tinyskies]])
- **Web inmersiva para artista**: las cuatro combinadas

## Recursos para empezar

1. Lee [[Three.js]] y sigue los ejemplos oficiales de threejs.org
2. Descarga un modelo GLTF de prueba y comprímelo con [[Draco]] o [[glTF Transform]]
3. Si quieres efectos, instala [[Plume]] sobre Three.js
4. Para inspirarte, hojea [[Whitespace Experiments]] y copia un experimento


## De fotografías a una escena navegable

No es una cadena automática intercambiable: un mapa de profundidad, una malla y una escena de Gaussian splats representan cosas distintas. Una sola imagen no muestra los lados ocultos; estimarlos no equivale a reconstruirlos fielmente. Varias vistas bien capturadas suelen ser necesarias para recorrer una escena con consistencia.

- **Profundidad**: [[Depth Anything V2]] estima profundidad monocular. No produce por sí solo una escena completa para volar alrededor.
- **Geometría y cámaras**: [[DUSt3R]] y [[VGGT]] estiman estructura y alineación a partir de vistas, con sus propias entradas y salidas. Requieren preparación y validación antes de alimentar otras herramientas.
- **Representación y navegación**: [[3D Gaussian Splatting]] permite entrenar una representación de la escena; [[Nerfstudio]] ofrece métodos, visor y trayectorias de cámara. No basta con renombrar un mapa de profundidad a splats.
- **Limpieza y web**: [[SuperSplat]] sirve para editar splats existentes; [[Spark]] los renderiza dentro de [[Three.js]].
- **Objetos aislados**: [[TripoSR]] estima un objeto desde una imagen. [[Hunyuan3D 2]] ofrece generación de forma y texturas: no es una etapa universal que texturice automáticamente cualquier escena anterior.
- **Acabado**: Blender puede servir para composición, cámara y render; [[Blender MCP]] es una vía de control con agentes, no requisito del flujo.

### Licencias y recursos

No todos estos repos son de uso comercial libre. Depth Anything V2 Small es Apache 2.0, pero sus modelos mayores son no comerciales; DUSt3R también es no comercial. VGGT distingue el checkpoint original del comercial. La implementación de referencia de Gaussian Splatting tiene licencia propia. Hunyuan3D 2.0 excluye UE, Reino Unido y Corea del Sur. Hay que revisar la variante concreta antes de un trabajo para clientes. Entrenar, generar geometría y renderizar pueden requerir GPU y memoria; que un visor funcione en navegador no traslada todo el cálculo al navegador.

## Gráficos procedurales con shaders

[[GLSL Studies]] reúne estudios de materiales, terrenos, vegetación y efectos ópticos hechos con GLSL ES 3.00 para WebGL2. Algunos son shaders de fragmento completos y otros son funciones que hay que ensamblar: no se cargan como modelos GLTF. Los independientes requieren un renderizador y sus uniformes de entrada, como `uResolution`; los controles de tiempo, cámara o iluminación dependen de cada estudio. Sirve como referencia para desarrollar efectos propios, no sustituye al motor de escena.

Para montar la escena en React, [[React Three Fiber]] expresa Three.js como componentes. Si el flujo es un editor colaborativo en el navegador, [[PlayCanvas]] cubre escena, scripts y publicación. Antes de publicar un GLB, [[glTF Transform]] inspecciona y comprime geometría y texturas.

## Modelos 3D gratuitos

[[Polyfork]] ofrece un catálogo de modelos low poly gratuitos y parametrizables, listos para three.js u otros motores, que un agente puede consultar por MCP.

#tipo/guia #tema/diseno/interfaces #tema/imagen-3d
