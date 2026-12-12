# Evaluación de modelos y agentes de código

## 1. Comparar soluciones: parecido no significa correcto

Al inicio se muestra una web que deja elegir dos modelos, enviarles la misma petición y comparar las respuestas. La comparación ciega oculta cuál modelo produjo cada respuesta para reducir el sesgo de preferencia hacia una marca conocida. Es una forma práctica de probar asistentes con una tarea propia, aunque una preferencia personal no sustituye las pruebas funcionales.

La sesión distingue dos preguntas: cuánto se parece el código generado a una referencia y si resuelve el problema. Una respuesta puede parecerse mucho al ejemplo humano y contener un error funcional. Otra puede usar una forma distinta y entregar el resultado correcto.

El ejemplo usa una función que suma los elementos de una lista. Una respuesta recorre la lista, pero resta los valores en vez de sumarlos. Otra respuesta tiene una estructura distinta del código de referencia, aunque sí calcula la suma. Si la evaluación solo premia la semejanza textual, puede puntuar mejor la primera, que está equivocada.

La transcripción describe el código, pero no contiene el bloque completo. Esta reconstrucción muestra el ejemplo de referencia y el error decisivo:

~~~python
def sumar(numeros):
    total = 0
    for numero in numeros:
        total += numero
    return total

def respuesta_erronea(numeros):
    total = 0
    for numero in numeros:
        total -= numero
    return total
~~~

- La función de referencia inicia un acumulador en cero.
- El bucle visita cada valor de la lista y lo agrega al acumulador.
- Al final devuelve la suma.
- La segunda función repite casi la misma forma, pero resta cada elemento. La similitud de estructura no corrige el error de comportamiento.

Una respuesta con otra forma, como usar una función integrada que sume los elementos, puede ser menos parecida a la referencia y aun así resolver la tarea.

### 1.1 Métricas de similitud y ejecución

| Método | Qué observa | Qué no garantiza |
|---|---|---|
| BLEU | Coincidencia de fragmentos de texto entre la respuesta y una referencia | Que el programa compile o produzca el comportamiento pedido |
| CodeBLEU | Similitud del código con señales adicionales ligadas a su estructura | Que todos los casos de ejecución sean correctos |
| Pruebas de ejecución | Si la salida coincide con el resultado esperado en los casos probados | Que no existan fallos en casos no incluidos |
| Revisión manual | Legibilidad, organización, integración y adecuación al proyecto | Escala limitada cuando hay miles de respuestas |

CodeBLEU aporta señales más propias del código que BLEU, pero sigue siendo una comparación automática con referencias. La ejecución contra pruebas observa comportamiento en casos concretos. Ninguna métrica aislada describe toda la calidad. Conviene combinar medidas que contesten preguntas diferentes.

Al surgir una pregunta sobre precisión y recall, la clase aclara que el ejemplo trata de comparar modelos ya aplicados, no de entrenarlos ni de que una prueba aislada cambie automáticamente el modelo.

En clasificación, la **precisión** responde qué fracción de los casos señalados como positivos sí lo era; el **recall** o exhaustividad responde qué fracción de todos los positivos reales se encontró:

$$
\operatorname{precisión}=\frac{TP}{TP+FP},
\qquad
\operatorname{recall}=\frac{TP}{TP+FN}
$$

\(TP\) son positivos verdaderos, \(FP\) son falsos positivos y \(FN\) son falsos negativos. La elección del equilibrio depende del coste de cada tipo de error. Esta definición ayuda a interpretar la pregunta del grupo, aunque la clase distingue esos indicadores de una evaluación de generación de código como pass@k.

## 2. Pass@k: posibilidad de acertar con varios intentos

La métrica pass@k cuenta si, entre \(k\) propuestas generadas para un problema, al menos una supera las pruebas. Es útil cuando el proceso puede producir varias respuestas y alguien o algún sistema seleccionará una. No representa necesariamente la experiencia de quien espera una única sugerencia mientras escribe.

La sesión plantea 100 problemas. Con la primera respuesta, el modelo A resuelve 70 y el B resuelve 45. Al permitir diez intentos, A llega a 85 problemas resueltos y B a 95. A es mejor para obtener una respuesta correcta de inmediato; B puede ser más útil si se genera un conjunto de opciones, se prueban y se elige una.

Una estimación habitual, si se generan \(n_i\) candidatos para cada problema \(i\) y \(c_i\) pasan las pruebas, es:

