# Mediciones del arranque

En uno de los intentos de T-13, la copia de dependencias tomó 185 147 ms y la migración, 1 390 ms. La copia por sí sola superaba los 180 000 ms del fixture de Playwright.

Después del diagnóstico, el fixture de Playwright quedó en 360 000 ms. La prueba de arranque HTTP tuvo un límite total de 300 000 ms. La espera por HTTP siguió en 120 000 ms desde que comienza esa fase. El tiempo de copiar el proyecto y las dependencias se suma al de migración y primera respuesta.

El primer contraste reportó agotamiento del tiempo de preparación para T-13 y T-16. Con una carpeta temporal externa, la repetición de ambos casos llegó a las aserciones y terminó con dos aprobadas. El arranque HTTP se ejecutó por separado.

- [Salida del arranque HTTP](../evidencias/contraste/http-smoke-retry.log)
- [Log del servidor](../evidencias/contraste/smoke-http-servidor.log)
- [Repetición de Playwright](../evidencias/contraste/playwright-repeticion.log)
