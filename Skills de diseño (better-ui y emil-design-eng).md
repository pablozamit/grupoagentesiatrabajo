# Skills de diseño (better-ui y emil-design-eng)

Dos repos de **skills de diseño para agentes** (MIT, instalables con `npx skills add`) que protagonizan el caso viral del CRM en 2 días:

- **better-ui** ([jakubkrehel/skills](https://github.com/jakubkrehel/skills), 5.9k ⭐): colección que mejora interfaces por disciplinas — better-ui (radios concéntricos, alineación óptica, hit areas...), better-typography, better-colors, better-layout, better-accessibility, better-writing + `interface-review` (auditoría cruzada) y `variant` (múltiples versiones para iterar)
- **emil-design-eng** ([emilkowalski/skills](https://github.com/emilkowalski/skills), 35.9k ⭐, 250k installs): la filosofía de diseño de Emil Kowalski (ex-Vercel/Linear) — animación con criterio (curvas, duraciones, qué animar y qué no), `review-animations` (desde la v2, `improve-animations review`), `animation-vocabulary` (pedir animaciones con las palabras exactas) y `pick-ui-library`. Desde la v2 absorbe `/animate` y es la skill principal


### Gestos e interacciones de arrastre

La skill `/gestures` ayuda a diseñar interacciones táctiles y de arrastre con rebote elástico (*rubber banding*), sensibilidad a la velocidad y continuidad del movimiento al soltar el elemento. También aborda detalles de física de interacción aprendidos al crear componentes como Sonner y Vaul. Al implementarlos, hay que cuidar cómo convive el arrastre con el scroll y decidir los umbrales de acción teniendo en cuenta tanto la distancia como la velocidad, para evitar activaciones accidentales.

## Versión 2.0: menos skills, el mismo trabajo

El 1 de enero de 2027 Emil recortó la colección de 23 a 17 skills. Motivo: si dos skills podían animar el mismo desplegable, el agente tenía que adivinar cuál cargar. Nada de lo que se podía hacer ha desaparecido.

- **improve-animations** es la única skill de movimiento, con seis formas de usarla: `review`, `audit`, `find`, `remove`, `interrupt` y `performance`. Se escribe la palabra detrás del comando o se describe el problema y elige él. Absorbe review-animations, la auditoría de improve-animations, find-animation-opportunities, remove-animations, interrupt-ui y animation-performance, que ahora comparten un solo juego de reglas (antes estaban copiadas en varias skills).
- **emil-design-eng** absorbe `/animate`: ya no hay que elegir entre las dos. Es la skill principal y va al lado de improve-animations como opción por defecto.
- **find-me-a-prompt**, nueva y pequeña: busca entre los prompts que colecciona los que encajan con tu proyecto y ejecuta los que elijas.

Actualizar (la segunda línea borra las copias viejas, que si no compiten con las nuevas; añadir `-g` a las dos si se instalaron globalmente):

```bash
npx skills@latest update
npx skills@latest remove animate review-animations find-animation-opportunities remove-animations interrupt-ui animation-performance
```

Con el plugin de Claude Code: `claude plugin marketplace update emilkowalski` y `claude plugin update emil@emilkowalski`, y reiniciar.

Su criterio: seguir escribiendo «use emil's skills» en los prompts da mejores resultados, sobre todo en movimiento, pero hacer más skills de detalle de implementación ya no da tanto retorno porque los modelos mejoran. Las skills no desaparecen: hay que adaptarlas al modelo. Para 2027 apunta a skills de más alto nivel, como **ui-research** (diciembre de 2026: mira cómo resolvieron tu problema de UI los mejores productos y termina con una recomendación; también puede escribir un prompt de traspaso para otro agente). Para elegir skill está **ask-emil**, que hace de router: le describes lo que quieres construir y usa la skill o la secuencia que toque.

El resto de la colección: learn-taste (convierte cada corrección de diseño de una sesión en una regla), choreograph, gestures, pick-ui-library, break-ui, mobile-native, fix-layout-shift, write-swift, ask-sonner y animate-expo.

## El caso: CRM Next.js en 2 días

Un caso práctico documenta la construcción de un **dashboard CRM completo en Next.js en ~2 días** con Claude Fable 5.1 y estas dos skills ([demo viva](https://sales-crm-kargulstudio.vercel.app)).

## Matices honestos del propio hilo

- El **diseño se hizo a mano en Figma**, no lo generó Fable: el modelo implementó, el gusto vino de fuera
- "Dos días para un CRM es un problema de gusto UI, no de codegen": las skills resuelven la consistencia visual; lo que come el segundo día es **datos reales y auth** (OnFinality)
- Hay quien dice lograrlo con Opus 4.8 **sin skills** (Chad Moran): las skills aceleran, no hacen magia

```bash
npx skills add jakubkrehel/skills
npx skills@latest add emilkowalski/skills
```

## Recursos

- Repos: [jakubkrehel/skills](https://github.com/jakubkrehel/skills) · [emilkowalski/skills](https://github.com/emilkowalski/skills)
- Demo: [CRM en Next.js](https://sales-crm-kargulstudio.vercel.app)

## Relacionado

- Framework anti-slop: [[Taste-Skill]]
- Directorios de skills: [[UI Skills]], [[Open Design]]
- Metodología con referencias: [[Workflow de diseño con IA (Breeje Anadkat)]], [[find-references]], [[Design Hub]]
- Extraer un lenguaje visual: [[Extract Taste]]
- Demos de producto simuladas: [[Stageshow]]
- Generación 3D con frontier: [[Pietro Schirano (@skirano)]] (Fable 5 en webs cinematográficas)


#tipo/skill #tema/programacion/desarrollo-con-ia #tema/diseno/interfaces
