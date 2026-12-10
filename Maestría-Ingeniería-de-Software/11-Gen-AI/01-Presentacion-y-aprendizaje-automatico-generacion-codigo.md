# Presentación y aprendizaje automático aplicado a la generación de código

## 1. Marco de la asignatura

La asignatura continúa el estudio de la inteligencia artificial aplicado al desarrollo de software. Combina fundamentos con ejemplos prácticos, porque las herramientas cambian con rapidez y un modelo o una interfaz puede quedar desactualizado en pocos meses. El aprendizaje que perdura es entender qué tarea se delega, qué información necesita el sistema y cómo se verifica el resultado.

### 1.1 Bloques temáticos

| Tema | Contenido |
|---|---|
| 1 | Aprendizaje automático aplicado a la generación de código |
| 2 | Modelos generativos especializados en programación |
| 3 | Automatización de tareas repetitivas en el ciclo de desarrollo |
| 4 | Integración de IA en entornos de desarrollo y asistencia al escribir código |
| 5 | Generación de pruebas, verificación y calidad de software |
| 6 | Optimización de algoritmos con inteligencia artificial |

La dinámica anunciada incluye sesiones semanales, demostraciones, ejercicios abiertos y trabajo guiado con herramientas. Se espera que el estudiante examine tanto lo que la IA puede hacer como sus límites.

### 1.2 Evaluación y actividades descritas

La sesión presenta dos entregas que suman el 80 % de la nota y una prueba final que aporta el 20 %. También hay cuestionarios de autoevaluación al terminar los temas. La primera actividad consiste en desarrollar una aplicación sencilla con ayuda de un asistente. La segunda continúa el trabajo y pide crear pruebas para esa aplicación.

Para la primera entrega, el diseño sigue siendo responsabilidad del estudiante: definir requisitos funcionales, delimitar el alcance, preparar un diagrama de clases y decidir qué datos manejará el sistema. Después se usa un asistente para producir el código, se conserva la conversación y se prepara una memoria con una evaluación crítica. La propuesta es que, en lo posible, todo el código salga del asistente mientras el estudiante aporta instrucciones y revisa las respuestas. La sesión pide interacción directa, en vez de delegar el proyecto completo a un agente autónomo, para practicar cómo formular instrucciones, aportar contexto y corregir resultados.

La segunda actividad reutiliza la aplicación y pide generar pruebas unitarias y el entorno de pruebas con un asistente. Se debe valorar si las pruebas verifican el comportamiento requerido y qué partes del proceso resultaron más rápidas o más lentas con IA. La planificación sugerida es empezar la primera actividad alrededor de la semana 4 y entregarla cerca de las semanas 9 o 10; la segunda empieza alrededor de la semana 11 y se completa hacia la semana 15. La fecha final que se menciona es el 14 de diciembre de 2026. Las entregas pueden adelantarse; se recomienda avisar en el foro de la actividad para que quede constancia de que ya está lista.

## 2. Qué significa que una IA programe

Generar texto con forma de código no equivale a resolver un problema de programación. Una solución debe respetar la sintaxis del lenguaje, compilar o ejecutarse, producir el comportamiento pedido y encajar en el proyecto donde se usará. También debe poder revisarse y mantenerse.

Programar tiene una dimensión creativa. Para una misma necesidad pueden existir soluciones distintas: una función factorial puede implementarse con un bucle, con recursión o con programación dinámica. La tarea exige elegir cómo representar el problema y qué compromisos aceptar; no consiste solo en copiar una regla mecánica.

La sesión compara esta tarea con generar dibujos y cuentos. Aunque una petición permita muchas respuestas, siguen existiendo límites implícitos: se espera que una figura humana tenga dos brazos y dos piernas, y un cuento infantil use lenguaje sencillo y evite expresiones impropias. El usuario puede acotar estilo, nivel de detalle o personajes. En programación, las restricciones funcionales suelen ser más estrictas: una salida que «casi» calcula el área o la media no es correcta.

El aprendizaje automático busca regularidades en los datos. En código, puede aprender patrones de escritura, relaciones entre instrucciones, estructuras de control, llamadas a funciones y usos frecuentes de bibliotecas. Con esos patrones genera una continuación probable o una solución que se parece a ejemplos vistos. La semejanza estadística ayuda, pero no demuestra que la respuesta sea correcta.

### 2.1 Restricciones de una salida válida

En una imagen o un cuento puede haber varios resultados aceptables. El código suele tener criterios más estrictos:

