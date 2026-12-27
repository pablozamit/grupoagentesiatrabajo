# Design Hub

**Design Hub** (AI Native Operators) es una biblioteca gratuita de estudios de webs y sistemas de diseño ya publicados. Cada estudio explica por qué funciona, qué movimiento conviene tomar prestado y qué evitar. Está pensada para que un agente de diseño la lea antes de construir.

En el índice para agentes consultado el 27-dic-2026 hay **409 estudios**. La portada indica actualización del 21-dic-2026. En la lista de skills de diseño en X aparece como *Design-hub* de @amirmxt.

No es una skill instalable con `npx skills add`. El hub se usa leyendo el índice o conectando un servidor MCP. El paquete de pago *Design + UX Skills* (15 skills) es un producto distinto: hace que el agente lea este hub en cada tarea de diseño. El hub sigue siendo gratuito.

## Cómo usarlo desde un agente

1. Leer el índice: [ainativeoperators.ai/design-hub/agent/index.md](https://ainativeoperators.ai/design-hub/agent/index.md)
2. Elegir de 3 a 6 estudios cuyo movimiento encaje con el brief, no solo con el sector.
3. Leer cada estudio en `https://ainativeoperators.ai/design-hub/agent/<slug>.md`
4. Mirar la captura cuando importe el detalle visual.

Hay un MCP sin clave: `https://ainativeoperators.ai/design-hub/mcp`, con las herramientas `search_studies` y `get_study`.

```bash
claude mcp add --transport http ano-design-hub https://ainativeoperators.ai/design-hub/mcp
```

```bash
codex mcp add ano-design-hub --url https://ainativeoperators.ai/design-hub/mcp
```

La regla del propio hub: tomar un movimiento de cada estudio, decir qué no se toma, reconstruirlo con los tokens y recursos del proyecto, y no copiar nombre, textos, imágenes ni logotipo de la marca.

## Fuente

- [Design Hub](https://ainativeoperators.ai/design-hub)
- [Índice para agentes](https://ainativeoperators.ai/design-hub/agent/index.md)
- [Lista de skills de diseño en X](https://x.com/i/status/2135034097663954949)

## Relacionado

- Buscar referencias con fuente: [[find-references]]
- Extraer un lenguaje visual: [[Extract Taste]]
- Galerías de inspiración: [[Recent Design]], [[21st.dev]]
- Otras skills de diseño: [[UI Skills]], [[Taste-Skill]], [[Stageshow]]

#tipo/coleccion #tema/diseno/inspiracion #tema/agentes
