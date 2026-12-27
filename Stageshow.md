# Stageshow

**Stageshow** (en la lista de skills de diseño aparece como *Stage-show*) es una skill de Benji Taylor para agentes de programación. Ayuda a construir **interfaces de producto simuladas** que se leen como el producto real: ilustraciones fijas, tarjetas de función, demos con cursor y rejillas bento, en React y CSS.

La idea central de la skill: se lee como un producto real, simplificado a lo que el espectador necesita, encuadrado con intención, y cada movimiento tiene una causa.

## Qué incluye

- `SKILL.md`: la idea, cinco formas en que falla una UI simulada (demasiado, wireframe, encajonada, plana, sosa), un flujo de siete pasos y el kit.
- `references/`: criterio de composición, movimiento, encuadre, rejillas, looks, productos reales y verificación.
- `examples/`: ejemplos de referencia, incluidos estudios de productos conocidos.
- `kit/`: piezas React portátiles (escenario, ventanas, teléfonos, cursor). El kit sostiene la geometría y el movimiento; el aspecto se adapta al producto.
- `scripts/`: `film.mjs` filma la demo y arma una hoja de contactos; `jumps.mjs` detecta saltos de un fotograma; `layout.mjs` comprueba que texto y controles caben.

Las demos son ilustraciones autoradas: `a.click()` dibuja el cursor pulsando y `a.set()` cambia la escena. No automatizan controles reales de la aplicación.

## Cómo se usa

```bash
npx skills add benjitaylor/skills --skill stageshow
```

Después conviene pedir algo pequeño: una interacción, un producto, un tamaño. El agente lee la skill, parte del ejemplo más cercano, construye la demo, la filma y corrige. El resultado es un componente React normal.

El playground local (Node 20.19+) se abre desde la carpeta de la skill con `npm install` y `npm run dev`. La skill y el kit se publican con [licencia MIT](https://github.com/benjitaylor/skills/blob/main/stageshow/LICENSE).

## Fuente

- [Página de Stageshow](https://benji.org/stageshow)
- [Repositorio](https://github.com/benjitaylor/skills)
- [Lista de skills de diseño en X](https://x.com/i/status/2135034097663954949)

## Relacionado

- Referencias antes de diseñar: [[find-references]], [[Extract Taste]], [[Design Hub]]
- Motion de interfaz: [[Transitions-dev]], [[ui-wireframe-reveal]]
- Skills de diseño: [[UI Skills]], [[Taste-Skill]]

#tipo/skill #tema/diseno/interfaces #tema/agentes
