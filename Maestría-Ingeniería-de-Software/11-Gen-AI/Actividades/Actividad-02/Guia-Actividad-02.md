# Guía paso a paso para la Actividad 02

El objetivo es comprobar con pruebas automatizadas que el editor Markdown de la Actividad 01 conserva el trabajo del usuario. En esta actividad importa distinguir cuatro cosas: lo que estás escribiendo, lo que ya guardaste, lo que quedó en el historial y lo que sale en la exportación.

[Consigna y rúbrica oficiales](psuiadesoft02_act2.md) · [Plantilla del informe en Word](Plantilla-Entregable-Actividad-02.docx) · [Guía de la Actividad 01](../Actividad-01/Guia-Actividad-01.md)

## Cómo usar estos prompts

Abre **otra conversación en modo chat**. Pega el **Prompt 01** completo al inicio y sigue con un prompt por paso. Si cambias de conversación, vuelve a pegar el Prompt 01 y adjunta la matriz aprobada y los archivos de la última versión que comprobaste. Sustituye los campos entre corchetes con tus datos reales.

**El asistente genera código. Nosotros lo revisamos, lo copiamos, instalamos las dependencias, arrancamos el servidor y ejecutamos todas las pruebas.** El asistente puede proponer comandos y analizar las salidas que le pasemos. Durante la actividad no le pedimos que ejecute comandos, levante servicios, interactúe con el navegador ni declare que un caso pasó sin nuestra evidencia.

Guarda el texto exacto de los prompts aplicados y los extractos relevantes de las respuestas. Numera las interacciones como `I-01`, `I-02`, etc. La numeración corresponde a tus intercambios reales. Puedes usar más de un intercambio para un mismo paso.

## Estado del proyecto al revisar la guía

Revisión documental del **13 de diciembre de 2026**. Se inspeccionaron los archivos del repositorio. En esta revisión de la guía no se ejecutaron pruebas.

