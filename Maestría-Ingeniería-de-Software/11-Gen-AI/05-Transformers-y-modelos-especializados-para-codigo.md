# Transformers y modelos especializados para código

## 1. El problema de generar código

La generación de código comparte técnicas con la generación de lenguaje natural, pero exige condiciones adicionales. Una frase puede seguir siendo comprensible aunque tenga una errata; en código, un carácter o una palabra clave mal ubicados pueden impedir la compilación, cambiar el resultado o introducir un defecto difícil de detectar.

Para que un programa generado sea útil debe cumplir, como mínimo, varios niveles:

1. **Corrección sintáctica:** respetar la gramática del lenguaje y poder analizarse o compilarse.
2. **Corrección funcional:** implementar el comportamiento que pide el requisito, incluidos casos límite.
3. **Compatibilidad contextual:** encajar con los tipos, interfaces, dependencias, convenciones y versiones del proyecto.
4. **Calidad de ingeniería:** ser legible, seguro, mantenible y razonablemente eficiente.

Estos niveles no son equivalentes. Que el código compile no prueba que haga lo correcto; que una prueba pase tampoco demuestra que cubra todos los requisitos. Por eso, la generación no reemplaza revisión, pruebas, análisis estático, control de versiones ni aclaración de requisitos.

En el desarrollo real rara vez se parte de una hoja en blanco. Lo habitual es modificar una aplicación existente: agregar una función, corregir un defecto o adaptar varias piezas relacionadas. Por eso, un modelo que aprovecha el contexto del repositorio puede ser más práctico que un completado que solo mire el token anterior.

## 2. Evolución de los enfoques de generación

### 2.1 De reglas explícitas a modelos estadísticos

Los compiladores y las reglas estáticas aplican instrucciones explícitas: una gramática define qué secuencias son válidas y un analizador puede detectar ciertos errores. Son herramientas adecuadas cuando el criterio se puede formalizar.

Los modelos estadísticos de código aprenden regularidades a partir de ejemplos y estiman qué token o fragmento es probable que siga. El aprendizaje profundo permite construir representaciones internas más ricas de nombres, estructuras y relaciones. Estas representaciones no significan que el sistema comprenda el programa como lo haría una persona; reflejan regularidades capturadas en los datos y en el objetivo de entrenamiento.

Un nombre como **open** ilustra la ambigüedad: puede ser una función, un método, parte de un identificador o texto dentro de una cadena. Su interpretación probable depende de los tokens y estructuras cercanas.

### 2.2 Por qué los Transformers fueron importantes

La arquitectura Transformer, presentada en 2017, usa mecanismos de atención para relacionar partes distintas de una secuencia. En código, una variable declarada al principio puede usarse muchas líneas después; una atención contextual permite que el modelo considere esas relaciones al representar o generar texto.

En términos conceptuales, la atención compara una consulta (*query*) con claves (*keys*) y combina los valores (*values*) asociados. Las ponderaciones resultantes hacen que algunas posiciones influyan más que otras. Las señales posicionales aportan información del orden, y la atención multicabeza permite aprender varios patrones de relación. No se debe asumir que cada cabeza corresponde a una regla humana clara o fácilmente interpretable.

El entrenamiento de Transformers puede procesar posiciones en paralelo en varias etapas, a diferencia de una generación autoregresiva que produce el siguiente token dependiendo del prefijo ya generado. La arquitectura facilita aprender relaciones de contexto, pero no garantiza que la salida sea verdadera, segura ni funcional.

### 2.3 Atención, contexto y límites

Una llamada aislada como **result = procesar(datos)** deja muchas preguntas abiertas:

- ¿Qué tipo de datos recibe la función?
- ¿Qué debe devolver si la colección está vacía?
- ¿Debe ignorar valores faltantes o rechazarlos?
- ¿Qué criterio define que un elemento se procesa?

Al añadir la implementación, las pruebas y los requisitos, el modelo puede inferir mejor el contexto. Por ejemplo, una función puede filtrar valores a partir de 18, mientras que el requisito escrito dice “mayores que 18”. La diferencia entre **>** y **>=** cambia el tratamiento del valor 18. El contexto adicional ayuda a detectar la discrepancia, siempre que se incluya y sea fiable.

Más contexto no siempre mejora la respuesta. Un repositorio puede contener código antiguo, requisitos contradictorios o ejemplos que no aplican al cambio actual. La selección de contexto debe favorecer fuentes pertinentes y confiables; el resultado aún necesita revisión.