- **Sintácticos:** debe respetar las reglas del lenguaje. Un paréntesis sin cerrar puede impedir la ejecución.
- **Semánticos:** las instrucciones deben significar lo que se pretendía. Una función puede compilar y aun así restar cuando debía sumar.
- **Funcionales:** el resultado debe cumplir el requisito. Si se pide la media de diez valores, no basta con devolver un número cercano.
- **De contexto:** la solución debe usar las bibliotecas, convenciones y restricciones del proyecto.

Por eso la tarea difícil no es producir caracteres que parezcan código, sino comprender el problema, identificar sus condiciones y escoger una solución adecuada.

### 2.2 Ejemplo matemático: factorial

La sesión usa el factorial para mostrar que un mismo problema admite más de una estrategia. En la versión recursiva:

$$
\operatorname{factorial}(n)=
\begin{cases}
1, & n=0 \\
n \cdot \operatorname{factorial}(n-1), & n>0
\end{cases}
$$

- \(n\) es un entero no negativo.
- El caso base \(n=0\) devuelve 1 y detiene la recursión.
- Para \(n>0\), la función multiplica \(n\) por el factorial del entero anterior.
- Se usa cuando la definición del problema es recursiva. Una solución iterativa puede evitar muchas llamadas; la programación dinámica sirve cuando se reutilizan subresultados.

La fórmula ilustra la idea. La implementación también debería decidir qué hacer con entradas negativas, valores no enteros y números demasiado grandes.

## 3. Antes de pedir código: precisar el problema

La petición «escribe una función que calcule la nota media del alumnado» parece clara, pero deja decisiones sin resolver. El asistente podría escogerlas por su cuenta y producir una función que compile, aunque no refleje las reglas académicas reales.

| Pregunta de requisitos | Decisión que cambia en la implementación |
|---|---|
| ¿En qué lenguaje se escribirá? | Sintaxis, tipos y convenciones |
| ¿Los datos llegan como lista, arreglo o argumentos separados? | Firma de la función y recorrido de valores |
| ¿Qué rango de notas se admite? | Validación de entradas |
| ¿Qué escala se usa? | Interpretación del resultado; la sesión contrasta 0 a 10 y 0 a 30 |
| ¿Qué ocurre con actividades sin nota? | Excluirlas, tratarlas como cero o rechazar la entrada |
| ¿Cuántos decimales se devuelven? | Precisión y presentación |
| Si se requiere un entero, ¿se redondea o se trunca? | Regla de conversión |
| ¿El resultado es numérico o una categoría como «bien» o «notable»? | Tipo de salida y reglas de clasificación |

Estas preguntas se parecen al análisis de requisitos de un proyecto real. La IA no debería decidir por sí sola reglas de negocio que el cliente o el equipo aún no ha definido. Un prompt útil explica el objetivo, las entradas, los límites, el resultado esperado y las restricciones del entorno.

~~~mermaid
flowchart TD
    A[Necesidad del usuario] --> B[Preguntas y requisitos]
    B --> C[Contexto, tipos y restricciones]
    C --> D[Propuesta de código]
    D --> E[Compilación y pruebas]
    E --> F[Revisión humana]
    F -->|Cumple| G[Integración en el proyecto]
    F -->|No cumple| B
~~~

## 4. Aplicaciones de IA durante el desarrollo

La sesión describe usos que cubren más que la escritura de un archivo completo:

| Uso | Qué puede aportar | Qué debe comprobar quien desarrolla |
|---|---|---|
| Código desde lenguaje natural | Crear una función o bloque desde una descripción | Que incluya todas las reglas y el comportamiento sea correcto |
| Autocompletado | Anticipar líneas, completar funciones y proponer alternativas en el IDE | Que la sugerencia haga lo pedido y respete el contexto |
| Corrección | Señalar fallos sintácticos o discrepancias entre comentarios y comportamiento | Que el diagnóstico sea real y el arreglo no añada otro fallo |
| Refactorización y optimización | Simplificar, buscar redundancias, localizar código muerto o proponer cambios estructurales | Que se conserve la funcionalidad y se mida la mejora |
| Pruebas | Proponer pruebas unitarias y casos de error | Que incluya límites, casos negativos y entradas inválidas |
| Migración | Adaptar código a bibliotecas, versiones o plataformas nuevas | Que la lógica y las dependencias sigan siendo válidas en el destino |
| Documentación | Explicar funciones, describir parámetros y generar ejemplos | Que el texto coincida con el comportamiento real |
| Requisitos y seguridad | Ayudar a detectar contradicciones y posibles vulnerabilidades | Que una persona confirme el requisito y valide cualquier corrección |

