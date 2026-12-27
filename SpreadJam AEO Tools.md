# SpreadJam AEO Tools

[Jam](https://www.spreadjam.com/tools) (SpreadJam) publica cinco herramientas web gratuitas y sin registro para mirar la visibilidad de una marca en respuestas de IA y revisar `llms.txt`. El índice se consultó el 27-dic-2026. El producto de pago de Jam hace seguimiento semanal y más motores; estas cinco herramientas son la versión puntual y gratuita.

## Las cinco herramientas

1. **[AI visibility checker](https://www.spreadjam.com/tools/ai-visibility-checker)** — Lee la portada y algunas páginas clave, escribe cinco preguntas de comprador y las lanza en ChatGPT y Perplexity, en inglés de EE. UU. y con búsqueda web. Muestra si te nombran, a quién nombran en tu lugar y las fuentes citadas. El Visibility Score es la parte de respuestas que te nombran, entre las que recomiendan al menos un producto o empresa. Cada visitante puede hacer cinco comprobaciones nuevas al día. Un sitio revisado en los últimos 7 días muestra el resultado guardado.
2. **[AI competitor finder](https://www.spreadjam.com/tools/ai-competitor-finder)** — Con las mismas cinco preguntas y los mismos dos motores, lista las marcas que la IA recomienda, su parte de respuestas, las respuestas en las que te ganan y los sitios citados al nombrarlas. Marca como nuevas las marcas que tu propia web no señala. También admite cinco búsquedas nuevas al día por visitante.
3. **[AI crawler checker](https://www.spreadjam.com/tools/ai-crawler-checker)** — Revisa 13 rastreadores o reglas de IA: OAI-SearchBot, ChatGPT-User, GPTBot, Claude-SearchBot, Claude-User, ClaudeBot, PerplexityBot, Perplexity-User, Google-Extended, Applebot-Extended, Meta-ExternalAgent, CCBot y Bytespider. Lee `robots.txt` y pide la página con el user agent de cada uno, para detectar un bloqueo de firewall aunque `robots.txt` permita el acceso. Google-Extended y Applebot-Extended son reglas de `robots.txt`, no rastreadores: la herramienta las lee y no hace fetch como ellas.
4. **[llms.txt validator](https://www.spreadjam.com/tools/llms-txt-validator)** — Comprueba `/llms.txt` contra la especificación llmstxt.org v2.1: HTTP 200, texto, UTF-8, H1 inicial, resumen en blockquote, secciones H2 con enlaces y apertura de hasta 20 enlaces. También se puede pegar el archivo o indicar una ruta distinta de la raíz. Informa si existe `llms-full.txt`, que no forma parte de la especificación.
5. **[llms.txt generator](https://www.spreadjam.com/tools/llms-txt-generator)** — Lee la portada, el sitemap y hasta 20 páginas, y escribe un `llms.txt` editable y descargable. Según la propia herramienta, no usa un modelo: cada línea sale de los títulos y descripciones que las páginas ya publican. El archivo debe quedar en la raíz del sitio, junto a `robots.txt`.

La misma página lista un sexto recurso, **OpenAEO**: una skill MIT de auditoría AEO para Claude Code y otros agentes, sin claves ni panel. Esta ficha cubre las cinco herramientas web del anuncio; OpenAEO no tiene nota propia aquí.

## Límites

- Las comprobaciones de visibilidad y competidores son una foto de cinco preguntas en ChatGPT y Perplexity. La propia herramienta dice que no son una medida estable: las respuestas cambian entre ejecuciones. Gemini, AI Overviews, AI Mode, Copilot y Claude quedan en los planes de pago de Jam.
- El crawler checker pide las páginas desde el servidor de Jam, no desde las IP publicadas por cada empresa. Un firewall que valide por dirección puede aceptar al rastreador real y rechazar esta prueba. Un rechazo es una señal fuerte, no una prueba.
- Sobre `llms.txt`, la documentación de estas herramientas dice que ningún motor grande de respuestas (ChatGPT, Gemini, Perplexity o AI Overviews) ha confirmado que lo lea al elegir qué citar. Sirve a agentes y herramientas de documentación que sí lo siguen. Publicarlo es barato; no sustituye páginas que respondan la pregunta ni menciones en fuentes que la IA ya usa.
- El generador depende de títulos y descripciones en el HTML. Si la web solo los pinta con JavaScript, nombra páginas por la URL y hay que editar el archivo a mano.

Estas herramientas complementan el checklist de [[GEO]] y la mención opcional de `llms.txt` en [[Checklist SEO y AI SEO (Otto F. González)]]. Para datos propios de Google, ver [[MCP de Google Search Console]].

## Recursos

- Índice: [spreadjam.com/tools](https://www.spreadjam.com/tools)
- Validador: [llms.txt validator](https://www.spreadjam.com/tools/llms-txt-validator)
- Generador: [llms.txt generator](https://www.spreadjam.com/tools/llms-txt-generator)
- Difusión en X: [post de referencia](https://x.com/i/status/2136495812691558532)

## Relacionado

- Estrategia GEO/AEO: [[GEO]], [[Best AEO Skill]], [[Menciones en listicles y reviews (GEO)]]
- Otras lecturas de visibilidad en IA: [[SEOTrends]], [[Ryze AI]]
- Checklist con `llms.txt`: [[Checklist SEO y AI SEO (Otto F. González)]]
- Datos de Search Console: [[MCP de Google Search Console]]

#tipo/herramienta #tema/marketing/seo #tema/programacion/web
