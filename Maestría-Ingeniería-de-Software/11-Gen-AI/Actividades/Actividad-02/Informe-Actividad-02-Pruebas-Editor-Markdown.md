# Generación de pruebas para un editor Markdown con un asistente de IA

Miguel de Jesus Chavez Barragan

Maestría en Ingeniería de Software, Universidad Internacional de La Rioja

Generación de Código de Automatización en Desarrollo de Software con IA

CARLOS RUBERT ESCUDER

14 de diciembre de 2026

---

## 1. De los requisitos a la matriz de pruebas

Partí del editor Markdown que desarrollé en la Actividad 1, en la rama `main`. En el [documento inicial del editor](attachments/Entrega/materiales/Documento-Inicial-Editor-Markdown.pdf) tenía nueve requisitos, desde abrir una nota por su ID hasta relacionarla con otras. La consigna de esta actividad pedía identificar qué funciones necesitaban pruebas y justificar su prioridad (Universidad Internacional de La Rioja, s. f.). Abrí la rama `testing` para trabajar sobre ese editor y usé los mismos identificadores RF en la matriz.

Primero leí cada requisito como una acción que pudiera repetir. Anoté los datos con los que empezaría, lo que haría y lo que tendría que comprobar al final. Por ejemplo, RF-02 hablaba de guardar y conservar el trabajo. Un aviso de **Todo guardado** me decía algo sobre la interfaz. Para verificar la persistencia preparé T-02, que guarda una nota, detiene el servidor y vuelve a abrirla desde otro proceso con la misma base SQLite. T-03 comprueba el rechazo de títulos vacíos. Con T-14 pasé al navegador para comprobar el atajo y lo que ocurre con el borrador cuando falla el guardado.

Decidí la prioridad según el efecto de un fallo. Puse arriba el guardado, el borrado y la exportación, donde perder datos o compartir un borrador tiene consecuencias inmediatas. Para escoger la herramienta me fijé en dónde podía observar el resultado. Jest me permitía comprobar el HTML que devuelve el renderizador. HTTP y SQLite servían para comparar el estado antes y después de una operación. Reservé Chromium para los recorridos que dependen de lo que la persona ve o puede hacer en el editor.

En RF-07 separé dos situaciones que al principio estaban en T-09. T-09a exige que un cambio de título o cuerpo cree una revisión. T-09b repite el mismo guardado y exige que el historial quede igual. El editor de la Actividad 1 registraba una revisión en cada guardado explícito. Mantuve en la matriz la expectativa del requisito inicial para poder comprobar esa diferencia. También agregué T-18 como verificación adicional del acceso local. La suite se concentró en Chromium y dejó fuera otros navegadores y la demo publicada.

**Tabla 1**

*Matriz de requisitos, prioridades y casos*

| Requisito                              | Riesgo y prioridad                                                                                    | Caso y nivel                                                         | Comportamiento esperado                                                                                                                                                            |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RF-01. Crear, listar y abrir           | Alta. Abrir un ID equivocado mezcla el contenido de dos notas.                                        | T-01 · HTTP                                                          | Cada ID recupera el título y cuerpo que se guardaron para su nota.                                                                                                                 |
| RF-02. Guardar y conservar el borrador | Alta. Un rechazo o reinicio puede perder trabajo.                                                     | T-02 y T-03 · HTTP y SQLite. T-14 · Chromium                         | El guardado persiste entre procesos. Se rechaza un título inválido. El atajo guarda y, ante un 503 preparado, se muestra un aviso y permanece el borrador editable.                |
| RF-03. Eliminar con confirmación       | Alta. Un borrado puede dejar datos huérfanos o eliminar notas ajenas.                                 | T-04 · HTTP y SQLite. T-15 · Chromium                                | Cancelar conserva B. Confirmar elimina B, sus revisiones y sus vínculos, y deja disponible lo que no depende de B.                                                                 |
| RF-04. Alternar vistas                 | Alta. Cambiar de vista podría perder cambios pendientes.                                              | T-13 · Chromium                                                      | Los tres modos conservan la nota activa y su borrador.                                                                                                                             |
| RF-05. Previsualizar Markdown          | Alta para el tratamiento de HTML y la escritura accidental. Media para formato y orden de respuestas. | T-05 y T-06 · Jest. T-07 · HTTP. T-13 y T-17 · Chromium              | Se genera el formato previsto, se trata el HTML literal como texto, la vista previa conserva el guardado y una respuesta tardía no sustituye el borrador reciente.                 |
| RF-06. Exportar                        | Alta. Se puede compartir por error un borrador.                                                       | T-08 · HTTP. T-16 · Chromium histórico y comprobación manual         | El HTML contiene la última versión guardada incluso cuando la vista previa muestra otro texto. T-16 también revisa Markdown y PDF.                                                 |
| RF-07. Mantener el historial           | Alta. Las revisiones deben representar cambios y poder consultarse.                                   | T-04, T-07, T-09a y T-09b · HTTP y SQLite. T-16 · Chromium histórico | Crear registra la revisión inicial. Un cambio real agrega una revisión. Repetir el mismo guardado mantiene conteo, última versión y filas. Se puede consultar una revisión previa. |
| RF-08. Organizar en carpetas           | Media. Una nota puede quedar en una ubicación distinta de la indicada.                                | T-10 · HTTP y SQLite                                                 | `folderId` conserva el ID de **Apuntes** hasta mover la nota a **Sin carpeta**, cuando vuelve a `null`.                                                                            |
| RF-09. Relacionar notas                | Media para las operaciones de vínculos. Alta para la limpieza al eliminar una nota.                   | T-04, T-11 y T-12 · HTTP y SQLite                                    | El vínculo conserva sus IDs tras renombrar. Se puede quitar solo esa relación y se rechazan vínculos inválidos sin alterar el existente.                                           |
| Acceso a la demo                       | Caso opcional. Alta dentro del alcance de acceso.                                                     | T-18 · HTTP                                                          | En el editor y en la API, una credencial ausente o incorrecta da 401. La credencial ficticia válida da 200.                                                                        |