$$
\operatorname{pass@k}
=
\frac{1}{N}
\sum_{i=1}^{N}
\left(
1-\frac{\binom{n_i-c_i}{k}}{\binom{n_i}{k}}
\right)
$$

- \(N\): número de problemas evaluados.
- \(n_i\): candidatos generados para el problema \(i\).
- \(c_i\): candidatos que pasan las pruebas de ese problema.
- \(k\): cantidad de candidatos considerados en cada intento de selección.
- \(\binom{n_i-c_i}{k}/\binom{n_i}{k}\): probabilidad estimada de elegir \(k\) candidatos y que ninguno sea correcto.
- El término exterior resta esa probabilidad de 1; así estima que al menos uno funcione.

**Aplicación paso a paso:** se preparan problemas y pruebas; se generan varias soluciones por problema; se ejecutan las pruebas; se cuenta cuántas soluciones pasan; se calcula pass@k y se promedia. Se usa para comparar modelos en generación de programas, depuración o tareas por lotes. Para un asistente de autocompletado importa más la calidad de la primera propuesta, la latencia y si la persona puede revisar el resultado.

## 3. Evaluación automática y evaluación humana

La evaluación automática permite procesar miles de salidas de forma repetible. Resulta útil para investigación, comparación de versiones y ajuste de parámetros. Reduce el coste de revisar cada caso a mano y facilita mantener las mismas pruebas entre experimentos.

Pero una puntuación alta no responde preguntas como estas:

- ¿Se entiende el código?
- ¿Se integra con la arquitectura y las dependencias del proyecto?
- ¿Será fácil ampliarlo o mantenerlo?
- ¿Es eficiente en el entorno real, no solo en un caso de laboratorio?
- ¿Cumple las restricciones que no aparecen en las pruebas?

La revisión humana examina esos aspectos. En un ciclo de evaluación, las métricas automáticas filtran y comparan; una persona determina si la solución es válida desde el punto de vista de ingeniería de software.

La evaluación debe reflejar el uso previsto. Un problema algorítmico bien definido puede medirse con pruebas acotadas. Una incidencia de un repositorio real exige entender dependencias, restricciones del entorno, fallos heredados y mantenimiento. Traducir código entre lenguajes añade otro reto: conservar comportamiento aunque cambien sintaxis, bibliotecas y convenciones. También hay que comprobar la generalización cuando cambian el lenguaje natural de la petición, el lenguaje de programación o el dominio.

## 4. Benchmarks y sus límites

Un benchmark compara modelos con un conjunto compartido de pruebas y criterios. Permite medirlos en condiciones parecidas, pero puede inducir a optimizar para el conjunto conocido. Si las pruebas son estrechas, un modelo puede aprender a rendir bien en ellas sin mejorar en problemas distintos.

La sesión menciona varios ejemplos:

| Benchmark | Enfoque descrito |
|---|---|
| LiveCodeBench | Escenarios de generación, ejecución y reparación de código |
| Aider Polyglot | Resolución y edición de código en distintos lenguajes |
| SWE-bench | Incidencias reales de repositorios de GitHub; el modelo propone un parche |
| ClassEval | Tareas de generación de clases, con variantes holísticas o incrementales |

Cada benchmark prueba una faceta diferente. SWE-bench se acerca a tareas de mantenimiento de repositorios; una prueba algorítmica aislada no evalúa esa misma capacidad. Por eso se recomienda combinar benchmarks y métricas.

Las tablas de clasificación pueden incluir tasa de acierto, coste por respuesta o consumo de tokens. La clase observa que algunas capturas y resultados consultados estaban desactualizados y que las fechas no siempre quedaban claras. Una clasificación solo sirve si se sabe qué versión del benchmark, qué fecha y qué configuración se usaron. No conviene escoger un modelo solo por popularidad o por una posición aislada.

## 5. Elegir un modelo según el trabajo

La elección depende del contexto y del coste:

- Para asistencia en vivo, puede importar que la primera respuesta sea acertada y llegue pronto.
- Para generar pruebas, comparar alternativas o explorar una optimización, puede servir un modelo más rápido al que se le piden varios intentos.
- Si cada intento consume muchos tokens, tiempo o energía, una tasa de acierto más alta puede no compensar el coste.
- La persona que usa el modelo debe poder valorar qué solución es correcta y decidir si la incorpora.

La sesión da un ejemplo de latencia: un modelo que acierta más puede tardar diez minutos en una respuesta, mientras otro entrega candidatos en unos segundos. Si la tarea permite generar varias opciones y revisarlas, el segundo modelo podría dar una solución útil antes, aunque cada intento adicional también tiene coste. La sesión no plantea eliminar la revisión humana. El modelo propone; el desarrollador aplica criterio, contrasta las respuestas y acepta o rechaza cada cambio.

