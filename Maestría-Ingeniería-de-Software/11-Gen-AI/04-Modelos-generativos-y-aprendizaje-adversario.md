# Modelos generativos y aprendizaje adversario para código

## 1. Pregunta central del tema

Esta cuarta sesión abre el tema 2: cómo se diseñan modelos que generan código y qué señales les permiten mejorar. La clase organiza el problema en tres preguntas:

1. ¿Cómo se representa la petición y el programa?
2. ¿Cómo se produce el código?
3. ¿Cómo se evalúa la salida y se informa al modelo de sus errores?

La generación de código abarca tareas distintas. Crear una función desde una descripción requiere relacionar texto con una implementación. Traducir un programa entre lenguajes debe conservar el comportamiento. Optimizar exige definir qué se quiere mejorar y cómo medirlo. Generar pruebas busca comprobar que las pruebas detecten errores. Cambiar una implementación existente requiere respetar el contexto del proyecto.

Por eso, una puntuación solo tiene sentido si se sabe qué tarea y qué propiedad mide. Una evaluación de sintaxis no prueba que el programa funcione; una prueba de ejecución no garantiza que el código se integre con el resto del sistema.

## 2. Dimensiones que se combinan al construir un modelo

En la conversación se nombran aprendizaje supervisado, procesamiento del lenguaje natural, Transformers, aprendizaje por refuerzo y redes generativas adversarias (GAN). Son conceptos de distintas dimensiones, no alternativas que deban excluirse entre sí.

| Dimensión | Pregunta que responde | Ejemplos |
|---|---|---|
| Campo o tipo de problema | ¿Qué datos se procesan? | Lenguaje natural y código |
| Arquitectura | ¿Cómo se organiza el cálculo? | Transformer, red recurrente, codificador-decodificador |
| Método de aprendizaje | ¿Cómo se ajustan los parámetros? | Supervisado, autosupervisado, por refuerzo |
| Enfoque de generación | ¿Cómo se producen o evalúan salidas nuevas? | Modelo autoregresivo, difusión, GAN |
| Tarea | ¿Qué debe hacer el sistema? | Generar, traducir, reparar, probar o buscar código |

Estos elementos pueden combinarse. Un Transformer puede recibir preentrenamiento autosupervisado y luego ajuste por refuerzo. Un modelo de código puede formar parte de un sistema con generador y discriminador. El tipo de arquitectura no define por sí solo el objetivo de aprendizaje ni la tarea.

El conjunto de entrenamiento también limita lo que el modelo aprende. Si contiene sobre todo funciones sencillas en un lenguaje, el modelo tendrá más ejemplos de ese patrón que de otros. Puede incluir código desactualizado, defectuoso o de estilo poco claro. Antes de evaluar, hay que preguntar qué situaciones aparecen en los datos y cuáles faltan.

## 3. Qué es una GAN

Una red generativa adversaria contiene dos componentes que se entrenan en competencia:

- **Generador \(G\):** produce ejemplos nuevos. Para código, puede recibir una descripción y proponer un programa.
- **Discriminador \(D\):** intenta distinguir muestras del corpus de muestras generadas.

«Real» significa que un fragmento proviene del conjunto de datos. No significa que sea correcto, seguro, eficiente o bien escrito. Si el corpus contiene malas prácticas, el discriminador puede aprenderlas como rasgos de origen.

Una GAN clásica busca este equilibrio:

$$
\min_G \max_D
\left(
\mathbb{E}_{x,c\sim p_{\mathrm{datos}}}
[\log D(x,c)]
+
\mathbb{E}_{z\sim p_z,\,c}
[\log(1-D(G(z,c),c))]
\right)
$$

- \(G\) es el generador y \(D\) el discriminador.
- \(x\) es un programa del corpus.
- \(c\) es la condición, por ejemplo la petición «ordena esta lista».
- \(z\) es una entrada aleatoria que ayuda a producir propuestas distintas.
- \(D(x,c)\) estima si el programa \(x\), junto con la condición \(c\), parece provenir de los datos.
- El discriminador intenta clasificar el origen; el generador intenta producir salidas que lo engañen.

**Entrenamiento, paso a paso:**

1. El generador produce programas condicionados por una petición.
2. El discriminador compara ejemplos del corpus con los generados.
3. Se actualiza el discriminador para distinguir mejor ambas fuentes.
4. Se mantiene temporalmente fijo el generador y se usa la señal del discriminador para ajustarlo.
5. Se alternan las actualizaciones; los dos componentes cambian durante el entrenamiento.

