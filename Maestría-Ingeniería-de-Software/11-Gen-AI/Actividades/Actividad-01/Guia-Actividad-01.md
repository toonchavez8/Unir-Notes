# Guía paso a paso para la actividad 1

La entrega tiene que mostrar que la aplicación resuelve un problema concreto y que tú dirigiste su desarrollo mediante un asistente de IA. Empieza por una necesidad pequeña que se pueda verificar en el navegador. Guarda desde la primera conversación los intercambios que explican cómo llegaste al resultado.

En la consigna, la definición vale 2 puntos, las instrucciones al asistente y el funcionamiento suman 5, y la documentación y presentación completan los 3 restantes. [Consigna y rúbrica oficiales](psuiadesoft02_act1.md) · [Plantilla del informe en Word](Plantilla-Entregable-Actividad-01.docx)

## 1. Fija un alcance que también sirva para la actividad 2

En el proyecto sugerido, Reserva de una sala de estudio, un estudiante consulta los turnos de un catálogo y reserva uno con su nombre. La aplicación genera un folio que le permite cancelar la reserva. Puedes usar Python, Flask y SQLite con vistas HTML para tener una aplicación local, una sola base y reglas sencillas de verificar. Si eliges otro proyecto o lenguaje, conserva la misma relación entre requisito, resultado y evidencia.

Antes de pedir código, guarda un documento inicial fechado con la necesidad, el usuario, el alcance, los requisitos y sus criterios de aceptación. El catálogo puede tener fechas de demostración fijas o turnos numerados. Define cómo se inicializa, qué dato identifica cada turno y qué se conserva al reiniciar. Para acotar el ejercicio, deja fuera cuentas, pagos, correos y sincronización de calendarios.

| ID | Requisito sugerido | Criterio de aceptación |
| --- | --- | --- |
| RF-01 | Consultar disponibilidad | Dado un catálogo con un turno libre y uno reservado, la pantalla distingue ambos estados y permite reservar el libre. |
| RF-02 | Crear una reserva con persistencia | Al enviar un nombre válido para un turno libre, aparece un folio. Tras detener y volver a iniciar la app con la misma base, el turno sigue reservado y conserva el folio. |
| RF-03 | Evitar reservas activas duplicadas | Si llega una segunda solicitud para un turno ocupado, la aplicación muestra el conflicto y conserva una sola reserva activa para ese turno. |
| RF-04 | Cancelar y liberar un turno | Al cancelar una reserva activa con su folio, el turno vuelve a estar disponible y se puede reservar de nuevo. Si el folio es desconocido, el estado permanece igual. |
| RF-05 | Validar datos de entrada | Si el nombre está vacío o solo contiene espacios, se muestra un mensaje y el turno permanece libre. |

Antes de continuar, comprueba que otra persona pueda leer cada requisito y decir qué debe ver y en qué condiciones. Conserva estos IDs para las pruebas. [Guía de la actividad 2](../Actividad-02/Guia-Actividad-02.md)

## 2. Pide al asistente que trabaje por entregas pequeñas

Personaliza estos prompts y conserva el texto que realmente envíes. La consigna exige que el asistente genere todo el código. Pídele también los ajustes de scripts, dependencias y configuración que se necesiten. Tu trabajo es especificar, revisar cambios, ejecutar y pedir correcciones.

> Tengo un proyecto para reservar una sala de estudio. Lee [archivo de requisitos] y revisa el estado del repositorio. Propón la estructura mínima y cómo verificarás RF-01 a RF-05. Espera mi decisión sobre [duda concreta de alcance] antes de implementar.

> Implementa RF-01 y RF-02 con [stack elegido]. Usa datos de demostración y persistencia local. Incluye el manifiesto de dependencias y los pasos de arranque. Indica los archivos que cambiaste, qué comprobaste y qué debo ejecutar en mi entorno para confirmar el resultado.

> Implementa RF-03 a RF-05. Mantén el contrato de RF-01 y RF-02. Si una reserva se rechaza, comprueba que la base conserva el estado esperado. Indica cómo reproduzco cada escenario desde un estado conocido.

En cada iteración anota el prompt exacto, el fragmento de respuesta que influyó en tu decisión, los archivos afectados y la comprobación que tú ejecutaste. Numera los intercambios como I-01, I-02 y así sucesivamente. Añade el hash del cambio cuando uses Git.

