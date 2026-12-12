# Guía paso a paso para la actividad 2

Genera y ejecuta una batería de pruebas para el **editor Markdown de la actividad 1**. La pregunta principal es si el editor preserva el trabajo del usuario. Además de verificar el CRUD, la suite debe distinguir el borrador que se previsualiza, el documento guardado, las revisiones y la versión que se exporta.

Trabaja **en modo chat, sin activar el modo agente**, según la indicación dada en clase. Tú compartes requisitos y archivos, integras las pruebas y la configuración generadas y ejecutas los comandos. Pide al chat cualquier corrección de código o scripts y registra la salida que tú observaste.

La priorización vale 2 puntos, el trabajo con IA y la calidad de los casos suman 5, y la documentación y presentación completan los 3 restantes. [Consigna y rúbrica oficiales](psuiadesoft02_act2.md) · [Plantilla del informe en Word](Plantilla-Entregable-Actividad-02.docx)

## 1. Identifica la versión y los riesgos

Anota el hash, la etiqueta o el nombre exacto del ZIP entregado en la actividad 1. Conserva la línea base y trabaja en una copia. Recupera la especificación aprobada, el árbol de archivos, la configuración de la base y las rutas reales de la API. Si tu versión final cambió algún criterio, refleja esa diferencia en la matriz y en el informe. [Requisitos del editor en la guía de la actividad 1](../Actividad-01/Guia-Actividad-01.md#1-fija-un-alcance-que-también-sirva-para-la-actividad-2)

Prioriza la pérdida de cambios, la eliminación del documento equivocado, la exportación de una versión incorrecta y una revisión que se pierda o duplique. Los resultados esperados salen del requisito aprobado. El código sirve para localizar el punto de entrada y preparar datos.

### Matriz de partida

Agrupa o parametriza casos cuando compartan preparación. Conserva en la matriz qué resultado observable comprueba cada uno.

| Caso | Requisito y prioridad | Nivel sugerido | Acción y resultado esperado |
| --- | --- | --- | --- |
| T-01 | RF-01 · alta | Integración | Crear dos documentos con títulos y textos distinguibles. La lista contiene sus IDs y abrir cada ID devuelve su propio contenido. |
| T-02 | RF-02 · alta | Integración | Renombrar y guardar otro cuerpo. Abrir una nueva instancia con la misma base temporal y verificar el nuevo título y Markdown. |
| T-03 | RF-02 · alta | Integración | Intentar guardar con título vacío o solo espacios. La API rechaza el cambio y conserva el título y cuerpo guardados. |
| T-04 | RF-03, RF-07, RF-09 · alta | Integración | Borrar B después de crear una revisión y vincular A con B. Al reabrir la base de prueba, B sigue ausente de la lista y de la consulta por ID. Se limpian su historial y sus relaciones y A sigue accesible. |
| T-05 | RF-05 · media | Unitaria | Entregar al renderizador encabezado, lista, enlace permitido y bloque de código. Comprobar el HTML relevante, sin comparar espacios propios de la librería. |
| T-06 | RF-05 · alta | Unitaria | Dar al renderizador una etiqueta HTML de ejemplo, como `<em>literal</em>`, y verificar que se muestra como texto. Comprobar también que una URL fuera del conjunto permitido no se convierte en un enlace con destino activo. |
| T-07 | RF-05, RF-07 · alta | Integración | Enviar un borrador distinto a vista previa. La respuesta lo formatea y una consulta posterior devuelve el contenido guardado y el mismo número de revisiones. |
| T-08 | RF-06 · alta | Integración | Descargar un documento guardado. La respuesta anuncia una descarga HTML y contiene su título y texto formateado. El borrador de una solicitud previa de renderizado no aparece en la descarga. |
| T-09 | RF-07 · alta | Integración | Crear, guardar un cambio de texto, repetir el mismo guardado y cambiar solo el título. Verificar que se agrega una revisión por cambio real y que una revisión anterior sigue consultable en lectura. |
| T-10 | RF-08 · media | Integración | Crear «Apuntes», asignar un documento, consultar el filtro y devolverlo a «Sin carpeta». La ubicación correcta permanece tras recargar o consultar de nuevo. |
| T-11 | RF-09 · media | Integración | Vincular A con B, renombrar B, volver a abrir la relación y quitarla. El ID sigue apuntando a B durante el cambio de nombre. |
| T-12 | RF-09 · media | Integración | Intentar repetir A → B, crear A → A y vincular con un destino inexistente. Se rechazan y las relaciones válidas permanecen iguales. |
| T-13 | RF-04, RF-05 · alta | Interfaz | Escribir un borrador con encabezado y un bloque de código de un lenguaje admitido. Cambiar entre edición, dividido y vista a página completa. Comprobar el formato, el resaltado acordado y que el borrador se conserva al regresar. |
| T-14 | RF-02 · alta | Interfaz | Guardar con el atajo apropiado para el entorno. Desaparece el estado de cambios pendientes, y al recargar se ve el contenido guardado. Ante un rechazo, el aviso es visible y el texto permanece editable. |
| T-15 | RF-03 · alta | Interfaz | Cancelar la confirmación y comprobar que el documento sigue visible. Repetir la acción, confirmar y comprobar que desaparece. |
| T-16 | RF-06, RF-07 · alta | Interfaz | Abrir una revisión anterior, volver al documento activo, editar un borrador y descargar HTML. El archivo corresponde a la última versión guardada y el borrador sigue disponible. |

T-02 comprueba que otra instancia puede abrir los datos. Si afirmas que hubo un reinicio de proceso, conserva evidencia de dos procesos separados. T-14 puede dividirse en dos casos si preparas el rechazo con un fallo controlado del servidor de pruebas. Para RF-05, agrega un caso de respuestas fuera de orden si implementaste renderizado asíncrono. Retrasa la primera respuesta en el entorno de pruebas, escribe un segundo texto identificable y comprueba que la vista muestra el segundo al terminar ambas peticiones.

Usa datos distinguibles. Por ejemplo, guarda «Versión uno» y «Versión dos» y deja «Borrador sin guardar» en el editor. Esto facilita comprobar el historial y la exportación sin inferir el resultado a partir de una captura ambigua. La prueba de cambio de documento puede comprobar también las decisiones de conservar, descartar o guardar el borrador si forman parte de la especificación que entregaste.

### Paso 1. Prepara el chat con la versión de partida

~~~text
Trabajaremos en modo chat. Yo proporciono el contexto, apruebo cada paso,
copio el código generado y ejecuto los comandos. No uses modo agente ni
edites archivos o ejecutes comandos por tu cuenta.

La línea base del editor es [hash, etiqueta o ZIP]. Usa mis requisitos
aprobados para definir resultados esperados y el código para localizar
las rutas, el renderizador, el almacenamiento y la preparación del entorno.
Si falta un contrato o archivo, pídemelo. Devuelve cada archivo generado
completo, identificado por su ruta, y deja cada comando pendiente de mi
ejecución.
~~~

### Paso 2. Ajusta y aprueba la matriz

~~~text
<requisitos>
[Pega la especificación de la actividad 1, RF-01 a RF-09 y el contrato de
guardado, borrado, historial y exportación.]
</requisitos>
<proyecto>
[Pega el árbol, manifiesto y archivos que definen el arranque, la API, la
base y el renderizador. Añade la matriz sugerida o tu versión de la matriz.]
</proyecto>

Revisa la matriz con ID, requisito, nivel, prioridad, datos, acción, resultado
esperado y estado posterior. Prioriza pérdida de datos y errores de versión:
distingue qué se edita, qué se guarda, qué se registra y qué se descarga.
Separa los casos unitarios de los que pasan por API, base o navegador. Basa
las aserciones en el requisito y los puntos de entrada en el código que te
compartí. Identifica expectativas pendientes de confirmar. Responde con la
matriz para aprobación.
~~~

**Antes de avanzar**, compara cada expectativa con la especificación. Si el código difiere, registra el posible defecto y conserva el criterio original de la prueba.

## 2. Prepara un entorno reproducible

Para la propuesta Flask y SQLite, puedes usar pytest para las pruebas unitarias y de integración y el cliente de pruebas de Flask para la API. Usa Playwright para los recorridos donde importan las acciones del navegador, la confirmación de borrado o la descarga. Si cambiaste el stack, pide sus equivalentes y conserva las capas y los criterios.

### Paso 3. Genera el entorno y comprueba que está aislado

~~~text
Genera el entorno de pruebas para [sistema, shell, runtime y framework].
Adjunto la matriz, el manifiesto y los archivos reales de inicialización
de Flask, configuración de SQLite y renderizado.

Devuelve configuración, dependencias, fixtures, scripts y README inicial.
Cada caso debe usar una base temporal independiente y datos distinguibles.
Para T-02, dos instancias del mismo caso pueden abrir el mismo archivo de
prueba. El navegador, cuando se use, debe apuntar a una app de pruebas y
descargar a una carpeta temporal. Incluye una comprobación mínima de
descubrimiento, ejecución y aislamiento de la base.

Indica qué comandos exactos debo ejecutar desde una copia limpia. Si falta
un punto de entrada para seleccionar la base de pruebas, explica el problema
y espera mi decisión antes de proponer cambios en la aplicación.
~~~

**Antes de avanzar**, instala desde una copia limpia, ejecuta el caso mínimo y verifica que usa una base temporal. Guarda la versión del runtime, el comando y la salida.

## 3. Genera y ejecuta los casos por grupos

### Paso 4. Genera las pruebas de persistencia, borrado e historial

~~~text
Mi comprobación del entorno dio [salida real]. Genera T-01 a T-04 y T-09
según la matriz aprobada. Adjunto rutas o puntos de entrada, esquema,
archivos de acceso a datos y fixtures vigentes.

Crea documentos distintos. Comprueba guardado y reapertura con la misma
base temporal, y que un título inválido no modifica el documento guardado.
Al borrar, verifica la ausencia por ID, la limpieza de revisiones y vínculos
y la conservación de otros documentos. Para el historial, comprueba la
revisión inicial, un cambio de texto, un guardado idéntico, un cambio solo
de título y la lectura de una revisión anterior.

Devuelve los archivos completos por ruta, los IDs cubiertos y los comandos
para ejecutar cada grupo. Si usas un código de respuesta, indica también
qué consulta o comprobación demuestra el efecto en los datos.
~~~

**Antes de avanzar**, ejecuta cada grupo. Contrasta el resultado con los casos esperados y revisa que los tests no se apoyen en el orden de ejecución.

### Paso 5. Genera las unitarias del renderizador y el resto de integraciones

~~~text
Genera T-05 a T-08 y T-10 a T-12. Pego el contrato vigente, el renderizador,
las rutas de vista previa, exportación, carpetas y vínculos, las fixtures y
los tests ya aprobados.

Para T-05 y T-06 llama al renderizador sin servidor ni base. Comprueba la
estructura esperada y el tratamiento de HTML de entrada y destinos no
admitidos. Para T-07 y T-08 usa contenidos guardado y borrador distintos.
Comprueba tanto la salida renderizada como la versión persistida y el
historial. En carpetas, verifica el filtro y la vuelta a «Sin carpeta».
En vínculos, verifica persistencia por ID tras renombrar, eliminación y
rechazo de duplicados, vínculos al propio documento y destinos inexistentes.

Devuelve por ruta los archivos completos nuevos o cambiados. Mantén los
casos aprobados si se comparten archivos. Indica qué prueba corresponde
a cada ID y los comandos de ejecución.
~~~

**Antes de avanzar**, examina las aserciones importantes. Que el HTML de exportación contenga un encabezado no basta para saber qué versión se descargó. Usa los textos distintos preparados para ese caso y comprueba la persistencia por separado.

### Paso 6. Genera las pruebas de navegador

~~~text
Genera T-13 a T-16 con [framework]. Adjunto HTML o plantillas reales, roles
y etiquetas disponibles, contrato, matriz y arranque de la app de pruebas.

Comprueba los tres modos, el borrador al volver al editor, el guardado por
atajo y el resultado tras recargar. Incluye un bloque de código de un
lenguaje admitido y comprueba el resaltado según el contrato. Prepara un
rechazo controlado para verificar que el borrador se conserva. Comprueba cancelar y confirmar el
borrado. Abre una revisión anterior y descarga HTML con un borrador
pendiente. Inspecciona el archivo descargado y el estado del editor.
Si cubrimos previsualizaciones fuera de orden, usa respuestas controladas
para demostrar que prevalece el último texto.

Usa una base temporal por caso, localizadores existentes y esperas que
comprueben un estado observable. Devuelve tests, configuración, dependencias
y comandos. Identifica cómo arrancar el servidor de pruebas y dónde guardar
informes y descargas de la ejecución.
~~~

**Antes de avanzar**, revisa los selectores a partir de la interfaz real. Ejecuta los escenarios contra el proyecto aislado. Si alguno queda sin automatizar, registra la comprobación manual real por separado de la ejecución automatizada.

### Paso 7. Diagnostica el fallo con salida real

~~~text
En [revisión] ejecuté [comando exacto] para [T-XX y RF-XX] desde
[precondición y datos]. Esperaba [criterio aprobado]. Obtuve
[salida y resultado real]. Adjunto [traza, test, fixture o archivo de app
que corresponda].

Clasifica la causa probable como configuración, datos, prueba o aplicación,
y señala qué evidencia la respalda. Si corresponde cambiar la preparación
o el test, devuelve el archivo completo y conserva el criterio de negocio.
Si la app incumple el requisito, documenta el defecto y espera mi decisión
sobre la corrección. Indica qué caso debo repetir antes de ejecutar la suite.
~~~

Si decides corregir la app, conserva la evidencia original, pide el cambio en otro intercambio e identifica la revisión corregida. [Prompt de corrección de la actividad 1](../Actividad-01/Guia-Actividad-01.md#paso-8-pide-una-corrección-con-la-evidencia-de-tu-ejecución)

| Interacción | Caso y revisión | Decisión | Evidencia |
| --- | --- | --- | --- |
| [I-XX y fecha] | [T-XX, RF-XX e identificador] | [Extracto y archivo afectado] | [Comando, salida y referencia al log] |

## 4. Reúne resultados y explica la cobertura

### Paso 8. Cruza la salida de la suite con la matriz

Ejecuta la suite completa en la revisión que entregarás. Registra fecha, entorno, revisión, comando, casos descubiertos, aprobados, fallidos, omitidos y con error según el framework. Conserva la salida y una captura legible. Incluye evidencias de las pruebas de navegador cuando aporten información que el log no muestra.

~~~text
Te doy [revisión, matriz, nombres de tests, comando y salida de la corrida
final]. Cruza cada ID con los casos encontrados y devuelve requisito, caso,
nivel, resultado observado y referencia a la evidencia. Distingue sin
ejecutar, omitido, con error, fallido y aprobado según lo que conste.

Cuenta cuántos de los requisitos en alcance tienen al menos un caso
ejecutado y cuántos tienen todos sus casos previstos ejecutados y aprobados.
Usa numerador y denominador. Marca lo que quede sin evidencia.
~~~

Si mides cobertura de código, registra herramienta, comando y alcance de archivos, además del porcentaje real. Es una medida distinta de cubrir la especificación. Explica qué riesgos quedaron comprobados y cuáles quedan abiertos, por ejemplo concurrencia de edición o recuperación tras interrupciones, si quedaron fuera del alcance.

## 5. Prepara el PDF y reproduce la entrega

### Paso 9. Genera el README de ejecución

~~~text
Redacta el README final a partir de [revisión base, revisión de la suite,
árbol, dependencias y comandos que sí ejecuté con sus resultados].

Incluye cómo obtener la versión base, instalar entorno y dependencias,
preparar una base temporal, ejecutar un caso y ejecutar toda la suite.
Para el navegador, agrega la instalación necesaria, el arranque de la app
de pruebas, la ejecución y la ubicación de informes, trazas o descargas.
Marca los pasos que aún debo confirmar. Devuelve el README completo.
~~~

### Paso 10. Organiza el informe con las pruebas reales

~~~text
Ayúdame con el esquema del informe de la actividad 2. Adjunto la plantilla,
la matriz final, los resultados y mis interacciones de generación y ajuste.

Organiza el alcance, riesgos, evidencia, resultados y conclusiones.
Distingue la versión base de la versión ejecutada. Usa mis datos para
explicar qué comprobamos sobre la persistencia, la vista previa, el
historial y la exportación. Incluye un ajuste solo si consta en mis
interacciones. Marca cualquier caso o cifra sin evidencia.
~~~

1. Completa la plantilla de Word, exporta a PDF y verifica la legibilidad de tablas, figuras y logs. Si adjuntas un HTML exportado, preséntalo como evidencia del editor.
2. Entrega el código de pruebas en repositorio público o ZIP, con README, dependencias y la app o instrucciones exactas para obtener la revisión base.
3. Repite el procedimiento desde una carpeta nueva. Comprueba el comando, los casos descubiertos, la ubicación de informes y que la base de la actividad 1 se mantiene separada de los datos de prueba.

## Revisión contra la rúbrica

| Criterio oficial | Puntos | Qué debe poder comprobar quien evalúa |
| --- | ---: | --- |
| C1. Identificación y prioridad | 2 | El alcance se apoya en la aplicación de la actividad 1, lleva los mismos IDs y explica el impacto de cada riesgo alto. |
| C2. Comunicación con IA | 2,5 | Hay extractos de peticiones de entorno, casos y ajustes. Cada ajuste tiene un motivo y una comprobación posterior. |
| C3. Cobertura y calidad | 2,5 | La matriz enlaza requisitos con casos. Las aserciones validan el comportamiento esperado y cubren escenarios normales y de rechazo. Los datos se aíslan para repetir la suite. |
| C4. Documentación y resultados | 2 | El PDF cita la ejecución con revisión y comando, presenta capturas y logs, y explica fallos, omisiones o límites observados. |
| C5. Organización | 1 | El acceso funciona y el README, las dependencias y la revisión probada permiten repetir la ejecución desde una copia limpia. |