La IA puede ahorrar trabajo repetitivo, pero las pruebas automáticas no reemplazan la lectura técnica. Una propuesta puede ser sintácticamente válida y no resolver la necesidad.

En la conversación también se proponen usos antes y después de escribir código: revisar requisitos para encontrar contradicciones, como exigir inicio de sesión para comprar y permitir a la vez comprar como invitado; ejecutar pruebas al hacer cada commit; apoyar mantenimiento y monitorización; generar alertas; y analizar código en busca de vulnerabilidades. En una revisión de seguridad, el asistente puede señalar el fragmento, explicar el riesgo y sugerir un cambio. Una persona debe confirmar el diagnóstico y revisar la corrección antes de integrarla.

Como ejemplo de generación desde lenguaje natural, la sesión menciona pedir el volumen de una esfera. El asistente podría escoger Python, usar la constante matemática adecuada, añadir comentarios y validar que el radio no sea negativo. La petición sola no fija todas esas decisiones: hay que confirmar lenguaje, unidades, precisión y política para entradas inválidas.

La transcripción no conserva el código que se generó. Esta reconstrucción didáctica representa las decisiones que menciona:

~~~python
import math

def volumen_esfera(radio):
    if radio < 0:
        raise ValueError("El radio no puede ser negativo")
    return (4 / 3) * math.pi * radio ** 3
~~~

- La importación da acceso a la constante \(\pi\).
- La función recibe el radio.
- La condición rechaza un radio negativo y comunica que la entrada no es válida.
- La última línea aplica la fórmula \(V=\frac{4}{3}\pi r^3\) y devuelve el volumen.
- La fórmula presupone que el radio está expresado en una unidad coherente; el cubo del radio determina la unidad cúbica del resultado.

En corrección automática, un comentario puede decir que una función calcula el área de un triángulo mientras el código multiplica base por altura sin dividir entre dos. El programa puede ejecutarse y aun así contradecir su propósito. Un asistente podría detectar la diferencia entre descripción y comportamiento, aunque su sugerencia también debe revisarse.

En refactorización, puede buscar cuellos de botella, código muerto o redundante y proponer reorganizar clases. Una mejora interna debe conservar la funcionalidad externa. No se debe aceptar un cambio solo porque produce un código más corto o una métrica favorable.

### 4.1 Pruebas: el ejemplo de los números pares

En la sesión se muestra una función que determina si un número es par y dos pruebas para valores positivos pares. La transcripción describe la operación, pero no conserva el bloque exacto. Esta reconstrucción reproduce la lógica explicada:

~~~python
def es_par(numero):
    return numero % 2 == 0
~~~

- La primera línea declara una función que recibe un valor llamado número.
- El operador módulo calcula el residuo al dividirlo entre dos.
- La comparación con cero verifica si el residuo es nulo.
- La función devuelve verdadero si es par y falso en otro caso.

Probar 2 y 4 solo comprueba dos casos del mismo tipo. Una suite más útil incluiría un impar positivo, un par negativo, un impar negativo, cero y los límites del tipo de dato admitido. Si se aceptan decimales o texto, también hace falta definir qué ocurre con esas entradas. La cobertura mide qué partes se ejecutaron; por sí sola no demuestra que los resultados sean correctos.

### 4.2 Código heredado y migración

En sistemas antiguos puede haber código escrito en C, Pascal o COBOL, con documentación escasa. La gente que lo creó quizá ya no mantenga el sistema. Un asistente puede ayudar a explicar funciones, adaptar bibliotecas y llevar una aplicación a otra plataforma. Aun así, debe conservarse el comportamiento original y comprobarse contra las restricciones del sistema nuevo. Migrar no siempre es una conversión literal: pueden cambiar APIs, dependencias, convenciones y requisitos del entorno.

La clase ilustra el problema con un comentario que podría aparecer en un sistema heredado: «No sé por qué funciona así, pero funciona. No tocar.» Se refiere a código cuyo comportamiento nadie se atreve a cambiar porque falta una explicación de la decisión original. Un asistente puede ayudar a entenderlo, pero el equipo debe comprobar su explicación antes de modificar una pieza crítica.

### 4.3 Documentación y mantenimiento

Comentarios, ejemplos de uso y documentación de parámetros ayudan a que el conocimiento del sistema no quede en manos de una sola persona. La IA puede generar borradores en formatos conocidos, pero una explicación inventada o desactualizada induce a errores. El texto se compara con el código existente.

## 5. Cómo se prepara un corpus de código

