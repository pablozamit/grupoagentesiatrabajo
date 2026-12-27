# React Three Fiber

[React Three Fiber](https://r3f.docs.pmnd.rs/getting-started/introduction) es un renderizador de React para [[Three.js]]. La escena se describe con componentes reutilizables: un `<mesh>` en JSX equivale a `new THREE.Mesh()`. Los componentes reaccionan al estado de React, reciben eventos de puntero y pueden entrar en el bucle de fotogramas. El paquete se publica con licencia MIT.

No sustituye a Three.js: expresa su API. Si Three.js añade o cambia una clase, el elemento JSX correspondiente queda disponible sin esperar a una versión nueva de Fiber. La documentación indica que no hay un coste extra de rendimiento frente a Three.js; los componentes se actualizan fuera del ciclo de React.

## Versiones e instalación

Fiber es un renderizador de React y debe emparejarse con la versión mayor de React, igual que `react-dom`. `@react-three/fiber@8` va con React 18; `@react-three/fiber@9` va con React 19. La versión 10 está en alpha: añade WebGPU y un planificador nuevo del bucle de fotogramas.

```bash
npm install three @react-three/fiber
```

`<Canvas>` crea la escena, la cámara y el bucle de render, y se adapta al tamaño del contenedor padre. Los argumentos del constructor de Three.js se pasan en la prop `args`, siempre como array. Si `args` cambia, el objeto se reconstruye.

Hay guías para Vite, Next.js, uso sin herramientas de build y React Native. En Next.js 13.1 o posterior suele hacer falta `transpilePackages: ['three']`. En React Native se importa desde `@react-three/fiber/native`.

## Ecosistema

- `@react-three/drei`: cámaras, controles, cargadores GLTF, texto, entorno y ayudas de escena.
- [[react-postprocessing]]: bloom, profundidad de campo y otros efectos declarados como componentes.
- `@react-three/rapier` y `@react-three/cannon`: física 3D.
- `@react-three/gltfjsx`: convierte un GLTF en un componente JSX.

Un agente que ya escribe React puede montar una escena 3D con el mismo modelo de componentes que el resto de la interfaz. Conviene conocer Three.js (escena, cámara, malla, material) antes de pedir una escena compleja.

## Fuente

- [Introducción](https://r3f.docs.pmnd.rs/getting-started/introduction)
- [Instalación](https://r3f.docs.pmnd.rs/getting-started/installation)
- [Repositorio](https://github.com/pmndrs/react-three-fiber)
- [Drei](https://drei.docs.pmnd.rs/getting-started/introduction)

## Relacionado

- Librería base: [[Three.js]]
- Posproducción en React: [[react-postprocessing]]
- Editor de edificios que usa Fiber: [[Pascal]]
- Flujo 3D en el navegador: [[Stack 3D en web]]
- Alternativa con editor y MCP: [[PlayCanvas]]

#tipo/herramienta #tema/imagen-3d #tema/programacion/web