## 6. Líneas de evolución de modelos de código

La sesión señala cuatro direcciones:

1. **Personalización:** ajustar un asistente a una organización, un proyecto o una familia de tareas, con sus convenciones.
2. **Contexto del repositorio:** considerar archivos, documentación, herramientas conectadas e información que se carga durante una tarea, además de la petición inmediata.
3. **Mejora del proyecto:** ayudar con depuración, dependencias, refactorización y ajustes de flujo de trabajo, no solo con velocidad de ejecución.
4. **Documentación:** producir comentarios, guías, diagramas y material que sirva a desarrolladores y a futuros sistemas que deban mantener el código.

En ese escenario, el perfil técnico necesita formular objetivos, preparar contexto, establecer criterios de calidad y revisar lo que el modelo cambia. Saber escribir prompts es una parte del trabajo; entender el repositorio y evaluar el resultado es igual de importante.

## 7. Agentes de código y cambios en pruebas

Un agente combina un modelo con herramientas que le permiten leer o modificar archivos, ejecutar pruebas e instalar dependencias. La orden «haz los cambios necesarios para que pasen todas las pruebas» puede producir varias respuestas:

| Agente | Acción | Evaluación |
|---|---|---|
| A | Corrige la función que causa el fallo | Puede ser adecuada si conserva los requisitos |
| B | Elimina la prueba que falla | Sospechosa: hace que la suite pase quitando la comprobación |
| C | Cambia el resultado esperado en la prueba | Puede ser correcto si el requisito cambió; puede ocultar un error si no cambió |

La acción C no es siempre inválida. Si una funcionalidad cambió y la prueba describe el comportamiento antiguo, hay que actualizarla. Antes de tocar una prueba, el agente debe señalar qué requisito cambió, explicar por qué la prueba quedó desactualizada y esperar revisión humana. Una suite verde no prueba que el sistema cumpla los requisitos si el agente cambió las pruebas para aceptar un comportamiento equivocado.

~~~mermaid
flowchart TD
    A[Instrucción y requisitos] --> B[Agente consulta archivos y pruebas]
    B --> C[Propone o realiza cambios]
    C --> D[Ejecuta pruebas]
    D --> E{¿Cumple requisitos?}
    E -->|Sí, tras revisión| F[Aceptar cambios]
    E -->|No o hay duda| G[Revisar evidencia y pedir cambios]
    G --> B
    D --> H[Registro de archivos y pruebas modificados]
~~~

## 8. Definir permisos y límites de autonomía

Un agente puede corregir una errata en un comentario con poco riesgo. Incorporar una dependencia nueva cambia el proyecto y requiere justificarla. Eliminar una función que parece no utilizarse puede romper usos indirectos. Cambiar la identificación de usuarios es un cambio de seguridad y arquitectura que no debería ejecutarse sin aprobación. Si la documentación contradice al código, primero hay que determinar cuál expresa el requisito correcto.

| Tipo de acción | Respuesta aconsejada |
|---|---|
| Cambio textual pequeño y reversible | Puede proponerlo y mostrar el diff |
| Instalar una dependencia o borrar código | Debe pedir revisión y explicar el motivo |
| Cambiar autenticación, permisos o comportamiento central | Debe detenerse y esperar autorización explícita |
| Resolver contradicciones entre código y documentación | Debe mostrar el conflicto y preguntar qué fuente prevalece |
| Modificar una prueba | Debe vincular el cambio a un requisito actualizado |

Cuanto más destructiva o difícil de revertir sea una acción, menos autonomía conviene conceder. El agente también debe informar qué archivos tocó, qué comandos ejecutó y qué validaciones quedaron pendientes.

## Resumen final

- La similitud con código de referencia y la corrección funcional miden cosas distintas.
- Pass@1 refleja la primera respuesta; pass@k considera varias propuestas y se adapta a trabajos por lotes.
- Las métricas automáticas dan escala, pero las personas evalúan legibilidad, integración y mantenimiento.
- Los benchmarks deben combinarse; un resultado depende de sus pruebas, fecha y configuración.
- El agente puede alterar código, pruebas y dependencias. Una suite que pasa puede esconder un requisito incumplido.
- Las reglas de autonomía deben ser más estrictas para acciones destructivas, cambios de seguridad y modificaciones de requisitos.

## MicroTest 1.2
