# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: editor-flows.spec.cjs >> T-14 guarda con Control+S, persiste tras recargar y conserva el borrador ante un rechazo
- Location: tests\playwright\editor-flows.spec.cjs:45:1

# Error details

```
Error: expect(locator).toContainText(expected) failed

Locator: getByRole('alert')
Expected substring: "T-14 · rechazo controlado del guardado"
Error: strict mode violation: getByRole('alert') resolved to 2 elements:
    1) <div role="alert" class="fixed bottom-5 right-5 z-[80] flex max-w-[calc(100vw-2.5rem)] items-center gap-4 rounded-md border border-destructive/60 bg-card px-4 py-3 text-sm shadow-xl">…</div> aka getByText('T-14 · rechazo controlado del')
    2) <div role="alert" aria-live="assertive" id="__next-route-announcer__"></div> aka locator('[id="__next-route-announcer__"]')

Call log:
  - Expect "toContainText" getByRole('alert') with timeout 15000ms
  - waiting for getByRole('alert')

```

# Page snapshot

```yaml
- generic [active] [ref=f1e1]:
  - main [ref=f1e2]:
    - generic [ref=f1e3]:
      - button "Minimizar biblioteca" [expanded] [ref=f1e4]
      - generic [ref=f1e6]: MARKDOWN
      - navigation "Modo de vista" [ref=f1e7]:
        - button "Editar" [ref=f1e8]
        - button "Dividida" [pressed] [ref=f1e12]
        - button "Vista previa" [ref=f1e16]
      - generic [ref=f1e25]:
        - generic [ref=f1e26]: Documento
        - textbox "Título de la nota" [ref=f1e27]: T-14 · Borrador sin guardar
      - generic [ref=f1e28]:
        - generic [ref=f1e29]: Cambios pendientes
        - generic [ref=f1e30]: Exporta la última versión guardada
        - generic [ref=f1e31]: Formato de exportación
        - combobox "Formato de exportación" [ref=f1e32]:
          - option "HTML" [selected]
          - option "Markdown"
          - option "PDF"
        - button "Exportar como HTML" [ref=f1e33]:
          - generic [ref=f1e37]: Exportar
        - button "Ver historial de versiones" [ref=f1e38]
        - button "Eliminar nota" [ref=f1e42]
        - button "Guardar versión" [ref=f1e45]
    - generic "Paneles de biblioteca, editor y previsualización" [ref=f1e50]:
      - complementary "Biblioteca de notas" [ref=f1e53]:
        - generic [ref=f1e54]:
          - text: Tus documentos
          - heading "Biblioteca" [level=1] [ref=f1e55]
        - generic [ref=f1e56]:
          - button "Nueva nota" [ref=f1e57]
          - button "Carpeta" [ref=f1e60]
        - generic [ref=f1e64]:
          - region "Nota modificada más recientemente" [ref=f1e65]:
            - paragraph [ref=f1e66]: Archivo editado recientemente
            - list [ref=f1e67]:
              - listitem [ref=f1e68]:
                - generic [ref=f1e69]:
                  - button "T-14 · Versión 2 Sin carpeta" [ref=f1e70]:
                    - generic [ref=f1e74]:
                      - generic [ref=f1e75]: T-14 · Versión 2
                      - generic [ref=f1e76]: Sin carpeta
                  - button "Eliminar T-14 · Versión 2" [ref=f1e77]
          - region "Sin carpeta" [ref=f1e80]:
            - list [ref=f1e85]:
              - listitem [ref=f1e86]:
                - generic [ref=f1e87]:
                  - button "T-14 · Versión 2 Sin carpeta" [ref=f1e88]:
                    - generic [ref=f1e92]:
                      - generic [ref=f1e93]: T-14 · Versión 2
                      - generic [ref=f1e94]: Sin carpeta
                  - button "Eliminar T-14 · Versión 2" [ref=f1e95]
          - generic [ref=f1e98]:
            - paragraph [ref=f1e99]: Carpetas
            - paragraph [ref=f1e100]: Todavía no hay carpetas.
          - region "Vínculos" [ref=f1e101]:
            - heading "Vínculos" [level=2] [ref=f1e106]
            - generic [ref=f1e107]:
              - generic [ref=f1e108]:
                - generic [ref=f1e109]:
                  - text: Crear vínculo desde esta nota hacia
                  - combobox "Crear vínculo desde esta nota hacia" [disabled] [ref=f1e110]:
                    - option "Selecciona una nota…" [selected]
                - button "Agregar vínculo" [disabled]
              - generic [ref=f1e111]:
                - heading "Referencias entrantes" [level=3] [ref=f1e112]
                - paragraph [ref=f1e113]: Ninguna nota enlaza a esta.
      - separator "Ajustar ancho de la biblioteca" [ref=f1e114]
      - generic [ref=f1e125]:
        - region "Markdown" [ref=f1e128]:
          - generic [ref=f1e129]:
            - heading "Markdown" [level=2] [ref=f1e130]
            - generic [ref=f1e131]: EDITOR
          - textbox "Contenido Markdown de la nota" [ref=f1e134]: "# Borrador sin guardar Este texto debe permanecer editable."
        - separator "Ajustar ancho del editor y la vista previa" [ref=f1e135]
        - region "Preview" [ref=f1e146]:
          - generic [ref=f1e147]:
            - heading "Preview" [level=2] [ref=f1e148]
            - generic [ref=f1e149]: VISTA PREVIA
          - generic [ref=f1e153]:
            - heading "T-14 · Borrador sin guardar" [level=1] [ref=f1e154]
            - article "Markdown formateado" [ref=f1e155]:
              - heading "Borrador sin guardar" [level=1] [ref=f1e156]
              - paragraph [ref=f1e157]: Este texto debe permanecer editable.
    - alert [ref=f1e158]:
      - text: T-14 · rechazo controlado del guardado
      - button "Cerrar mensaje" [ref=f1e159]
  - generic [ref=f1e165]:
    - generic [ref=f1e166]: Drag to move the badge to another corner. To move it with a keyboard, open Preferences and choose Position.
    - button "Open Next.js Dev Tools" [ref=f1e169]
  - alert [ref=f1e173]
```

