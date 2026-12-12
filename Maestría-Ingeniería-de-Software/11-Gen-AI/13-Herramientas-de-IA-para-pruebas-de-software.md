# Herramientas de IA para pruebas de software

## 1. Qué parte del proceso conviene automatizar

La sesión cierra el tema 5 y compara herramientas para generar pruebas unitarias, verificar APIs, explorar recorridos de usuario, organizar suites y detectar regresiones visuales. El punto de partida puede ser el **código**, un **requisito**, el **tráfico observado** o una **referencia visual**. La fuente determina qué tipo de defecto puede revelarse y qué verificación adicional hace falta.

Un ejecutor repite pruebas previamente definidas. Un **asistente** propone entradas y aserciones o resume resultados bajo la dirección del usuario. Un **agente** organiza varios pasos, consulta herramientas y elige cómo seguir según sus observaciones. Cuanta más autonomía tiene, más importa delimitar dónde opera y revisar sus conclusiones. Una historia de recuperación de contraseña, por ejemplo, permite proponer el recorrido válido y casos con enlaces vencidos o solicitudes repetidas, siempre de acuerdo con el contrato.

| Modalidad | Ventaja práctica | Aspecto que se debe revisar |
|---|---|---|
| Motor ejecutado dentro del entorno de la organización | Control directo de código, datos y ejecución | Operación, recursos y qué conexiones utiliza cada componente |
| Plataforma gestionada | Configuración centralizada, ejecución e informes compartidos | Qué se transmite y almacena, costes y dependencia del proveedor |
| Flujo híbrido | Conecta herramientas locales con ejecución o informes gestionados | Qué parte del trabajo hace cada componente y dónde quedan los datos |

Un conector local puede usar un modelo remoto. En aplicaciones con datos personales o configuración confidencial se comprueba el recorrido completo de código, entradas, capturas, credenciales y artefactos. También son relevantes la licencia, la compatibilidad con el entorno, la integración en CI y el esfuerzo de mantener las pruebas.

## 2. Diffblue Cover para unidades Java