| Punto de partida | Lo que consta en el repositorio |
| --- | --- |
| Revisión | Rama `testing` limpia en `cfa2879`, en el mismo commit que `main`. Conserva ese hash como referencia si parte de la Actividad 01. Registra por separado el hash que termines probando. |
| Stack | Next.js 16.5.1 con App Router, React 19.3.1 y TypeScript. Usa npm y `package-lock.json`. El README registra Node.js 24.22.3 y npm 11.19.1. Anota las versiones de tu propia ejecución. |
| Persistencia | SQLite con Drizzle ORM y `better-sqlite3`. En local usa `./editor.db`. En Railway usa `/data/editor.db`. `npm run dev` y `npm start` aplican las migraciones antes de arrancar. |
| Markdown | `src/lib/markdown-renderer.ts` utiliza `markdown-it`, `highlight.js` para JavaScript y `sanitize-html`. La vista previa recibe el borrador y la exportación lee la versión guardada. |
| Acceso | La [demo de Railway](https://editor-markdown-production.up.railway.app/) pide autenticación HTTP básica. El desarrollo local puede arrancar sin `EDITOR_AUTH_SHA256`. Si la prueba requiere autenticación, usa una credencial ficticia que solo exista en el entorno de pruebas. |
| Suite | `package.json` declara arranque, migración, compilación, lint y formato. Todavía no declara scripts ni dependencias para una suite automatizada. La Actividad 02 consiste en construirla. |

### Decisiones que afectan las aserciones

- **RF-07 exige que un guardado idéntico no agregue una revisión.** La lectura del código actual muestra que `PUT /api/documents/[id]` registra una revisión nueva aunque el título y el cuerpo sean iguales. Es una discrepancia detectada al revisar el código. El caso **T-09** debe exigir que el historial quede igual. Si falla cuando lo ejecutemos, conservaremos ese resultado y pediremos la corrección en un intercambio separado.
- El historial sirve las **tres revisiones más recientes**. Para contar todas, consulta la base temporal en modo lectura o prepara un caso donde el límite no oculte el defecto. **Cargar como borrador** modifica el editor y requiere un guardado explícito para persistir.
- Las carpetas se muestran como un árbol y pueden anidarse. Para RF-08, comprueba dónde aparece la nota y qué `folderId` queda guardado. El alcance base no depende de que exista un selector de filtros separado.
- Los vínculos actuales se consultan como **referencias entrantes**. Si enlazas A → B, al abrir B aparece A como origen. Valida la relación por ID tras renombrar y documenta cualquier diferencia con el recorrido descrito en RF-09.
- RF-06 se evalúa con la descarga **HTML**. Markdown y la opción de imprimir o guardar como PDF pueden cubrirse aparte. La ruta con `format=pdf` devuelve HTML preparado para imprimir.
- Los resultados de compilación, lint, autenticación y persistencia que ya se comprobaron durante la Actividad 01 sirven de contexto. Para la Actividad 02 registra tu propia ejecución de la suite.

### Mapa de archivos y contratos

| Flujo | Punto de entrada real |
| --- | --- |
| Crear y listar | `POST /api/documents` crea la nota con título provisional y sin cuerpo. `GET /api/documents` lista las notas. |
| Abrir, guardar y eliminar | `GET /api/documents/[id]`, `PUT /api/documents/[id]` con `{title, body}` y `DELETE /api/documents/[id]`. |
| Vista previa | `POST /api/preview` con `{documentId, markdown, requestId}`. Devuelve HTML, el ID de la nota y el ID de la petición. El cliente controla el orden y cancela peticiones anteriores. |
| Historial y exportación | `GET /api/documents/[id]/revisions` y `GET /api/documents/[id]/export?format=html`. |
| Carpetas | `GET /api/folders`, `POST /api/folders` con `{name, parentId}` y `PATCH /api/folders/[id]` con `{parentId}`. Para mover una nota, `PATCH /api/documents/[id]/folder` con `{folderId}`. `null` devuelve la nota a «Sin carpeta». |
| Vínculos | `POST /api/documents/[id]/links` con `{targetId}`, `GET /api/documents/[id]/backlinks` y `DELETE /api/documents/[id]/backlinks/[sourceId]`. En las dos últimas, `id` corresponde a la nota destino. |
| Base y migraciones | `src/lib/db/path.mjs`, `src/lib/db/index.ts`, `src/lib/db/schema.ts`, `scripts/migrate.mjs` y `drizzle/`. |
| Interfaz y acceso | `src/app/page.tsx`, `src/components/editor/`, `src/proxy.ts` y `src/lib/editor-auth.ts`. |

## Paso 1. Abre el chat y fija la versión

**Prepara.** Ten a mano la consigna, los RF de la Actividad 01, el README, el manifiesto y el árbol del repositorio. Si trabajas desde un ZIP, identifica su versión. Si trabajas con Git, puedes consultar `git status --short --branch` y `git rev-parse HEAD` tú mismo.

### Prompt 01 · Encuadre para un chat nuevo

~~~text
Voy a preparar las pruebas de la Actividad 02 sobre mi editor Markdown. La revisión de partida es [hash o ZIP] en [rama]. Trabajo en [sistema, shell, versión de Node.js y versión de npm]. Adjunto la consigna, los requisitos RF-01 a RF-09, el README y los archivos que identifican el stack y las rutas.

Trabajemos en modo chat. Puedes generar código, configuración, scripts, comandos y documentación. Nosotros aplicamos los cambios, arrancamos la app, ejecutamos todas las pruebas y te compartimos las salidas. No ejecutes comandos ni pruebas, no uses el navegador y no edites archivos por tu cuenta. Cuando te pida código, devuelve el contenido completo de cada archivo nuevo o modificado y su ruta. Si necesitas ver otro archivo, pídeme ese archivo.

Redacta en español claro y directo. Si tienes disponible la skill human-writing, úsala para que las instrucciones y las explicaciones suenen naturales.

En esta primera respuesta identifica la versión, los puntos de entrada reales y las funciones con mayor riesgo de pérdida de datos. Distingue lo que puedes confirmar leyendo archivos de lo que tendremos que comprobar nosotros. Por ahora no generes la suite.
~~~

**Avanza cuando** la respuesta identifique la línea base, el alcance inicial y los archivos que falta compartir.

## Paso 2. Decide qué pruebas entran en la entrega

| Caso | Requisito y nivel                | Prioridad                | Qué debe comprobar                                                                                                                                         |
| ---- | -------------------------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| T-01 | RF-01 · API                      | Alta                     | Crea A y B, guarda textos distintos y comprueba lista, IDs y contenido de cada nota.                                                                       |
| T-02 | RF-02 · API/SQLite               | Alta                     | Guarda título y cuerpo. Cierra y vuelve a iniciar el proceso con el mismo archivo temporal y reabre la nota.                                               |
| T-03 | RF-02 · API                      | Alta                     | Un título vacío o de solo espacios se rechaza. Los datos guardados y el historial se conservan.                                                            |
| T-04 | RF-03, RF-07, RF-09 · API/SQLite | Alta                     | Al borrar B desaparecen su documento, sus revisiones y sus vínculos entrantes y salientes. A sigue accesible.                                              |
| T-05 | RF-05 · Unitaria                 | Media                    | Un encabezado, una lista, un enlace HTTP/HTTPS y un bloque JavaScript producen el formato esperado. Un lenguaje desconocido conserva el código legible.    |
| T-06 | RF-05 · Unitaria                 | Alta                     | El HTML escrito se muestra como texto. Destinos como una URL relativa o `mailto:` quedan sin enlace activo.                                                |
| T-07 | RF-05, RF-07 · API               | Alta                     | Previsualizar un borrador distinto devuelve su HTML y conserva el título, cuerpo e historial guardados.                                                    |
| T-08 | RF-06 · API                      | Alta                     | La descarga HTML anuncia un archivo y contiene la última versión guardada aunque exista un borrador distinto.                                              |
| T-09 | RF-07 · API/SQLite               | Alta                     | Crear registra la revisión 1. Cambiar el cuerpo o solo el título agrega una revisión por cambio. Repetir el mismo título y cuerpo conserva el historial.   |
| T-10 | RF-08 · API                      | Media                    | Asignar una carpeta a una nota y devolverla a «Sin carpeta» cambia el `folderId` persistido de forma comprobable.                                          |
| T-11 | RF-09 · API                      | Media                    | En A → B, B muestra la referencia entrante de A. Renombrar una nota conserva el vínculo por ID y quitarlo elimina solo esa relación.                       |
| T-12 | RF-09 · API                      | Media                    | Duplicado, autorreferencia y destino inexistente se rechazan. La relación válida permanece intacta.                                                        |
| T-13 | RF-04, RF-05 · Navegador         | Alta                     | Se puede alternar entre edición, dividido y vista previa. El borrador permanece y el código se ve resaltado.                                               |
| T-14 | RF-02 · Navegador                | Alta                     | Guardar por atajo persiste el contenido. Si el guardado se rechaza, el aviso aparece y el borrador sigue editable.                                         |
| T-15 | RF-03 · Navegador                | Alta                     | Cancelar conserva la nota. Confirmar elimina la nota seleccionada y conserva las demás.                                                                    |
| T-16 | RF-06, RF-07 · Navegador         | Alta                     | El historial muestra una versión anterior. Con otro borrador sin guardar, el HTML descargado corresponde a la última versión guardada.                     |
| T-17 | RF-05 · Navegador                | Media                    | Retrasar de forma controlada una petición de vista previa y escribir otro texto deja en pantalla el resultado más reciente.                                |
| T-18 | Acceso a la demo · HTTP          | Alta si entra en alcance | Un servidor local con una credencial ficticia devuelve `401` sin ella o si es incorrecta. Con la credencial válida se abre el editor y se consulta su API. |


### Prompt 02 · Ajusta la matriz

~~~text
Adjunto la matriz de partida, los RF aprobados y los contratos que revisamos. Quiero una matriz que nos diga qué observar cuando ejecutemos cada prueba. Para cada caso devuelve ID, requisito, prioridad y motivo, nivel, preparación, acción, resultado esperado y cómo se verificará. Separa los casos opcionales.

Conserva T-09 como prueba de aceptación. Si guardo dos veces el mismo título y cuerpo, el segundo guardado debe dejar intacto el historial. El código actual parece agregar una revisión: registra la discrepancia como hallazgo pendiente de ejecución. No adaptes la expectativa para que el caso pase ni cambies la app en este paso.

Distingue la expectativa aprobada del comportamiento que solo hemos leído en código. Si una parte de RF-08 o RF-09 no coincide con la interfaz actual, deja la diferencia explícita. Termina con la matriz para que la revisemos. Todavía no generes ni ejecutes pruebas.
~~~

**Avanza cuando** cada caso tenga un resultado comprobable y exista una decisión sobre T-18, T-19 y las diferencias de alcance.

## Paso 3. Genera el entorno de pruebas

**Propuesta.** Usa Jest para funciones puras, Playwright para el navegador y peticiones HTTP a una instancia real de Next.js para integración. El asistente puede proponer otro reparto de herramientas si justifica cómo respetará el stack y el aislamiento. Consulta las guías de Jest y Playwright de la versión instalada, en `node_modules/next/dist/docs/app/guides/testing/`, antes de adoptar una configuración.

### Prompt 03 · Genera configuración, scripts y un caso mínimo

~~~text
Adjunto package.json, package-lock.json, tsconfig.json, next.config.ts, AGENTS.md, la matriz y los archivos de base y migraciones. Compartiré también las guías de Jest y Playwright incluidas en la versión de Next.js instalada si no puedes consultarlas.

Genera la configuración y los scripts para Jest, integración HTTP y Playwright en Windows con PowerShell y npm. Primero entrégame un caso mínimo para cada grupo. Quiero comprobar que el runner descubre los tests, que Next.js responde y que Chromium abre el editor local. Indica qué comandos debemos ejecutar después de aplicar los archivos.

Cada caso que escribe en SQLite debe usar un directorio temporal propio o un servidor aislado con un reinicio de datos explícito. El servidor de pruebas debe arrancar en loopback, con un puerto asignado para esa ejecución. Las migraciones, las peticiones y las comprobaciones de SQLite tienen que usar el mismo archivo temporal. Si se prueba un reinicio, los dos procesos de ese caso deben usar ese mismo archivo.

Todavía no existe una variable genérica para elegir cualquier archivo de SQLite. Revisa src/lib/db/path.mjs y propón cómo aislarlo: una copia desechable del proyecto con su propia base, o un ajuste explícito y revisable para recibir una ruta temporal. Si propones ese ajuste, explica cómo quedará impedido que una prueba use editor.db de trabajo o Railway. Deja que aprobemos el ajuste antes de generar el cambio de la app.

Devuelve configuración, fixtures, código, scripts y comandos completos por ruta. Incluye cómo se cierran los procesos y dónde quedan los logs y descargas. No instales dependencias ni ejecutes las comprobaciones.
~~~

**Avanza cuando** esté claro cómo distinguir la base normal de la temporal. En PowerShell anota la ruta real que abrió el servidor. No borres ni reutilices tu `editor.db`. Las pruebas nunca deben apuntar al dominio de Railway ni a `/data/editor.db`.
![[Pasted image 20261213180229.png]]

### Evidencia de aislamiento recuperada

El manifiesto de T-02 registra la carpeta temporal, el archivo SQLite y la versión de Node.js de la ejecución en `007770e`. También confirma que la copia excluyó archivos `.env` y que no heredó las variables de Railway. El paso 6 incluye la comprobación de que ambos procesos abrieron la misma base. [Manifiesto del entorno T-02](attachments/actividad-02-007770e/T-02-entorno.json).

## Paso 4. Comprueba la instalación antes de generar toda la suite

**Hazlo tú.** Aplica los archivos que aprobaste, instala las dependencias y ejecuta solo los casos mínimos. Guarda el comando, las versiones, la salida y la ruta temporal. Si falla, pasa la salida al asistente con este prompt.
``
### Prompt 04 · Revisa la prueba de arranque

~~~text
Apliqué [archivos] y ejecuté [comando exacto] en [revisión, sistema y versiones]. Esta es mi salida: [pega el log y el resultado]. La base que abrió el servidor fue [ruta] y usé el puerto [puerto].

Dime si la evidencia alcanza para confirmar que se descubrieron los casos, arrancó la app y quedó aislada la base. Si falta una comprobación, dame el comando exacto para que yo la haga. Si encontraste un problema de configuración, explica la causa probable y devuélveme los archivos completos que deba cambiar. Yo repito la ejecución.
~~~

**Avanza cuando** tú hayas ejecutado los casos mínimos y registrado evidencia de aislamiento y arranque.


### Evidencia de arranque recuperada

- Chromium abrió el editor local aislado en la ejecución de `npm run test:playwright`. [Salida de Playwright](attachments/actividad-02-007770e/playwright-local.log).
- El smoke HTTP de la ejecución en `007770e` agotó su plazo de 120 segundos, también en la repetición focalizada. El servidor registró la migración y el lanzamiento de Next. La captura anterior del paso 5 conserva el smoke HTTP que sí pasó. [Salida de la repetición](attachments/actividad-02-007770e/http-smoke-retry.log) · [Registro de preparación del servidor](attachments/actividad-02-007770e/smoke-http-servidor.log).

![[attachments/actividad-02-007770e/smoke-chromium.png]]

## Paso 5. Genera las pruebas unitarias del renderizador

### Prompt 05 · Formato y contenido permitido

~~~text
Genera T-05 y T-06. Adjunto src/lib/markdown-renderer.ts, package.json y la configuración de Jest aprobada. Usa renderMarkdown con datos escritos para cada caso. Estas pruebas deben poder correr sin Next.js ni una base SQLite.

Comprueba lo que importa del HTML: encabezado, lista, enlaces HTTP y HTTPS, resaltado de un bloque JavaScript y texto escapado cuando el lenguaje no se reconoce. Incluye HTML literal escrito en Markdown y destinos que no deben resultar clicables. Evita comparar espacios, el HTML entero o detalles de marcado sin valor para el requisito.

Devuelve los archivos completos, los IDs cubiertos y los comandos para ejecutar solo estas unitarias. Yo ejecuto los tests y te paso la salida.
~~~

**Avanza cuando** las aserciones comprueben estructura o texto observable, y tengas el primer resultado real.

![[Pasted image 20261213181547.png]]

### Evidencia de Jest recuperada

`npm run test:jest` ejecutó un caso y pasó. El smoke ejercita `makeExportFilename` y confirma que Jest descubre y ejecuta código TypeScript del proyecto. T-05 y T-06 siguen sin pruebas unitarias en esta revisión. [Salida guardada de Jest](attachments/actividad-02-007770e/jest.log).

## Paso 6. Genera las integraciones de guardado, borrado e historial

### Prompt 06 · Comprueba qué queda en SQLite

~~~text
Genera T-01 a T-04 y T-09. revisa los Route Handlers de documentos e historial, el esquema, las migraciones y el entorno temporal que ya ejecutamos. genera la Prueba a través de HTTP. Puedes consultar las tablas del archivo temporal en modo lectura para comprobar las eliminaciones en cascada y contar todas las revisiones.

Para T-02 haz una separación real de procesos: guarda mediante el primero, ciérralo, inicia el segundo con la misma base temporal y recupera la nota por ID. Para T-04 crea vínculos que entren y salgan de B, borra B y verifica qué se conserva y qué desaparece.

En T-09 cubre revisión inicial, cambio de cuerpo y cambio de título. Separa el caso del guardado idéntico: toma los datos ya guardados, repite el mismo PUT y exige que no cambien la cantidad de revisiones ni su versión más reciente. Mantén la aserción aunque hayas leído que el código actual incumple el requisito. No simules el guardado con un mock y no lo marques como omitido. No corrijas la app todavía.

Entrégame los archivos completos y un comando para ejecutar T-09 por separado. Yo correré el grupo y conservaré la salida del caso tal como se observe.
~~~

**Avanza cuando** hayas guardado evidencia de la primera ejecución. Si T-09 falla, conserva esa salida antes de pedir la corrección en el paso 10.
![[Pasted image 20261213182750.png]]

![[Pasted image 20261213182820.png]]

```bash
npm run test:http

> unir-gen-ai-actividad@0.1.0 test:http
> node --test --test-concurrency=1 tests/integration/http-smoke.test.cjs tests/integration/documents.test.cjs tests/integration/revisions.test.cjs

✔ T-01 crea, lista y abre A y B por sus propios IDs (51098.025ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-01-9b49f511
ℹ SQLite: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-01-9b49f511\project\editor.db
✔ T-02 recupera título y Markdown en un segundo proceso con la misma SQLite (96849.5242ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-02-1208d9bf
ℹ SQLite: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-02-1208d9bf\project\editor.db
ℹ Procesos consecutivos 44024 y 39132; SQLite C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-02-1208d9bf\project\editor.db
✔ T-03 rechaza títulos vacíos y de espacios y conserva datos e historial (74715.1212ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-03-1293cf1e
ℹ SQLite: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-03-1293cf1e\project\editor.db
✔ T-04 borra B, todas sus revisiones y sus vínculos, y conserva A, C y A → C (63784.8866ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-04-fe54153a
ℹ SQLite: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-04-fe54153a\project\editor.db
✔ Next responde en loopback y consulta la SQLite aislada (60931.7307ms)
✔ T-09a registra revisión inicial y agrega una por cambio de cuerpo o solo título (70500.022ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-09a-f87ec9d7
ℹ SQLite: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-09a-f87ec9d7\project\editor.db
✖ T-09b un PUT idéntico conserva la cantidad total de revisiones y la última versión (63643.4187ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-09b-9af7c27c
ℹ SQLite: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-09b-9af7c27c\project\editor.db
ℹ PUT idéntico: antes={"count":4,"latestVersion":4} después={"count":5,"latestVersion":5}
ℹ tests 7
ℹ suites 0
ℹ pass 6
ℹ fail 1
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 481863.3002

✖ failing tests:

test at tests\integration\revisions.test.cjs:62:1
✖ T-09b un PUT idéntico conserva la cantidad total de revisiones y la última versión (63643.4187ms)
  AssertionError [ERR_ASSERTION]: Un PUT idéntico debe conservar el total de revisiones y su última versión.
  + actual - expected

    {
  +   count: 5,
  +   latestVersion: 5
  -   count: 4,
  -   latestVersion: 4
    }

      at TestContext.<anonymous> (F:\07_Projects\unir-gen-ai-actividad\tests\integration\revisions.test.cjs:93:10)
      at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
      at async Test.run (node:internal/test_runner/test:1389:7)
      at async Test.processPendingSubtests (node:internal/test_runner/test:960:7) {
    generatedMessage: false,
    code: 'ERR_ASSERTION',
    actual: { count: 5, latestVersion: 5 },
    expected: { count: 4, latestVersion: 4 },
    operator: 'deepStrictEqual',
    diff: 'simple'
  }
```


### Evidencia de guardado e historial recuperada

En la corrida completa sobre `007770e`, T-01 a T-04 y T-09a pasaron. En T-02, los procesos `23324` y `24808` abrieron el mismo archivo SQLite temporal. En T-04 desaparecieron B, sus revisiones y sus vínculos, y se conservó A → C. [Salida HTTP](attachments/actividad-02-007770e/http-local.log) · [Reinicio de T-02](attachments/actividad-02-007770e/T-02-reinicio.jsonl) · [Comprobaciones de T-04](attachments/actividad-02-007770e/T-04-borrado.jsonl).

T-09b reprodujo el fallo de la salida original de este paso. El PUT con el mismo título y cuerpo respondió, pero la consulta a SQLite cambió de `{"count":4,"latestVersion":4}` a `{"count":5,"latestVersion":5}`. [Comprobaciones de SQLite de T-09b](attachments/actividad-02-007770e/T-09b-revisiones.jsonl).

## Paso 7. Genera las integraciones de vista previa, exportación, carpetas y vínculos

### Prompt 07 · Distingue borrador, guardado y relaciones

~~~text
Genera T-07, T-08 y T-10 a T-12 con la base temporal aprobada. Adjunto las rutas de vista previa, exportación, carpetas, links y backlinks, y los tests de integración ya generados.

Usa textos que pueda identificar a simple vista: «Versión uno», «Versión dos» y «Borrador sin guardar». Comprueba que POST /api/preview representa el borrador y conserva el estado persistido. En GET /api/documents/[id]/export?format=html verifica la descarga y el contenido de la versión guardada. Asegúrate de que el borrador no aparezca en el archivo.

En carpetas, comprueba el cambio de folderId y la vuelta a null. En vínculos, respeta la dirección A → B y consulta las referencias entrantes en B. Comprueba que renombrar no rompe el ID, que quitar el vínculo no borra notas y que las solicitudes inválidas no alteran la relación válida.

Si T-18 o T-19 están aprobados, genéralos como casos separados. Para autenticación, usa exclusivamente una credencial local ficticia. Para carpetas, incluye ciclos y borrado según el efecto que defina el contrato. Devuélveme los archivos completos, los IDs y los comandos. Yo ejecuto el grupo.
~~~

**Avanza cuando** los casos validen tanto la respuesta como los datos que deben permanecer o cambiar.
![[Pasted image 20261213190433.png]]

![[Pasted image 20261213190443.png]]

![[Pasted image 20261213190505.png]]


### Evidencia de vista previa, exportación, carpetas y vínculos recuperada

| Caso | Resultado observado | Archivo guardado |
| --- | --- | --- |
| T-07 | La vista previa representó el borrador y conservó el documento y el historial guardados. | [Comprobaciones de T-07](attachments/actividad-02-007770e/T-07-vista-previa.jsonl) |
| T-08 | El HTML descargado contenía la Versión 2 guardada y excluía el borrador. | [HTML descargado](attachments/actividad-02-007770e/T-08-version-2.html) |
| T-10 | `folderId` se guardó con la carpeta y volvió a `null` al desasignar la nota. | [Comprobaciones de carpeta](attachments/actividad-02-007770e/T-10-carpetas.jsonl) |
| T-11 y T-12 | El vínculo sobrevivió al cambio de nombre. Las solicitudes inválidas dejaron intacta la relación válida. | [Relación por ID](attachments/actividad-02-007770e/T-11-vinculo.jsonl) · [Validaciones](attachments/actividad-02-007770e/T-12-validaciones.jsonl) |
| T-18 | El editor y la API devolvieron `401` sin credencial o con una incorrecta y `200` con la credencial ficticia válida. | [Salida del caso de acceso](attachments/actividad-02-007770e/auth-local.log) · [Estados HTTP registrados](attachments/actividad-02-007770e/T-18-estados-http.jsonl) |

## Paso 8. Genera y ejecuta las pruebas de navegador

### Prompt 08 · Prueba los recorridos con Playwright

~~~text
Genera T-13 a T-17 con Playwright. Adjunto src/app/page.tsx, los componentes del editor, la matriz y el arranque local aislado. Usa los roles y las etiquetas que existen en el código, como «Modo de vista», «Contenido Markdown de la nota» y «Ver historial de versiones». Si un control no tiene un nombre estable, explícame qué selector propones y por qué.

Comprueba los tres modos, el guardado con Ctrl+S en Windows, su efecto tras recargar y la conservación del borrador ante un rechazo controlado. Cubre cancelar y confirmar un borrado, abrir el historial y descargar el HTML de la última versión guardada mientras existe un borrador diferente.

Para T-17 controla el orden de las respuestas de vista previa. Escribe dos borradores distinguibles y comprueba que, cuando termina el flujo, aparece el segundo. Usa esperas basadas en un estado observable. Las trazas, capturas y descargas deben asociarse con el ID del caso.

Devuelve tests, configuración y comandos completos. Yo instalo el navegador, arranco Next.js en el entorno de pruebas y ejecuto los escenarios. Si algo queda como comprobación manual, identifícalo aparte.
~~~

**Avanza cuando** la ejecución use el servidor local de pruebas y puedas relacionar cada captura o traza con un caso de la matriz. Si el entorno no permite automatizar un flujo, conserva el límite y registra una comprobación manual solo si la realizaste.

![[Pasted image 20261213195400.png]]


```bash
npm run test:playwright:editor -- --list
npm run test:playwright:editor

> unir-gen-ai-actividad@0.1.0 test:playwright:editor
> playwright test --config playwright.config.cjs editor-flows.spec.cjs history-exports.spec.cjs --list

Listing tests:
  editor-flows.spec.cjs:7:1 › T-13 alterna los tres modos y conserva el borrador con JavaScript resaltado
  editor-flows.spec.cjs:45:1 › T-14 guarda con Control+S, persiste tras recargar y conserva el borrador ante un rechazo
  editor-flows.spec.cjs:94:1 › T-15 cancelar conserva B y confirmar elimina solo B
  editor-flows.spec.cjs:123:1 › T-17 la respuesta del primer borrador llega al final y se conserva el segundo
  history-exports.spec.cjs:11:1 › T-16 consulta una revisión y exporta HTML, Markdown y PDF de la última guardada
Total: 5 tests in 2 files

> unir-gen-ai-actividad@0.1.0 test:playwright:editor
> playwright test --config playwright.config.cjs editor-flows.spec.cjs history-exports.spec.cjs

Running 5 tests using 1 worker

  ✓  1 tests\playwright\editor-flows.spec.cjs:7:1 › T-13 alterna los tres modos y conserva el borrador con JavaScript resaltado (5.4s)
[T-13] SQLite C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-13-c970fc5e\project\editor.db
[T-13] Logs F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-13-c970fc5e
  ✘  2 tests\playwright\editor-flows.spec.cjs:45:1 › T-14 guarda con Control+S, persiste tras recargar y conserva el borrador ante un rechazo (5.2s)
[T-14] SQLite C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-14-93175c3b\project\editor.db
[T-14] Logs F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-14-93175c3b
  ✓  3 tests\playwright\editor-flows.spec.cjs:94:1 › T-15 cancelar conserva B y confirmar elimina solo B (9.7s)
[T-15] SQLite C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-15-da869b5a\project\editor.db
[T-15] Logs F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-15-da869b5a
  ✓  4 tests\playwright\editor-flows.spec.cjs:123:1 › T-17 la respuesta del primer borrador llega al final y se conserva el segundo (5.8s)
[T-17] SQLite C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-17-03fa5775\project\editor.db
[T-17] Logs F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-17-03fa5775
  ✓  5 tests\playwright\history-exports.spec.cjs:11:1 › T-16 consulta una revisión y exporta HTML, Markdown y PDF de la última guardada (13.1s)
[T-16] SQLite C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-16-c2fd01b2\project\editor.db
[T-16] Logs F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-16-c2fd01b2

  1) tests\playwright\editor-flows.spec.cjs:45:1 › T-14 guarda con Control+S, persiste tras recargar y conserva el borrador ante un rechazo

    Error: expect(locator).toContainText(expected) failed

    Locator: getByRole('alert')
    Expected substring: "T-14 · rechazo controlado del guardado"
    Error: strict mode violation: getByRole('alert') resolved to 2 elements:
        1) <div role="alert" class="fixed bottom-5 right-5 z-[80] flex max-w-[calc(100vw-2.5rem)] items-center gap-4 rounded-md border border-destructive/60 bg-card px-4 py-3 text-sm shadow-xl">…</div> aka getByText('T-14 · rechazo controlado del')
        2) <div role="alert" aria-live="assertive" id="__next-route-announcer__"></div> aka locator('[id="__next-route-announcer__"]')

    Call log:
      - Expect "toContainText" getByRole('alert') with timeout 15000ms
      - waiting for getByRole('alert')

      78 |     await bodyInput(page).press("Control+s");
      79 |     expect((await rejected).status()).toBe(503);
    > 80 |     await expect(page.getByRole("alert")).toContainText("T-14 · rechazo controlado del guardado");
         |                                           ^
      81 |     await expect(bodyInput(page)).toBeEnabled();
      82 |     await expect(bodyInput(page)).toHaveValue(draftBody);
      83 |     await expect(titleInput(page)).toHaveValue(draftTitle);
        at F:\07_Projects\unir-gen-ai-actividad\tests\playwright\editor-flows.spec.cjs:80:43

    attachment #1: T-14-entorno (application/json) ─────────────────────────────────────────────────
    artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\attachments\T-14-entorno-2f1e7356cc62135716bec654f028a094a4642a75.json
    ────────────────────────────────────────────────────────────────────────────────────────────────

    attachment #2: screenshot (image/png) ──────────────────────────────────────────────────────────
    artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\test-failed-1.png
    ────────────────────────────────────────────────────────────────────────────────────────────────

    attachment #3: T-14-estado-final (image/png) ───────────────────────────────────────────────────
    artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\attachments\T-14-estado-final-c91dcd96ae8f6b8ff0ca6d530285ee649cea2f45.png
    ────────────────────────────────────────────────────────────────────────────────────────────────

    attachment #4: video (video/webm) ──────────────────────────────────────────────────────────────
    artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\video.webm
    ────────────────────────────────────────────────────────────────────────────────────────────────

    Error Context: artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\error-context.md

    attachment #6: trace (application/zip) ─────────────────────────────────────────────────────────
    artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\trace.zip
    Usage:

        npx playwright show-trace artifacts\playwright\test-results\editor-flows-T-14-guarda-c-fe12c-el-borrador-ante-un-rechazo\trace.zip

    ────────────────────────────────────────────────────────────────────────────────────────────────

  1 failed
    tests\playwright\editor-flows.spec.cjs:45:1 › T-14 guarda con Control+S, persiste tras recargar y conserva el borrador ante un rechazo
  4 passed (8.2m)

To open last HTML report run:

  npx playwright show-report artifacts\playwright\report
```


```bash
 npm run test:playwright:manual

> unir-gen-ai-actividad@0.1.0 test:playwright:manual
> node scripts/start-isolated-editor.cjs

Abre el editor de pruebas en http://127.0.0.1:58880
Abre T-16 manual · Versión 2 y escribe Borrador sin guardar sin guardarlo.
Guarda el PDF y las capturas de la comprobación en F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-16-manual-38ef4a20\downloads
SQLite de este entorno: C:\Users\FoodLovers\AppData\Local\Temp\unir-gen-ai-actividad-test-runs\t-16-manual-38ef4a20\project\editor.db
Pulsa Ctrl+C en esta terminal al terminar para cerrar Next.


```

![[Pasted image 20261213200006.png]]

![[Pasted image 20261213200022.png]]

![[Pasted image 20261213200036.png]]

### Evidencia automatizada de navegador recuperada

La corrida completa aprobó T-15 y T-17. T-13 y T-16 agotaron el tiempo de preparación en esa corrida y pasaron al repetirlos. T-14 se detuvo en el selector del aviso después del `503` simulado. [Salida de la corrida completa](attachments/actividad-02-007770e/playwright-local.log) · [Salida de la repetición de T-13 y T-16](attachments/actividad-02-007770e/playwright-retry-sibling.log).

| Caso                                             | Evidencia                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| T-13 · Modos del editor y resaltado              | [Captura de la repetición](attachments/actividad-02-007770e/T-13-estado-final.png) · [Traza aprobada](attachments/actividad-02-007770e/T-13-traza.zip)                                                                                                                                                                                                         |
| T-14 · Guardado y rechazo                        | [Traza del fallo](attachments/actividad-02-007770e/T-14-traza.zip) · [Contexto del selector](attachments/actividad-02-007770e/T-14-error-context.md) · [Consulta posterior de SQLite](attachments/actividad-02-007770e/t14-sqlite-final.json)                                                                                                                  |
| T-15 · Cancelar y confirmar borrado              | [Captura final](attachments/actividad-02-007770e/T-15-estado-final.png) · [Traza](attachments/actividad-02-007770e/T-15-traza.zip)                                                                                                                                                                                                                             |
| T-16 · Historial y exportaciones                 | [Captura final](attachments/actividad-02-007770e/T-16-estado-final.png) · [Traza aprobada](attachments/actividad-02-007770e/T-16-traza.zip) · [HTML](attachments/actividad-02-007770e/T-16-version-2.html) · [Markdown](attachments/actividad-02-007770e/T-16-version-2.md) · [PDF generado por Chromium](attachments/actividad-02-007770e/T-16-version-2.pdf) |
| T-17 · Respuestas de vista previa fuera de orden | [Captura final](attachments/actividad-02-007770e/T-17-estado-final.png) · [Traza](attachments/actividad-02-007770e/T-17-traza.zip)                                                                                                                                                                                                                             |

En T-14, la captura recoge el borrador, los cambios pendientes y el aviso de rechazo. La consulta posterior confirmó el título y el cuerpo guardados, con las revisiones `3, 2, 1`. La aserción de edición tras el rechazo sigue pendiente.

![[attachments/actividad-02-007770e/T-14-estado-final.png]]

La captura siguiente corresponde a la página imprimible de la prueba automatizada T-16. Los archivos y capturas de la comprobación manual del equipo conservan sus referencias arriba.

![[attachments/actividad-02-007770e/T-16-pagina-imprimible.png]]

## Paso 9. Revisa los fallos que ya tienen evidencia

### Ejecución de contraste del 13 de diciembre de 2026

Codex ejecutó las pruebas automatizadas por petición del equipo sobre `testing`, commit `007770e`, en Windows con PowerShell, Node.js `26.3.0` y npm `11.16.0`. Cada servidor de prueba usó una copia temporal con su propia SQLite. Esta ejecución se registra aparte de las salidas y capturas que el equipo ya dejó en los pasos anteriores. La impresión manual de T-16 conserva la evidencia del paso 8.

En esa comprobación anterior, las capturas muestran un borrador pendiente, la página de impresión y el Markdown descargado. El directorio `artifacts/test-runs/t-16-manual-38ef4a20/downloads/` contiene el PDF, el HTML y el Markdown guardados por el equipo.

Los nuevos logs están en `artifacts/activity-02-run-007770e/`, desde la raíz del repositorio. Los manifiestos del entorno y las comprobaciones de SQLite están en `artifacts/test-runs/<id>/`.

| Grupo | Comando | Resultado | Registro |
| --- | --- | --- | --- |
| Jest | `npm run test:jest` | 1 aprobado | `jest.log` |
| Integración HTTP | `npm run test:http` | 10 aprobados (T-01 a T-04, T-07, T-08, T-09a y T-10 a T-12), T-09b fallido y 1 smoke cancelado | `http-local.log` |
| Autenticación local | `npm run test:http:auth` | T-18 aprobado | `auth-local.log`, `t-18-auth-c79d1d5f/` |
| Playwright, grupo completo | `npm run test:playwright` | 3 aprobados. T-14 falló en el selector. T-13 y T-16 quedaron bloqueados durante la preparación. | `playwright-local.log`, `playwright-local-report/` |
| Playwright, repetición focalizada | `npm run test:playwright:editor -- --grep 'T-13 alterna\|T-16 consulta'` | T-13 y T-16 aprobados con la carpeta temporal fuera del repositorio | `playwright-retry-sibling.log`, `playwright-retry-sibling-report/` |
| Smoke HTTP, repetición focalizada | `node --test tests/integration/http-smoke.test.cjs` | Cancelado al agotar los 120000 ms | `http-smoke-retry.log`, `http-smoke-5c3b2270/server.log` |

- **T-09b · RF-07.** El PUT idéntico volvió a aumentar el conteo y la última versión de `4` a `5`. El fallo coincide con la salida del paso 6 y se reproduce en `007770e`. T-09a pasó con los cambios reales de título o cuerpo. La aserción fallida está en `tests/integration/revisions.test.cjs:93`. La evidencia de SQLite se guardó en `artifacts/test-runs/t-09b-3b475e4e/checks.jsonl`.
- **T-14 · RF-02.** El PUT interceptado devolvió `503`. El aviso del editor y `__next-route-announcer__` coincidieron con `getByRole('alert')`. La aserción de la línea 80 detuvo las comprobaciones de edición y persistencia del propio test. La traza y `error-context.md` están en la carpeta de T-14 dentro de `playwright-local-results/`. La captura del estado final muestra el borrador, los cambios pendientes y el aviso. Una consulta posterior a SQLite en modo lectura comparó la nota y el contenido de las revisiones con las respuestas HTTP previas al rechazo. Seguían guardados `T-14 · Versión 2`, su cuerpo y las revisiones `3, 2, 1`. Esta comprobación complementaria consta en `t14-sqlite-final.json`. La capacidad de editar tras el rechazo queda por repetir en Playwright.
- **Preparación de T-13 y T-16.** La primera corrida local agotó el límite de 180000 ms del fixture `app`. Un intento focalizado apuntó la carpeta temporal dentro del repositorio y la copia se rechazó. Con una carpeta temporal hermana en `F:` ambos pasaron sin cambios en los tests. T-16 produjo el archivo `T-16-version-2.pdf` de 17789 bytes, el HTML y el Markdown de la última versión guardada en `playwright-retry-sibling-results/`.
- **Smoke HTTP.** El grupo HTTP y la repetición focalizada agotaron el plazo de 120000 ms antes de completar el smoke. En ambos registros se aplicaron las migraciones y se lanzó Next. Esta comprobación queda bloqueada en la revisión de contraste. La captura previa del paso 5 conserva la ejecución en la que sí pasó.

Los primeros intentos dentro del entorno aislado tuvieron problemas de arranque. Playwright primero buscó Chromium en un almacén vacío. Al apuntar al navegador instalado, Chromium con ventana se cerró al iniciarse. En autenticación, Turbopack recibió `Access is denied (os error 5)` al renombrar su caché. Las repeticiones usaron el entorno local de Windows y el Chromium instalado. Esos intentos de arranque se conservan aparte en `playwright.log`, `playwright-browser-cache.log` y `auth.log`.

La captura del paso 5 muestra el smoke unitario, que ejercita `makeExportFilename`. El commit verificado aún tiene pendientes las pruebas unitarias T-05 y T-06. El caso opcional T-19 tampoco tiene una prueba automatizada en esta revisión. Las comprobaciones HTTP de vista previa y los escenarios de navegador tienen su propia evidencia.

### Prompt 09A · Diagnostica T-09b y T-14

~~~text
Estoy preparando la entrega de la Actividad 02 en la rama testing. Adjunto la salida del paso 6, la de Playwright del paso 8 y la repetición automatizada que figura debajo. Usa la skill human-writing y escribe en español directo.

En T-09b repetimos un PUT con el mismo título y cuerpo guardados. SQLite pasó de count=4 y latestVersion=4 a count=5 y latestVersion=5. El requisito RF-07 exige que el historial permanezca intacto. Contrasta el antes y después con tests/integration/revisions.test.cjs y src/app/api/documents/[id]/route.ts. Identifica la operación que explica el cambio.

En T-14 el PUT interceptado devolvió el 503 que preparaba la prueba. La aserción de tests/playwright/editor-flows.spec.cjs se detuvo porque getByRole("alert") encontró tanto el aviso con «T-14 · rechazo controlado del guardado» como __next-route-announcer__. La captura muestra el borrador y el aviso. Adjunto también t14-sqlite-final.json: una consulta posterior en modo lectura confirmó el título, el cuerpo y las tres revisiones guardadas. Indica dónde se detuvo Playwright, qué respalda esa evidencia complementaria y qué sigue pendiente de comprobar al repetir el caso.

Devuélveme una ficha por caso con la aserción, el resultado observado, el origen del problema y el archivo que conviene revisar. Usa el 503 como dato preparado por el test. Deja el parche para el paso 10. Trabajamos en modo chat: te adjunto la evidencia y tú la analizas sin ejecutar comandos.
~~~

### Prompt 09B · Revisa los tiempos de preparación

~~~text
T-13 y T-16 pasaron en la ejecución de cinco casos del paso 8. En la nueva ejecución de la suite completa, ambos dieron «Fixture "app" timeout of 180000ms exceeded during setup». El smoke HTTP también se detuvo antes de responder y tiene un límite de 120000 ms. Adjunto los logs de las dos suites, los run.json, los fixtures, el harness y los resultados de las repeticiones focalizadas. Usa human-writing.

Identifica qué llegó a ocurrir entre la copia de dependencias, la migración, el arranque de Next y la primera respuesta HTTP. Dime qué parte quedó sin comprobar y qué demostró la repetición. La carpeta temporal debe quedar fuera del repositorio para que la copia no intente copiarse dentro de sí misma. Si sigue bloqueado, propone un cambio pequeño y medible para el arranque. Mantén las aserciones de los dos casos. Dame el comando focalizado y dime qué salida compartir. Yo ejecuto y registro la comprobación.
~~~

## Paso 10. Pide los cambios en dos intercambios

Guarda el resultado original de cada caso antes de aplicar un cambio. Pide el arreglo de RF-07 y el ajuste del localizador por separado para poder revisar y repetir cada uno con su evidencia.

### Prompt 10A · Corrige el guardado con el mismo título y cuerpo

~~~text
RF-07 falló en T-09b en la línea base 007770e. Con el mismo título y cuerpo, SQLite cambió de {count: 4, latestVersion: 4} a {count: 5, latestVersion: 5}. Adjunto el log, tests/integration/revisions.test.cjs, el handler PUT de src/app/api/documents/[id]/route.ts y AGENTS.md. Usa human-writing para explicar el cambio.

Genera la corrección en el handler. Tras validar la petición y obtener la nota dentro de la transacción, devuelve la nota existente si su título y cuerpo ya coinciden. Conserva sus datos, updatedAt y todas las revisiones. Cuando cambie alguno de esos campos, conserva la actualización y el registro de la revisión en la misma transacción. Mantén el contrato de respuesta, incluida la nota inexistente, y las aserciones actuales de T-09a y T-09b. Consulta la documentación local de Next.js que indique AGENTS.md antes de proponer el código.

Dame el archivo completo, su ruta y los comandos de repetición. Empezaré con npm run test:http:t09 y después correré npm run test:http para revisar también guardado, previsualización y exportación. Yo aplico el cambio, ejecuto las pruebas y guardo el antes y después.
~~~

### Prompt 10B · Ajusta el selector del aviso en T-14

~~~text
Quiero corregir T-14 en tests/playwright/editor-flows.spec.cjs. El PUT simulado devolvió 503. Playwright encontró dos alertas al evaluar getByRole("alert"): el aviso del editor con «T-14 · rechazo controlado del guardado» y el anunciador de Next.js. Adjunto la traza, el test y src/components/editor/error-toast.tsx. Usa human-writing para explicar el cambio en pocas líneas.

Acota el selector al aviso esperado por su rol y su texto, y comprueba que se vea. Conserva el rechazo 503 y las comprobaciones posteriores: campos editables, título y cuerpo del borrador, cambios pendientes, una petición rechazada y estado guardado e historial intactos. Usa un selector que identifique un único aviso por su contenido. El cambio debe quedar en el archivo de prueba.

Devuélveme el archivo completo. Yo repetiré npm run test:playwright:editor -- --grep "T-14 guarda" y, si llega al final, correré npm run test:playwright. Si aparece otro fallo, conservaré esa traza y te pasaré la aserción que se detuvo.
~~~


Preparé las dos pruebas contra el renderizador real:

- [T-05](F:/07_Projects/unir-gen-ai-actividad/tests/unit/markdown-format.test.cjs) comprueba encabezado, lista, enlaces HTTP/HTTPS, resaltado JavaScript y código de lenguaje desconocido.
- [T-06](F:/07_Projects/unir-gen-ai-actividad/tests/unit/markdown-policy.test.cjs) comprueba HTML literal y destinos no permitidos.

Ajusté Jest para transformar las dependencias ESM con el compilador ya instalado.

## Paso 11. Repite las pruebas en la revisión de entrega

Registra la revisión que ejecutes después de aplicar cambios. Corre cada grupo por separado para obtener las cuatro salidas aunque falle un caso. `test:all` encadena comandos con `&&` y deja fuera el grupo independiente de autenticación.

```powershell
npm run test:jest
npm run test:http
npm run test:http:auth
npm run test:playwright
```


```bash
  unir-gen-ai-actividad  testing  export TEST_APP_TEMP_ROOT='F:/07_Projects/.unir-actividad-02-tmp'

npm run test:all

> unir-gen-ai-actividad@0.1.0 test:all
> npm run test:jest && npm run test:http && npm run test:http:auth && npm run test:playwright

> unir-gen-ai-actividad@0.1.0 test:jest
> jest --config jest.config.cjs --runInBand

 PASS  tests/unit/markdown-format.test.cjs
 PASS  tests/unit/runner-smoke.test.cjs
 PASS  tests/unit/markdown-policy.test.cjs

Test Suites: 3 passed, 3 total
Tests:       3 passed, 3 total
Snapshots:   0 total
Time:        0.413 s, estimated 1 s
Ran all test suites.

> unir-gen-ai-actividad@0.1.0 test:http
> node --test --test-concurrency=1 tests/integration/http-smoke.test.cjs tests/integration/documents.test.cjs tests/integration/revisions.test.cjs tests/integration/preview-export.test.cjs tests/integration/folders-links.test.cjs

[t-01-ae4b8f14] copy-project start
[t-01-ae4b8f14] copy-project end 482ms
[t-01-ae4b8f14] copy-dependencies start
[t-01-ae4b8f14] copy-dependencies end 184357ms
[t-01-ae4b8f14] migrations start
[t-01-ae4b8f14] migrations end 1394ms
[t-01-ae4b8f14] next-process start
[t-01-ae4b8f14] first-http start
[t-01-ae4b8f14] first-http end 21723ms
[t-02-7cd34af6] copy-project start
[t-02-7cd34af6] copy-project end 1943ms
[t-02-7cd34af6] copy-dependencies start
[t-02-7cd34af6] copy-dependencies end 246044ms
[t-02-7cd34af6] migrations start
[t-02-7cd34af6] migrations end 2648ms
[t-02-7cd34af6] next-process start
[t-02-7cd34af6] first-http start
✔ T-01 crea, lista y abre A y B por sus propios IDs (211034.1892ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-01-ae4b8f14
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-01-ae4b8f14\project\editor.db
[t-02-7cd34af6] first-http end 28459ms
[t-02-7cd34af6] migrations start
[t-02-7cd34af6] migrations end 490ms
[t-02-7cd34af6] next-process start
[t-02-7cd34af6] first-http start
[t-02-7cd34af6] first-http end 3456ms
[t-03-aee3da48] copy-project start
[t-03-aee3da48] copy-project end 4129ms
[t-03-aee3da48] copy-dependencies start
[t-03-aee3da48] copy-dependencies end 176475ms
[t-03-aee3da48] migrations start
[t-03-aee3da48] migrations end 1314ms
[t-03-aee3da48] next-process start
[t-03-aee3da48] first-http start
✔ T-02 recupera título y Markdown en un segundo proceso con la misma SQLite (287523.7579ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-02-7cd34af6
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-02-7cd34af6\project\editor.db
ℹ Procesos consecutivos 34372 y 35624; SQLite F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-02-7cd34af6\project\editor.db
[t-03-aee3da48] first-http end 21357ms
[t-04-d2fa07de] copy-project start
[t-04-d2fa07de] copy-project end 833ms
[t-04-d2fa07de] copy-dependencies start
[t-04-d2fa07de] copy-dependencies end 249282ms
[t-04-d2fa07de] migrations start
[t-04-d2fa07de] migrations end 1434ms
[t-04-d2fa07de] next-process start
[t-04-d2fa07de] first-http start
✔ T-03 rechaza títulos vacíos y de espacios y conserva datos e historial (206787.1253ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-03-aee3da48
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-03-aee3da48\project\editor.db
[t-04-d2fa07de] first-http end 21975ms
✔ T-04 borra B, todas sus revisiones y sus vínculos, y conserva A, C y A → C (279508.9722ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-04-d2fa07de
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-04-d2fa07de\project\editor.db
[t-10-de2aac9f] copy-project start
[t-10-de2aac9f] copy-project end 2790ms
[t-10-de2aac9f] copy-dependencies start
[t-10-de2aac9f] copy-dependencies end 202652ms
[t-10-de2aac9f] migrations start
[t-10-de2aac9f] migrations end 1155ms
[t-10-de2aac9f] next-process start
[t-10-de2aac9f] first-http start
[t-10-de2aac9f] first-http end 21478ms
[t-10-de2aac9f] migrations start
[t-10-de2aac9f] migrations end 524ms
[t-10-de2aac9f] next-process start
[t-10-de2aac9f] first-http start
[t-10-de2aac9f] first-http end 3620ms
[t-11-cadbc821] copy-project start
[t-11-cadbc821] copy-project end 479ms
[t-11-cadbc821] copy-dependencies start
[t-11-cadbc821] copy-dependencies end 198905ms
[t-11-cadbc821] migrations start
[t-11-cadbc821] migrations end 1528ms
[t-11-cadbc821] next-process start
[t-11-cadbc821] first-http start
✔ T-10 persiste folderId en Apuntes y lo devuelve a null (240047.2083ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-10-de2aac9f
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-10-de2aac9f\project\editor.db
[t-11-cadbc821] first-http end 21087ms
[t-12-8c0ef32d] copy-project start
[t-12-8c0ef32d] copy-project end 2089ms
[t-12-8c0ef32d] copy-dependencies start
[t-12-8c0ef32d] copy-dependencies end 225209ms
[t-12-8c0ef32d] migrations start
[t-12-8c0ef32d] migrations end 1298ms
[t-12-8c0ef32d] next-process start
[t-12-8c0ef32d] first-http start
✔ T-11 mantiene A → B por ID tras renombrar y quita solo ese vínculo (228302.9449ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-11-cadbc821
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-11-cadbc821\project\editor.db
[t-12-8c0ef32d] first-http end 23396ms
✔ T-12 rechaza duplicado, autorreferencia y destino inexistente sin alterar A → B (260558.7232ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-12-8c0ef32d
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-12-8c0ef32d\project\editor.db
[http-smoke-2b99f0a4] copy-project start
[http-smoke-2b99f0a4] copy-project end 5553ms
[http-smoke-2b99f0a4] copy-dependencies start
[http-smoke-2b99f0a4] copy-dependencies end 192148ms
[http-smoke-2b99f0a4] migrations start
[http-smoke-2b99f0a4] migrations end 1297ms
[http-smoke-2b99f0a4] next-process start
[http-smoke-2b99f0a4] first-http start
[http-smoke-2b99f0a4] first-http end 22949ms
✔ Next responde en loopback y consulta la SQLite aislada (223460.0011ms)
[t-07-7a21e0cc] copy-project start
[t-07-7a21e0cc] copy-project end 482ms
[t-07-7a21e0cc] copy-dependencies start
[t-07-7a21e0cc] copy-dependencies end 213899ms
[t-07-7a21e0cc] migrations start
[t-07-7a21e0cc] migrations end 1220ms
[t-07-7a21e0cc] next-process start
[t-07-7a21e0cc] first-http start
[t-07-7a21e0cc] first-http end 28161ms
[t-08-9afdfea4] copy-project start
[t-08-9afdfea4] copy-project end 1223ms
[t-08-9afdfea4] copy-dependencies start
[t-08-9afdfea4] copy-dependencies end 246343ms
[t-08-9afdfea4] migrations start
[t-08-9afdfea4] migrations end 1279ms
[t-08-9afdfea4] next-process start
[t-08-9afdfea4] first-http start
✔ T-07 POST /api/preview representa el borrador y conserva documento e historial (248959.1624ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-07-7a21e0cc
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-07-7a21e0cc\project\editor.db
[t-08-9afdfea4] first-http end 22556ms
✔ T-08 GET export HTML descarga Versión 2 y excluye el borrador sin guardar (280522.8448ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-08-9afdfea4
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-08-9afdfea4\project\editor.db
ℹ HTML descargado: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-08-9afdfea4\downloads\version-2.html
[t-09a-5da56ce7] copy-project start
[t-09a-5da56ce7] copy-project end 1536ms
[t-09a-5da56ce7] copy-dependencies start
[t-09a-5da56ce7] copy-dependencies end 209191ms
[t-09a-5da56ce7] migrations start
[t-09a-5da56ce7] migrations end 1222ms
[t-09a-5da56ce7] next-process start
[t-09a-5da56ce7] first-http start
[t-09a-5da56ce7] first-http end 21511ms
[t-09b-6da47286] copy-project start
[t-09b-6da47286] copy-project end 653ms
[t-09b-6da47286] copy-dependencies start
[t-09b-6da47286] copy-dependencies end 224911ms
[t-09b-6da47286] migrations start
[t-09b-6da47286] migrations end 1200ms
[t-09b-6da47286] next-process start
[t-09b-6da47286] first-http start
✔ T-09a registra revisión inicial y agrega una por cambio de cuerpo o solo título (237130.5666ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-09a-5da56ce7
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-09a-5da56ce7\project\editor.db
[t-09b-6da47286] first-http end 21018ms
✔ T-09b un PUT idéntico conserva la cantidad total de revisiones y la última versión (251757.8736ms)
ℹ Artefactos: F:\07_Projects\unir-gen-ai-actividad\artifacts\test-runs\t-09b-6da47286
ℹ SQLite: F:\07_Projects\.unir-actividad-02-tmp\unir-gen-ai-actividad-test-runs\t-09b-6da47286\project\editor.db
ℹ PUT idéntico: antes={"count":4,"latestVersion":4} después={"count":4,"latestVersion":4}
ℹ tests 12
ℹ suites 0
ℹ pass 12
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 2956319.**3838**

```
### Prompt 11 · Cruza la línea base y la repetición

~~~text
Adjunto la ejecución automatizada de la rama testing en 007770e, mis salidas anteriores de los pasos 6 a 8 y, si ya apliqué cambios, el hash y los logs de la repetición. Usa la skill human-writing. Prepara una tabla por caso con requisito, revisión, comando, resultado y referencia al log o captura.

Para T-09 muestra T-09a y T-09b por separado. Registra el conteo y la última versión del PUT idéntico antes y después. Para T-14 indica si la ejecución llegó a comprobar que se conserva el borrador editable y que SQLite quedó igual después del 503. Si solo separamos el selector y falta la repetición, el caso sigue pendiente de verificación.

Mantén separados los smokes, los casos de aceptación y la evidencia manual de impresión. El smoke unitario llama a makeExportFilename y no cubre T-05 ni T-06. Registra ambos como sin caso automatizado en 007770e. Si T-19 está contemplado, pide confirmar su alcance antes de contarlo. Calcula la cobertura de requisitos solo con casos y criterios identificados. Distingue fallo de aserción, fallo de arranque, comprobación parcial y caso sin ejecutar. Usa los resultados de los logs adjuntos.
~~~

| Caso | Revisión y comando | Esperado | Observado | Evidencia |
| --- | --- | --- | --- | --- |
| T-09b · RF-07 | `007770e` · `npm run test:http` | El PUT idéntico conserva la cantidad y versión | Falló. Ambas subieron de `4` a `5`. | `http-local.log` y `t-09b-3b475e4e/checks.jsonl` |
| T-14 · RF-02 | `007770e` · `npm run test:playwright` | El borrador sigue editable y SQLite queda igual tras el 503 simulado | Falló el selector tras el 503. La comprobación posterior confirmó los datos guardados. Queda por ejecutar la edición posterior al rechazo. | `playwright-local.log`, traza de T-14 y `t14-sqlite-final.json` |

## Paso 12. Redacta el README y el informe

### Prompt 12A · Documenta cómo repetir las pruebas

~~~text
Escribe el README de pruebas de la Actividad 02. Adjunto package.json, package-lock.json, el harness, la matriz y los logs. Usa human-writing. Identifica 007770e como revisión de la ejecución de contraste y deja espacio para el hash final si todavía no lo tengo.

Incluye cómo instalar las dependencias y Chromium, dónde confirmar que la SQLite está en la copia temporal, los cuatro comandos automatizados por separado y cómo repetir solo T-09b o T-14. Explica dónde quedan los logs, trazas y descargas. Incluye test:playwright:manual en una sección propia para quien quiera reproducir la impresión manual del paso 8. Explica el límite real de test:all si el script sigue igual.

Dame el README completo. Yo comprobaré los comandos en una copia limpia. Si falta un dato para que alguien repita el trabajo, marca cuál falta. Usa únicamente credenciales ficticias en los ejemplos de autenticación.
~~~

### Prompt 12B · Redacta el informe para la plantilla

~~~text
Ayúdame a escribir el informe de la Actividad 02 con human-writing. Adjunto la rúbrica, la matriz, las capturas que tomé, las salidas de cada suite y los fragmentos de chat que elegí. Conserva las citas de esos intercambios tal como aparecen.

Explica qué riesgos priorizamos y cómo comprobamos cada uno. Usa T-09b para documentar el cambio real en SQLite y T-14 para explicar por qué se detuvo la prueba de navegador y qué queda por comprobar. Si adjunto una repetición posterior, cita su revisión y su resultado. Distingue el PDF generado por Chromium en T-16 de la evidencia manual que ya guardé. Vincula los resultados y las cifras con el log, la revisión o la figura correspondiente.

Devuélveme el texto para la plantilla. Deja explícitos los casos sin implementación o con comprobaciones pendientes. Yo reviso el informe y exporto el PDF.
~~~

## Paso 13. Revisa la entrega con una copia limpia

Sigue el README en otra carpeta y guarda la salida de los comandos que ejecutes. Abre el PDF y confirma que cada referencia a una captura o log resuelve desde la entrega.

### Prompt 13 · Comprueba que la entrega se pueda reproducir

~~~text
Adjunto el inventario del repositorio o ZIP, la revisión final, el README, la matriz, el informe y mis salidas de la copia limpia. Revisa la entrega con la consigna y la rúbrica. Usa human-writing. Dime qué debe recibir quien evalúa para repetir los casos y dónde falta una referencia o un archivo.

Contrasta primero T-09b y T-14 con sus logs de línea base y repetición. Revisa también que T-05 y T-06 no se den por cubiertos con el smoke, que T-18 tenga registro propio y que la evidencia manual se identifique por separado. Comprueba que los totales del PDF coincidan con la matriz y los resultados adjuntos.

Devuélveme los ajustes concretos de entrega con su archivo o sección. Usa los resultados que adjunto. Yo haré los cambios finales y comprobaré el PDF.
~~~

### Entrega

- PDF con alcance, resultados, capturas, logs, transcripciones relevantes y conclusiones.
- Código de pruebas en repositorio o ZIP, con la revisión base identificada, manifiesto y lockfile.
- README con comandos reproducibles, aislamiento de SQLite y ubicación de resultados.
- Registros de ejecución generados por nosotros. Si quedan fallos u omisiones, aparecen como tales.

| Criterio | Puntos | Qué debe poder comprobar quien evalúa |
| --- | --- | --- |
| C1. Identificación y prioridad | 2 | Qué riesgos cubre la matriz y por qué tienen esa prioridad. |
| C2. Comunicación con IA | 2,5 | Qué le pedimos al asistente, qué cambió tras una salida real y qué ejecutamos nosotros. |
| C3. Cobertura y calidad | 2,5 | Qué requisitos comprueba cada caso, qué resultados espera y cómo aísla sus datos. |
| C4. Documentación y resultados | 2 | Qué pasó en la revisión ejecutada y dónde está la evidencia de cada resultado. |
| C5. Organización | 1 | Cómo reproducir el entorno y localizar la suite, dependencias e informe. |


### chat

https://chatgpt.com/s/cx_6b1f7e391bcc81919f16cb0096d27733


