#tipo/herramienta #tema/videojuegos #tema/programacion/desarrollo-con-ia

# Estudio de juegos con IA: 20 repos open source

Recopilación de 20 repositorios gratuitos y open source que se le dan a un agente (Claude Code, Codex, Antigravity) para hacer juegos con calidad de estudio. Un modelo ya saca un demo jugable rápido; lo que separa un demo de un producto es el flujo de desarrollo, el control del motor, el arte y la música, y las pruebas automáticas de juego. Con estos 20 se monta un estudio de IA completo sin pagar. Complementa a [[40 Mejores Herramientas para Vibe Coding de Juegos]].

*Fuente: [@double_burger_2](https://x.com/double_burger_2/status/2128762823241277481), 4-dic-2026. Las estrellas son las del hilo.*

## Skills y mesas de trabajo para desarrollar juegos

- **[Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)** (41,8k ⭐): 49 agentes con roles de estudio y 75 skills de flujo. Va de la idea y la propuesta de una página al prototipo funcionando en segundo plano, con capturas para validarlo.
- **[Awesome GameDev Agent Skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** (13k ⭐): 79 skills para 12 motores (Godot, Unity, Unreal, Three.js, Phaser…), se activan según la tarea y están probadas en motores reales.
- **[Godogen](https://github.com/htdt/godogen)** (7,5k ⭐): pack de skills para Claude Code, Codex y Antigravity. Elección de motor, modelado 3D y voces/sonidos locales gratis, y capturas y grabaciones de pantalla para validar.
- **[OhMyGame](https://github.com/WhiteTowerAI/ohmygame)** (4,9k ⭐): app de escritorio de estudio unipersonal. Documentos de diseño, lienzos de imagen/3D/audio, código, prueba automática y publicación web multijugador con un clic. Se conecta a tu propio agente.
- **[Three.js Game Skills](https://github.com/majidmanzarpour/threejs-game-skills)** (3,3k ⭐): 10 skills para juegos 3D en web, con kit de efectos de armas y magia y scripts de prueba automática.
- **[DSH Game Studio](https://github.com/ZSeven-W/dsh-game-studio)** (1,1k ⭐): de @FiniYang. Plantillas 2D/3D, cambio de arte con IA, prueba automática y exportación a web o a minijuego de WeChat (máx. 4 MB).

## MCP para motores y software 3D

- **[MCP for Blender](https://github.com/ahujasid/mcp-for-blender)** (36,9k ⭐): el agente controla Blender (escenas, materiales, luces, exportar assets). Antes se llamaba blender-mcp. Ver [[Blender MCP]].
- **[Unity MCP](https://github.com/CoplayDev/unity-mcp)** (16,4k ⭐): 50 herramientas para montar escenas, editar scripts C#, lanzar tests y empaquetar desde el editor de Unity.
- **[Godot AI](https://github.com/hi-godot/godot-ai)** (3,9k ⭐): MCP en vivo con el editor de Godot 4.7+, 46 herramientas y más de 120 operaciones. Se configura con un clic para Claude Code, Codex y Antigravity.
- **[Unreal Engine Skills](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)** (2,1k ⭐): plugin oficial de Epic para Claude Code. Más de 30 grupos de herramientas por MCP: blueprints, materiales, partículas y tests.

## Motores, física y frameworks

- **[Godot](https://github.com/godotengine/godot)** (121,4k ⭐): motor 2D/3D libre. Escenas y scripts son texto plano, así que la IA lee el proyecto, edita y depura mejor que con binarios cerrados. Ver [[Godot]].
- **[Three.js](https://github.com/mrdoob/three.js)** (120,1k ⭐): el motor principal de 3D en web; la IA tiene mucho material de entrenamiento y saca prototipos jugables rápido.
- **[Phaser](https://github.com/phaserjs/phaser)** (40,9k ⭐): framework HTML5 2D con físicas, animación y controles de serie. La IA acierta mucho con juegos 2D web.
- **[Rapier](https://github.com/dimforge/rapier)** (6,2k ⭐): motor de física 2D/3D en Rust, para web, Godot y Bevy. Colisiones, gravedad y vehículos estables.

## Assets 3D, efectos y música

- **[TRELLIS.2](https://github.com/microsoft/TRELLIS.2)** (13,4k ⭐): modelo de Microsoft (MIT, 4.000 M de parámetros) que convierte una imagen en un asset 3D con luces y materiales.
- **[Blender Skills](https://github.com/arjun988/blender-skills)** (5,8k ⭐): 94 skills de arte de juegos para Blender. Con Blender MCP cubren desde la malla base y texturas hasta el rig y la exportación a los tres motores grandes.
- **[pixelfx](https://github.com/patch-gg/pixelfx)** (10,7k ⭐): 244 efectos pixel art (fuego, explosiones, magia, golpes) hechos con código, exportables como animación a cualquier motor, con skill de Claude Code para afinarlos viendo la imagen.
- **[ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5)** (15,4k ⭐): modelo de música IA local, con menos de 4 GB de VRAM (también en Mac). Bandas sonoras y loops gratis y sin límite.

## Pruebas automáticas y mods

- **[Playwright](https://github.com/microsoft/playwright)** (101,7k ⭐): el agente abre un navegador real, juega un juego web con el teclado y captura cada fotograma. Detecta pantallas negras, bloqueos y interfaz desalineada.
- **[Universal Modder](https://github.com/rehan-remade/universal-modder)** (10k ⭐): apunta el agente a un juego de PC ya instalado; detecta el motor, lee el código, escribe mods, añade arte y sonido y lo prueba dentro del juego.