# Test source

```ts
  1   | const {
  2   |   test, expect, bodyInput, titleInput, openEditor, createNote, openNote,
  3   |   saveFromEditor, isDocumentResponse,
  4   | } = require("./fixtures.cjs");
  5   | const { readDocumentState, requestJson, documentRoute } = require("../support/http-test-helpers.cjs");
  6   | 
  7   | test("T-13 alterna los tres modos y conserva el borrador con JavaScript resaltado", async ({ page, app }) => {
  8   |   await openEditor(page, app);
  9   |   const saved = await createNote(page, "T-13 · Versión 1", "# Versión 1 guardada");
  10  |   const before = await readDocumentState(app, saved.id);
  11  |   const draftTitle = "T-13 · Borrador sin guardar";
  12  |   const draftBody = "# Borrador sin guardar\n\n```javascript\nconst mensaje = 'Segundo texto';\n```";
  13  |   await titleInput(page).fill(draftTitle);
  14  |   await bodyInput(page).fill(draftBody);
  15  |   const modes = page.getByRole("navigation", { name: "Modo de vista", exact: true });
  16  |   const preview = page.getByRole("article", { name: "Markdown formateado", exact: true });
  17  | 
  18  |   await modes.getByRole("button", { name: "Editar", exact: true }).click();
  19  |   await expect(modes.getByRole("button", { name: "Editar", exact: true })).toHaveAttribute("aria-pressed", "true");
  20  |   await expect(bodyInput(page)).toHaveValue(draftBody);
  21  |   await expect(preview).toHaveCount(0);
  22  | 
  23  |   await modes.getByRole("button", { name: "Dividida", exact: true }).click();
  24  |   await expect(modes.getByRole("button", { name: "Dividida", exact: true })).toHaveAttribute("aria-pressed", "true");
  25  |   await expect(bodyInput(page)).toHaveValue(draftBody);
  26  |   await expect(preview.getByRole("heading", { name: "Borrador sin guardar", exact: true })).toBeVisible();
  27  |   const code = preview.locator("pre code.language-javascript");
  28  |   await expect(code).toHaveText("const mensaje = 'Segundo texto';\n");
  29  |   await expect(code.locator(".hljs-keyword")).toHaveText("const");
  30  |   const codeColor = await code.evaluate((element) => getComputedStyle(element).color);
  31  |   await expect(code.locator(".hljs-keyword")).not.toHaveCSS("color", codeColor);
  32  | 
  33  |   await modes.getByRole("button", { name: "Vista previa", exact: true }).click();
  34  |   await expect(modes.getByRole("button", { name: "Vista previa", exact: true })).toHaveAttribute("aria-pressed", "true");
  35  |   await expect(bodyInput(page)).toHaveCount(0);
  36  |   await expect(preview.getByRole("heading", { name: "Borrador sin guardar", exact: true })).toBeVisible();
  37  | 
  38  |   await modes.getByRole("button", { name: "Editar", exact: true }).click();
  39  |   await expect(bodyInput(page)).toHaveValue(draftBody);
  40  |   await expect(titleInput(page)).toHaveValue(draftTitle);
  41  |   await expect(page.getByText("Cambios pendientes", { exact: true })).toBeVisible();
  42  |   expect(await readDocumentState(app, saved.id)).toEqual(before);
  43  | });
  44  | 
  45  | test("T-14 guarda con Control+S, persiste tras recargar y conserva el borrador ante un rechazo", async ({ page, app }) => {
  46  |   await openEditor(page, app);
  47  |   let saved = await createNote(page, "T-14 · Versión 1", "# Versión 1 guardada con botón");
  48  |   await titleInput(page).fill("T-14 · Versión 2");
  49  |   await bodyInput(page).fill("# Versión 2 guardada con Control+S");
  50  |   await expect(page.getByText("Cambios pendientes", { exact: true })).toBeVisible();
  51  |   saved = await saveFromEditor(page, saved.id, true);
  52  |   expect(await requestJson(app, documentRoute(saved.id))).toEqual(saved);
  53  | 
  54  |   await page.reload({ waitUntil: "domcontentloaded" });
  55  |   await expect(page.getByRole("complementary", { name: "Biblioteca de notas" })
  56  |     .getByText("Cargando biblioteca…", { exact: true })).toHaveCount(0);
  57  |   await openNote(page, saved);
  58  |   const beforeFailure = await readDocumentState(app, saved.id);
  59  |   const draftTitle = "T-14 · Borrador sin guardar";
  60  |   const draftBody = "# Borrador sin guardar\n\nEste texto debe permanecer editable.";
  61  |   await titleInput(page).fill(draftTitle);
  62  |   await bodyInput(page).fill(draftBody);
  63  | 
  64  |   let rejectedRequests = 0;
  65  |   const rejectSave = async (route) => {
  66  |     if (route.request().method() !== "PUT") return route.continue();
  67  |     rejectedRequests += 1;
  68  |     await route.fulfill({
  69  |       status: 503,
  70  |       contentType: "application/json",
  71  |       body: JSON.stringify({ error: "T-14 · rechazo controlado del guardado" }),
  72  |     });
  73  |   };
  74  |   const saveUrl = `${app.url}${documentRoute(saved.id)}`;
  75  |   await page.route(saveUrl, rejectSave);
  76  |   try {
  77  |     const rejected = page.waitForResponse((response) => isDocumentResponse(response, saved.id, "PUT"));
  78  |     await bodyInput(page).press("Control+s");
  79  |     expect((await rejected).status()).toBe(503);
> 80  |     await expect(page.getByRole("alert")).toContainText("T-14 · rechazo controlado del guardado");
      |                                           ^ Error: expect(locator).toContainText(expected) failed
  81  |     await expect(bodyInput(page)).toBeEnabled();
  82  |     await expect(bodyInput(page)).toHaveValue(draftBody);
  83  |     await expect(titleInput(page)).toHaveValue(draftTitle);
  84  |     await expect(page.getByText("Cambios pendientes", { exact: true })).toBeVisible();
  85  |     await bodyInput(page).fill(`${draftBody}\n\nSigo editando después del rechazo.`);
  86  |     await expect(bodyInput(page)).toHaveValue(`${draftBody}\n\nSigo editando después del rechazo.`);
  87  |     expect(rejectedRequests).toBe(1);
  88  |     expect(await readDocumentState(app, saved.id)).toEqual(beforeFailure);
  89  |   } finally {
  90  |     await page.unroute(saveUrl, rejectSave);
  91  |   }
  92  | });
  93  | 
  94  | test("T-15 cancelar conserva B y confirmar elimina solo B", async ({ page, app }) => {
  95  |   await openEditor(page, app);
  96  |   const a = await createNote(page, "T-15 · Nota A", "# A · Versión 1 conservada");
  97  |   const b = await createNote(page, "T-15 · Nota B", "# B · Versión 1 para eliminar");
  98  |   const beforeA = await readDocumentState(app, a.id);
  99  |   const beforeB = await readDocumentState(app, b.id);
  100 |   const dialog = page.getByRole("alertdialog", { name: "Eliminar nota", exact: true });
  101 |   await page.getByRole("button", { name: "Eliminar nota", exact: true }).click();
  102 |   await expect(dialog.getByText(b.title, { exact: true })).toBeVisible();
  103 |   await dialog.getByRole("button", { name: "Cancelar", exact: true }).click();
  104 |   await expect(dialog).toBeHidden();
  105 |   expect(await readDocumentState(app, b.id)).toEqual(beforeB);
  106 | 
  107 |   await page.getByRole("button", { name: "Eliminar nota", exact: true }).click();
  108 |   const removed = page.waitForResponse((response) => isDocumentResponse(response, b.id, "DELETE"));
  109 |   await dialog.getByRole("button", { name: "Eliminar", exact: true }).click();
  110 |   expect((await removed).status()).toBe(204);
  111 |   await expect(dialog).toBeHidden();
  112 |   await expect(page.getByText("Sin nota abierta", { exact: true })).toBeVisible();
  113 |   await expect(page.getByRole("complementary", { name: "Biblioteca de notas" })
  114 |     .getByTitle(`Abrir o mover ${b.title}`, { exact: true })).toHaveCount(0);
  115 |   await requestJson(app, documentRoute(b.id), { status: 404 });
  116 |   expect(await readDocumentState(app, a.id)).toEqual(beforeA);
  117 | 
  118 |   await page.reload({ waitUntil: "domcontentloaded" });
  119 |   await openNote(page, a);
  120 |   await requestJson(app, documentRoute(b.id), { status: 404 });
  121 | });
  122 | 
  123 | test("T-17 la respuesta del primer borrador llega al final y se conserva el segundo", async ({ page, app }, testInfo) => {
  124 |   // Simula un transporte que completa las peticiones aunque se aborte su señal.
  125 |   // Las respuestas siguen procediendo del servidor real.
  126 |   await page.addInitScript(() => {
  127 |     const nativeFetch = window.fetch.bind(window);
  128 |     window.__activity02ParsedPreviews = [];
  129 |     window.fetch = async (input, init) => {
  130 |       const url = new URL(typeof input === "string" ? input : input.url, location.href);
  131 |       if (url.pathname !== "/api/preview") return nativeFetch(input, init);
  132 |       const { signal, ...withoutSignal } = init ?? {};
  133 |       const response = await nativeFetch(input, withoutSignal);
  134 |       const nativeJson = response.json.bind(response);
  135 |       response.json = async () => {
  136 |         const data = await nativeJson();
  137 |         window.__activity02ParsedPreviews.push(data.requestId);
  138 |         return data;
  139 |       };
  140 |       return response;
  141 |     };
  142 |   });
  143 |   await openEditor(page, app);
  144 |   const saved = await createNote(page, "T-17 · Nota guardada", "# Versión 1 guardada");
  145 |   const preview = page.getByRole("article", { name: "Markdown formateado", exact: true });
  146 |   await expect(preview.getByRole("heading", { name: "Versión 1 guardada", exact: true })).toBeVisible();
  147 |   const before = await readDocumentState(app, saved.id);
  148 |   const firstText = "# Primer borrador retrasado\n\nEste resultado debe descartarse.";
  149 |   const secondText = "# Segundo borrador vigente\n\nEste resultado debe permanecer.";
  150 |   const firstReady = Promise.withResolvers();
  151 |   const releaseFirst = Promise.withResolvers();
  152 |   const firstFinished = Promise.withResolvers();
  153 |   const secondFinished = Promise.withResolvers();
  154 |   const events = [];
  155 |   let routeError = null;
  156 | 
  157 |   await page.route("**/api/preview", async (route) => {
  158 |     const payload = route.request().postDataJSON();
  159 |     if (![firstText, secondText].includes(payload.markdown)) return route.continue();
  160 |     const isFirst = payload.markdown === firstText;
  161 |     try {
  162 |       const response = await route.fetch();
  163 |       const data = await response.json();
  164 |       events.push({ phase: "server-response", requestId: data.requestId, markdown: payload.markdown });
  165 |       if (isFirst) {
  166 |         firstReady.resolve(data);
  167 |         await releaseFirst.promise;
  168 |       }
  169 |       await route.fulfill({ response });
  170 |       events.push({ phase: "released-to-browser", requestId: data.requestId });
  171 |       if (isFirst) firstFinished.resolve(data);
  172 |       else secondFinished.resolve(data);
  173 |     } catch (error) {
  174 |       routeError = String(error);
  175 |       firstReady.resolve(null);
  176 |       firstFinished.resolve(null);
  177 |       secondFinished.resolve(null);
  178 |     }
  179 |   });
  180 | 
```