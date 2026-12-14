# Desarrollo de un editor Markdown con un asistente de IA

[Nombre completo]  
[Matrícula]  
Maestría en Ingeniería de Software, Universidad Internacional de La Rioja  
Inteligencia Artificial Generativa · Actividad 1  
[Nombre del docente]  
[Fecha de entrega]

---

## 1. Definición inicial del proyecto

Desarrollé un editor web de Markdown para estudiantes que escriben apuntes y quieren revisar cómo se ven antes de compartirlos. Pensé en una situación concreta. Estoy tomando notas de una clase, quiero comprobar si un encabezado o un bloque de código quedó bien y necesito guardar el documento sin perder lo que estaba escribiendo. Después puedo buscarlo en una carpeta, abrir una nota relacionada o descargar una copia para compartirla con alguien que solo tiene un navegador.

El 11 de diciembre de 2026 redacté la versión 0.1 de la especificación. Definí un editor de uso individual con guardado explícito, vista previa del borrador y exportación de la última versión guardada. Planteé dos notas ficticias, Notas de clase y "Lecturas", para reproducir las operaciones con datos que cualquiera pueda crear. Dejé fuera las cuentas, la sincronización y la colaboración en tiempo real para concentrarme en el recorrido de una sola persona. El caso de demostración parte de dos guardados sucesivos y un tercer texto pendiente de guardar. [Documento inicial del proyecto](Documento-Inicial-Editor-Markdown.md)

### Requisitos y criterios de aceptación

La Tabla 1 recoge los criterios que usé como punto de partida. Algunos cambiaron durante la implementación y explico esas diferencias en la sección de resultados.

**Tabla 1**

*Requisitos de la especificación inicial*

| ID | Requisito | Criterio verificable |
| --- | --- | --- |
| RF-01 | Crear, listar y abrir | Creo dos notas con título y cuerpo distintos. Ambas aparecen en la biblioteca y cada ID abre el contenido que le corresponde. |
| RF-02 | Renombrar y guardar | Al editar veo que hay cambios pendientes. Guardo por botón o atajo y puedo reabrir el mismo título y cuerpo con la misma base. Un título vacío o de solo espacios se rechaza y el borrador sigue editable. |
| RF-03 | Eliminar con confirmación | Cancelar conserva la nota. Confirmar elimina la nota, sus revisiones y los vínculos asociados. Las demás notas siguen disponibles. |
| RF-04 | Alternar vistas | Paso de edición a vista dividida o vista previa completa y regreso conservando el borrador y la nota activa. |
| RF-05 | Previsualizar con formato | El borrador muestra encabezados, listas, enlaces HTTP o HTTPS y código resaltado para un lenguaje acordado. El HTML escrito aparece como texto y los enlaces fuera de la política quedan inactivos. Previsualizar conserva el último guardado y el historial. |
| RF-06 | Exportar HTML | Descargo un archivo que abre en el navegador y contiene el título y el cuerpo de la versión guardada, aun cuando el borrador sea distinto. |
| RF-07 | Consultar revisiones | Crear una nota registra la revisión inicial. Guardar un cambio de título o cuerpo agrega una revisión. Guardar los mismos datos conserva el historial. Puedo consultar el número, la fecha y el contenido de una revisión anterior. |
| RF-08 | Organizar en carpetas | Creo una carpeta plana, muevo una nota, la encuentro en el filtro de carpeta o la devuelvo a "Sin carpeta". Su ubicación se conserva al recargar. |
| RF-09 | Vincular notas | Agrego y quito una relación A → B. El vínculo abre B por ID tras recargar o renombrarlo. Se rechazan duplicados, vínculos a la misma nota y destinos inexistentes. |

*Nota.* Elaboración propia a partir del documento inicial, versión 0.1 del 11 de diciembre de 2026.

### Diseño técnico