Se usa esta idea cuando se quiere que un generador aprenda a producir muestras parecidas a una distribución de datos. En código, la competición puede mejorar la plausibilidad o la estructura. Por sí sola no demuestra que una salida satisfaga la petición ni que pase pruebas funcionales.

~~~mermaid
flowchart LR
    A[Petición o condición] --> G[Generador]
    Z[Semilla o ruido] --> G
    G --> S[Programa generado]
    R[Ejemplos del corpus] --> D[Discriminador]
    S --> D
    A --> D
    D -->|Señal de aprendizaje| G
~~~

### 3.1 Por qué el discriminador no basta

Un discriminador entrenado para reconocer ejemplos del corpus aprende a estimar semejanza con esos ejemplos. No conoce automáticamente el comportamiento esperado. Un código puede parecer familiar y contener un error lógico; dos programas con estructuras distintas pueden resolver la misma tarea.

La clase muestra una función que debería devolver el mayor de dos números. El primer estilo se parece al corpus, pero compara con el operador incorrecto. La transcripción describe el error, no conserva el código literal. Esta reconstrucción muestra la diferencia:

~~~python
def mayor(a, b):
    return a if a < b else b

def mayor_correcto(a, b):
    return a if a > b else b
~~~

- La primera línea declara una función con dos argumentos.
- La primera condición devuelve \(a\) cuando \(a<b\), que en ese caso es el menor. En caso contrario devuelve \(b\), así que la función obtiene el mínimo.
- En la segunda función solo cambia el sentido de la comparación; ahora se devuelve el mayor.

Una métrica centrada en el estilo podría preferir la primera si su forma se parece más al corpus. Hace falta una señal que compruebe el requisito, como ejecutar pruebas con distintos pares de valores. También pueden incorporarse medidas de eficiencia, seguridad o uso de memoria, pero cada una debe corresponder a un objetivo explícito.

## 4. Dificultades de las GAN al generar código

### 4.1 El código se produce con decisiones discretas

El generador elige tokens: una palabra reservada, un identificador, un operador o un símbolo. Esa selección discreta no permite propagar el gradiente del discriminador de la misma manera que en una salida continua, como una imagen representada por valores numéricos. El modelo necesita otro modo de atribuir mérito o error a las elecciones de tokens.

### 4.2 Un programa debe respetar estructura y significado

La sintaxis y la semántica plantean requisitos distintos. Un árbol sintáctico válido puede representar la operación equivocada. En una expresión como \(a+b\cdot c\), el árbol conserva que la multiplicación ocurre antes de sumarse \(a\); aun así, una estructura válida podría representar resta si el operador fuera distinto.

### 4.3 Inestabilidad y pérdida de diversidad

El generador y el discriminador evolucionan al mismo tiempo, por lo que el entrenamiento puede perder equilibrio. El generador también puede concentrarse en pocas salidas que reciben buenas puntuaciones. Esa reducción de variedad se llama **colapso de modos**: el modelo repite un tipo de respuesta que funciona para la señal de entrenamiento, aunque no cubra otras peticiones.

### 4.4 Atajos en la función de recompensa

La salida puede aprender a ganar puntos sin cumplir la tarea. La clase propone ordenar una lista conservando todos sus elementos y los repetidos. Si la evaluación solo recompensa sintaxis válida, pocas líneas y poco uso de memoria, el generador podría devolver una lista vacía: sería corta y barata, pero no ordena la entrada.

Para detectar ese atajo, una validación debe comprobar que la salida esté ordenada y conserve la cantidad de cada elemento. La siguiente regla formaliza esas condiciones:

$$
\operatorname{validaOrden}(x,y)=
\begin{cases}
\text{rechazar}, & |x|\ne|y| \\
\text{rechazar}, & \exists i\in\{0,\ldots,n-2\}: y_i>y_{i+1} \\
\text{rechazar}, & \exists v:\operatorname{freq}_x(v)\ne\operatorname{freq}_y(v) \\
\text{aceptar}, & \text{en otro caso}
\end{cases}
$$

- \(x\) es la lista de entrada y \(y\) la lista devuelta.
- \(n\) es el número de elementos.
- \(|x|\) y \(|y|\) son las longitudes.
- \(y_i\) es el elemento de la posición \(i\).
- \(\operatorname{freq}_x(v)\) cuenta cuántas veces aparece el valor \(v\) en \(x\).