*Nota.* RF identifica el requisito del editor y T identifica el caso con el que lo comprobé. Un requisito puede necesitar varios casos para cubrir condiciones distintas.

## 2. Generación y ajuste del entorno con IA

Trabajé con ChatGPT por mensajes en el IDE. Pedí al asistente que generara configuración y casos, y le proporcioné la matriz, los archivos que tocaban cada flujo y las salidas de terminal. En los intercambios de desarrollo yo ejecuté los comandos y compartí los resultados. La guía también conserva una ejecución de contraste que solicité por separado y que fue realizada con Codex. La identifico como E-01 para distinguirla de mis salidas y comprobaciones. Usé también IA como apoyo para ordenar este borrador a partir del chat y las evidencias.

**Tabla 2**

*Configuración del entorno y función de cada herramienta*

| Elemento | Configuración y justificación |
| --- | --- |
| Aplicación y dependencias | Next.js 16.5.1, React 19.3.1, TypeScript y SQLite con Drizzle ORM 0.45.4 y better-sqlite3 13.2.0. El lockfile fija Jest 30.5.2 y Playwright 1.66.0. |
| Sistema y ejecución | Windows. La corrida de contraste usó PowerShell, Node.js 26.3.0 y npm 11.16.0. E-05 usó PowerShell, Node.js 24.22.3, npm 11.19.1 y Chromium 160.0.8195.19. |
| Jest | Comprueba la salida del renderizador real sin levantar Next.js. La configuración transforma con SWC las dependencias ESM que necesita la cadena de `htmlparser2`. |
| Integración HTTP y SQLite | `node --test` usa peticiones reales contra Next.js y consultas de solo lectura para comparar el estado persistido. En T-02, dos procesos consecutivos comparten la misma base del caso. |
| Playwright | Usa Chromium con ventana, un worker y cero reintentos automáticos. Comprueba la interfaz con roles y etiquetas de los controles, y guarda capturas y trazas. |
| Aislamiento y arranque | `isolated-app-server.cjs` crea una copia por caso, fuera del repositorio, con sus dependencias y migraciones. Next.js escucha en loopback en un puerto asignado. La copia excluye la base de trabajo y los archivos `.env*` y el arranque descarta variables de Railway y la autenticación heredada. |
| Registros | El manifiesto `run.json` identifica las rutas y el entorno. `startup.jsonl` recoge tiempos de preparación y primera respuesta. Los resultados HTTP y las consultas de comprobación quedan en `http.jsonl` y `checks.jsonl` cuando el caso los genera. |

### I-01. Entorno e instalación

Pedí empezar con una prueba mínima por grupo. Mi instrucción incluyó "Las migraciones, las peticiones y las comprobaciones de SQLite tienen que usar el mismo archivo temporal". El asistente respondió "Para aislar SQLite elegí una copia del proyecto por caso". Preferí esa opción porque me permitía probar la aplicación con su ruta local habitual y reservar una SQLite propia para cada escenario. El primer intento de cargar el renderizador en Jest se detuvo durante la importación de una dependencia ESM. Pasé por separado un caso de arranque para Jest, otro para HTTP y otro para Chromium. El smoke unitario aprobado llama a `makeExportFilename`. Cuando quise comprobar el formato y la política de enlaces pedí T-05 y T-06 contra el renderizador, con sus propias aserciones. Véanse la Figura 1 y los [extractos del chat](attachments/Entrega/materiales/Intercambios-del-chat.md) (OpenAI, 2026).