Elegí Next.js con App Router y TypeScript para mantener la interfaz y la API en un mismo proyecto. Usé Tailwind CSS para el diseño y componentes de shadcn/ui para controles como el botón y los paneles redimensionables. Los Route Handlers reciben las operaciones del editor. Drizzle ORM y el adaptador better-sqlite3 las conectan con SQLite. Así pude conservar documentos, revisiones, carpetas y vínculos en un archivo local, y preparar cambios de esquema mediante migraciones.

La propuesta inicial mencionaba remark y rehype. Durante RF-05 opté por markdown-it para convertir el texto, highlight.js para resaltar JavaScript y sanitize-html para filtrar el HTML generado. Compartí ese renderizador entre la vista previa y la exportación que requiere HTML. La diferencia está en la entrada. La vista previa recibe lo que estoy escribiendo y la descarga lee lo que ya guardé. Para el entorno usé Windows con PowerShell, Node.js 24.22.3 y npm 11.19.1 como punto de partida. La salida de `npm ls` registró Next.js 16.5.1, React 19.3.1, Drizzle ORM 0.45.4, Drizzle Kit 0.31.11 y better-sqlite3 13.2.0.

## 2. Desarrollo dirigido con IA

Trabajé por mensajes con ChatGPT en el IDE de Visual Studio Code. Al inicio le pedí que revisara la especificación y esperara mi aprobación antes de generar código. Compartí requisitos, archivos y salidas de terminal conforme hacían falta. En pasos posteriores pedí cambios interactivos concretos dentro del IDE. El asistente generó las propuestas de código y yo decidí cuáles aplicar o pedir que se ajustaran. Ejecuté las instalaciones, las migraciones y las comprobaciones de terminal que reporto aquí.

Preparé los mensajes con una estructura que me funcionó bien. Daba el ID del requisito y explicaba qué tenía ya el proyecto, qué debía verse al terminar y qué estado tenía que conservarse. Si una respuesta suponía un comportamiento ambiguo, lo aterrizaba con un ejemplo. Para los vínculos, decir "B apunta a A y quiero ver B al abrir A" fue más claro que pedir una lista de notas relacionadas.

**Tabla 2**

*Interacciones seleccionadas y su resultado*

| Iteración | Qué pedí o qué encontré | Ajuste y evidencia |
| --- | --- | --- |
| I-01 | Revisar RF-01 a RF-09 antes de programar. El asistente veía la ruta del adjunto y solo alcanzó a leer parte del documento en el IDE. | Pegué la especificación en el chat y obtuve la revisión por requisito. Después compartí `package.json` y la salida de `npm ls` para trabajar con las dependencias instaladas. Figuras 1 y 2 y Anexo A. |
| I-02 | Construir el editor por requisitos. Precisar la interfaz, el borrador, el borrado, la exportación y lo que muestra el historial. | Volví a pedir Tailwind y shadcn/ui, y señalé que faltaba el control de borrado. En los siguientes pasos definí el origen de la exportación, la recuperación de revisiones y el movimiento de notas. Figuras 3 a 8 y Anexo A. |
| I-03 | Corregir fallos que encontré al ejecutar la aplicación y la compilación. | Compartí primero el error de `runtime` con `cacheComponents` y, más adelante, el log de los seis errores de tipos. Apliqué las correcciones y reporté que la compilación final terminó. Anexo A. |

### Interacción I-01. Especificación

Mi instrucción fue "Revisa RF-01 a RF-09 conservando sus IDs". Le pedí también una precondición, una acción y un resultado observable para cada requisito. La primera dificultad fue de acceso. Yo esperaba que el adjunto del IDE estuviera disponible y terminé pegando el documento en el chat para completar la revisión. Una vez que tuvo el texto, el asistente confirmó que "se exporta el título y el contenido de la última versión guardada, incluso si el borrador difiere". Usé esa regla para especificar la exportación y formular su comprobación manual. Véase el Anexo A, I-01.

### Interacción I-02. Implementación y ajustes de alcance

