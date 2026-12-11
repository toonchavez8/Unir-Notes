# Pruebas de regresión, integración continua y Playwright

## 1. Regresiones en software que cambia

Una **regresión** es la pérdida de un comportamiento que funcionaba antes de un cambio. Puede aparecer al corregir un defecto, agregar una función o adaptar requisitos. La sesión pone el ejemplo de una tienda donde modificar descuentos afecta el cálculo de gastos de envío. La dependencia entre ambos cálculos explica por qué revisar solo el módulo editado deja casos sin comprobar.

Las pruebas de regresión conservan ejemplos que representan comportamientos previos o que ya descubrieron defectos. Ejecutarlas sistemáticamente reduce el tiempo entre introducir un fallo y enterarse. Al fallar una prueba, la política de la canalización determina si se bloquea una integración, se detiene un despliegue o se notifica al equipo.

## 2. Incorporar pruebas al repositorio

| Práctica | Qué automatiza | Qué sucede después |
|---|---|---|
| Integración continua (CI) | Construye y comprueba cambios pequeños y frecuentes | El equipo obtiene resultados antes de integrar y evita mantener versiones divergentes durante mucho tiempo |
| Entrega continua | Mantiene una versión preparada para liberarse después de superar controles | Puede mantenerse una autorización para desplegar en producción |
| Despliegue continuo | Publica automáticamente cambios que superan los controles definidos | El conjunto de controles gobierna qué llega a los usuarios |

Una **canalización** es una serie de trabajos que se activan por un evento, preparan un entorno, instalan dependencias, ejecutan órdenes, guardan resultados y aplican una política. GitLab CI/CD expresa trabajos, condiciones y dependencias en archivos de configuración. Jenkins permite personalizar el proceso y administrarlo en infraestructura propia. Azure Pipelines lo integra en el ecosistema de Microsoft. GitHub Actions se activa, por ejemplo, al subir cambios o abrir una solicitud de integración. Una suite de pytest o Playwright se puede mover de plataforma si se reproducen entorno, dependencias y comandos.

```mermaid
flowchart LR
    R["Cambio en repositorio"] --> E["Preparar entorno y dependencias"]
    E --> T["Compilar y ejecutar comprobaciones"]
    T --> A["Guardar informes, resultados y trazas"]
    A --> P{"¿Se cumplen los controles?"}
    P -->|Sí| C["Continuar la integración o entrega"]
    P -->|No| F["Notificar o bloquear según la política"]
```

Las pruebas unitarias rápidas suelen ejecutarse en cada cambio. Una integración con base de datos, un recorrido de interfaz o una prueba de carga pueden requerir más tiempo o infraestructura. La frecuencia se decide según coste y riesgo. Pagos, autenticación, tratamiento de datos personales y defectos que ya llegaron al usuario justifican controles específicos.

## 3. Cobertura y selección por riesgo

La cobertura mide qué elementos del programa se recorrieron. Puede orientar la búsqueda de casos que faltan.

$$
C=\frac{N_{\mathrm{ejecutados}}}{N_{\mathrm{medibles}}}\cdot100\%.
$$

$C$ es el porcentaje de cobertura. El numerador cuenta los elementos ejercitados y el denominador los elementos medibles para esa métrica. Se instrumenta el programa, se ejecuta la suite y se examina el porcentaje junto con el detalle de los elementos que quedaron fuera. Se usa para localizar huecos y comparar suites bajo la misma configuración.

| Métrica | Qué cuenta | Ejemplo de hueco |
|---|---|---|
| Líneas o sentencias | Instrucciones recorridas | Se ejecutó una línea cuyos resultados nunca se verifican |
| Ramas | Resultados alternativos de una decisión | Un `if` se evalúa como verdadero en todas las pruebas |
| Condiciones | Valores de cada condición elemental, según la métrica y la herramienta | El cortocircuito impide evaluar la segunda condición |

Con 100 % de cobertura de líneas se pueden dejar sin comprobar ramas, fronteras o errores en las expectativas. Los requisitos indican qué comportamientos importan. Para envío gratuito **a partir de 50 €**, los casos de 49,99 €, 50,00 € y 50,01 € permiten verificar tanto la frontera como el sentido de la comparación. Una prueba con un importe de 200 € puede recorrer la misma rama válida y dejar indetectable un uso erróneo de `>` en vez de `>=`.

## 4. Intervención de la IA en la canalización

Antes de ejecutar, la IA puede leer requisitos y código, proponer casos ausentes y preparar pruebas. Después de la ejecución puede agrupar fallos, resumir trazas o sugerir causas. Durante el mantenimiento puede localizar duplicados y ayudar a actualizar la suite cuando cambia un requisito. Los resúmenes y diagnósticos son hipótesis que se verifican con los datos de la ejecución.

Una prueba generada desde el código puede reproducir el cálculo defectuoso del descuento. También puede introducir dependencias innecesarias, entradas inválidas para el escenario o comprobaciones frágiles. El equipo debe revisar el requisito, la aserción, las precondiciones y la estabilidad antes de integrar el caso.

En un formulario de registro se pueden proponer combinaciones, como un usuario que ya existe, y luego enlazar cada prueba aprobada con su requisito o criterio de aceptación. Si el análisis utiliza un servicio externo, se comprueba antes qué datos del repositorio, registros o credenciales formarían parte del contexto.

