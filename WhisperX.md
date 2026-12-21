# WhisperX

[WhisperX](https://github.com/m-bain/whisperX) es una herramienta open source (BSD-2-Clause) de reconocimiento de voz rápido (hasta 70x tiempo real con large-v2, sobre backend faster-whisper) que añade timestamps precisos a nivel de palabra mediante alineación forzada con wav2vec2, preprocesado VAD y diarización de hablantes con pyannote. Es la pieza para subtítulos sincronizados al milisegundo en un pipeline de vídeo con agentes: no es Whisper de OpenAI ni faster-whisper, sino una capa sobre ellos.

En [[Mapas animados para Shorts]], comprueba que cada cifra de la narración coincide con la etiqueta que aparece en ese instante. Si el guion cambia después de la grabación, alinea de nuevo la toma corregida antes de exportar. Para evaluar el episodio, consulta [[Formatos de Shorts con agentes]].

#tipo/herramienta #tema/audio/transcripcion
