# Automatización de tareas en el ciclo de desarrollo de software

## 1. Propósito y criterio de automatización

El tema abre con una pregunta práctica: ¿qué tareas del desarrollo conviene automatizar y con qué tipo de herramienta? La decisión no debe ser “usar IA porque está disponible”. Primero se identifica el problema, la frecuencia, el resultado esperado y la forma de comprobarlo.

La IA puede ayudar a interpretar información ambigua, resumir contexto, localizar componentes o proponer alternativas. En cambio, si una regla está bien definida y debe ejecutarse igual cada vez, una herramienta determinista suele ser más apropiada: compiladores, formateadores, análisis estático, ejecutores de pruebas, sistemas de construcción y CI.

La comparación correcta abarca el ciclo completo. Una generación rápida que exige mucha revisión o corrección puede no ahorrar tiempo.

### Medición del tiempo total

$$
T_{\text{total}} =
T_{\text{solicitud}} +
T_{\text{generación}} +
T_{\text{revisión}} +
T_{\text{corrección}} +
T_{\text{validación}} +
T_{\text{integración}}
$$

**Variables:** \(T_{\text{solicitud}}\) es el tiempo de formular la tarea y reunir contexto; \(T_{\text{generación}}\), el de producir una propuesta; \(T_{\text{revisión}}\), el de inspeccionarla; \(T_{\text{corrección}}\), el de arreglar errores; \(T_{\text{validación}}\), el de ejecutar pruebas y comprobaciones; y \(T_{\text{integración}}\), el de incorporar el cambio al proyecto.

**Pasos de uso:** medir el tiempo manual de una tarea comparable; medir cada componente del proceso asistido; sumar el tiempo total; contrastar calidad, defectos, seguridad y mantenibilidad. El beneficio de tiempo solo es positivo si \(T_{\text{manual}}-T_{\text{total}}>0\), y además deben cumplirse los requisitos de calidad y seguridad.

**Cuándo se usa:** al decidir si se automatiza una tarea, comparar una herramienta tradicional con IA o evaluar un piloto. Deben compararse tareas y condiciones semejantes, no una demostración favorable con un flujo manual distinto.

## 2. Alcance del ciclo de software

La automatización puede aparecer en muchas etapas:

1. análisis de requisitos y planificación;
2. creación inicial del proyecto y configuración del entorno;
3. implementación y cambios incrementales;
4. comprensión y búsqueda dentro de repositorios;
5. generación y extensión de pruebas;
6. revisión, refactorización, depuración y seguridad;
7. documentación y comunicación de cambios;
8. modernización, migración y actualización tecnológica;
9. despliegue, operación e investigación de incidentes.

La herramienta adecuada depende de la tarea. No todos los pasos son seguros para la misma autonomía: redactar documentación tiene consecuencias distintas a ejecutar un despliegue en producción.

## 3. Niveles de autonomía

| Nivel | Qué hace el sistema | Control recomendado |
|---|---|---|
| Sugerencia en el IDE | Propone una continuación o explicación; la persona decide si la usa. | Revisar el fragmento antes de aceptarlo. |
| Edición con confirmación | Puede proponer o aplicar cambios a archivos después de la aprobación del usuario. | Revisar diferencias y validar el conjunto de archivos afectados. |
| Agente con herramientas | Planifica pasos, navega el repositorio, modifica archivos y ejecuta comandos o pruebas. | Limitar permisos, conservar registro de acciones, revisar diffs y poder revertir. |

A mayor autonomía, mayores permisos y superficie de impacto. La trazabilidad, los límites de ejecución, la supervisión y los mecanismos de recuperación son parte del diseño, no accesorios.

## 4. Flujo de trabajo asistido

~~~mermaid
flowchart TD
  A[Petición, requisito o incidente] --> B[Recuperar contexto del repositorio]
  B --> C[Analizar y proponer un plan]
  C --> D{¿Se autoriza la acción?}
  D -- No --> E[Aclarar o ajustar la propuesta]
  E --> C
  D -- Sí --> F[Implementar con herramientas]
  F --> G[Ejecutar pruebas y comprobaciones]
  G --> H{¿Cumple requisitos?}
  H -- No --> I[Revisar errores y corregir]
  I --> G
  H -- Sí --> J[Revisión humana e integración]
  J --> K[Aprobación para acciones de impacto alto]
