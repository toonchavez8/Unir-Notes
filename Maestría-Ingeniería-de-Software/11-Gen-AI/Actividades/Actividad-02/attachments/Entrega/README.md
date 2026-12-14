# Actividad 2. Pruebas del editor Markdown

El editor de la Actividad 1 está en `main`. Para revisar las pruebas se usa la rama **`testing`** del [repositorio público](https://github.com/toonchavez8/unir-gen-ai-actividad/tree/testing).

## Ejecutar la suite

Usa Windows con escritorio, PowerShell, Git, Node.js 24.22.3 y npm 11.19.1. Desde una carpeta nueva, ejecuta lo siguiente.

~~~powershell
git clone --branch testing --single-branch https://github.com/toonchavez8/unir-gen-ai-actividad.git
Set-Location -LiteralPath '.\unir-gen-ai-actividad'
npm ci --include=dev
npx playwright install chromium

$env:TEST_APP_TEMP_ROOT = Join-Path ([System.IO.Path]::GetTempPath()) 'unir-actividad-02'
npm run test:all 2>&1 | Tee-Object -FilePath .\test-all.log
$codigoSalida = $LASTEXITCODE
Write-Output "Código de salida: $codigoSalida"
~~~

La suite prepara sus servidores locales y una base SQLite temporal para cada caso que la necesita. T-18 usa una credencial ficticia incluida en la prueba.

## Consultar los resultados

- En la copia clonada, `test-all.log` guarda la salida de la terminal. Las comprobaciones de HTTP y SQLite quedan en `artifacts/test-runs/`. La salida HTML de las unitarias del renderizador queda en `artifacts/jest/`.
- En `artifacts/playwright/test-results/` quedan las capturas y trazas. El reporte se abre con `npx playwright show-report artifacts/playwright/report`.
- En esta entrega, el [informe](Informe-Actividad-02-Pruebas-Editor-Markdown.md) une los resultados con las capturas y los fragmentos de prueba. La corrida registrada terminó con [21 de 21 pruebas aprobadas y código de salida 0](evidencias/ejecucion-final/resultado.json). Se conserva el [log completo](evidencias/ejecucion-final/test-all.log) junto con los archivos de `evidencias/ejecucion-final/`.
- Las repeticiones previas y el [PDF generado por Chromium en T-16](evidencias/contraste/T-16-version-2.pdf) están en `evidencias/contraste/`. La [página imprimible del recorrido manual](evidencias/manual/T-16-impresion.png) está en `evidencias/manual/`. T-16 queda fuera de la selección automatizada de `test:all`.
