# Eccos

[Eccos](https://eccos.chat/) es un gateway open source (MIT) sobre la **API oficial de WhatsApp Business** (Meta Cloud API): conecta un número de WhatsApp con tus programas para enviar y recibir mensajes por HTTP, sin automatización no oficial de WhatsApp Web (sin riesgo de baneo). Repo: [github.com/santigamo/eccos](https://github.com/santigamo/eccos). Estado declarado: v0, primera ola de clientes (junio de 2026).

## Claves

- **Coexistencia**: el equipo sigue contestando desde la app de WhatsApp Business del móvil; lo escrito a mano también llega a tu programa (evento `echo`), para no mandar un recordatorio a quien ya respondió.
- **Sin cuota por mensaje**: las conversaciones las factura Meta directamente a la empresa (servicio/entrantes y utilidad dentro de ventana son gratis); el gateway no mide ni recarga.
- **Eventos normalizados**: entrantes, entregados/leídos, respuestas y ecos se reenvían a tu webhook firmados (HMAC) con reintentos.
- **Dos despliegues, un núcleo**: binario **Bun** autoalojado (SQLite) o todo en **Cloudflare Workers** (Durable Objects). Su nube (Eccos Cloud) cobra cuota fija por número: 5 €/mes el primero, +3 € los números 2-5, 19 € fijos de 6-15, con almacenamiento en la UE.

## Self-host (verificado 1-dic-2026)

El código es gratis (MIT); solo se pagan a Meta las conversaciones. Requisitos:

1. **Docker** (`docker compose up -d` con el compose del repo, datos SQLite en volumen) o **Bun 1.3** como proceso único.
2. **URL HTTPS pública y estable** para el webhook de Meta: el self-host no la incluye; hace falta un túnel permanente (cloudflared) o dominio propio (en desarrollo vale ngrok/cloudflared).
3. **App propia de Meta + WhatsApp Business Account**: token permanente de System User (`whatsapp_business_messaging` + `whatsapp_business_management`), `phone_number_id`, WABA id, App Secret y un verify token; todo en `.env`.

Limitaciones frente a su cloud: sin Embedded Signup `/connect` (el alta del número es manual en el panel de Meta), single-tenant en v1, sin consola de operador (solo Workers) y las funciones nuevas llegan primero a Workers.

## Relacionado

- [[WhatsApp personal para agentes de IA]] - Vía no oficial (riesgo de baneo) para el número personal
- [[Kapso]] - Otro relay de mensajería para agentes
- [[Cloudflare Agentic Inbox]] - Bandeja de entrada para agentes, mismo ecosistema edge


#tipo/herramienta #tema/agentes/integraciones
