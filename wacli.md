# wacli

**[wacli](https://wacli.sh/)** permite buscar conversaciones de WhatsApp y enviar mensajes, archivos y notas de voz desde la terminal. Un agente con acceso a la terminal, como Codex, puede usarlo para localizar una petición de presupuesto y preparar una respuesta para que la revises.

## Buscar presupuestos pendientes

1. Descarga la versión para Windows, macOS o Linux desde [GitHub](https://github.com/openclaw/wacli/releases).
2. Ejecuta `wacli auth` y escanea el QR desde **Dispositivos vinculados** en WhatsApp. La primera sincronización guarda los mensajes disponibles en una base de datos local.
3. Busca la palabra «presupuesto» en la copia sincronizada con `wacli --read-only messages search "presupuesto"`. El modo de solo lectura impide que ese comando modifique datos o envíe mensajes.

Para distinguir una solicitud pendiente de otra ya atendida, conviene leer también los mensajes posteriores. Puedes pedirle al agente lo siguiente.

> Revisa los chats donde se pidió un presupuesto esta semana. Comprueba si ya respondimos y prepara un borrador por cada solicitud pendiente. Si falta contexto, marca el caso para revisión. No envíes nada.

La búsqueda solo cubre los mensajes sincronizados. Si falta parte del historial, el agente podría pasar por alto una respuesta.

## Responder con una nota de voz

El agente redacta la respuesta. Tras revisar el texto, puedes generar el audio con una herramienta de voz como ElevenLabs y escucharlo antes de enviarlo. El comando [`wacli send voice`](https://wacli.sh/send.html) envía el archivo como nota de voz. La síntesis de voz y la aprobación del envío se gestionan por separado.

## Privacidad y alternativas

wacli usa el protocolo de WhatsApp Web como cliente no oficial. La cuenta puede sufrir restricciones. Protege la sesión vinculada y la copia local de los chats. Antes de compartir mensajes con un servicio de IA, revisa qué datos necesita.

Consulta [[WhatsApp personal para agentes de IA]] para comparar wacli con WAHA y whatsapp-mcp. Para integrar la API oficial de WhatsApp Business, consulta [[Kapso]].

#tipo/herramienta #tema/agentes/integraciones
