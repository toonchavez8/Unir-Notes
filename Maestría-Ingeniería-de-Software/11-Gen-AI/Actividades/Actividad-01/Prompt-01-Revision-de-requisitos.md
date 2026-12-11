# Primer prompt — Revisar la especificación del editor Markdown

Abre una conversación en modo chat y adjunta [Documento-Inicial-Editor-Markdown.md](Documento-Inicial-Editor-Markdown.md). Si el chat no admite adjuntos, pega el documento completo después del prompt. Guarda este intercambio como **I-01** para el informe.

~~~text
Estoy comenzando la actividad 1. Adjunto el documento inicial de un editor
Markdown para que revises sus requisitos. El frontend será Next.js con
App Router y TypeScript, Tailwind CSS y shadcn/ui. Para el backend propongo
Route Handlers de Next.js con runtime Node.js y SQLite con Drizzle ORM y
better-sqlite3. Mi entorno es Windows con PowerShell, Node.js 24.22.3 y
npm 11.19.1.

Trabajaremos en modo chat. Yo apruebo cada paso, proporciono los archivos,
aplico el código generado y ejecuto los comandos. No uses modo agente, no
modifiques archivos y no ejecutes comandos. Para esta interacción solo
necesito una revisión del documento.

1. Revisa RF-01 a RF-09 conservando sus IDs. Devuelve una tabla con
   requisito, prioridad, precondición, acción y resultado observable.
2. Revisa qué conserva el editor al cambiar de vista o de nota, qué cuenta
   como guardado, cuándo se registra una revisión y qué versión se descarga
   si hay un borrador distinto. Por cada ambigüedad relevante, indica qué
   comprobación quedaría indefinida.
3. Evalúa si el backend propuesto permite guardar el documento y la revisión
   juntos, reutilizar el renderizador y usar una base temporal para pruebas.
   Señala qué compatibilidad debo confirmar al preparar el entorno.
4. Distingue lo definido en el documento de tus propuestas de cambio.
   Devuelve hasta tres preguntas que requieran una decisión mía antes de
   aprobar la especificación. Si ninguna hace falta, indícalo directamente.

Termina al concluir la revisión. Deja la arquitectura detallada, los
comandos de instalación y la generación de código para otros pasos.
~~~

Contrasta la respuesta con los requisitos, guarda el extracto que justifique tus decisiones y actualiza el borrador antes de pasar a arquitectura. [Volver a la Guía 1](Guia-Actividad-01.md#2-prepara-el-chat-y-genera-la-aplicación-por-incrementos)