### I-02. Diseño de los casos

Para la persistencia escribí "Para T-02 haz una separación real de procesos". En RF-07 pedí "Mantén la aserción aunque hayas leído que el código actual incumple el requisito". El asistente explicó que el historial de la API devuelve solo tres revisiones. Consulté SQLite en modo lectura para comprobar el conteo total y la versión máxima. Esa consulta me permitió distinguir un historial estable de uno que mantiene la misma cantidad de filas visibles porque la API limita su respuesta.

También pedí que el borrado demostrara qué datos sobrevivían. T-04 creó vínculos entrantes y salientes de B, y añadió un vínculo de A a C como control. Después del borrado, el caso comprobó tanto las filas ausentes como la relación que debía quedarse. Abrir la nota, alternar los modos y verificar el aviso de guardado requirió un nivel distinto de prueba. Para eso usé Playwright.

### I-03. Depuración de la aplicación, la prueba y el arranque

**T-09b, aplicación.** Con el mismo título y cuerpo, el PUT respondió y SQLite pasó de cuatro a cinco revisiones. La quinta repetía el contenido de la cuarta. El asistente indicó que el manejador insertaba una revisión en cada solicitud. Pedí conservar la aserción y el código corregido en `testing` compara ambos campos dentro de la transacción. Si coinciden, devuelve la nota existente y conserva su fecha de modificación. Si cambian, actualiza la nota y registra una revisión. La salida posterior muestra conteo y versión máxima de 4 antes y después del PUT idéntico. La comparación está en la sección 4, bajo **Historial de revisiones**.

**T-14, localizador de la prueba.** El 503 era parte del escenario. En el primer contraste, `getByRole("alert")` encontró el aviso del editor y el anunciador de rutas de Next.js. La prueba se detuvo antes de comprobar que pudiera seguir editando. La captura de ese intento conserva el borrador y el aviso. La consulta posterior de solo lectura conserva el mismo título, cuerpo y revisiones 3, 2 y 1. En `testing` se acotó el localizador al aviso que contiene el botón **Cerrar mensaje**. Se mantuvo el 503 y se añadió un adjunto para comparar el estado persistido antes y después. Más tarde confirmé por chat que el caso ya pasaba. El registro de esa repetición posterior es mi confirmación en la conversación. Véase la Figura 2.

En E-05, Playwright completó T-14 tras el ajuste. La prueba confirmó que el atajo guardó la nota, que el rechazo controlado devolvió 503 y que pude seguir editando el borrador. El adjunto de la traza conserva el mismo documento, los mismos campos persistidos y las mismas revisiones 1, 2 y 3 antes y después. [Comparación de T-14 en E-05](attachments/Entrega/evidencias/ejecucion-final/T-14-comprobaciones.json)

**Arranque, entorno.** En varios intentos de Playwright se agotó el tiempo del fixture antes de llegar a las aserciones de T-13 y T-16. El primer reintento apuntó a un temporal dentro del repositorio y la copia se rechazó. Con una carpeta externa, ambos casos pasaron. Pedí medir copia, migración y primera respuesta HTTP por separado. Una medición de T-13 registró 185 147 ms solo copiando dependencias, por encima de los 180 000 ms del fixture de entonces. Se amplió el presupuesto del fixture a 360 000 ms y el límite total del smoke HTTP quedó en 300 000 ms. La espera HTTP propia del arranque quedó en 120 000 ms. La repetición del smoke confirmó la respuesta de Next.js y la consulta a SQLite. [Salida del smoke cancelado](attachments/Entrega/evidencias/contraste/http-smoke-retry.log) · [Log del servidor](attachments/Entrega/evidencias/contraste/smoke-http-servidor.log) · [Diagnóstico y mediciones](attachments/Entrega/materiales/Mediciones-del-arranque.md)

## 3. Ejecución de las pruebas

### Primer contraste y repetición focalizada

