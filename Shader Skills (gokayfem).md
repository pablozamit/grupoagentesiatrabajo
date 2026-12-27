# Shader Skills (gokayfem)

[Shader Skills](https://github.com/gokayfem/shader-skills) enseña a agentes como [[Codex]] a crear, depurar y optimizar efectos visuales en GLSL para Shadertoy y WebGL2. La skill se llama **`shader-art-coding`**. Incluye una biblioteca de funciones, herramientas para reunir el código y sus dependencias en un archivo, un verificador y un visor HTML local. Se distribuye con licencia MIT.

## Cómo usarla en Codex

Puedes pedirle a Codex que instale la skill desde [su carpeta en GitHub](https://github.com/gokayfem/shader-skills/tree/main/skills/shader-art-coding) o usar el siguiente comando para instalarla a nivel de usuario.

```bash
npx skills add gokayfem/shader-skills --skill shader-art-coding -a codex -g
```

Elige una referencia en [[GLSL Studies]] o describe el resultado que buscas. Por ejemplo, para la portada de una web puedes pedir lo siguiente.

> Usa $shader-art-coding para crear un fondo de agua en WebGL2 a partir del ejemplo `coastal-water.glsl`. Quiero olas lentas en azul oscuro y el centro tranquilo para colocar un titular blanco. Deja controles para cambiar el color, la velocidad y la altura de las olas. Entrégame una vista previa HTML y una imagen fija para quien prefiera reducir el movimiento.

## Qué comprobar antes de publicar

Prueba la escena con el texto real encima y en un móvil. Si la animación pierde fluidez, compara el resultado al reducir la resolución interna del efecto sin cambiar la del texto.

Los scripts usan Python 3. Sin `glslangValidator`, el verificador solo hace un análisis estático. Para comprobar que el shader funciona en el dispositivo de destino, abre la vista previa en un navegador con WebGL2.

## Ejemplos relacionados

- [[Claude Fable 5.2]] muestra cómo pasar de una imagen conceptual a una escena de lluvia con un coche en movimiento.
- [[El vídeo es código]] explica cómo coordinar los planos con la música durante el montaje.
- [[Castle Editor]] usa funciones de hash y ruido de esta skill en un editor 3D de castillos en el navegador.
- [[Working History]] renderiza explicativos 3D narrados en local a partir de esta skill y de [[GLSL Studies]].

#tipo/skill #tema/programacion/web #tema/programacion/desarrollo-con-ia
