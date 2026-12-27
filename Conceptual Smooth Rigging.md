# Conceptual Smooth Rigging

[Conceptual Smooth Rigging](https://github.com/gokayfem/conceptual-smooth-rigging) es una skill de Blender para agentes de IA. El anuncio del 25-dic-2026 la presenta como *conceptual rigging*: el auto-rig clásico ignora el entorno; si el modelo puede entender la escena, el rig también debería hacerlo. Las manos agarran el borde, los pies se quedan plantados y las articulaciones conservan su forma.

La skill cubre crear una escena desde un brief, convertir una referencia en movimiento editable y reparar un rig que pierde volumen. Incluye guías de contacto con el decorado, deformación, revisión visual y un ejemplo de orco en parkour.

El repositorio no declara una licencia en GitHub (consulta del 27-dic-2026). Hay que comprobar las condiciones antes de reutilizar el material.

## Cómo se instala

Hace falta Node.js 22.20+ y Git. Para crear o modificar una escena, el agente necesita acceso a los archivos y a un ejecutable local de Blender.

```bash
npx skills add gokayfem/conceptual-smooth-rigging
```

En Codex se selecciona con `$conceptual-smooth-rigging`. El ejemplo del README pide revisar `runner.blend` cuando el muslo parece desaparecer al girar la cámara en el aterrizaje, comprobar ambas piernas en toda la carrera, mantener los pies plantados y mostrar el mismo aterrizaje desde dos ángulos.

El rig editable de demostración (`Warrior.blend`, release v0.1.0) se abre en Blender 5.2.2 sin instalar la skill. El propio repositorio documenta defectos que siguen abiertos: parte de la armadura de la cadera se dobla hacia el pliegue y algunas superficies de la axila se intersectan.

## Fuente

- [Repositorio](https://github.com/gokayfem/conceptual-smooth-rigging)
- [Skill](https://github.com/gokayfem/conceptual-smooth-rigging/blob/main/skills/conceptual-smooth-rigging/SKILL.md)
- [Anuncio en X](https://x.com/i/status/2136586477966410168)

## Relacionado

- Rigging automático con un modelo: [[UniRig]]
- Otras skills de Blender: [[Blender Skills (EL4CTEO)]], [[Blender MCP]]
- Flujo de personaje jugable: [[Personajes 3D jugables desde IA]]
- Otros trabajos de gokayfem: [[Castle Editor]], [[Working History]], [[Shader Skills (gokayfem)]]

#tipo/skill #tema/imagen-3d/animacion-3d #tema/agentes