Un modelo especializado depende de los ejemplos con que aprende. Reunir repositorios sin filtrar no basta: el corpus debe tener fuentes adecuadas, variedad y una relación clara con la tarea que se quiere resolver.

### 5.1 Fuentes y selección

La sesión menciona repositorios abiertos como GitHub y GitLab, documentación oficial y comunidades de preguntas y respuestas como Stack Overflow o Reddit. Cada fuente aporta algo distinto:

- Los repositorios muestran proyectos y estilos reales.
- La documentación oficial suele explicar APIs y usos previstos.
- Los foros conservan problemas concretos y propuestas de solución.
- Los cambios, incidencias y versiones corregidas pueden enseñar cómo se repara un fallo.

La selección depende del propósito. Un modelo para detectar errores necesita ejemplos de errores y sus correcciones. Un asistente general puede beneficiarse de código acompañado de comentarios. No hay una regla única para conservar o eliminar un fragmento: primero se define para qué se entrena el sistema.

### 5.2 Preparación de datos

El flujo descrito en la sesión puede resumirse así:

1. **Limpieza:** quitar contenido irrelevante, duplicados y fragmentos que solo añaden ruido.
2. **Tokenización:** separar código en unidades que el modelo pueda representar, distinguiendo palabras reservadas, identificadores y operadores.
3. **Normalización:** reducir diferencias de formato o nomenclatura que no cambian el sentido.
4. **Representación estructural y semántica:** conservar relaciones entre argumentos, operaciones, funciones y valores de retorno, en vez de tratar el programa como una secuencia de palabras.
5. **Etiquetado cuando haga falta:** marcar qué versión contiene un error, cuál es la corrección o qué explica un comentario.

En código, un símbolo pequeño puede cambiar el comportamiento. El operador mayor que frente a mayor o igual, un punto y coma o un signo de exclamación pueden alterar el resultado. La tokenización debe conservar detalles que quizá serían menores en prosa.

### 5.3 Duplicados, errores y sesgos

Muchas copias del mismo fragmento pueden darle un peso excesivo a una solución. También pueden provocar filtraciones entre entrenamiento, validación y prueba: el modelo ve una función durante el entrenamiento y luego parece acertarla porque encontró una copia en la evaluación.

Los ejemplos erróneos no siempre se descartan. Si se conserva el error junto con su corrección y una etiqueta clara, puede servir para entrenar detección y reparación. Sin esa distinción, el modelo puede aprender el patrón defectuoso como si fuera válido. La variedad de lenguajes y estilos amplía lo que el modelo puede cubrir, aunque una distribución desequilibrada puede sesgarlo hacia los lenguajes o comunidades más representados.

Entrenar desde cero un modelo de generación de código requiere datos, cómputo y experiencia que suelen exceder los recursos de una persona. En la asignatura interesa entender cómo se construyen y evalúan estos sistemas, aunque en el trabajo cotidiano se use un modelo existente.

~~~mermaid
flowchart LR
    A[Repositorios, documentación y foros] --> B[Selección según la tarea]
    B --> C[Limpieza y deduplicación]
    C --> D[Tokenización y normalización]
    D --> E[Relaciones estructurales y etiquetas]
    E --> F[Entrenamiento y evaluación]
~~~

## 6. Legibilidad, coste y supervisión

Una solución puede funcionar y ser difícil de comprender. La sesión plantea un código que realiza una operación sencilla de forma innecesariamente enrevesada y con coste asintótico favorable. Que sea rápido no compensa que nadie del equipo pueda mantenerlo. La legibilidad, la estructura y la facilidad para cambiar el programa forman parte de la calidad.

La supervisión permite detectar si el modelo eligió un patrón adecuado, respetó los requisitos y produjo algo que seguirá siendo comprensible meses después. No basta con ejecutarlo una vez. Si aparece un error o hay que ampliar la función, el equipo necesita entender lo que se escribió.

## Resumen final

- La generación de código se apoya en patrones aprendidos, pero parecerse a ejemplos no prueba que el programa cumpla su función.
- Una solución válida respeta sintaxis, semántica, requisitos y contexto.
- Las decisiones de negocio, como tratar notas faltantes o redondear promedios, deben precisarse antes de pedir código.
- La IA puede asistir en escritura, corrección, pruebas, migración, documentación y análisis; una persona verifica cada resultado.
- El corpus se selecciona y prepara según la tarea. Duplicados, errores sin etiquetar y sesgos cambian lo que aprende el modelo.
- Un programa también debe ser entendible y mantenible, además de ejecutarse.

## MicroTest 1.1