## 3. Ejecuta la aplicación y documenta una corrección real

1. Arranca con las instrucciones generadas y anota qué requisitos previos necesitaste, incluidos el sistema operativo y la versión del runtime.
2. Consulta los turnos, reserva uno, apunta su folio y reinicia la app conservando el archivo de base. Comprueba el estado y captura la evidencia.
3. Comprueba el rechazo de un nombre vacío y el intento de reservar un turno ocupado. Si la interfaz desactiva el botón de un turno ocupado, usa como comprobación funcional dos pestañas abiertas antes de la primera reserva. Confirma que el error deja una sola reserva activa.
4. Cancela con el folio, verifica que el turno queda libre y resérvalo de nuevo. Comprueba también el comportamiento con un folio desconocido usando el flujo que ofrezca tu app.
5. Si algo falla, registra los pasos exactos, el resultado esperado y lo que ocurrió. Pide un cambio acotado al asistente. Repite la misma comprobación y comprueba un flujo relacionado. Si las primeras comprobaciones pasan, conserva una mejora real derivada de la revisión, por ejemplo una instrucción de arranque que faltaba.

> En [versión], desde [estado inicial], hice [pasos]. Esperaba [resultado] y observé [resultado real]. Adjunto [captura o log]. Revisa la causa y corrige únicamente [alcance]. Indica cómo puedo verificar el cambio y qué comportamiento relacionado debo volver a comprobar.

Usa un registro como este y agrega una fila por requisito. Puedes vincular varias figuras a una sola comprobación si se necesita mostrar el antes y el después.

| Requisito | Condición inicial y acción | Esperado | Observado | Evidencia |
| --- | --- | --- | --- | --- |
| RF-02 | [Turno inicial, reserva y reinicio] | [Estado y folio tras el reinicio] | [Resultado de tu ejecución] | [Figura, versión] |

## 4. Redacta el informe y prepara el paquete

En tus entregas de UX y AWS presentaste el problema de forma directa, numeraste las figuras y usaste la primera persona al describir lo que probaste. Conserva ese tono en el informe. En cada pie de figura explica qué se ve y qué requisito respalda. Si quedó un flujo sin validar, indícalo en el resultado correspondiente.

1. Completa la [plantilla de Word](Plantilla-Entregable-Actividad-01.docx). Sustituye los campos entre corchetes, agrega capturas de la interfaz y transcribe las partes relevantes de las conversaciones.
2. Entrega el informe en PDF y el código fuente en un repositorio público o en un ZIP. Incluye `requirements.txt` o el manifiesto equivalente. Adjunta instrucciones de ejecución local o el enlace al despliegue. Un README con los pasos de instalación, arranque y acceso es una forma práctica de documentar la opción local.
3. Desde otra carpeta, usa el código del ZIP o de la revisión publicada y sigue los pasos de arranque. Verifica que coincidan con la versión que identificas en el informe. Conserva ese ZIP, etiqueta o hash como punto de partida para la actividad 2.
4. Abre el PDF exportado y verifica que las capturas sean legibles, que se pueda localizar cada evidencia por su número y que el acceso al código funcione.

## Revisión contra la rúbrica

| Criterio oficial | Puntos | Qué debe poder comprobar quien evalúa |
| --- | ---: | --- |
| C1. Definición inicial | 2 | El problema, el usuario, el alcance y los requisitos estaban definidos antes de generar el código, con criterios comprobables. |
| C2. Instrucciones al asistente | 2,5 | Los extractos muestran contexto, condiciones, resultados esperados y una nueva instrucción motivada por lo que observaste. |
| C3. Calidad y funcionalidad | 2,5 | La versión entregada arranca y los flujos esenciales se pueden repetir. Las figuras muestran la aplicación en uso y los resultados de cada comprobación. |
| C4. Documentación y análisis crítico | 2 | Es posible seguir una iteración desde el síntoma o la decisión hasta la verificación. Las conclusiones explican qué resolviste, qué aprendiste y dónde acaba la validación. |
| C5. Organización | 1 | Se abren el PDF y el código. Las dependencias, el arranque o enlace y la versión están localizables. |
