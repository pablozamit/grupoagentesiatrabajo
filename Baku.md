# Baku

[Baku](https://anoma.ly/baku/) es un Blender headless pensado para agentes: el agente escribe **Psychoscript** (la API `bpy` de Blender en JavaScript, sin Python) y un proceso de Blender sin ventana, que se mantiene en caliente entre comandos, hace el resto. Sin add-on y sin Python arbitrario: el agente trabaja en un lenguaje confinado con snapshots y rollback exacto.

## Puntos clave

- **CLI + MCP**: se maneja con la CLI `ba` o como servidor MCP (`ba mcp --session <nombre>`), con sesiones independientes por escena.
- **Instalación**: `curl -fsSL https://anoma.ly/release/baku/cli/stable/install | sh`. Linux x86_64 y macOS Apple Silicon; en Windows x64 se compila desde el código fuente.
- **Skill incluida**: tras instalar, se copia `~/.local/share/baku/current/skills/baku` a la carpeta de skills del agente.
- **Render aislado**: la edición es CPU-only; EEVEE, Workbench y Cycles GPU van en workers aislados que no bloquean el editor.
- Repo `anomalyco/baku` (~350 ⭐, creado el 8-dic-2026); licencia no estándar («Other» en GitHub).

## Relacionado

- [[Blender MCP]]: conecta agentes con Blender vía MCP, pero como add-on y ejecutando Python arbitrario; Baku va sin add-on y con lenguaje confinado.
- [[Sculta]]: otra alternativa headless, en Rust.
- [[Blender Skills (EL4CTEO)]]: flujo de producción 3D completo como skills de agente.

#tipo/herramienta #tema/agentes #tema/imagen-3d
