# Guía paso a paso para la actividad 2

Parte de la versión que entregaste en la actividad 1. Los puntos se ganan al explicar por qué escogiste cada prueba, mostrar cómo pediste y ajustaste el entorno con IA, y dejar una ejecución que otra persona pueda repetir. Recupera el código, los requisitos y las capturas de la primera entrega antes de abrir una nueva conversación con el asistente.

La priorización vale 2 puntos, el trabajo con IA y la calidad de los casos suman 5, y la documentación y presentación completan los 3 restantes. [Consigna y rúbrica oficiales](psuiadesoft02_act2.md) · [Plantilla del informe en Word](Plantilla-Entregable-Actividad-02.docx)

## 1. Identifica la versión y los riesgos

Anota la etiqueta, hash o nombre exacto del ZIP de la actividad 1. Si vas a cambiar algo al agregar pruebas, conserva la línea base y señala en el informe qué revisión contiene los tests y qué revisión usaste para la corrida final. Recupera los IDs de tu documento inicial. [Requisitos de ejemplo en la guía de la actividad 1](../Actividad-01/Guia-Actividad-01.md#1-fija-un-alcance-que-también-sirva-para-la-actividad-2)

Para la aplicación de reservas, prioriza la pérdida de una reserva, la doble asignación y un turno que sigue ocupado después de cancelar. Un error en cualquiera de esos flujos impide usar la aplicación para su propósito. La siguiente matriz es un punto de partida. Ajusta requisitos, prioridades y casos al código que realmente entregaste.

| Caso | Requisito y prioridad | Nivel sugerido | Acción y resultado esperado |
| --- | --- | --- | --- |
| T-01 | RF-01 · media | Integración | Cargar un catálogo con turno libre y ocupado. La respuesta distingue sus estados. |
| T-02 | RF-02 · alta | Integración | Reservar un turno, crear una nueva instancia de la app con el mismo archivo de prueba y consultar el turno. Conserva su estado y folio. |
| T-03 | RF-03 · alta | Integración | Enviar dos solicitudes consecutivas para el mismo turno. La segunda produce el resultado de conflicto definido por la app y queda una sola reserva activa. |
| T-04 | RF-04 · alta | Integración | Cancelar una reserva existente. El turno queda libre y una nueva reserva obtiene su propio folio. |
| T-05 | RF-04 · alta | Integración | Intentar cancelar con un folio desconocido. Se devuelve el resultado previsto y se conserva la reserva activa. |
| T-06 | RF-05 · media | Unitaria | Pasar una entrada válida, una vacía y una de espacios a la función de validación, si existe. Cada caso devuelve la decisión esperada. |
| T-07 | RF-05 · media | Integración | Enviar el formulario con datos inválidos. Aparece el mensaje esperado y el turno sigue libre. |
| T-08 | RF-01, RF-02 · media | Interfaz, si procede | En navegador, seleccionar un turno libre, rellenar el formulario y reservar. La pantalla muestra el folio y marca el turno como ocupado. |

Si la validación vive dentro de la ruta, un caso ejecutado a través de esa ruta es de integración. Pide al asistente que identifique otra regla aislable para la prueba unitaria o que proponga extraer la validación preservando el comportamiento y documentando el cambio. T-03 comprueba duplicados secuenciales. Si el alcance requiere concurrencia, define y ejecuta un caso específico para solicitudes simultáneas. T-02 comprueba que una instancia nueva puede leer los datos guardados. Si afirmas que probaste un reinicio del proceso, registra también la ejecución en procesos separados.

## 2. Pide un entorno de pruebas reproducible

Si seguiste la propuesta de Python y Flask, empieza con pytest para unitarias e integración y usa el cliente de pruebas de la app para las rutas. Un caso con Playwright tiene sentido para comprobar el formulario, la navegación y el estado que realmente ve el estudiante. Si la interfaz no procede en tu aplicación, explica en el informe por qué y qué capa valida el flujo.

> Inspecciona [versión de la actividad 1] y lee [requisitos y matriz]. Propón qué reglas se pueden probar de forma unitaria y qué escenarios necesitan integración o navegador. Indica los puntos de entrada reales que usarías y qué datos necesita cada caso.

> Genera la configuración de pruebas, dependencias, fixtures, scripts y README para [sistema y runtime]. Cada caso debe iniciar con un estado controlado. Para persistencia, usa una base temporal de ese caso que pueda reabrirse entre instancias. Documenta los comandos de instalación y ejecución desde cero, incluida la instalación del navegador y el arranque del servidor si usamos pruebas de interfaz.

Comprueba la instalación desde una copia limpia. Verifica que las pruebas usan su propia base, que la inicialización incorpora datos reproducibles y que el entorno no depende del orden de los casos. Registra el sistema, la versión del runtime, las dependencias efectivas y el comando exacto. Según la consigna, solicita al asistente toda la generación y corrección del código de test, scripts y configuración.

Pide que el README indique, en orden, cómo obtener la revisión de partida, crear el entorno, instalar dependencias y correr un caso, la suite y las pruebas de interfaz cuando apliquen. El último paso debe decir dónde encontrar el reporte o cómo guardar la salida. Verifica cada comando en el mismo sistema que declares en el PDF.

## 3. Genera los casos y revisa qué demuestran

1. Pide primero los casos de mayor prioridad. Dale al asistente los pasos, las precondiciones y el resultado esperado. Los nombres de los casos deben identificar el comportamiento y poder cruzarse con la matriz.
2. Para una integración, revisa la respuesta y el estado posterior. Por ejemplo, pedir un mensaje de conflicto y contar las reservas activas verifica dos partes de RF-03. Una prueba unitaria comprueba el resultado de su regla con entradas concretas.
3. Ejecuta casos individuales y después la suite. Comprueba que la corrida completa descubre los casos esperados. Si hay errores de instalación, fallos o casos omitidos, guarda el mensaje que aparece y clasifícalo antes de pedir un ajuste.
4. Al depurar, conserva el criterio de aceptación. Si fallaba la preparación, documenta ese cambio. Si el caso detectó un defecto de la aplicación, guarda la evidencia original y registra cualquier corrección pedida al asistente junto con la versión probada. Vuelve a ejecutar el mismo caso y después la suite.

> En [revisión], [comando] devuelve [salida real] para [caso y requisito]. Esperaba [resultado], observé [resultado]. Identifica si el problema está en el entorno, el test o la aplicación. Propón el cambio más pequeño y conserva la comprobación de [condición de negocio].

Guarda una interacción clave por decisión relevante y vincúlala al caso, el archivo modificado y el resultado observado. Si la primera suite pasa, una revisión real de una aserción que solo comprueba un código de respuesta puede dar lugar a un ajuste verificable. La documentación debe reflejar lo que efectivamente probaste.

## 4. Registra resultados y explica la cobertura

Conserva la salida completa y una captura legible de la ejecución. En el PDF incluye el fragmento de log que permita interpretar el resultado y una referencia a la salida completa, si la adjuntas. Registra fecha, revisión, comando y cuántos casos pasaron, fallaron, se omitieron o quedaron con error, según el reporte del framework. Si un caso se omitió, explica por qué.

Informa por separado cuántos requisitos en alcance tuvieron al menos un caso ejecutado y cuántos quedaron comprobados por todos los casos previstos que pasaron. Escribe numerador y denominador. Si mides cobertura de código, indica comando, alcance de archivos y porcentaje real. Un porcentaje de líneas por sí solo deja abierta la comprobación de las reglas de negocio.

Explica una decisión con tus datos y en primera persona. Puedes partir de «Prioricé [regla] porque [impacto]. Al ejecutar [caso], observé [resultado]. Eso me permitió confirmar [alcance de la conclusión]». Cierra con los escenarios que todavía quedan por comprobar.

## 5. Prepara el PDF y prueba la entrega desde cero

1. Completa la [plantilla de Word](Plantilla-Entregable-Actividad-02.docx) con la matriz, los resultados reales, capturas, logs y conversaciones. Exporta a PDF y revisa que se lean los identificadores y la salida de terminal.
2. Entrega el código de pruebas en repositorio público o ZIP, con `README.md` y `requirements.txt` o equivalente. Incluye la app de la actividad 1 o deja en el README el origen exacto y cómo obtener la versión base para ejecutar la suite.
3. En una carpeta nueva, sigue el README desde la instalación hasta la ejecución. Comprueba el comando, el número de casos descubiertos, el resultado y la forma de obtener los reportes. Si documentas un cambio, pídele al asistente que actualice el README o los scripts correspondientes.

## Revisión contra la rúbrica

| Criterio oficial | Puntos | Qué debe poder comprobar quien evalúa |
| --- | ---: | --- |
| C1. Identificación y prioridad | 2 | El alcance se apoya en la aplicación de la actividad 1, lleva los mismos IDs y explica el impacto de cada riesgo alto. |
| C2. Comunicación con IA | 2,5 | Hay extractos de peticiones de entorno, casos y ajustes. Cada ajuste tiene un motivo y una comprobación posterior. |
| C3. Cobertura y calidad | 2,5 | La matriz enlaza requisitos con casos. Las aserciones validan el comportamiento esperado y cubren escenarios normales y de rechazo. Los datos se aíslan para repetir la suite. |
| C4. Documentación y resultados | 2 | El PDF cita la ejecución con revisión y comando, presenta capturas y logs, y explica fallos, omisiones o límites observados. |
| C5. Organización | 1 | El acceso funciona y el README, las dependencias y la revisión probada permiten repetir la ejecución desde una copia limpia. |