## 3. Familias de arquitecturas y tareas

La arquitectura suele asociarse con el tipo de entrada y salida que se necesita. Esta clasificación describe familias generales, no productos concretos.

| Familia | Funcionamiento general | Tareas de código adecuadas |
|---|---|---|
| Solo codificador (*encoder-only*) | Construye representaciones contextualizadas de la entrada. | Clasificación, búsqueda semántica, similitud entre fragmentos, recuperación de código o documentación. |
| Codificador-decodificador (*encoder-decoder*) | Codifica una entrada y genera una salida condicionada por ella. | Traducción entre lenguajes, resumen, reparación y conversión de lenguaje natural a código. |
| Solo decodificador (*decoder-only*) | Predice tokens sucesivos condicionados por el prefijo. | Generación, autocompletado, conversación sobre código y edición generativa. |

Un mismo producto de asistencia puede combinar modelos, búsqueda del repositorio, interfaz, herramientas y políticas de validación. Por ello conviene separar tres niveles:

- **Arquitectura:** diseño general de la red.
- **Modelo:** pesos entrenados y objetivos concretos, normalmente derivados de una arquitectura.
- **Producto o sistema:** modelo integrado con interfaz, contexto, herramientas y acciones.

Que un producto se llame “asistente de código” no significa que sea solamente un modelo de autocompletado.

## 4. Generación Fill-in-the-Middle

*Fill-in-the-Middle* (FIM) es un objetivo o capacidad de entrenamiento que permite completar un hueco teniendo en cuenta el texto situado antes y después del hueco. No es una arquitectura Transformer independiente.

Esto se ajusta al trabajo de edición: el fragmento nuevo debe concordar con el código que lo precede y con el que viene después. En generación causal ordinaria, el modelo produce el siguiente token usando el prefijo disponible; el entrenamiento FIM presenta ejemplos en los que el contenido faltante se reconstruye a partir de ambos lados.

### Ejemplo conceptual

La clase describe una función **media(valores)** cuyo cuerpo debe calcular el total y la cantidad de elementos para obtener la media. El hueco puede completarse considerando tanto la firma como la línea posterior que divide total entre cantidad. Aun así quedan decisiones que el contexto debe resolver:

- ¿Qué ocurre si la lista está vacía?
- ¿Cómo se tratan elementos nulos?
- ¿Se devuelve un valor especial o se lanza una excepción?

FIM ayuda a insertar código en una posición coherente; no decide por sí solo los requisitos de los casos límite.

## 5. Otras tareas de modelos de código

Los modelos pueden participar en tareas distintas de escribir una función nueva:

- **Lenguaje natural a código:** traducir una petición a una implementación inicial.
- **Resumen de código:** explicar propósito, entradas, salidas o relaciones entre componentes.
- **Búsqueda semántica:** encontrar fragmentos por significado aproximado, además de coincidencia textual.
- **Traducción entre lenguajes:** expresar una implementación en otra sintaxis o ecosistema.
- **Detección de defectos:** señalar patrones sospechosos o posibles fallos. Es una propuesta de revisión, no una prueba de que el defecto exista.
- **Generación de pruebas:** sugerir casos que después deben contrastarse con los requisitos.

Estas capacidades pueden combinarse con recuperación de información, ejecución de pruebas, analizadores estáticos y revisión humana. En un sistema completo, el modelo es un componente y no todo el proceso.

## 6. Ejemplos de modelos y criterios de selección vistos en clase

La sesión menciona distintas familias como ejemplos de enfoques y compromisos. Son referencias presentadas en clase, no una clasificación vigente ni una recomendación universal:

| Ejemplo citado | Enfoque que ilustra en la sesión |
|---|---|
| GPT-4.1 | Modelo generalista, seguimiento de instrucciones y contexto amplio. |
| Codex de OpenAI | Sistema orientado a tareas de agente en repositorios, con posibilidad de trabajar en varios archivos y usar comandos o pruebas. |
| Claude Sonnet | Ejemplo de modelo de programación para tareas largas; la clase comenta el compromiso de trabajar con una plataforma propietaria. |
| Gemini 2.5 Pro | Ejemplo multimodal: además de texto, puede considerarse información visual, como una captura de interfaz. La elección de datos debe tener en cuenta privacidad. |
| Codestral | Ejemplo de generación interactiva y completado con capacidad FIM. |
| DeepSeek-Coder-V2 | Ejemplo de mezcla de expertos (MoE): se activa un subconjunto de parámetros para cada token, con un compromiso entre capacidad y cómputo. |
| StarCoder2 15B | Ejemplo de modelo disponible para explorar despliegue y uso interno, con variantes y objetivos diferentes. |