En la primera propuesta de interfaz encontré estilos de diseño en CSS puro. Ya había indicado Tailwind CSS y shadcn/ui en el documento inicial, así que reiteré esa decisión y pedí que se aplicara en el código. Más adelante, durante la revisión de la pantalla, señalé que no veía el botón de eliminar y que `page.tsx` concentraba demasiadas responsabilidades. Pedí separar los paneles y reutilizar los controles. La respuesta incorporó la confirmación y la operación de borrado. En el paso de RF-03 pedí llevar también esa acción a cada fila de la biblioteca.

Para RF-04 pedí conservar el modo al cambiar de nota y dejar accesible la biblioteca. En RF-06 elegí HTML y Markdown como descargas y PDF mediante el diálogo de impresión del navegador. Los tres formatos parten del último guardado. En RF-07 tuve que decidir qué quería decir con "las últimas tres". Elegí mostrar las tres más recientes y conservar todo el historial en SQLite. También pedí cargar una versión anterior como borrador editable y, para esta entrega, registrar una revisión en cada guardado explícito. Esas decisiones están en las Figuras 4 a 6.

En RF-08 amplié el alcance a carpetas anidadas y movimiento por arrastre. Para RF-09 elegí que un vínculo B → A se registre desde B y aparezca como referencia entrante en A. Desde esa referencia se puede abrir B. Con esa decisión definí tanto la dirección del vínculo en SQLite como el lugar donde se ve en la interfaz.

### Interacción I-03. Revisión y corrección

Al intentar crear una nota con Next.js 16.5.1 apareció un error en `src/app/api/documents/route.ts`. Compartí la salida, que señalaba la declaración de `runtime`, y aclaré que ya había corrido las migraciones. El asistente retiró esa declaración de los dos manejadores de documentos por el conflicto con `cacheComponents`. Pude seguir con el editor y más tarde completé los recorridos manuales de guardado, vista previa y exportación.

En el cierre apareció otro problema. `npm run build` compiló parte del proyecto, pero la verificación de TypeScript reportó seis errores en cuatro archivos. Compartí el log y pedí revisar los tipos. La propuesta ajustó el manejo de `documentId` en los componentes de vínculos, vista previa e historial, y los atributos devueltos por los transformadores de `sanitize-html` en `src/lib/markdown-renderer.ts`. Volví a ejecutar `npm run build`. La salida confirmó que TypeScript terminó y que Next.js generó las páginas y listó las rutas de la API. Por separado, ejecuté `npm run lint -- --max-diagnostics=100`. La salida registrada indica que Biome revisó 53 archivos sin diagnósticos. Los extractos y el log están identificados en el Anexo A.

## 3. Aplicación en funcionamiento

Trabajé con la versión de paquete 0.1.0 en mi entorno local. El commit `401d3bc` recoge las correcciones de lint y compilación y sirve como referencia del cierre local. Al cerrar la actividad reporté que había comprobado guardar, previsualizar y exportar desde la aplicación. También confirmé el movimiento de notas por arrastre, la persistencia de las carpetas y el uso de las relaciones. Registré el resultado manual en el chat, junto con las salidas de compilación y análisis estático. La Tabla 3 indica qué cubre cada registro y dónde queda una comprobación por documentar.

Para preparar las Figuras 9 a 12 usé una reproducción local asistida del 14 de diciembre de 2026. La copia de `401d3bc` arrancó con una base SQLite temporal y dos notas ficticias. El ejercicio incluyó abrir ambas notas, guardar dos cuerpos distintos en **Notas de clase**, consultar el historial y comparar un borrador con el HTML que devolvió la aplicación.

**Tabla 3**

*Resultados y alcance de la evidencia reunida*

