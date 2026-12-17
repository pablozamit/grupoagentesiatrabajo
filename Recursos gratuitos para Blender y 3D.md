# Recursos gratuitos para Blender y 3D

Catálogo de recursos para crear escenas, renders y videojuegos 3D:

| Recurso | Uso |
|---|---|
| [Poly Haven](https://polyhaven.com/) | HDRI, texturas y modelos 3D gratuitos; no requiere registro. |
| [AmbientCG](https://ambientcg.com/) | Materiales y texturas realistas. |
| [Texturelabs](https://texturelabs.org/) | Texturas para composición y renders. |
| [BlenderKit](https://www.blenderkit.com/) | Biblioteca de modelos y materiales accesible desde Blender. |
| [Mixamo](https://www.mixamo.com/) | Auto-rig y animaciones para personajes. |
| [Quaternius](https://quaternius.com/) | Modelos low-poly, especialmente útiles para prototipos y juegos. |
| [Kenney](https://kenney.nl/) | Packs de recursos 2D y 3D para videojuegos. |
| [OpenGameArt](https://opengameart.org/) | Recursos compartidos para crear juegos; revisar la licencia de cada asset. |

Antes de usar un recurso en un proyecto publicado o comercial, comprobar su licencia y las condiciones vigentes en su página.

## Physika: simulación física

Physika es un motor gratuito y de código abierto para simular cuerpos rígidos, fracturas y deformación. Usa Jolt como motor base y calcula cómo se transmiten las cargas entre las piezas, teniendo en cuenta las fuerzas de contacto y la fricción. Puede simular cómo se desmorona el hormigón, cómo se astilla la madera o cómo se deforma una pared al recibir un impacto.

En Blender, el complemento permite precalcular la simulación en lugar de usar el motor nativo (Bullet). Los agentes también pueden escribir escenas en Python sin Blender y exportar la animación a USD para importarla en Houdini, Unreal, Maya, NVIDIA Omniverse o Blender. Sirve para precalcular escenas en videojuegos y generar datos sintéticos para modelos de visión.

En una prueba del desarrollador con 145.000 fichas de dominó, el precálculo tardó 2 min 14 s con Physika y 49 min con Bullet en el mismo equipo. En la demostración de una escena con 2.376 productos, Physika tardó 11 s frente a 65 s en Blender.

Ver también: [[Blender MCP]] [[#juegos]]


#tipo/coleccion #tema/imagen-3d #tema/videojuegos
