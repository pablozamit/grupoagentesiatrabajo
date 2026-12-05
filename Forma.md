# Forma

[Forma](https://github.com/wrong-nebula/forma) (`wrong-nebula/forma`) es un motor de modelado 3D poliédrico escrito en Rust puro, pensado para que lo use un agente de IA: un «Blender headless» reescrito como un binario de ~1,7 MB (o ~0,8 MB en WASM), con CLI, librería JS/TS (paquete npm `forma-3d`) y servidor MCP de 4 herramientas. Permite que un agente cree y exporte piezas 3D sin instalar Blender ni usar GPU.

## Puntos clave

- **Lenguaje declarativo Forma-Pipe**: encadena primitivas y operaciones (`box | bevel | shell | cut`) con selectores semánticos (`top_rim`, `outer_rim`, `sides`...), sin índices de vértices frágiles.
- **Kernel 3D en Rust**: booleanas CSG estrictas con mallas watertight, bevel, shell, loft, sweep, `text3d`, roscas helicoidales, patrones lineales/radiales y consultas espaciales (clearance, secciones 2D, género de Euler).
- **Render sin GPU**: previsualización PNG de estudio en 4 vistas y planos técnicos SVG acotados (`forma draw`).
- **Exportación**: `.glb` (glTF 2.0 con PBR), `.obj`, `.stl`, `.3mf`, `.step` facetado (sin cilindros analíticos ni NURBS) y `.blend` mediante un puente opcional con Blender. Importa `.glb`, `.obj` y `.stl`.
- **v0.4.5 (4-dic-2026)**: soporte completo de escenas (varias piezas con sus materiales en un mismo preview y exportación) e instancias de escena más eficientes, además de materiales translúcidos/emisivos. Según el autor, usa 3,5× menos tokens de salida y hasta 8,6× menos coste de API que Blender headless.
- **Hecho para agentes**: servidor MCP (`npx -y -p forma-3d forma-3d-mcp`), `SKILL.md`, `AGENTS.md`, `llms.txt` y gramática GBNF para decodificación restringida.

## A tener en cuenta

- Proyecto muy joven: creado el 2-dic-2026, con ~2.600 ⭐ en su primer día y ~7.100 ⭐ el 4-dic. API inestable y sin apenas historial; madurez por comprobar.
- Las cifras de su README (~77-89× más rápido que Blender headless, ~3,5× menos tokens, 95-100% de acierto entre 12 modelos) son benchmarks del propio autor, sin verificación independiente.
- No es CAD paramétrico: trabaja con mallas poligonales y el STEP que exporta es facetado, así que no sirve para ingeniería de precisión.
- Licencia GPLv3: condiciona integrarlo en productos comerciales cerrados.

## Posible uso

Que un agente genere modelos y renders de piezas físicas sencillas (por ejemplo pines o llaveros para Produpin) y los exporte como `.stl`/`.3mf` para impresión 3D. Pendiente de probar si la calidad del render llega a la de un render de producto.

## Relacionado

- [[Blender MCP]]: la alternativa de controlar Blender completo por MCP.
- [[Stack 3D en web]]
- [[Jolteon]]: renderizador 3D headless de la misma familia.
- [[Hullyeah]]: limpieza y preparación de mallas 3D.

#tipo/herramienta #tema/imagen-3d/modelado-3d #tema/agentes/integraciones