El 13 de diciembre solicité una ejecución de contraste en `testing`, identificada como E-01. Los grupos se ejecutaron por separado para conservar la salida de cada uno. Jest ejecutó una prueba de arranque. HTTP aprobó 10 de 12 pruebas. T-09b falló al aparecer una quinta revisión y la comprobación de arranque se canceló. Autenticación aprobó su caso. Playwright reportó 3 de 6 aprobadas. T-13 y T-16 se quedaron en la preparación del entorno y T-14 se detuvo al encontrar dos elementos con el mismo rol. [Jest](attachments/Entrega/evidencias/contraste/jest.log) · [HTTP](attachments/Entrega/evidencias/contraste/http.log) · [Autenticación](attachments/Entrega/evidencias/contraste/autenticacion.log) · [Playwright](attachments/Entrega/evidencias/contraste/playwright.log)

**Figura 1**

*Comprobaciones iniciales de Jest, HTTP y Chromium*

![Terminal con las comprobaciones de arranque de Jest, HTTP y Chromium.](attachments/Entrega/evidencias/contraste/arranque-inicial.png)

*Nota.* La primera prueba de Jest era una comprobación de arranque. Las unitarias T-05 y T-06 se incorporaron después.

**Figura 2**

*Aviso de guardado en el primer intento de T-14*

![Editor con el borrador y el aviso del rechazo controlado.](attachments/Entrega/evidencias/contraste/T-14-estado-final.png)

*Nota.* El aviso y el borrador quedaron visibles. El localizador encontró dos alertas y la ejecución se detuvo antes de comprobar que el borrador siguiera editable.

En E-02 repetí T-13 y T-16 con un directorio temporal fuera del repositorio. Los dos casos terminaron y llegaron a las aserciones del navegador. Por separado repetí el arranque HTTP, que seguía sin completar la primera respuesta dentro del tiempo previsto. [Repetición de Playwright](attachments/Entrega/evidencias/contraste/playwright-repeticion.log) · [Repetición del arranque HTTP](attachments/Entrega/evidencias/contraste/http-smoke-retry.log)

### Ejecución completa en testing

El 14 de diciembre de 2026 solicité una ejecución de `npm run test:all` en una copia limpia de la rama `testing`. E-05 terminó a las 11:58:23, hora de Ciudad de México, después de 18 min 54,8 s. Pasaron **21 de 21 pruebas** y el proceso devolvió **código de salida 0**. El total incluye tres comprobaciones de arranque. T-16 quedó fuera de esta ejecución y conserva sus propias evidencias.

*Extractos de los cuatro grupos en E-05. Se omiten las líneas intermedias.*

~~~text
# Jest
Test Suites: 3 passed, 3 total
Tests:       3 passed, 3 total

# HTTP y SQLite
ℹ tests 12
ℹ pass 12
ℹ fail 0

# Autenticación
ℹ tests 1
ℹ pass 1
ℹ fail 0

# Playwright
5 passed (6.2m)
~~~

El [log de test:all](attachments/Entrega/evidencias/ejecucion-final/test-all.log) reúne la ejecución. Guardé también el [registro de cierre](attachments/Entrega/evidencias/ejecucion-final/resultado.json) y las salidas de [Jest](attachments/Entrega/evidencias/ejecucion-final/jest.log), [HTTP](attachments/Entrega/evidencias/ejecucion-final/http.log), [autenticación](attachments/Entrega/evidencias/ejecucion-final/autenticacion.log) y [Playwright](attachments/Entrega/evidencias/ejecucion-final/playwright.log).

## 4. Qué comprobó cada grupo de pruebas

### Formato y política de enlaces (T-05 y T-06)

En T-05 comprobé que el renderizador generara encabezados, listas, enlaces HTTP y HTTPS, y código JavaScript resaltado. El bloque con un lenguaje desconocido conservó su texto. En T-06 comprobé que el HTML literal se mostrara como texto y que los destinos fuera de la política, como las rutas relativas y `mailto:`, quedaran sin enlace activo. Los dos casos aparecen aprobados en el [log final de Jest](attachments/Entrega/evidencias/ejecucion-final/jest.log).

*Fragmentos de las aserciones de formato y filtrado.*

~~~javascript
// T-05
const headings = elements(tree, "h1");
expect(headings).toHaveLength(1);
expect(content(headings[0])).toBe("Versión 1");
const lists = elements(tree, "ul");
expect(lists).toHaveLength(1);
expect(elements(lists[0], "li").map(content)).toEqual(["Apunte uno", "Apunte dos"]);

// T-06
expect(elements(tree, "script")).toHaveLength(0);
expect(elements(tree, "img")).toHaveLength(0);
const inactiveSpans = elements(tree, "span").map(content);
expect(inactiveSpans).toEqual(expect.arrayContaining([
  "Ruta relativa no permitida",
  "Correo no permitido",
]));
~~~

### Documentos, persistencia y borrado (T-01 a T-04 y T-15)

