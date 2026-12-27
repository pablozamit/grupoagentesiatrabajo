# Buddy Android

**Buddy** ([ghorbelhamdi/buddy-android](https://github.com/ghorbelhamdi/buddy-android)) es una aplicación Android de código abierto (Apache-2.0) que deja a un agente leer la pantalla, pulsar y escribir en un móvil real. El uso habitual no pide root, ADB ni un ordenador: Buddy es una app normal con servicio de accesibilidad. El agente corre dentro de la propia app.

Sirve para que [[Claude Code]], [[Codex]], [[OpenCode]] u otros agentes operen las apps del teléfono: mensajes, ajustes, compras u otras pantallas. El proyecto es independiente; no está hecho por Anthropic, OpenAI, Google ni xAI.

## Cómo funciona

Buddy muestra un chat en burbuja flotante. El agente se ejecuta en un Linux Alpine dentro de la app (proot) y usa las herramientas del teléfono —leer pantalla, tocar, escribir, desplazar, abrir apps— a través de un servidor MCP local en `127.0.0.1`. Ese camino no usa ADB ni depuración inalámbrica y funciona sin Wi-Fi.

Requisitos publicados: Android 11 o posterior, 64 bits. La instalación oficial es el APK de [GitHub Releases](https://github.com/ghorbelhamdi/buddy-android/releases) o [F-Droid](https://f-droid.org/packages/app.buddy.assistant/). Google Play rechazó Buddy porque su política no permite apps que usen accesibilidad para ejecutar tareas.

El README lista, entre otros, Claude Code con el plan de Claude, Codex con el plan de ChatGPT, OpenCode con modelos gratuitos, Antigravity, Grok, Copilot, Pi y Hermes. No hace falta clave de API para esos planes; se pueden añadir claves de otros servicios.

## Modo en segundo plano

Hay un modo opcional para que el agente trabaje en una pantalla virtual mientras se usa el teléfono. Ese modo se empareja una vez con la depuración inalámbrica del propio móvil, sin PC. El uso diario por accesibilidad no depende de ese emparejamiento.

Las mismas herramientas del teléfono pueden usarse desde una sesión propia de Claude Code, Codex u OpenCode: en el móvil, contra `http://127.0.0.1:8765/mcp`; desde un ordenador, con el puente stdio y Tailscale. El primer uso desde otro equipo pide emparejar ese ordenador en el teléfono.

## Permisos y límites

Un servicio de accesibilidad puede ver y operar todo el dispositivo. El README indica:

- Las herramientas escuchan solo en local, con un token aleatorio por instalación.
- Buddy, no el agente, detiene acciones como enviar, publicar, pagar o borrar hasta que se aprueban.
- El riesgo principal es la inyección de instrucciones desde un mensaje o una página. El texto en pantalla se trata como contenido; la tarjeta de aprobación es el respaldo.
- Buddy no escribe contraseñas, códigos ni datos de pago: cede esos pasos a la persona.
- Sale del teléfono solo lo que el agente envía a su proveedor para responder.

El propio proyecto avisa de que funciona en el día a día pero tiene aristas, y de que se ha probado sobre todo en un OnePlus 12. No hay iPhone: iOS no deja que una app opere otras apps.

## Diferencia con otras notas

- [[Phone Use]] describe control de teléfonos en la nube, iPhone por mirroring o Android por ADB. Pegar un MCP alojado no da el móvil personal.
- [[Mobile MCP]] controla simuladores, emuladores y dispositivos reales conectados; hace falta preparar el dispositivo y, en el uso local, el entorno de desarrollo.
- [[Noqa]] es QA visual en móviles a partir de capturas.

Buddy encaja cuando el agente tiene que usar el teléfono personal, en el propio aparato, sin cable ni ordenador.

## Recursos

- [Repositorio](https://github.com/ghorbelhamdi/buddy-android)
- [Web del proyecto](https://ghorbelhamdi.github.io/buddy-android/)
- [F-Droid](https://f-droid.org/packages/app.buddy.assistant/)
- [Puente MCP stdio](https://github.com/ghorbelhamdi/buddy-android/blob/main/mcp-bridge/README.md)
- Difusión en X: [post de referencia](https://x.com/i/status/2132009253473006015)

## Relacionado

- Categoría de control de teléfonos: [[Phone Use]]
- Control local con dispositivo preparado: [[Mobile MCP]]
- QA visual en móviles: [[Noqa]]
- Agentes que Buddy puede ejecutar: [[Claude Code]], [[Codex]], [[OpenCode]]

#tipo/herramienta #tema/agentes/navegacion-y-control #tema/programacion/movil
