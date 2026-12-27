# MCP de Google Search Console

En `https://searchconsole.googleapis.com/mcp` hay un servidor MCP en el dominio de Google que deja a un agente leer datos de rendimiento de Search Console. El 27-dic-2026 el endpoint respondía al handshake MCP. **No es una interfaz soportada**: no figura en la [lista oficial de servidores MCP de Google](https://docs.cloud.google.com/mcp/supported-products) (actualizada el 17-dic-2026) y el 24-dic-2026 Search Relations confirmó que se retirará. Para un flujo permanente, usar la [API de Search Console](https://developers.google.com/webmaster-tools).

## Estado comprobado

Comprobación del 27-dic-2026, sin iniciar sesión:

- `POST` a `/mcp` con `initialize` devolvió HTTP 200, protocolo `2025-06-18` y la descripción «Google Search Console API MCP service for managing and discovering verified properties».
- `tools/list` devolvió dos herramientas, ambas marcadas como solo lectura: `sites_list` y `query`.
- `GET` a `/mcp` devolvió HTTP 405.
- Llamar a `sites_list` sin credenciales devolvió HTTP 401. Los metadatos OAuth del recurso apuntan a `https://accounts.google.com/` y a los ámbitos `webmasters` y `webmasters.readonly`.

El 24-dic-2026 se indicó que el servidor «no es un MCP oficial todavía» y que se retirará; no se dio fecha ni se prometió un lanzamiento oficial posterior. Ese mismo día el endpoint seguía respondiendo, y el 27-dic-2026 también. Puede dejar de responder en cualquier momento.

## Qué puede hacer un agente

- **`sites_list`**: lista las propiedades de Search Console a las que la cuenta autenticada tiene acceso, con su nivel de permiso. El `siteUrl` debe coincidir exactamente con la propiedad, por ejemplo `sc-domain:ejemplo.com`.
- **`query`**: consulta `searchanalytics.query`. Devuelve clics, impresiones, CTR y posición media, y permite agrupar o filtrar por fecha, consulta, página, país, dispositivo, apariencia en búsqueda y clasificación de marca. Las fechas van en `YYYY-MM-DD`, en hora del Pacífico. `rowLimit` admite de 1 a 25 000 filas.

El parámetro `scope` de `query` admite `OVERALL` (rendimiento total) y `GENERATIVE_AI` (solo funciones de IA generativa). Eso permite pedir clics, impresiones y CTR de AI Overviews y AI Mode, alineado con lo que Google documentó el 9-dic-2026 para la API: el ámbito `generativeAi` cubre esas funciones en Search y Discover. En esa documentación oficial, los datos de IA generativa:

- existen para búsqueda web de texto, web multimodal y Discover;
- tienen historial desde el 18-may-2026;
- no incluyen posición media ni desglose por consulta;
- se agrupan por página, país, dispositivo o fecha.

Un post de difusión habla de «hasta 7 meses» de datos de AI Overviews y AI Mode. La referencia documentada es el historial desde el 18-may-2026.

## Qué no cubre

El servidor no expone inspección de URLs, sitemaps ni estado de indexación. Esas operaciones siguen en la API documentada; ver [[Indexación y rastreo de URLs en Google Search Console]].

Los datos de Search Console miden la propiedad propia en Google. No miden citas en ChatGPT, Claude o Perplexity. Tampoco sustituyen el informe de [[GEO]] ni las guías de consultas: [[Encontrar oportunidades de contenido con consultas de Search Console]] sigue siendo un filtro de la interfaz, no una función de este MCP.

Otras herramientas de la enciclopedia ya leen Search Console por su cuenta, por ejemplo [[OpenSEO]] y [[NotFair Plugin]]. Este endpoint es el servidor MCP en el dominio de Google.

## Límites de uso

- Hace falta OAuth de la cuenta que tiene la propiedad verificada. Sin token no hay datos.
- Search Analytics tiene retraso de procesamiento; no sirve para datos al minuto.
- Al ser una interfaz no soportada, no conviene montar informes de clientes, alertas ni tareas recurrentes sobre ella.
- Un flujo de AEO que cruce estos datos con Analytics, priorice páginas y abra cambios en el código es una propuesta de trabajo publicada en el post de difusión. El servidor solo lista propiedades y consulta rendimiento.

## Recursos

- Endpoint: [https://searchconsole.googleapis.com/mcp](https://searchconsole.googleapis.com/mcp)
- API documentada: [Search Console API](https://developers.google.com/webmaster-tools)
- Datos de IA generativa en la API (9-dic-2026): [anuncio oficial](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms)
- Informes de IA en Search Console (1-dic-2026): [anuncio oficial](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)
- Lista de MCP soportados: [Google Cloud MCP](https://docs.cloud.google.com/mcp/supported-products)
- Confirmación de retirada: [Search Engine Roundtable, 24-dic-2026](https://www.seroundtable.com/google-search-console-mcp-going-away-42854.html)
- Difusión en X: [post de referencia](https://x.com/i/status/2136246737492648306)

## Relacionado

- Informes de IA en Search Console: [[GEO]]
- Consultas e indexación: [[Encontrar oportunidades de contenido con consultas de Search Console]], [[Indexación y rastreo de URLs en Google Search Console]]
- Otras lecturas de Search Console: [[OpenSEO]], [[NotFair Plugin]]
- Auditoría y AEO: [[Auditoría SEO]], [[Best AEO Skill]], [[Estudio de AI Overviews (SE Ranking)]], [[SpreadJam AEO Tools]]

#tipo/herramienta #tema/agentes/integraciones #tema/marketing/seo