T-01 creó dos notas y recuperó cada una por su ID. En T-02 los procesos 85660 y 82100 abrieron el mismo archivo SQLite. Al consultar la nota desde el segundo proceso, el título y el cuerpo seguían guardados. T-03 obtuvo HTTP 400 al enviar un título vacío o de espacios y comprobó que la nota y el historial quedaran intactos. T-04 eliminó B y verificó en SQLite que desaparecieron tanto sus revisiones como sus vínculos. A y C conservaron sus datos y el vínculo entre ambas notas. [Ejecución HTTP](attachments/Entrega/evidencias/ejecucion-final/http.log) · [Registro de los dos procesos](attachments/Entrega/evidencias/ejecucion-final/T-02-checks.jsonl) · [Consulta de borrado del contraste](attachments/Entrega/evidencias/contraste/T-04-borrado.jsonl)

*Fragmento de T-02. La prueba comprueba el archivo SQLite que abre el segundo proceso y compara el estado de la nota.*

~~~javascript
assert.ok(Number.isInteger(secondPid));
assert.notEqual(secondPid, firstPid);
assert.equal(fs.realpathSync.native(app.databasePath), firstDatabasePath);
assert.deepEqual(await requestJson(app, documentRoute(saved.id)), saved);
assert.deepEqual(readRevisions(app, saved.id), before);
~~~

Con T-15 repetí la comprobación desde la interfaz. Cancelar conservó B. Al confirmar, B salió de la biblioteca y su ID devolvió 404. La prueba recargó la página, abrió A y volvió a consultar el ID de B. [Traza de T-15](attachments/Entrega/evidencias/ejecucion-final/T-15-traza.zip)

**Figura 3**

*Nota A disponible después de eliminar B en T-15*

![Biblioteca y editor abiertos en la nota A que se conservó después de borrar B.](attachments/Entrega/evidencias/ejecucion-final/T-15-chromium.png)

*Nota.* Captura final de Playwright. La traza registra los pasos de cancelación, confirmación y recarga.

*Comprobaciones de T-01, T-03, T-04 y T-15 sobre la consulta, el rechazo y el borrado.*

~~~javascript
// T-01. Abrir cada nota por ID.
for (const saved of [savedA, savedB]) {
  assert.deepEqual(listed.find((item) => item.id === saved.id), saved);
  assert.deepEqual(await requestJson(app, documentRoute(saved.id)), saved);
}

// T-03. Comparar la nota y su historial después del rechazo.
assert.deepEqual(await requestJson(app, documentRoute(saved.id)), saved);
assert.deepEqual(await requestJson(app, `${documentRoute(saved.id)}/revisions`), beforeApiHistory);
assert.deepEqual(readRevisions(app, saved.id), beforeSqlHistory);

// T-04. Revisar qué filas quedan en SQLite.
assert.deepEqual(bRows, []);
assert.deepEqual(bHistory, []);
assert.deepEqual(remainingLinks, [{ source_id: a.id, target_id: c.id }]);

// T-15. Consultar los datos después de recargar la página.
await page.reload({ waitUntil: "domcontentloaded" });
await openNote(page, a);
await requestJson(app, documentRoute(b.id), { status: 404 });
~~~

### Historial de revisiones (T-09a y T-09b)

T-09a comprobó la revisión inicial y una revisión nueva por cada cambio de cuerpo o título. En T-09b quise saber si guardar exactamente los mismos datos alteraba el historial. En el contraste, SQLite pasó de 4 a 5. En la ejecución final antes y después quedaron **4 revisiones y última versión 4**. La comprobación también compara las filas completas y la respuesta de la API del historial. [SQLite en el contraste](attachments/Entrega/evidencias/contraste/T-09b-revisiones.jsonl) · [SQLite en la ejecución final](attachments/Entrega/evidencias/ejecucion-final/T-09b-checks.jsonl)

*Fragmento de T-09b. Aserciones después de repetir el guardado.*

~~~javascript
assert.deepEqual(after, before, "Un PUT idéntico debe conservar el total de revisiones y su última versión.");
assert.deepEqual(rowsAfter, rowsBefore, "Todas las revisiones deben permanecer intactas.");
assert.deepEqual(apiAfter, apiBefore);
~~~

### Vista previa, modos y exportación HTML (T-07, T-08, T-13 y T-17)

T-07 envió un borrador a la API de vista previa y comparó el estado persistido antes y después. La API devolvió el borrador formateado y conservó la nota y las revisiones. T-08 descargó el HTML de la **Versión 2** con el borrador todavía pendiente. El archivo contenía el título y el texto guardados. [Consulta de vista previa del contraste](attachments/Entrega/evidencias/contraste/T-07-vista-previa.jsonl) · [HTML descargado en E-05](attachments/Entrega/evidencias/ejecucion-final/T-08-version-2.html)