| ID | Comprobación | Resultado registrado | Evidencia |
| --- | --- | --- | --- |
| RF-01 | Crear, listar y abrir notas distintas. | Las notas **Notas de clase** y **Lecturas** aparecieron en la biblioteca. Al alternar entre ellas, la aplicación cargó el contenido guardado de cada una. | Figura 9 y Anexo A, I-02 e I-03. |
| RF-02 | Editar, guardar y reabrir. | Después de guardar, la cabecera mostró **Todo guardado**. Al abrir otra nota y regresar, **Notas de clase** conservó el cuerpo guardado. Queda por registrar el reinicio con la misma base y el rechazo de un título vacío. | Figura 9 y Anexo A, verificación manual. |
| RF-03 | Cancelar y confirmar el borrado de una nota. | La interfaz incorporó la confirmación y el borrado. En el esquema confirmé la configuración de borrado en cascada para revisiones y vínculos. Queda por registrar la ejecución de ambos caminos del diálogo y comprobar la limpieza en SQLite. | Figura 3, chat de RF-03 y `src/lib/db/schema.ts`. |
| RF-04 | Cambiar de modo conservando el borrador. | Pasé de solo edición a vista previa y regresé a vista dividida. El texto **Borrador sin guardar** permaneció en la nota activa. | Figuras 9 y 11 y chat de RF-04. |
| RF-05 | Previsualizar el Markdown mientras se edita. | La vista dividida mostró el encabezado, la lista y el código JavaScript con resaltado. La vista previa también mostró el borrador pendiente. Queda por registrar la política de enlaces y el descarte de respuestas atrasadas. | Figuras 9 y 11 y chat de RF-05. |
| RF-06 | Exportar la última versión guardada con otro texto en el borrador. | Mientras el editor mostraba **Borrador sin guardar**, la ruta de exportación devolvió un archivo HTML con el título **Notas de clase** y el contenido **Versión dos**. El texto pendiente quedó fuera del archivo. | Figuras 4, 11 y 12. |
| RF-07 | Consultar y cargar una revisión anterior. | El historial mostró la revisión inicial y los dos guardados. Abrí la revisión 2 en modo lectura y cargué su cuerpo como borrador. La revisión 3 siguió siendo la última guardada, como confirma la exportación posterior. | Figuras 5, 6, 10 y 12. |
| RF-08 | Mover una nota a una carpeta y recargar. | Confirmé que el arrastre funcionaba y que la ubicación se conservaba. La implementación admite carpetas anidadas. | Figuras 7 y 8 y Anexo A, verificación manual. |
| RF-09 | Crear y consultar un vínculo dirigido. | Confirmé el funcionamiento de las relaciones. En la interfaz acordada, B → A se consulta desde A como referencia entrante. Queda por registrar las respuestas a los tres intentos inválidos. | Anexo A, I-02 y verificación manual. |

*Nota.* Las Figuras 1 a 8 documentan el desarrollo. Las Figuras 9 a 12 muestran la aplicación en uso y el resultado de la exportación HTML. El chat conserva las comprobaciones originales y las salidas de terminal.

### Capturas del proceso

Las Figuras 1 y 2 corresponden a la preparación de dependencias. Las Figuras 3 y 4 muestran dos cambios de la interfaz y el servidor. Las Figuras 5 a 8 documentan las decisiones sobre historial y carpetas.

**Figura 1**

*Instalación de las dependencias de persistencia*

![Terminal de PowerShell con la instalación de Drizzle ORM, Drizzle Kit y better-sqlite3.](attachments/Pasted%20image%2020261212115747.png)

*Nota.* Captura propia del 12 de diciembre de 2026. La terminal muestra los comandos y los avisos de npm.

**Figura 2**

*Revisión de las dependencias en el IDE*

![Chat con los comandos propuestos y el manifiesto del proyecto abierto en el IDE.](attachments/Pasted%20image%2020261212120151.png)

*Nota.* Captura propia del 12 de diciembre de 2026. Consulté el manifiesto para conservar la instalación de Next.js y añadir las dependencias de persistencia.

**Figura 3**

*Separación de componentes e incorporación del botón de borrado*

![Conversación sobre los componentes de la página y cambios en el código del editor.](attachments/Pasted%20image%2020261212200041.png)

*Nota.* Captura propia del 12 de diciembre de 2026. El intercambio recoge el ajuste de `page.tsx` y la incorporación de la confirmación de borrado.

**Figura 4**

*Ruta de exportación de la versión guardada*

![Respuesta sobre los formatos HTML, Markdown y PDF junto al código de la ruta de exportación.](attachments/Pasted%20image%2020261212212835.png)