**Pasos:** primero se comprueba que no se hayan perdido o añadido elementos; luego se recorre la salida para confirmar que está en orden; por último se comparan las frecuencias para comprobar que se conservaron duplicados. Esta validación sirve para una función de ordenamiento que deba preservar todos los valores.

La sesión plantea otro caso: aceptar valores iguales o superiores a 10. No basta con decir que una salida «falló»; conviene identificar la entrada que falló y el resultado esperado. Probar 9, 10 y 11 permite comprobar el lado inferior, el límite exacto y un valor por encima. En entrenamiento, esos resultados pueden convertirse en recompensas numéricas. La señal debe distinguir qué comportamiento falló.

## 5. Tres propuestas adversarias para generar código

### 5.1 GANCoder: describir una tarea y generar un árbol de sintaxis

GANCoder traduce descripciones en lenguaje natural a código mediante un generador codificador-decodificador. La entrada se representa y el decodificador produce el programa. El método incorpora reglas gramaticales para guiar qué construcciones pueden generarse.

El código se representa con un **árbol de sintaxis abstracta (AST)**. El árbol describe cómo se agrupan las operaciones y qué relación tienen los componentes, más allá del orden de caracteres. En el ejemplo de \(a+b\cdot c\), la suma queda en la raíz y la multiplicación forma una rama de su operando derecho.

~~~mermaid
graph TD
    Suma --> a
    Suma --> Multiplicacion
    Multiplicacion --> b
    Multiplicacion --> c
~~~

El discriminador puede usar la estructura del AST y la petición para puntuar la salida. La gramática ayuda a reducir construcciones sintácticas inválidas. No decide si se escogió la operación correcta: sumar y restar pueden tener árboles válidos. La funcionalidad se debe evaluar aparte.