## 5. Playwright y un ejemplo con pytest

Playwright automatiza acciones de aplicaciones web y permite probar motores Chromium, Firefox y WebKit. Ofrece interfaces para JavaScript y TypeScript, Python, Java y .NET. Puede abrir páginas, pulsar botones, completar formularios y producir evidencia de diagnóstico, como trazas que reconstruyen acciones y estado de la página.

La transcripción describe por líneas un ejemplo de alta de tareas, sin indicar la URL ni el literal de la tarea. El siguiente fragmento reconstruye la secuencia con datos de ejemplo. Está pensado para una aplicación de pruebas abierta en la dirección indicada.

```python
from playwright.sync_api import expect

def test_agregar_tarea(page):
    page.goto("http://localhost:3000")
    campo = page.get_by_role("textbox")
    campo.fill("Comprar leche")
    campo.press("Enter")
    expect(page.get_by_text("Comprar leche", exact=True)).to_be_visible()
```

| Línea | Qué hace |
|---|---|
| `from … import expect` | Importa la API de aserciones de Playwright |
| `def test_agregar_tarea(page)` | Declara una prueba de pytest y solicita la página que proporciona su plugin de Playwright |
| `page.goto(…)` | Abre la aplicación de tareas |
| `page.get_by_role("textbox")` | Identifica el campo por su rol accesible. Si hay varios campos, se puede especificar también su nombre accesible |
| `campo.fill(…)` | Escribe el texto de la nueva tarea |
| `campo.press("Enter")` | Envía la entrada con el teclado |
| `expect(…).to_be_visible()` | Comprueba que la tarea aparece visible. Si nunca aparece, falla aunque todas las acciones anteriores hayan sido posibles |

El objetivo del caso es comprobar un resultado observable. Si el requisito exigiera persistencia, haría falta además recargar la página o consultar el estado persistido.

## 6. Agente con Playwright MCP

**Model Context Protocol (MCP)** permite exponer operaciones del navegador a un asistente. El modelo interpreta la petición y decide qué observar. Playwright ejecuta acciones y devuelve resultados, por ejemplo una representación estructurada de roles, nombres y referencias a elementos. En un entorno de pruebas, el agente puede abrir la aplicación, localizar un formulario, usar datos de prueba y proponer escenarios con la información descubierta. [Documentación de snapshots de Playwright MCP](https://playwright.dev/mcp/snapshots)

La clase muestra un asistente en Visual Studio Code que explora una aplicación de películas. El equipo ya contaba con casos preparados. La búsqueda de *Star Wars* llevó a resultados inesperados con otras películas, lo que aportó un caso adicional para investigar. La demostración recorre exploración, propuesta de casos, código ejecutable y revisión de trazas.

Al observar la interfaz, el agente descubre qué campos, acciones y mensajes existen. El requisito determina cuáles deberían existir y qué respuesta corresponde. Si la aplicación admite una contraseña de tres caracteres y la especificación exige una longitud superior, una prueba correcta verifica el rechazo. La misma distinción se aplica a impuestos y descuentos en un carrito. Las condiciones esperadas se comprueban contra los criterios de aceptación.

## 7. Integrar y mantener la suite web

En la variante TypeScript, la clase describe un archivo de especificación de compras, `playwright.config.ts` para navegadores, opciones e informes, y `package.json` para dependencias y configuración del paquete. Los comandos dictados se normalizan así. [Referencia de la CLI de Playwright](https://playwright.dev/docs/test-cli)

```bash
npx playwright test
npx playwright show-report
```

La primera línea inicia la suite configurada. La segunda abre un informe HTML cuando se ha generado con el *reporter* correspondiente. En CI se prepara el entorno, se instalan las dependencias y los navegadores requeridos, se inicia o apunta al servicio de pruebas y se publican el informe y las trazas según la configuración.

Antes de aceptar una prueba, se revisa que el resultado esperado corresponda a requisitos, que el estado inicial y los datos sean repetibles y que los localizadores se apoyen en elementos estables. Conviene revisar también si la prueba depende de un servicio externo o de datos de otra ejecución. Una suite integrada facilita detectar regresiones en modificaciones posteriores.

La actividad comentada al final propone volver al software de la actividad anterior, proporcionar al modelo las funcionalidades esperadas, generar una batería mediante interacciones y ejecutar y revisar los resultados. Esas interacciones permiten documentar qué casos aportó el modelo y cuáles exigieron correcciones.

## Resumen final

- CI ejecuta comprobaciones sistemáticas. Entrega y despliegue continuos determinan cómo se prepara y publica una versión.
- La cobertura ayuda a detectar código sin ejercitar. Las fronteras y la calidad de los oráculos determinan qué fallos puede encontrar una suite.
- Playwright ejecuta acciones. Una aserción sobre el resultado convierte esas acciones en una prueba.
- Playwright MCP aporta observaciones del navegador a un asistente. Los requisitos siguen guiando las expectativas.
- Revisar aserciones, datos, selectores e informes permite incorporar pruebas generadas al proceso habitual de calidad.

## MicroTest 1.12
