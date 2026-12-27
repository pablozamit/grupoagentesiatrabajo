# PlayCanvas

[PlayCanvas](https://playcanvas.com/) es una plataforma de gráficos 3D para la web: un motor open source (WebGL2 y WebGPU) y un editor visual que corre en el navegador. Sirve para juegos, configuradores de producto, visualización arquitectónica y experiencias WebXR. El motor, el editor y el resto de la plataforma se publican con licencia MIT.

El editor permite montar escenas, importar modelos (FBX, OBJ, glTF, GLB), ajustar materiales, animar y publicar con un clic. Varias personas pueden editar el mismo proyecto a la vez. El 21-oct-2026, la versión 2.35 del editor añadió un tablero de proyectos y la gestión de proyectos por MCP, para que un agente de IA pueda listar, crear y abrir proyectos de la cuenta conectada.

## Cómo conectarlo a un agente

El [servidor MCP del editor](https://developer.playcanvas.com/user-manual/editor/mcp-server/) enlaza un asistente con una sesión abierta del editor. El cliente MCP arranca el servidor en local; el editor se conecta a él. Casi todas las herramientas actúan sobre el proyecto abierto. Hace falta Node.js 22.18 o posterior.

```bash
claude mcp add playcanvas -- npx -y @playcanvas/editor-mcp-server
```

```bash
codex mcp add playcanvas -- npx -y @playcanvas/editor-mcp-server
```

Después: abrir un proyecto en [playcanvas.com/editor](https://playcanvas.com/editor), pulsar el botón MCP de la barra inferior, comprobar el puerto `52000` y conectar. Solo un editor puede estar conectado a la vez. En Chrome hay que permitir el acceso a aplicaciones en el dispositivo; si se bloquea, la conexión falla en silencio.

Las operaciones MCP cambian el proyecto directamente. Conviene crear un punto de control antes de una tarea grande, pedir un resultado observable (captura del visor, escena en ejecución, errores de consola) y revisar el resultado antes de aceptarlo. El servidor puede borrar entidades, assets o ramas: no hay que autorizar un reinicio duro salvo que esa sea la intención.

Si el agente solo debe editar scripts en disco y revisar el diff antes de subirlos, la extensión de VS Code es el flujo adecuado. MCP sirve cuando hace falta acceso directo a la escena, los assets, el visor o la aplicación en marcha.

Para un proyecto de código, sin el editor:

```bash
npm create playcanvas@latest
```

El asistente ofrece plantillas de motor, React o Web Components.

## Fuente

- [Sitio](https://playcanvas.com/)
- [Editor](https://playcanvas.com/products/editor)
- [Manual del editor](https://developer.playcanvas.com/user-manual/editor/)
- [Servidor MCP](https://developer.playcanvas.com/user-manual/editor/mcp-server/)
- [Repositorio del editor](https://github.com/playcanvas/editor)
- [Repositorio del servidor MCP](https://github.com/playcanvas/editor-mcp-server)

## Relacionado

- Motor 3D más extendido en la web: [[Three.js]]
- Escenas 3D en React: [[React Three Fiber]]
- Limpieza de Gaussian splats: [[SuperSplat]]
- Flujo 3D en el navegador: [[Stack 3D en web]]
- Editor 3D de edificios en el navegador: [[Pascal]]

#tipo/herramienta #tema/imagen-3d/modelado-3d #tema/agentes/integraciones
