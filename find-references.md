# find-references

**find-references** es una skill de [Ibelick](https://x.com/Ibelick) para agentes de IA. Recibe una referencia (imagen, web, cita, canción, objeto, logo, lugar o idea), identifica qué la hace especial y busca ese mismo rasgo en otros campos. Cada hallazgo enlaza a su fuente y se coloca en un lienzo.

Forma parte del mismo repositorio que [[Extract Taste]]: [ibelick/skills](https://github.com/ibelick/skills), licencia MIT. El anuncio de Ibelick (21-dic-2026) describe el uso así: das una imagen, una pieza de interfaz o cualquier cosa visual, y la skill busca referencias en la web, con conexiones entre campos distintos.

## Qué genera

- Una carpeta `references/<slug>/` con `board.json` (referencia, hilos e ítems) e `index.html` (el lienzo). `preview.png` es la captura del tablero.
- Unos quince a veinte hallazgos agrupados por lo que comparten. `"leap": true` marca uno de otro campo.
- Las imágenes permanecen en su origen; solo se guardan capturas de sitios web. La skill indica no publicar el tablero salvo que el usuario lo decida.

## Cómo se usa

```bash
npx skills add ibelick/skills --skill find-references
```

Necesita Node 18+ y Chrome, Chromium, Edge o Brave. No pide cuentas ni claves. El flujo interno es: entender la referencia en tres a seis frases concretas, buscar en la web abierta, elegir a ojo y construir el tablero. Si pides solo webs, parecidos cercanos o cinco imágenes, hace eso.

Sirve como paso previo a [[Extract Taste]]: primero reúnes referencias con fuente; después extraes el lenguaje visual de una de ellas.

## Fuente

- [Skill en GitHub](https://github.com/ibelick/skills/blob/main/skills/find-references/SKILL.md)
- [Ficha en UI Skills](https://www.ui-skills.com/skills/ibelick/find-references)
- [Lista de skills de diseño en X](https://x.com/i/status/2135034097663954949), donde aparece junto a [[Extract Taste]], [[Stageshow]] y [[Design Hub]]

## Relacionado

- Extraer el gusto de una referencia: [[Extract Taste]]
- Otras skills del mismo autor: [[UI Skills]]
- Inspiración curada: [[Recent Design]], [[Design Hub]]

#tipo/skill #tema/diseno/inspiracion #tema/agentes