~~~

El flujo común recibe una solicitud, consulta código, documentación y pruebas relevantes, propone una respuesta o plan, y luego ejecuta herramientas autorizadas. Los resultados de pruebas alimentan un ciclo de corrección. Las acciones de impacto alto deben tener un punto de aprobación humana.

## 5. Nueve ámbitos de aplicación

### 5.1 Requisitos y planificación

Los requisitos iniciales pueden estar incompletos, ser ambiguos o contradecirse. Un asistente puede identificar preguntas pendientes, señalar conflictos y dividir una iniciativa en tareas más pequeñas. Por ejemplo, si se pide “mejorar el precio” sin aclarar impuestos, descuentos o redondeo, debe solicitarse precisión antes de implementar.

La sesión cita Atlassian Rovo, Sourcegraph Cody y soluciones con RAG como ejemplos de herramientas o enfoques para trabajar con contexto. Su mención describe el material de clase, no una garantía sobre las capacidades actuales de cada producto.

### 5.2 Arranque de proyecto y entorno

La IA puede preparar estructuras de carpetas, archivos de configuración, dependencias, Docker o una canalización de CI. Los borradores deben revisarse para verificar:

- versiones compatibles;
- dependencias necesarias y no excesivas;
- secretos y variables de entorno;
- puertos, permisos y comandos;
- diferencias entre desarrollo, pruebas y producción.

Una configuración que “parece funcionar” puede exponer credenciales o usar versiones obsoletas.

### 5.3 Implementación incremental

Para una función de producto, se puede pedir una ruta/controlador, un servicio, validación o un DTO, siguiendo el diseño existente. La sesión favorece entregar contexto y trabajar en incrementos verificables en lugar de pedir una aplicación completa en un único prompt.

Cursor, Aider y Copilot aparecen como ejemplos de asistencia en edición. La persona debe revisar cómo se integra el cambio con el resto del sistema, en vez de aceptar una gran modificación sin inspección.

### 5.4 Comprensión y búsqueda en repositorios

Ante un defecto de precios, por ejemplo, hay que ubicar dónde se calcula el precio, qué módulos lo llaman y qué pruebas cubren el comportamiento. La búsqueda literal encuentra nombres coincidentes; la búsqueda semántica intenta hallar código relacionado por significado. Ninguna basta por sí sola.

Las respuestas deben aportar rutas o fragmentos que permitan comprobar su fundamento. RAG puede ayudar a recuperar contexto, pero está limitado por la ventana de contexto, el índice y la calidad de la recuperación.

### 5.5 Generación y ampliación de pruebas

Un modelo puede proponer pruebas unitarias o de integración y cubrir casos límite. Para un descuento, entre los ejemplos útiles están 0 %, 100 %, un porcentaje negativo, un porcentaje fuera del rango admitido y valores en los límites.

Las pruebas generadas pueden repetir un defecto del código actual. El oráculo debe ser el requisito, no únicamente la implementación existente. Una cobertura del 100 % indica que se ejecutaron líneas o ramas medidas; no prueba que todos los comportamientos relevantes tengan aserciones adecuadas.

También se menciona generar datos de prueba sintéticos en vez de usar información personal real.

### 5.6 Revisión, refactorización, depuración y seguridad

La IA puede ayudar a detectar duplicación, defectos posibles, consultas SQL sospechosas, problemas de seguridad o dependencias que merecen revisión. Debe complementar analizadores y escáneres especializados:

- análisis estático para reglas y patrones definidos;
- herramientas de seguridad y dependencias para vulnerabilidades conocidas;
- búsqueda de secretos para credenciales expuestas;
- revisión humana para intención, contexto y riesgo.

Sentry aparece como ejemplo relacionado con errores e incidentes. La señal generada debe confirmarse con evidencia y pruebas; una explicación plausible no confirma la causa raíz.

