# Intercambios seleccionados de la Actividad 2

Extractos de la conversación con ChatGPT exportada el 13 de diciembre de 2026. Los fragmentos conservan el texto de los mensajes.

## Preparación del entorno

**Solicitud**

Genera la configuración y los scripts para Jest, integración HTTP y Playwright en Windows con PowerShell y npm. Primero entrégame un caso mínimo para cada grupo. Quiero comprobar que el runner descubre los tests, que Next.js responde y que Chromium abre el editor local. Indica qué comandos debemos ejecutar después de aplicar los archivos.

**Respuesta**

Para aislar SQLite elegí una copia del proyecto por caso. No cambié src/lib/db/path.mjs: la copia omite la base de trabajo y los archivos .env*, y los procesos de migración y Next usan esa misma carpeta como directorio de trabajo. El harness quita las variables RAILWAY_*; las consultas SQLite reciben la misma ruta que usa el servidor. Cada ejecución usa loopback y un puerto asignado dinámicamente.

## Diseño de los casos

**Solicitud**

Para T-02 haz una separación real de procesos: guarda mediante el primero, ciérralo, inicia el segundo con la misma base temporal y recupera la nota por ID. Para T-04 crea vínculos que entren y salgan de B, borra B y verifica qué se conserva y qué desaparece.

## Ajuste de T-14

**Respuesta**

La captura respalda que el borrador y el aviso estaban visibles. La consulta posterior respalda que permanecían el título, cuerpo y tres revisiones guardadas. Las comprobaciones automáticas de editabilidad posteriores al selector requieren completar la nueva ejecución.

**Confirmación después del cambio**

Ya pasa la T14, revisa la matriz para revisar qué pruebas faltan de pasar y me confirmas.