*Nota.* Captura propia del 12 de diciembre de 2026. Aquí se ve la propuesta aplicada a RF-06. El PDF utiliza el diálogo de impresión.

**Figura 5**

*Decisiones sobre la creación y recuperación de revisiones*

![Preguntas y respuestas sobre cuándo crear una revisión, cómo recuperarla y cuántas mostrar.](attachments/Pasted%20image%2020261212213616.png)

*Nota.* Captura propia del 12 de diciembre de 2026. Confirmé que quería mostrar las tres más recientes y mantener todo el historial, con la opción de cargar una revisión como borrador.

**Figura 6**

*Guardado del documento y su revisión en una transacción*

![Respuesta sobre RF-07 y diff del manejador que actualiza el documento y registra la revisión.](attachments/Pasted%20image%2020261212215129.png)

*Nota.* Captura propia del 12 de diciembre de 2026. La imagen muestra los cambios de código y los comandos de migración propuestos.

**Figura 7**

*Orden de las notas y comportamiento al borrar carpetas*

![Intercambio sobre la ubicación y el orden de las notas junto a cambios de esquema y rutas.](attachments/Pasted%20image%2020261212221511.png)

*Nota.* Captura propia del 12 de diciembre de 2026. Revisé qué debía pasar con las notas y subcarpetas al eliminar su carpeta.

**Figura 8**

*Movimiento de notas entre carpetas*

![Respuesta sobre RF-08 junto al código de la ruta que mueve un documento a otra carpeta.](attachments/Pasted%20image%2020261212222655.png)

*Nota.* Captura propia del 12 de diciembre de 2026. El chat muestra la implementación del movimiento. Mi comprobación posterior del arrastre y la persistencia está en el Anexo A.

### Capturas de la aplicación en funcionamiento

La Figura 9 muestra las notas de demostración y la vista dividida. En la Figura 10 abrí la revisión anterior. Las Figuras 11 y 12 comparan el texto pendiente con el HTML de la última versión guardada.

**Figura 9**

*Biblioteca, editor Markdown y vista previa en modo dividido*

![Editor local con las notas Notas de clase y Lecturas, el texto Markdown en el centro y la vista formateada a la derecha.](attachments/actividad-01-editor-en-uso.jpg)

*Nota.* Captura de la reproducción local del 14 de diciembre de 2026. La cabecera indica **Todo guardado**. A la derecha se distinguen la lista y el resaltado de JavaScript.

**Figura 10**

*Consulta de una revisión anterior en el historial*

![Historial abierto con las revisiones 1, 2 y 3. La revisión 2 está seleccionada y muestra el cuerpo Versión uno en modo lectura.](attachments/actividad-01-historial-de-versiones.jpg)

*Nota.* Captura de la reproducción local del 14 de diciembre de 2026. La aplicación asigna el número 1 al documento recién creado. Por eso el primer cuerpo que guardé, **Versión uno**, aparece en la revisión 2.

**Figura 11**

*Exportación HTML disponible con cambios pendientes*

![Editor con Borrador sin guardar en la vista previa, el formato HTML seleccionado y el aviso de que se exporta la última versión guardada.](attachments/actividad-01-exportacion-con-borrador.jpg)

*Nota.* Captura de la reproducción local del 14 de diciembre de 2026. El aviso de la cabecera indica qué versión se exporta mientras el borrador sigue visible.

**Figura 12**

*Resultado HTML de la última versión guardada*

![Resultado HTML abierto en el navegador con el título Notas de clase y el encabezado Versión dos.](attachments/actividad-01-resultado-exportacion-html.jpg)

*Nota.* Captura de la reproducción local del 14 de diciembre de 2026. Abrí en el navegador una copia del HTML devuelto por la ruta de exportación. El cuerpo corresponde a **Versión dos**, guardada como revisión 3, y excluye el borrador de la Figura 11.

## 4. Análisis y conclusiones