El nombre de un modelo no basta para decidir. Importan la calidad en la tarea concreta, latencia, coste, privacidad, licencia, integración, hardware y la variante (por ejemplo, base, chat o instruct). Un resultado de benchmark no garantiza calidad en un repositorio particular.

### 6.1 Mezcla de expertos

En una arquitectura MoE, varios submodelos expertos están disponibles, pero una compuerta selecciona cuáles participan en cada entrada o token. Se busca una capacidad total elevada sin ejecutar todos los parámetros en cada paso. El ahorro depende de la implementación, del hardware y del uso; no implica que el modelo sea automáticamente más barato o rápido en cualquier entorno.

## 7. Evaluación del resultado completo

Comparar solo los segundos que tarda el modelo en generar texto ofrece una medida incompleta. Una propuesta de diez segundos que requiera veinte minutos de correcciones puede ser más costosa que escribir el cambio manualmente.

La evaluación debe medir el flujo completo:

- tiempo para preparar la petición y reunir contexto;
- latencia de generación;
- tiempo para revisar, corregir e integrar;
- pruebas que pasan y comportamiento exigido;
- defectos introducidos o evitados;
- calidad, seguridad y mantenibilidad;
- impacto sobre el trabajo humano total.

Una prueba puede pasar porque el agente modificó también la prueba. En la sesión se comenta un caso de 12 pruebas en verde y 3 pruebas modificadas. El cambio de las pruebas podría ser legítimo si cambió el requisito —por ejemplo, un descuento pasa de 10 % a 15 %—, pero debe explicarse y revisarse. No se deben aceptar cambios silenciosos que debiliten la verificación.

## 8. Modelo, asistente y agente

| Término | Función | Riesgo y supervisión |
|---|---|---|
| Modelo | Produce una inferencia a partir de entradas y contexto. | La salida puede ser incorrecta o incompleta. |
| Asistente | Presenta el modelo en una interfaz, reúne contexto y puede ofrecer herramientas. | El usuario decide normalmente si acepta sugerencias o cambios. |
| Agente | Recibe una tarea, planifica varios pasos y puede usar herramientas, modificar archivos o ejecutar comandos. | A más permisos y autonomía, mayor necesidad de registro, revisión, límites y capacidad de revertir. |

Un agente puede inspeccionar un repositorio, cambiar varios archivos y ejecutar pruebas. La autonomía ahorra pasos manuales, pero aumenta el alcance potencial de un error. Se deben revisar los diffs y los resultados; las acciones de impacto alto necesitan aprobación explícita.

## 9. Criterio práctico

No existe un único modelo “mejor” para todo. Primero se define la tarea y el resultado esperado; después se compara una selección pequeña de modelos y sistemas con ejemplos representativos del propio proyecto. La decisión debe ponderar calidad, latencia, coste, privacidad, licencia, contexto disponible e integración.

La IA puede acelerar exploración, edición y generación de borradores. Las pruebas, reglas estáticas, compiladores, validación de seguridad y control humano siguen aportando evidencia distinta. La confiabilidad surge del proceso combinado, no del nombre del modelo.

## Resumen final

- Generar código exige sintaxis válida, comportamiento correcto, compatibilidad con el proyecto y calidad de ingeniería.
- Los Transformers usan atención para representar relaciones entre partes distantes; eso no equivale a comprensión humana ni garantiza corrección.
- El contexto puede revelar dependencias y contradicciones, pero debe seleccionarse y validarse.
- Encoder-only, encoder-decoder y decoder-only se ajustan a tareas diferentes; FIM es un objetivo/capacidad para completar huecos con contexto a ambos lados.
- Los modelos ayudan a generar, resumir, buscar, traducir, detectar defectos y proponer pruebas, siempre con verificación.
- Evalúa el tiempo y la calidad de todo el flujo, no únicamente la rapidez de generación.
- Diferenciar modelo, asistente y agente ayuda a asignar permisos y supervisión adecuados.
- La selección debe basarse en tareas representativas y en compromisos de calidad, latencia, coste, privacidad, licencia e integración.

## MicroTest 1.5