Diffblue Cover se presenta como una herramienta comercial especializada en generar pruebas unitarias para Java. Analiza un proyecto que debe compilar y explora su comportamiento a partir del código compilado. En la sesión se describe el uso de técnicas de aprendizaje por refuerzo para buscar entradas, crear objetos, recorrer ramas y observar devoluciones y excepciones. El resultado es código de prueba que se puede incorporar al proyecto y ejecutar con su infraestructura habitual. [Documentación de Diffblue Cover](https://cover-docs.diffblue.com/get-started/what-is-diffblue-cover)

El caso típico es un proyecto Java antiguo, con pocos tests y que debe refactorizarse. Las pruebas de **caracterización** ayudan a registrar qué hace hoy un método. Son útiles para ampliar la cobertura y detectar cambios involuntarios. Hay que contrastar las expectativas con requisitos en puntos de negocio importantes, porque una aserción obtenida del comportamiento actual puede fijar un defecto existente.

La demostración destaca el análisis tras compilar, la integración con el IDE o el proceso de construcción y la posibilidad de ejecutar el motor dentro del entorno del cliente. La cobertura se interpreta según los elementos medidos y se complementa con pruebas de integración, aceptación y UI donde hagan falta.

## 3. Keploy para capturar y reproducir interacciones

Keploy registra solicitudes de una API y puede conservar respuestas e intercambios con dependencias, como una base de datos u otro servicio. En una ejecución posterior repite las solicitudes y utiliza **mocks** o dobles para reproducir respuestas de dependencias registradas. Esto permite probar una nueva versión sin volver a montar toda la infraestructura original. [Documentación de captura y reproducción de Keploy](https://keploy.io/record-replay-testing)

```mermaid
flowchart LR
    A["Solicitud y respuesta observadas"] --> B["Caso de prueba guardado"]
    X["Interacciones con dependencias"] --> Y["Dobles con respuestas registradas"]
    B --> R["Reproducir contra la nueva versión"]
    Y --> R
    R --> C["Comparar respuestas y revisar diferencias"]
```

La diferencia detectada puede ser una regresión, una modificación esperada o un dato variable, como una fecha o un identificador generado. Se deben definir las partes relevantes de la respuesta y qué variación se permite. Los casos solo representan el tráfico que se capturó. Un fallo en una combinación que nunca apareció necesita un caso adicional diseñado desde requisitos.

Se distinguen los componentes abiertos de captura y reproducción de las capacidades adicionales de servicios gestionados, como generar casos desde una especificación OpenAPI según la modalidad. La procedencia de los casos cambia en ese escenario. Se deducen de un contrato de interfaz en lugar de extraerse de peticiones observadas. Antes de elegir una forma de despliegue, conviene comprobar compatibilidad con infraestructura y dependencias y usar datos de prueba o registros preparados para que puedan almacenarse como artefactos.

## 4. TestSprite para explorar comportamientos

TestSprite representa herramientas de prueba que reciben descripciones funcionales, historias de usuario o documentos de requisitos y usan agentes para proponer y ejecutar escenarios. Los recorridos pueden abarcar registro, compra o modificación de datos desde una interfaz. [Descripción de las pruebas con agentes en TestSprite](https://www.testsprite.com/use-cases/en/agentic-testing-platform)

En el caso de comercio, el agente puede explorar un producto sin existencias, un cupón vencido o un pedido con campos requeridos incompletos. Antes de valorar su resultado, el equipo debe decidir qué rechazo, mensaje o efecto corresponde. El agente puede recorrer un flujo nuevo y aun así interpretar de forma incorrecta una especificación ambigua. La clase menciona una opción para probar la herramienta y también servicios externos. El acceso, la licencia y el precio se deben comprobar para la edición concreta.

## 5. mabl para gestionar pruebas en equipo

mabl se presenta como una plataforma comercial para crear, ejecutar, analizar y mantener pruebas. Su unidad de trabajo puede ser un **plan** que agrupa casos relacionados y permite compartir informes y configuraciones. Un equipo web o móvil puede separar planes por flujo o entorno y vincular la ejecución a CI. [Documentación de planes de mabl](https://docs.mabl.com/run-tests/plans/plans/)

La asistencia puede reducir tareas repetitivas de creación y diagnóstico. El beneficio se aprecia cuando hay numerosas pruebas, varios participantes y resultados que deben revisarse de forma compartida. Se evalúan costes, datos transmitidos, componentes que se ejecutan en el equipo y servicios del proveedor. Los conectores permiten adaptar el flujo a distintas infraestructuras según el producto contratado.

## 6. Applitools Eyes para regresión visual

Una verificación funcional puede confirmar que un formulario registra al usuario. Una verificación visual revisa además si campos, botones y textos aparecen en el tamaño y posición esperados. Una aplicación puede completar la operación con el botón recortado o con etiquetas superpuestas en una pantalla móvil.

El flujo parte de una **línea base visual** aprobada y toma una captura en condiciones equivalentes. La herramienta compara la apariencia y el equipo clasifica cada diferencia como defecto o cambio de diseño previsto. Puede integrarse con recorridos funcionales existentes añadiendo comprobaciones visuales en puntos importantes. [Documentación de niveles de comparación de Applitools](https://applitools.com/docs/eyes/concepts/working-with-eyes/match-levels)

La referencia debe corresponder al navegador, tamaño y estado del escenario. Una comprobación visual útil examina composición, dimensiones o contenido sin convertir el texto dinámico irrelevante en una fuente de falsos positivos. Si cambia deliberadamente el diseño, se revisa el resultado antes de aprobar una nueva referencia.

## 7. Playwright MCP como componente flexible

Playwright MCP aporta acciones de navegador a un asistente. Por ejemplo, puede abrir una aplicación de pruebas, localizar el formulario, usar credenciales de prueba y examinar el resultado del inicio de sesión. El cliente determina el modelo utilizado y el equipo configura oráculos, almacenamiento, ejecución continua e informes. Para equipos con necesidades específicas ofrece flexibilidad, a cambio de más trabajo de integración. [Documentación de Playwright MCP](https://playwright.dev/docs/getting-started-mcp)

## 8. Selección según el problema

| Necesidad | Herramienta de referencia | Evidencia que hay que revisar |
|---|---|---|
| Caracterizar métodos y aumentar cobertura en Java | Diffblue Cover | Asserts, ramas alcanzadas y requisitos independientes |
| Repetir solicitudes y aislar dependencias de API | Keploy | Respuestas, mocks y diferencias legítimas |
| Explorar historias de usuario completas | TestSprite | Interpretación, alcance y traza del recorrido |
| Crear planes y compartir ejecución e informes | mabl | Cobertura de los planes e integración con el equipo |
| Encontrar cambios visuales entre versiones o dispositivos | Applitools Eyes | Capturas de referencia y cambios intencionales |
| Construir una automatización web propia | Playwright MCP | Acciones, aserciones, datos y resultados persistidos |

La situación de cierre plantea una aplicación Java con pocas pruebas y código que debe permanecer en la organización. El ajuste técnico más directo entre las herramientas citadas es un generador unitario que opere dentro de esa infraestructura. Si el problema fuese una API con dependencias o flujos que deben verificarse de extremo a extremo, el punto de partida y las herramientas serían distintos. También hay solapamientos. Distintas combinaciones pueden cubrir una misma necesidad con costes de instalación y mantenimiento diferentes.

## Resumen final

- Diffblue Cover caracteriza unidades de Java. Keploy repite tráfico de API y simula dependencias.
- TestSprite parte de descripciones de comportamiento y explora recorridos. mabl organiza planes y resultados para equipos.
- Applitools Eyes comprueba apariencia. Playwright MCP aporta control del navegador a flujos diseñados por el equipo.
- Las aserciones, los dobles y las referencias visuales deben representar el criterio correcto.
- El lugar de ejecución, el tratamiento de los datos, la licencia y el coste de mantenimiento afectan la elección.

## MicroTest 1.13