Ya había trabajado con IA para desarrollar software. Venía de usar agentes, arneses de ejecución y OpenSpec para definir tareas. Volver a un intercambio de uno a uno por chat me hizo ruido al principio. Me costó recuperar el ritmo porque estaba acostumbrado a que el agente reuniera parte del contexto del proyecto. El primer intercambio lo dejó claro. Pensé que el asistente podía leer el documento desde el IDE y acabé pegando los requisitos para que los tuviera completos.

Una vez que empecé a pasarle el contexto de cada cambio, encontré un ritmo que me funcionó. Diría que obtuve buenos resultados en unas ocho a diez ocasiones. Es una estimación de mi experiencia, sin un conteo formal de turnos. Creo que mi experiencia previa ayudó a elegir qué archivo compartir, dónde poner un límite y cuándo acompañar la petición con el mensaje exacto de un error. Por ejemplo, cuando falló la compilación, el log identificó las rutas y los tipos que tenía que revisar. Así pude pedir una corrección concreta y repetir el mismo comando.

Hubo dos ocasiones en las que sentí que mi intención no quedó reflejada. En RF-01 tuve que volver a aclarar que quería Tailwind y shadcn/ui para el diseño. Después tuve que señalar que la pantalla todavía carecía del botón de borrado que esperaba. En ambos casos me funcionó describir lo que veía y lo que quería encontrar al volver a abrir la pantalla. También aprendí a precisar las palabras que yo daba por entendidas. "Recuperar una revisión" podía significar verla, cargarla para editar o guardarla de inmediato. Acordar ese comportamiento antes de pedir código me ahorró una corrección posterior.

La decisión que más influyó en el editor fue separar el borrador de la versión guardada. Puedo escribir y ver el formato, decidir cuándo conservar un cambio y exportar desde un estado conocido. Esa distinción también me dio una forma concreta de evaluar el resultado. Si tengo un borrador abierto y descargo un documento, sé con qué versión debo comparar el archivo. El guardado, la vista previa, la exportación y la organización de notas funcionaron en los recorridos que reporté. Con eso logré lo que quería para esta primera versión y el resultado cumplió mis expectativas.

Si retomara el proyecto, empezaría por documentar el comportamiento del historial con un guardado idéntico, una restauración como borrador y dos versiones que pueda comparar. Durante la actividad cambié el criterio inicial sobre cuándo crear revisiones, así que dejaría esa decisión escrita junto al código de la versión que se prueba. También distinguiría desde el inicio la evidencia de implementación de la evidencia en el navegador. Una captura del diff me sirve para explicar qué pedí. Para demostrar qué ocurrió al guardar o al exportar, necesito observar la pantalla o abrir el archivo resultante.

## 5. Acceso al código y ejecución

**Tabla 4**

*Material e instrucciones para reproducir la aplicación*