Una mejora en ejercicios controlados tampoco demuestra capacidad para desarrollar una aplicación completa. Casos límite, dependencias externas e integración pueden quedar fuera del experimento. [Artículo de GANCoder](https://arxiv.org/abs/1912.00609)

### 5.2 CodeeGAN: aprendizaje por refuerzo para secuencias de tokens

CodeeGAN aborda el problema de que el generador produce secuencias discretas. En vez de intentar retropropagar directamente a través de cada token elegido, trata la generación como una política de aprendizaje por refuerzo:

$$
\nabla_{\theta} J(\theta)
=
\mathbb{E}_{\tau\sim p_{\theta}}
\left[
R(\tau)\,\nabla_{\theta}\log p_{\theta}(\tau)
\right]
$$

- \(\theta\) son los parámetros del generador.
- \(\tau\) es la secuencia de tokens o programa generado.
- \(p_{\theta}(\tau)\) es la probabilidad de que el generador produzca esa secuencia.
- \(R(\tau)\) es la recompensa asignada por la evaluación.
- \(J(\theta)\) es el objetivo esperado que se intenta aumentar.

**Cómo funciona:** el generador elige un token a la vez; cada elección extiende el prefijo del programa; el sistema explora continuaciones posibles; luego estima qué tan útil fue la secuencia y ajusta las probabilidades de las acciones. El artículo descrito también usa búsquedas de continuaciones para estimar el valor de tokens antes de terminar todo el programa.

Este enfoque sirve para asignar señal de aprendizaje a elecciones discretas. Su calidad depende de la recompensa: si solo premia parecerse al corpus, el modelo aprenderá semejanza; si premia una prueba insuficiente, aprenderá a satisfacer esa prueba aunque incumpla otros requisitos. Una recompensa no equivale a una garantía funcional. [Artículo de CodeeGAN](https://link.springer.com/chapter/10.1007/978-981-15-1304-6_2)

### 5.3 CoCoGAN: generación y búsqueda de código

CoCoGAN conecta dos tareas: generar código para una consulta y buscar fragmentos que respondan a esa consulta. El generador produce candidatos; el buscador de código actúa como discriminador y compara la relación entre petición y solución.

Aquí, un fragmento no se puntúa aislado. Debe corresponder a la solicitud. Una función correcta que ordena una lista es irrelevante para una consulta que pide contar valores repetidos. Los pares consulta-código del entrenamiento enseñan esa relación.

La clase usa una petición para eliminar duplicados de un vector conservando el orden. Un fragmento que elimina duplicados pero cambia el orden cumple solo una parte del requisito. La descripción debe mencionar la restricción del orden para que el modelo pueda aprenderla y para que el evaluador la compruebe.

El buscador puede mejorar la recuperación de ejemplos y orientar la generación, pero recuperar código parecido no garantiza que funcione en el proyecto actual. El fragmento quizá dependa de bibliotecas distintas, suponga otro formato de datos o necesite adaptarse. La búsqueda y la integración son tareas diferentes. [Artículo de CoCoGAN](https://shangwenwang.github.io/files/OOPSLA-23.pdf)

## 6. Otras señales y enfoques de generación

Las GAN no son la base general de los asistentes actuales. La clase las usa para entender cómo se puede diseñar una señal de aprendizaje. Entre las líneas de trabajo también aparecen:

- **Ejecución y pruebas:** ejecutar programas, observar qué casos pasan y qué errores ocurren. La cobertura de pruebas ayuda a mostrar qué partes se ejercitaron, pero no demuestra que las pruebas representen todos los requisitos.
- **Generación conjunta de código y pruebas:** se pueden crear varias soluciones y pruebas, ejecutarlas y usar la concordancia de resultados para seleccionar una propuesta. CodeT es un ejemplo de este enfoque; su método usa pruebas generadas y acuerdo de ejecución para ordenar candidatos, no convierte automáticamente cada prueba en una garantía completa. [Artículo de CodeT](https://arxiv.org/abs/2207.10397)
- **Difusión para código:** en lugar de predecir necesariamente un token tras otro, un modelo de difusión refina una secuencia en varios pasos. La sesión menciona Mercury Coder como ejemplo de difusión aplicada a programación. [Informe técnico de Mercury Coder](https://arxiv.org/abs/2506.17298)
- **Búsqueda y contexto:** recuperar ejemplos puede ayudar, aunque los sistemas de recuperación aumentada pueden aportar contexto más amplio que una búsqueda aislada.

Estos mecanismos pueden combinarse. Un sistema puede generar candidatos, ejecutar pruebas, buscar contexto del repositorio y usar un modelo de lenguaje para revisar el resultado. Cada componente aporta una señal distinta; hay que verificar que el conjunto mide el comportamiento que importa.

## 7. Qué concluye la sesión sobre los modelos generativos

El generador aprende según la señal que recibe. Si se premia la semejanza, se favorece la semejanza. Si se premia una prueba, se favorece lo que esa prueba acepta. Si solo se mide que la salida esté ordenada, una lista vacía podría pasar; si también se verifica la conservación de elementos y duplicados, se bloquea ese atajo.

El problema sigue abierto en la corrección funcional. Un modelo puede generar código que parezca razonable, use varias bibliotecas y no dé errores al ejecutarse, pero incumpla la solicitud. La experiencia técnica ayuda a revisar detalles que un ejemplo pequeño no cubre, como opciones de comandos, salidas encadenadas o particularidades del sistema operativo.

La discusión final destaca que las GAN pueden tener usos de investigación en generación y mutación de código para pruebas de seguridad, y que algunas variantes podrían requerir menos cómputo que modelos de lenguaje grandes. El coste depende del diseño y del objetivo; no es una ventaja universal. Los Transformers y los modelos de lenguaje han ganado peso en asistentes de código por el contexto que procesan, mientras las GAN siguen siendo útiles para explorar entrenamiento adversario.

La idea de un discriminador que detecta respuestas incoherentes puede contribuir a reducir ciertos errores si fue entrenado con señales adecuadas. No elimina las alucinaciones por sí sola: la detección depende de los datos, del criterio de recompensa y de cómo se compruebe la salida.

## Resumen final

- Para generar código hay que definir cómo se representa la petición, cómo se genera el programa y qué evidencia determina si sirve.
- En una GAN, el generador produce y el discriminador clasifica; «real» describe el origen de una muestra, no su calidad.
- El código tiene tokens discretos, estructura y semántica. Un AST o una gramática pueden ayudar con la forma, no prueban la función.
- Una recompensa incompleta incentiva atajos, como devolver una lista vacía si solo se premian brevedad y sintaxis.
- GANCoder usa gramática y árboles sintácticos; CodeeGAN trata la secuencia como decisiones de refuerzo; CoCoGAN relaciona generación y búsqueda mediante la consulta.
- La ejecución, las pruebas generadas, la búsqueda y la difusión son señales o enfoques distintos que se pueden combinar.
- El resultado debe evaluarse contra requisitos completos, casos límite e integración en el proyecto.

## MicroTest 1.4
