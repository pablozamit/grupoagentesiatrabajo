# glTF Transform

[glTF Transform](https://gltf-transform.dev/) es un SDK de JavaScript y TypeScript para leer, editar y escribir modelos 3D en glTF 2.0, en Node.js y en el navegador. A diferencia de un modelador, no está pensado para esculpir: sirve para inspeccionar, empaquetar, partir u optimizar un modelo ya existente, aplicar correcciones habituales o construir geometría de forma procedural. El proyecto se publica con licencia MIT.

El núcleo (`@gltf-transform/core`) gestiona índices y desplazamientos de bytes. Las extensiones glTF van en `@gltf-transform/extensions`. Las operaciones habituales están en `@gltf-transform/functions`. La línea de comandos (`@gltf-transform/cli`) aplica esas funciones a uno o varios archivos.

## Inspeccionar y optimizar

Hace falta Node.js en versión LTS. La CLI usa Sharp para las imágenes; si la instalación falla por Sharp, hay que seguir la guía de esa biblioteca.

```bash
npm install --global @gltf-transform/cli
```

```bash
gltf-transform inspect modelo.glb
```

`inspect` lista mallas, materiales, texturas y extensiones, y ayuda a ver si el archivo pesa por geometría, por texturas o por demasiadas llamadas de dibujo.

```bash
gltf-transform optimize entrada.glb salida.glb --compress draco --texture-compress webp
```

`optimize` encadena deduplicación, instancias GPU, paleta de materiales, aplanado, unión de mallas, soldadura de vértices, simplificación, remuestreo de animación, poda, almacenamiento disperso y compresión de texturas y geometría. Los valores por defecto no sirven para todas las escenas: se pueden desactivar pasos (`optimize -h`) o aplicar comandos sueltos (`draco`, `meshopt`, `resize`, `webp`, `uastc`, `etc1s`).

La compresión de geometría por defecto de `optimize` es Meshopt (`EXT_meshopt_compression`). El visor tiene que poder decodificarla. Si el destino solo admite [[Draco]], hay que pasar `--compress draco`. Draco y Meshopt reducen el archivo; el visor debe decodificarlos antes de mostrar el modelo. KTX2 mantiene las texturas comprimidas en la GPU y pide más configuración.

Un agente puede inspeccionar el GLB, proponer un presupuesto de tamaño, escribir la salida en una carpeta de build y volver a inspeccionar. Hay que conservar el original y comprobar el modelo en el visor de destino: una simplificación agresiva cambia la forma, y un decoder ausente deja la escena en blanco.

En [gltf.report](https://gltf.report/) se puede cargar un modelo y probar el API de scripting sin instalar nada.

## Fuente

- [Documentación](https://gltf-transform.dev/)
- [Guía de la CLI](https://gltf-transform.dev/cli)
- [Repositorio](https://github.com/donmccurdy/glTF-Transform)
- [Paquete CLI en npm](https://www.npmjs.com/package/@gltf-transform/cli)

## Relacionado

- Compresión de mallas: [[Draco]]
- Carga en el navegador: [[Three.js]], [[React Three Fiber]]
- Flujo 3D en el navegador: [[Stack 3D en web]]
- Catálogo de modelos low poly: [[Polyfork]]

#tipo/herramienta #tema/imagen-3d/modelado-3d #tema/programacion/web