| Elemento                       | Datos                                                                                                                                                                                                                       |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Código fuente                  | Proyecto `unir-gen-ai-actividad`, versión de paquete 0.1.0. [Repositorio GitHub](https://github.com/toonchavez8/unir-gen-ai-actividad). La visibilidad pública queda por confirmar al preparar la entrega.                  |
| Cierre local de la Actividad 1 | `401d3bc` (13 de diciembre de 2026). Es el commit que registra los ajustes de lint y compilación.                                                                                                                           |
| Dependencias                   | `package.json` y `package-lock.json`. Entorno de partida documentado con Windows, PowerShell, Node.js 24.22.3 y npm 11.19.1.                                                                                                |
| Base                           | `editor.db` en la raíz del proyecto. El README registrado en el chat indica que las migraciones versionadas llegan a `0003_tearful_banshee.sql`, que crea `document_links`.                                                 |
| Arranque                       | Desde la raíz del código entregado, instalar con `npm ci`, aplicar las migraciones y arrancar Next.js. La dirección local habitual es `http://localhost:3000`.                                                              |
| Demo documentada               | [Editor Markdown en Railway](https://editor-markdown-production.up.railway.app/). El README indica que el acceso requiere una credencial de demostración. Las comprobaciones de este informe corresponden al entorno local. |
| Primer recorrido               | Crear "Notas de clase" y "Lecturas". En "Notas de clase", guardar "Versión uno" y después "Versión dos". Escribir un tercer texto sin guardar y comparar la vista previa, el historial y la exportación.                    |

Para reproducir el cierre local desde una copia limpia uso estos comandos en la raíz del proyecto, con `401d3bc` seleccionada.

~~~powershell
npm ci
npx drizzle-kit migrate
npm run dev
~~~

Abro la dirección que imprime Next.js. Si el puerto 3000 está ocupado, uso el puerto que aparezca en la terminal. La base SQLite se crea con las migraciones y los documentos de demostración se agregan desde la interfaz. En la revisión de la demo, `npm run dev` ejecuta las migraciones al arrancar mediante `predev`. Los resultados de compilación y análisis estático que reporto se obtuvieron en mi entorno de trabajo.

## Referencias

Universidad Internacional de La Rioja. (s. f.). *Actividad 1. Desarrollo de aplicaciones con asistentes de programación basados en IA* [Consigna y rúbrica de la asignatura]. [Documento de la actividad](psuiadesoft02_act1.md)

## Anexo A

*Registro de interacciones y comprobaciones*

Usé ChatGPT para generar y revisar código durante el desarrollo y como apoyo en la redacción de este borrador a partir de mis notas y evidencias. El registro conserva los mensajes de la actividad tal como se exportaron el 13 de diciembre de 2026. Los números de línea se refieren a la copia local. [Conversación completa](chat-export-acordar-flujo-interactivo.md) · [Conversación compartida](https://chatgpt.com/s/cx_6b1f80bf9a588191962a008dd2dd9df2)

**I-01. Revisión de requisitos** (líneas 28 a 55 y 240 a 280). Pedí "Revisa RF-01 a RF-09 conservando sus IDs". En su respuesta, el asistente indicó que "se exporta el título y el contenido de la última versión guardada, incluso si el borrador difiere". La especificación y el mensaje de inicio se conservan por separado. [Documento inicial](Documento-Inicial-Editor-Markdown.md) · [Primer prompt](Prompt-01-Revision-de-requisitos.md)

**I-02. Interfaz e historial** (líneas 1505 a 1540, 1648 a 1664 y 2070 a 2105). Para la interfaz pedí "en lugar de utilizar CSS puro, quiero que estés aprovechando Tailwind y ChatCN componentes" y después precisé "shadcn en lugar de chat cn". En el historial, mi elección fue "Mostrar las tres más recientes, pero guardar todo el historial". Para RF-09 confirmé "Sí, mostrar B como vínculo entrante al abrir A" (líneas 2421 a 2431).

**I-03. Correcciones y repetición** (líneas 1553 a 1596, 4435 a 4456 y 5352 a 5400). Compartí primero el error al crear un archivo y después pedí corregir los fallos de tipos con el log de compilación. El asistente señaló que "documentId sigue siendo nullable dentro de funciones asíncronas, y TypeScript infiere undefined en las uniones de atributos que devuelven los transformadores de sanitize-html". En la última ejecución registré "Listo, nuestro build ya compila, también agrégalo al readme".

**Verificación manual y análisis estático** (línea 3698 y líneas 4243 a 4253). En el chat confirmé "Ya probé la aplicación, los recorridos para guardar, vista previa, exportación, eso ya quedó". También reporté que el arrastre, la persistencia de carpetas y las relaciones funcionaban. El resultado de Biome quedó registrado como `Checked 53 files in 16ms. No fixes applied.`.

## Anexo B

*Especificación, secuencia de trabajo y registro de ejecución*

### Qué pedía la actividad

La consigna pedía definir y desarrollar una aplicación web funcional, solicitar al asistente el código y las correcciones, y documentar los intercambios, las comprobaciones y las limitaciones. La rúbrica distribuye los 10 puntos entre definición inicial (2), instrucciones al asistente (2,5), funcionalidad (2,5), documentación y análisis (2) y presentación (1). La entrega combina el informe en PDF con el código fuente, las dependencias y el acceso a la aplicación o sus instrucciones de arranque.

### Especificación y decisiones de la entrega

La especificación del 11 de diciembre de 2026 definió el guardado explícito. Al cambiar de nota con un borrador pendiente, el editor ofrece guardar, descartar o seguir editando. La vista previa procesa el borrador tras una pausa breve y descarta respuestas atrasadas. Para exportar se lee la versión guardada. En el desarrollo incorporé descargas en Markdown y una página que abre el diálogo de impresión para generar PDF.

Separé el contenido de las notas de su organización. Una carpeta cambia la ubicación de la nota, mientras que un vínculo conserva los IDs de origen y destino. En la interfaz, A → B se consulta como una referencia entrante a A al abrir B. También amplié el alcance previsto de carpetas planas para admitir subcarpetas. Para las revisiones acordé conservar todo el historial y mostrar tres entradas recientes. En esta versión, cada guardado explícito crea una revisión. El criterio para los guardados idénticos se retomó en la Actividad 2 y se comprobó con una prueba específica.

### Contratos de la aplicación

**Tabla B1**

*Operaciones que conectan el editor con su API*

| Operación | Ruta | Estado que consulta o modifica |
| --- | --- | --- |
| Crear y listar notas | `POST /api/documents` y `GET /api/documents` | Crea una nota con título inicial o lista las notas existentes. |
| Abrir, guardar o eliminar | `GET`, `PUT` y `DELETE /api/documents/[id]` | Abre por ID, persiste título y cuerpo o elimina la nota y los registros asociados. |
| Previsualizar | `POST /api/preview` | Convierte el borrador en HTML para mostrarlo mientras se escribe. |
| Consultar el historial | `GET /api/documents/[id]/revisions` | Devuelve las revisiones recientes. Cargar una revisión en el editor todavía requiere un guardado explícito. |
| Exportar | `GET /api/documents/[id]/export?format=html` | Devuelve el último título y cuerpo persistidos. El selector permite usar también Markdown o impresión. |
| Organizar | `/api/folders` y `/api/documents/[id]/folder` | Guarda carpetas y la ubicación de cada nota. |
| Crear o consultar relaciones | `/api/documents/[id]/links` y `/api/documents/[id]/backlinks` | Guarda vínculos dirigidos y muestra las referencias entrantes de la nota consultada. |

### Secuencia de trabajo con el asistente

Primero compartí los requisitos y pedí una revisión antes de generar el código. La instrucción fue "Revisa RF-01 a RF-09 conservando sus IDs. Devuelve una tabla con requisito, prioridad, precondición, acción y resultado observable." En ese paso pedí además distinguir cambios de vista y de nota, guardado, revisiones y descarga.

Después avancé por incrementos. Empecé con la biblioteca, los documentos y SQLite. Seguí con el editor, el atajo de guardado y la vista previa. Luego precisé la exportación y el historial. Cerré con carpetas y vínculos. Para pedir una corrección, compartí la acción, el resultado que esperaba y el error de la terminal. Así pude volver a ejecutar el mismo comando después del cambio.

### Extractos de terminal

El intercambio de cierre conserva esta salida del análisis estático.

~~~text
> biome check --max-diagnostics=100
Checked 53 files in 16ms. No fixes applied.
~~~

La compilación posterior a la corrección de tipos incluyó las siguientes líneas. El registro completo también enumera las rutas de la aplicación y de la API.

~~~text
> next build
▲ Next.js 16.5.1 (Turbopack)
✓ Compiled successfully in 2.1s
Running TypeScript ...
Finished TypeScript in 477ms ...
✓ Generating static pages using 15 workers (7/7) in 353ms
~~~

### Material de consulta

Los textos completos se conservan como respaldo de las decisiones transcritas en el informe. [Documento inicial](Documento-Inicial-Editor-Markdown.md) · [Guía](Guia-Actividad-01.md) · [Primer prompt](Prompt-01-Revision-de-requisitos.md) · [Consigna y rúbrica](psuiadesoft02_act1.md)