*Fragmentos de integración. La primera aserción compara el estado tras la vista previa. Las siguientes revisan el HTML descargado.*

~~~javascript
assert.deepEqual(after, before,
  "Previsualizar debe conservar título, cuerpo, fechas y todas las revisiones.");

assert.ok(downloadedHtml.includes("<h1>Versión 2</h1>"));
assert.ok(downloadedHtml.includes("<strong>Contenido guardado de la versión 2.</strong>"));
assert.equal(downloadedHtml.includes("Versión 1"), false);
assert.equal(downloadedHtml.includes("Contenido guardado de la versión 1."), false);
assert.equal(downloadedHtml.includes("Borrador sin guardar"), false);
assert.equal(downloadedHtml.includes("Texto exclusivo del borrador."), false);
~~~

En Chromium, T-13 alternó entre edición, vista dividida y vista previa. Al regresar a edición conservó el título y el cuerpo del borrador. La prueba también comprobó el resaltado de JavaScript. En T-17 se entregaron las respuestas al navegador en orden inverso al de las peticiones. El resultado del primer borrador llegó tarde y la vista previa conservó el segundo. [Traza de los tres modos](attachments/Entrega/evidencias/ejecucion-final/T-13-traza.zip) · [Orden registrado en T-17](attachments/Entrega/evidencias/ejecucion-final/T-17-comprobaciones.json) · [Traza de T-17](attachments/Entrega/evidencias/ejecucion-final/T-17-traza.zip)

**Figura 4**

*Borrador conservado al volver al modo edición en T-13*

![Editor con el borrador pendiente y su bloque de código al terminar T-13.](attachments/Entrega/evidencias/ejecucion-final/T-13-chromium.png)

*Nota.* La comprobación del resaltado ocurrió en la vista previa. La captura muestra el regreso a edición.

**Figura 5**

*Segundo borrador visible al terminar T-17*

![Vista previa de Playwright con el encabezado Segundo borrador vigente.](attachments/Entrega/evidencias/ejecucion-final/T-17-chromium.png)

*Nota.* La prueba entregó primero la respuesta 9 y liberó la 7 al final. Quedó visible el borrador de la respuesta 9.

*Aserciones de navegador para comparar el borrador al volver a edición y tras liberar la respuesta atrasada.*

~~~javascript
// T-13
await modes.getByRole("button", { name: "Editar", exact: true }).click();
await expect(bodyInput(page)).toHaveValue(draftBody);
await expect(titleInput(page)).toHaveValue(draftTitle);
await expect(page.getByText("Cambios pendientes", { exact: true })).toBeVisible();
expect(await readDocumentState(app, saved.id)).toEqual(before);

// T-17
await expect(preview.getByRole("heading", { name: "Segundo borrador vigente", exact: true })).toBeVisible();
await expect(preview.getByText("Este resultado debe permanecer.", { exact: true })).toBeVisible();
await expect(preview.getByRole("heading", { name: "Primer borrador retrasado", exact: true })).toHaveCount(0);
await expect(bodyInput(page)).toHaveValue(secondText);
expect(await readDocumentState(app, saved.id)).toEqual(before);
~~~

### Atajo de teclado y rechazo del guardado (T-14)

Primero guardé con `Ctrl+S` y recargué el editor para comprobar la versión persistida. Volví a editar y preparé un rechazo HTTP 503. Después del aviso pude seguir escribiendo. El título, el cuerpo guardado y las tres revisiones se conservaron en SQLite. La Figura 2 muestra dónde se detuvo el primer intento. La Figura 6 muestra el resultado tras ajustar el localizador. [Comparación de SQLite](attachments/Entrega/evidencias/ejecucion-final/T-14-comprobaciones.json) · [Traza de Playwright](attachments/Entrega/evidencias/ejecucion-final/T-14-traza.zip)

*Fragmento de T-14. La prueba comprueba el aviso, la edición posterior y el estado persistido.*