### 5.7 Documentación y comunicación

Un modelo puede preparar resúmenes de cambios, instrucciones de uso o documentación de API. La sesión menciona Mintlify como ejemplo de herramientas relacionadas con documentación. El texto requiere verificación: debe describir el comportamiento real, no el que el código parece sugerir.

Las tareas documentales suelen tener menor riesgo operativo que editar producción, aunque la información incorrecta también puede causar errores de uso.

### 5.8 Refactorización, modernización y migración

La **refactorización** cambia la estructura interna sin cambiar el comportamiento observable. La **migración** actualiza lenguaje, plataforma o bibliotecas y puede cambiar el comportamiento o las interfaces. Por ello, la migración requiere más validación.

La clase menciona AWS Transform, Kilo y OpenHands como ejemplos de enfoques o agentes para modernización, trabajo guiado por especificaciones y tareas de ingeniería. Los cambios deben ejecutarse de forma incremental, con pruebas antes y después, y revisión de incompatibilidades de APIs.

### 5.9 Despliegue, operaciones e incidentes

Los sistemas de observabilidad pueden aportar registros, trazas y errores para investigar incidentes. La sesión menciona asistentes de investigación y cambios relacionados con Sentry. En producción, una acción automatizada tiene consecuencias potencialmente mayores que un borrador local; deben fijarse permisos y aprobaciones.

## 6. Caso integrado: cambio en un descuento

Un incidente modifica el comportamiento de precios y descuentos. El trabajo asistido puede dividirse en estas etapas:

1. analizar el incidente y precisar el requisito;
2. localizar la implementación y sus dependencias;
3. preparar un plan de cambios para varios componentes;
4. modificar el código;
5. generar o actualizar pruebas, incluidos límites;
6. ejecutar las pruebas y analizar fallos;
7. revisar diff, riesgos y posibles cambios de pruebas;
8. aprobar e integrar el cambio;
9. tratar el despliegue como una decisión separada, con autorización apropiada.

Si el descuento pasó de 10 % a 15 %, actualizar una prueba para reflejar el nuevo requisito puede ser correcto. Pero el agente debe explicar qué cambió y por qué. Si modifica pruebas para hacerlas pasar sin respaldo del requisito, puede ocultar el defecto en lugar de resolverlo. El resultado verde debe leerse junto con los cambios realizados.

## 7. Cómo decidir qué automatizar

Antes de seleccionar un modelo:

1. definir la tarea, frecuencia y resultado esperado;
2. decidir si las reglas son deterministas o requieren interpretar ambigüedad;
3. identificar el contexto necesario y su fuente;
4. escoger las herramientas y acciones disponibles;
5. fijar el nivel de autonomía y los permisos;
6. definir cómo se validará la salida;
7. medir tiempo total, calidad, defectos, coste e integración.

Si la regla es formal y repetible, conviene comenzar por una herramienta determinista. Si la tarea exige interpretar lenguaje, buscar relaciones o formular propuestas, un modelo puede ayudar, con validación adecuada. Con frecuencia el mejor flujo combina IA para analizar o proponer y herramientas tradicionales para comprobar.

## Resumen final

- Automatizar empieza por definir el problema y el resultado; la disponibilidad de IA no es por sí sola una razón.
- Las reglas formales suelen favorecer herramientas deterministas; la IA aporta valor ante lenguaje ambiguo, contexto amplio y propuestas.
- El tiempo debe medirse de extremo a extremo, incluyendo solicitud, revisión, correcciones, validación e integración.
- La autonomía va desde sugerir hasta ejecutar acciones como agente; cada nivel requiere permisos y supervisión acordes.
- Los nueve ámbitos cubren requisitos, configuración, implementación, repositorios, pruebas, revisión y seguridad, documentación, migración y operaciones.
- Las pruebas se deben contrastar con requisitos independientes; cobertura alta o pruebas verdes no son garantías suficientes.
- Los cambios de pruebas y las acciones de producción requieren especial atención y trazabilidad.
- El mejor sistema combina análisis asistido, herramientas deterministas, revisión humana y medición del impacto real.

## MicroTest 1.7