~~~javascript
const errorAlert = page.getByRole("alert").filter({
  has: page.getByRole("button", { name: "Cerrar mensaje", exact: true }),
});
await expect(errorAlert).toHaveCount(1);
await expect(errorAlert).toBeVisible();
await expect(errorAlert).toContainText(rejectionMessage);
expect(afterRejection).toEqual(beforeFailure);
await expect(bodyInput(page)).toBeEnabled();
await expect(bodyInput(page)).toHaveValue(draftBody);
await expect(titleInput(page)).toHaveValue(draftTitle);
await expect(page.getByText("Cambios pendientes", { exact: true })).toBeVisible();
await bodyInput(page).fill(`${draftBody}\n\nSigo editando después del rechazo.`);
await expect(bodyInput(page)).toHaveValue(`${draftBody}\n\nSigo editando después del rechazo.`);
expect(rejectedRequests).toBe(1);
expect(await readDocumentState(app, saved.id)).toEqual(beforeFailure);
~~~

**Figura 6**

*Edición del borrador después del 503 controlado*

![Aviso de rechazo y texto añadido después de ese rechazo en el editor.](attachments/Entrega/evidencias/ejecucion-final/T-14-chromium.png)

*Nota.* En la captura se lee "Sigo editando después del rechazo". La comparación adjunta conserva los campos persistidos y las revisiones.

### Carpetas y relaciones (T-10 a T-12)

T-10 asignó una nota a **Apuntes**, reinició el servidor con la misma SQLite y comprobó que la asignación seguía guardada. Al devolverla a **Sin carpeta**, el valor de `folderId` volvió a `null`. T-11 creó un vínculo de A a B, conservó el vínculo después de renombrar B y lo retiró sin borrar los demás. T-12 comprobó que se mantuviera la relación válida al rechazar un duplicado (409), un vínculo de una nota a sí misma (400) y un destino inexistente (404). [Asignación de carpeta](attachments/Entrega/evidencias/contraste/T-10-carpetas.jsonl) · [Relación por ID](attachments/Entrega/evidencias/contraste/T-11-vinculo.jsonl) · [Rechazos registrados](attachments/Entrega/evidencias/contraste/T-12-validaciones.jsonl)

*Fragmento de T-10. El reinicio precede a la consulta con la que verifiqué la asignación.*

~~~javascript
await app.restart();
assert.deepEqual(await readDocumentState(app, saved.id), expectedAssigned);
assert.deepEqual(await requestJson(app, "/api/folders"), [folder]);
~~~

**Figura 7**

*Ejecución focalizada de cinco casos de integración*

![Terminal con cinco pruebas aprobadas del grupo de vista previa, exportación, carpetas y vínculos.](attachments/Entrega/evidencias/contraste/integracion-http.png)

*Nota.* Captura de `npm run test:http:features` del 13 de diciembre. Incluye T-07, T-08 y T-10 a T-12.

*Consultas de T-11 y casos de rechazo preparados en T-12.*

~~~javascript
// T-11
savedB = await saveDocument(app, b.id, "B renombrada · Versión 2", savedB.body);
savedA = await saveDocument(app, a.id, "A renombrada · Versión 2", savedA.body);
assert.deepEqual(await requestJson(app, documentRoute(b.id)), savedB);
assert.deepEqual(readRows(app, linksQuery), linksBefore);
assert.deepEqual(await requestJson(app, `${documentRoute(b.id)}/backlinks`), [
  { sourceId: a.id, sourceTitle: savedA.title },
]);

// T-12
const invalidRequests = [
  { label: "duplicado", targetId: b.id, status: 409 },
  { label: "autorreferencia", targetId: a.id, status: 400 },
  { label: "destino inexistente", targetId: missingId, status: 404 },
];
~~~

### Historial e impresión desde el navegador (T-16)

En la repetición focalizada abrí una revisión anterior en modo lectura y dejé otro texto sin guardar. Chromium generó HTML, Markdown y PDF de la última versión guardada. En una comprobación manual posterior abrí el diálogo de impresión desde el editor y contrasté el contenido visible con la nota que había guardado. La configuración de `test:all` deja T-16 fuera del grupo automatizado de la entrega. [Traza de la repetición](attachments/Entrega/evidencias/contraste/T-16-traza.zip) · [PDF generado por Chromium](attachments/Entrega/evidencias/contraste/T-16-version-2.pdf) · [HTML descargado](attachments/Entrega/evidencias/contraste/T-16-version-2.html) · [Markdown descargado](attachments/Entrega/evidencias/contraste/T-16-version-2.md)

*Fragmento de T-16. La prueba automatizada comprueba el contenido de la página imprimible.*

~~~javascript
await expect(printable.getByRole("heading", { name: savedTitle, exact: true })).toBeVisible();
await expect(printable.locator("article")).toContainText("Contenido exclusivo de la última versión guardada.");
await expect(printable.locator("body")).not.toContainText("Borrador sin guardar");
await expect(printable.locator("body")).not.toContainText("Texto exclusivo del borrador pendiente.");
~~~

**Figura 8**

*Página imprimible en el recorrido manual de T-16*

![Página de impresión de la nota Sin título 1 con el botón Imprimir o Guardar como PDF.](attachments/Entrega/evidencias/manual/T-16-impresion.png)

*Nota.* El título **Sin título 1** coincide con el guardado. La [captura del editor antes de abrir el diálogo](attachments/Entrega/evidencias/manual/T-16-editor.png) muestra el texto que seguía pendiente.

**Figura 9**

*Resultado de la repetición automatizada de T-16*

![Página imprimible de Chromium con el título T-16 Versión 2 y el texto de la última versión guardada.](attachments/Entrega/evidencias/contraste/T-16-pagina-imprimible.png)

*Nota.* La página imprimible y el PDF son dos evidencias de la misma repetición automatizada. El PDF vinculado arriba es el archivo que generó Chromium.

### Acceso al editor y a su API (T-18)

Preparé una credencial ficticia para el servidor de pruebas local. Sin ella, el editor y `/api/documents` devolvieron 401. Una credencial incorrecta produjo el mismo estado. Con la credencial ficticia válida, ambos respondieron 200. El caso comprobó el acceso a la instancia temporal. [Estados HTTP](attachments/Entrega/evidencias/ejecucion-final/T-18-checks.jsonl) · [Log de autenticación](attachments/Entrega/evidencias/ejecucion-final/autenticacion.log)

**Figura 10**

*Estados HTTP registrados en T-18*

![Registro que muestra 401 para acceso ausente o incorrecto y 200 para la credencial ficticia válida.](attachments/Entrega/evidencias/ejecucion-final/T-18-registro-de-autenticacion.png)

*Nota.* La figura se generó a partir del log y el archivo JSONL del caso. El servidor de la prueba estaba en loopback.

*Fragmento de T-18. Comprobaciones con la credencial ficticia válida.*

~~~javascript
const documents = await requestJson(app, "/api/documents", { headers: validHeaders });
assert.deepEqual(documents, []);
recordEvidence(app, "checks.jsonl", { scenario: "credencial ficticia válida", editorStatus: 200, apiStatus: 200 });
~~~

## 5. Cobertura y conclusiones

Hay al menos un caso ejecutado para cada uno de los nueve requisitos. Eso indica qué funciones pasaron por alguna comprobación, con distinto alcance según el caso. Por ejemplo, T-15 confirmó que B seguía ausente tras recargar la página. La prueba de borrado queda pendiente de repetir después de reiniciar todo el servidor. RF-08 quedó cubierto en la asignación y desasignación por API, tras reiniciar el servidor con la misma base SQLite. En el navegador quedaron pendientes el arrastre, las subcarpetas y el borrado de carpetas. Para RF-09 comprobé las operaciones por ID y sus rechazos. La interfaz muestra la referencia entrante en la nota de destino. Falta el recorrido de navegación desde la nota de origen que pedía el requisito inicial.

Lo más útil para mí fue comparar lo que esperaba con lo que quedaba guardado. En T-09b obtuve una respuesta exitosa y aun así apareció una quinta revisión. Ese dato me permitió pedir un cambio localizado en el guardado. En T-14, la captura mostró que el aviso sí había aparecido. La traza explicó por qué se detuvo Playwright y me dio un punto concreto que ajustar.

También aprendí a mirar cuánto tarda el entorno antes de cambiar una aserción. En T-13 la mayor parte del tiempo se iba en copiar las dependencias. Medir esa fase me ayudó a conservar la comprobación del borrador y a corregir el límite de preparación. Si amplío la suite, empezaría por el arrastre de notas entre carpetas y por abrir una referencia entrante desde la interfaz. Ya puedo comparar esos flujos con lo que guardan las pruebas HTTP.

## 6. Cómo repetir la ejecución

El [README de entrega](attachments/Entrega/README.md) explica cómo clonar `testing`, instalar las dependencias, preparar Chromium y ejecutar `npm run test:all`. Allí están las rutas del reporte, las trazas, los logs guardados y el código de salida. Para revisar el proyecto de partida se puede consultar `main` en el mismo repositorio.

## Referencias

OpenAI. (2026, 13 de diciembre). *Analiza editor Markdown para pruebas* [Conversación con ChatGPT]. [Extractos de la conversación](attachments/Entrega/materiales/Intercambios-del-chat.md).

Universidad Internacional de La Rioja. (s. f.). *Actividad 2. Generación de entornos de pruebas y casos de test asistidos por IA* [Consigna y rúbrica de la asignatura]. [Consigna oficial](attachments/Entrega/materiales/Consigna-Actividad-02.docx).
