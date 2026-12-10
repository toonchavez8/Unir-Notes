# Laboratorio con Langflow, DeepWiki y Aider

## 1. Propósito del laboratorio

La sesión compara tres formas de incorporar modelos de IA a tareas distintas del desarrollo:

1. **Langflow:** construir visualmente un flujo para convertir una petición en requisitos.
2. **DeepWiki Open:** analizar un repositorio y producir documentación organizada como wiki.
3. **Aider:** consultar y modificar código desde una terminal, dentro de un repositorio con Git.

Las tres herramientas trabajan sobre el mismo ejemplo: un pequeño proyecto público de Python llamado Cards, que administra tarjetas o tareas pendientes. La clase no intenta demostrar que el modelo local sea el mejor para programar. Usa un modelo reducido, ejecutado en el equipo del presentador, para enseñar cómo se conectan las herramientas y qué tipo de tareas facilitan.

El defecto elegido permite comparar la especificidad de cada enfoque. La aplicación ya rechaza una cadena vacía al crear una tarjeta, pero acepta una cadena formada únicamente por espacios. También deben considerarse otros caracteres en blanco, como tabuladores y saltos de línea. El comportamiento esperado es rechazar texto que no aporte contenido y conservar los títulos o resúmenes válidos.

La transcripción alterna los términos “título” y “resumen” para el campo de texto de la tarea. El concepto funcional es el mismo en la demostración: validar el contenido textual de la tarjeta antes de guardarla.

## 2. Entorno y modelo compartidos

El laboratorio usa Ollama para ejecutar el modelo local Qwen2.5-Coder en una variante pequeña de 3 mil millones de parámetros. La sesión la compara con una variante de 7 mil millones y explica que el tamaño menor se eligió por las limitaciones de hardware. La consecuencia esperable es menor consumo de recursos, a cambio de una capacidad más limitada que la de modelos mayores o más recientes.

El objetivo del ejercicio es observar el flujo de trabajo, no emitir una evaluación general del modelo. Por ello, que una respuesta sea genérica, incompleta o se aparte de la instrucción también sirve como evidencia sobre los límites del modelo.

### 2.1 Conexión desde Docker a Ollama

Cuando una aplicación está dentro de un contenedor Docker y Ollama corre en el equipo anfitrión, “localhost” desde el contenedor apunta al propio contenedor. En el entorno Windows descrito, se usa el nombre de host **host.docker.internal** para llegar al equipo anfitrión y al puerto de Ollama (habitualmente 11434).

Si se configura la dirección equivocada, la herramienta puede no encontrar el servicio local o intentar conectar a una dirección que no es accesible desde el contenedor. Es un detalle de red y despliegue; no es un problema de generación del modelo.

## 3. Langflow: diseñar un flujo de análisis de requisitos

### 3.1 Qué es un flujo visual

Langflow presenta componentes que se conectan en un lienzo. La salida de cada componente alimenta la entrada del siguiente. Así se construye un flujo de procesamiento sin tener que programar desde cero la coordinación entre entrada, prompt y modelo.

La sesión la presenta como una herramienta gráfica para crear y probar flujos con componentes de IA. En la demostración se usa una aplicación de escritorio/navegador y un modelo de Ollama.

### 3.2 Componentes y recorrido de datos

El flujo básico contiene:

| Componente | Responsabilidad |
|---|---|
| Chat Input | Captura la petición escrita por el usuario. |
| Prompt Template | Combina instrucciones estables con datos variables, como la petición. |
| Componente de Ollama/chat model | Envía el prompt al modelo local seleccionado. |
| Chat Output | Presenta la respuesta generada. |

El valor del flujo no está solo en conectar cajas. El prompt delimita el papel del sistema, la tarea y el formato esperado. En este caso se le pide actuar como analista de requisitos, describir un objetivo, redactar requisitos verificables y criterios de aceptación, y no escribir código. La variable de la petición se representa entre corchetes en el template; al crear una variable, Langflow expone una entrada que se puede conectar al Chat Input.

### 3.3 Petición funcional del ejercicio

Petición normalizada a partir de la transcripción:

> «Impide que se registre una tarjeta cuyo título esté compuesto únicamente por espacios; conserva el comportamiento actual para los títulos válidos y añade pruebas para verificar el comportamiento».

En el primer flujo, el modelo recibe una descripción general de la aplicación y la petición, pero no el código del repositorio. La salida puede reformular el objetivo y proponer criterios generales, por ejemplo:

- validar el texto antes de guardar la tarjeta;
- rechazar entradas compuestas solo por espacios;
- permitir una entrada con contenido significativo;
- comunicar que el título no es válido.

El flujo sirve para transformar una solicitud informal en requisitos que se puedan discutir o verificar. No es lo mismo que modificar el programa: en esta etapa se busca aclarar qué debe hacer el sistema.

### 3.4 Temperatura y variabilidad

La temperatura influye en cómo se distribuyen las probabilidades al seleccionar tokens. En términos generales, valores menores tienden a producir respuestas más repetibles y conservadoras; valores mayores suelen aumentar la variación y pueden favorecer alternativas menos previsibles. Una temperatura baja no elimina las alucinaciones ni demuestra que una respuesta sea correcta.

La explicación oral relaciona valores altos con creatividad y más riesgo de alucinación, y valores bajos con respuestas menos variables. Conviene interpretarlo como una tendencia, no como una medida directa de verdad.

### 3.5 Top-p: aclaración del parámetro

La transcripción describe Top-p como si fuera un umbral mínimo de probabilidad de que una respuesta sea correcta, incluso menciona un 80 %. Técnicamente, Top-p (muestreo de núcleo) limita el conjunto de tokens candidatos a aquellos cuya probabilidad acumulada alcanza el valor p. No estima la probabilidad de que la respuesta completa sea verdadera ni garantiza un porcentaje de acierto.

Temperatura y Top-p afectan la selección probabilística de tokens; no sustituyen las pruebas, la recuperación de fuentes ni la revisión de requisitos.

### 3.6 Qué aporta el contexto del proyecto

Sin código, el modelo puede proponer requisitos razonables, pero no sabe cómo se representa una tarjeta, dónde se aplica la validación ni cómo están organizadas las pruebas. La sesión muestra una mejora simple: añadir un componente para leer un archivo y pasar al prompt el módulo principal de la API.

Con ese archivo, el modelo ofrece una respuesta más específica y señala elementos del código que cree relevantes. Sin embargo, también se extiende y propone un ejemplo de implementación aunque se le había pedido no generar código. Esto ilustra dos puntos:

- el contexto puede aumentar la pertinencia de la respuesta;
- el contexto y una instrucción explícita no garantizan que el modelo se mantenga dentro del alcance pedido.

Pasar un archivo es contextualización directa, no un sistema RAG completo. Para trabajar con todo el repositorio, la clase menciona añadir recuperación: fragmentar e indexar archivos, buscar contexto relacionado con la petición y suministrarlo al prompt. Esa recuperación no se monta en el flujo Langflow de la primera demostración.

## 4. DeepWiki Open: generar documentación del repositorio

### 4.1 Propósito

DeepWiki analiza los archivos de un repositorio y genera páginas de documentación organizadas como una wiki. La salida puede describir el propósito del proyecto, archivos y componentes, relaciones entre partes y referencias a los ficheros que sustentan cada explicación.

La sesión distingue un servicio oficial con suscripción y la versión abierta ejecutada desde GitHub mediante Docker. La demostración usa la versión local para no depender de una API externa. La configuración de proveedores, modelos y variables de entorno debe ajustarse antes de iniciar el contenedor.

### 4.2 Cómo procesa el proyecto

El sistema puede recibir la dirección de un repositorio remoto o una ruta local, elegir el idioma de la documentación y aplicar opciones para incluir o excluir archivos. Para comprender y documentar el código, prepara fragmentos, genera embeddings y recupera información relevante durante la generación de páginas.

En la configuración de clase se usa:

- Qwen2.5-Coder 3B como modelo local de generación;
- Nomic Embed Text para crear representaciones vectoriales del código;
- Docker para ejecutar DeepWiki Open;
- variables de entorno/configuración para indicar proveedor y endpoint local.

El tamaño de los fragmentos, el solapamiento entre fragmentos y la cantidad de páginas o tareas concurrentes son parámetros relevantes. El solapamiento ayuda a conservar contexto que podría perderse si una función o explicación se corta justo en el límite de un fragmento.

### 4.3 Resultados y límites observados

La demostración muestra una wiki generada con páginas de información general, archivos y arquitectura. Las páginas pueden incluir referencias a las fuentes, lo cual es importante para comprobar de dónde salió una afirmación. Sin embargo, una página de arquitectura observada solo señalaba en qué fichero estaba la información y no explicaba realmente la arquitectura; por eso, la existencia de una página no equivale a documentación útil.

El proyecto de ejemplo era pequeño, con menos de unas decenas de archivos de código. La sesión reporta que la generación de la wiki tardó alrededor de tres horas en el equipo utilizado. En otra ejecución se mencionan nueve archivos de texto y hasta seis páginas procesadas en paralelo; el proceso todavía iba por cero páginas completas cuando se detuvo para pasar a la demostración de Aider.

Estas cifras describen la ejecución concreta, no el rendimiento universal de DeepWiki. El tamaño del repositorio, el modelo, el hardware, los parámetros, la concurrencia y la calidad de los fragmentos cambian el tiempo y el resultado. Además, un modelo pequeño puede producir documentación incompleta o equivocada. Cada página debe contrastarse con sus archivos fuente.

## 5. Aider: consulta y edición desde la terminal

### 5.1 Qué es y cómo se integra

Aider es un asistente/agente conversacional de programación que se ejecuta desde la consola y trabaja con el repositorio actual. Puede mapear archivos para construir contexto, contestar preguntas sobre el proyecto y, en modo de edición, cambiar uno o varios archivos.

El flujo de clase parte de un repositorio Git y una rama de prueba. La rama limita el impacto de los experimentos y facilita revisar o revertir cambios. Aider integra sus modificaciones con Git, presenta diffs y puede registrar cambios mediante commits. El desarrollador sigue siendo responsable de inspeccionar lo que se modificó.

### 5.2 Instalación y arranque descritos

La transcripción describe instalar el paquete y después ejecutar el instalador; el nombre exacto del modelo depende del que esté descargado en Ollama. Los comandos siguientes normalizan esa explicación:

~~~bash
python -m pip install aider-install
aider-install
setx OLLAMA_API_BASE http://127.0.0.1:11434
aider --model ollama_chat/qwen2.5-coder:3b
~~~

Línea por línea:

1. **Instalación:** descarga el paquete instalador de Aider mediante pip.
2. **Configuración:** ejecuta la utilidad para completar la instalación del comando Aider.
3. **Endpoint de Ollama en Windows:** guarda la dirección del servicio local para que Aider la encuentre. Después de usar setx hay que abrir una terminal nueva para que la variable esté disponible en ese proceso.
4. **Arranque con modelo local:** inicia Aider y selecciona el modelo servido por Ollama. El identificador tras la barra debe coincidir con el nombre instalado localmente; puede variar entre equipos.

La sesión también indica configurar la variable de entorno o el endpoint para que Aider encuentre Ollama. En redes con Docker, la dirección debe corresponder al contexto de ejecución. Los comandos son una reconstrucción normalizada de lo explicado oralmente, no una transcripción de un archivo de configuración del proyecto.

La sintaxis actual de instalación y conexión con Ollama se puede contrastar en la [documentación de instalación de Aider](https://aider.chat/docs/install.html) y la [guía de Aider con Ollama](https://aider.chat/docs/llms/ollama.html).

### 5.3 Modos y comandos de interacción

La clase distingue dos formas principales de trabajar:

| Modo | Uso | Efecto esperado |
|---|---|---|
| Ask | Preguntar cómo funciona el proyecto o pedir explicaciones. | Consulta el contexto sin solicitar cambios de código. |
| Code | Pedir una implementación o modificación. | El agente propone y aplica cambios a los archivos pertinentes. |

Durante la sesión también se mencionan comandos para añadir archivos al contexto, revisar diferencias, ejecutar pruebas y deshacer cambios. En la interfaz de Aider suelen escribirse como comandos de barra, por ejemplo, añadir un archivo, consultar diffs, ejecutar la suite de pruebas o revertir la última modificación. Deben usarse según la versión y configuración instalada.

La consola muestra el modelo activo, los archivos incorporados al chat, los cambios propuestos y los diffs. Cuando el modelo genera cambios en varios archivos, el desarrollador puede revisar el conjunto y comprobar si el alcance coincide con la petición. Aider puede registrar sus propios cambios en Git y ofrece una orden para deshacer el último commit que realizó; el detalle puede variar según la configuración. La [referencia de comandos de Aider](https://aider.chat/docs/usage/commands) documenta, entre otros, /add, /ask, /code, /diff, /test y /undo.

### 5.4 Consulta sobre el código existente

Primero se añade al contexto el módulo principal de la API y se pregunta cómo funciona el método que registra una tarjeta. El modo Ask responde describiendo validaciones, persistencia y comportamiento observado. Esta etapa permite entender el código antes de pedir una modificación.

Una consulta aislada puede quedar incompleta si el archivo necesario no está incluido o si la respuesta se basa en una lectura parcial. La respuesta debe verificarse contra el código y, cuando sea necesario, se agregan otros archivos, por ejemplo, pruebas o modelos relacionados.

### 5.5 Cambio solicitado y diff

Después se pide al modo Code rechazar resúmenes compuestos solo por espacios, mantener el comportamiento válido y agregar una prueba. El agente propone modificar el método de alta de tarjetas y añadir o ajustar pruebas. La demostración muestra un diff de los cambios y una prueba para una cadena en blanco.

La implementación debe tratar como vacía una cadena cuyo contenido se vuelve vacío tras eliminar los caracteres de espacio al inicio y al final. A la vez, debe conservar cadenas con contenido significativo.

### Regla de validación

$$
\operatorname{aceptar}(t) \iff \operatorname{trim}(t) \neq ""
$$

**Variables y funciones:** \(t\) es el texto enviado como título o resumen; \(\operatorname{trim}(t)\) elimina los caracteres de espacio alrededor del texto. La regla acepta el texto solo si después de normalizarlo queda al menos un carácter.

**Pasos:** recibir el texto; comprobar que existe el valor esperado; eliminar espacios en blanco de los extremos; si el resultado queda vacío, rechazar y producir el error definido por el sistema; si conserva contenido, seguir el flujo existente de creación y persistencia.

**Casos de uso:** validación de nombres, títulos, descripciones y otros campos obligatorios de texto. El conjunto de caracteres que se considera espacio debe corresponder al lenguaje y a los requisitos; conviene cubrir espacios, tabuladores y saltos de línea en pruebas.

La sesión muestra una prueba con una cadena de espacios, pero una suite robusta también debería comprobar la cadena vacía, tabuladores/saltos de línea y un valor válido como “Comprar leche”. Las pruebas deben asegurar tanto el rechazo de entradas vacías como la conservación del comportamiento anterior para entradas válidas.

### 5.6 Revisión y pruebas

El cambio generado no debe aprobarse solo porque el agente diga que terminó. Hay que revisar:

- que únicamente se modificaron los archivos necesarios;
- que la validación ocurre en el nivel adecuado;
- que se preserva el comportamiento de entradas válidas;
- que las pruebas comprueban requisitos y no solo repiten la implementación;
- que no se debilitó o eliminó una prueba existente;
- que el diff no contiene cambios accesorios.

La sesión reconoce que no llegó a ejecutar el comando de pruebas de Aider durante la demostración; menciona que se podrían ejecutar. Por tanto, el resultado observado es un cambio propuesto con una prueba añadida, no una implementación validada por una suite ejecutada. Esta diferencia debe quedar clara al evaluar la actividad.

## 6. Comparación de las herramientas

| Herramienta | Etapa del ciclo | Contexto principal | Resultado | Riesgo que se debe vigilar |
|---|---|---|---|---|
| Langflow | Análisis y preparación de requisitos | Petición, instrucciones del prompt y, opcionalmente, archivos seleccionados | Objetivo, requisitos y criterios; puede producir código si se desvía | Salida genérica sin contexto o incumplimiento del formato/alcance |
| DeepWiki Open | Comprensión y documentación | Repositorio completo o conjunto configurado de archivos, fragmentado y recuperado | Páginas de wiki con explicaciones y referencias a fuentes | Documentación larga, lenta, incompleta o sin explicación útil |
| Aider | Investigación y cambio de código | Archivos añadidos y mapa del repositorio Git | Respuestas, diffs, modificaciones y pruebas potenciales | Cambios excesivos, incorrectos o no validados |

Las herramientas no son intercambiables. Langflow organiza pasos y prompts; DeepWiki prioriza crear documentación navegable; Aider trabaja directamente con el repositorio y el ciclo de edición. Las tres pueden usar el mismo modelo local y aun así producir resultados diferentes porque cambian el contexto, las instrucciones y las acciones disponibles.

## 7. Principios que deja el laboratorio

### 7.1 Elegir la herramienta según la tarea

- Si todavía hay que aclarar qué significa el requisito, se puede estructurar la petición con un flujo de análisis.
- Si hace falta comprender o explicar un repositorio, se puede generar documentación y recuperar fuentes.
- Si el objetivo es modificar el código, se necesita una herramienta con acceso de edición, control de cambios y validación.

### 7.2 Trabajar por etapas verificables

Una secuencia segura y útil es: aclarar la necesidad, localizar el código, formular un cambio acotado, inspeccionar el diff y ejecutar pruebas. Se pueden pedir varios archivos en una misma interacción, pero el control de cada etapa debe ser explícito. Generar cinco archivos de una vez no demuestra que estén integrados o correctos.

### 7.3 El contexto mejora precisión, pero también puede aumentar latencia

El flujo genérico de Langflow respondió más rápido, pero fue menos específico. Al incorporar el módulo del proyecto, el modelo tuvo más información y produjo una respuesta más concreta, aunque tardó más y se desvió de la instrucción. Más contexto puede mejorar pertinencia; no sustituye el diseño del prompt ni la comprobación.

### 7.4 Evaluar lo que la IA realmente hizo

La salida debe compararse con el requisito y con los artefactos del repositorio. Si la herramienta pidió a la persona escribir manualmente el código que se le encargó implementar, eso también es un resultado del experimento: puede anotarse en la memoria o análisis de la actividad como evidencia de que la automatización no completó la tarea. La interacción con el modelo forma parte de la evaluación.

## Resumen final

- El laboratorio demuestra Langflow, DeepWiki Open y Aider usando un repositorio sencillo de tareas en Python y un modelo local Qwen2.5-Coder 3B.
- El defecto central es que se rechaza el texto vacío, pero se aceptan espacios en blanco; la corrección debe añadir validación y pruebas sin afectar entradas válidas.
- Langflow transforma peticiones en requisitos mediante componentes conectados; añadir un archivo da contexto directo, pero no constituye por sí solo RAG.
- DeepWiki crea páginas de documentación a partir de fragmentos y embeddings, aunque el tiempo y la calidad observados dependen del modelo, hardware y repositorio.
- Aider permite preguntar y editar desde la consola con contexto del proyecto y Git; Ask sirve para investigar y Code para modificar.
- Los diffs deben revisarse y las pruebas deben ejecutarse: en la demostración no se confirmó una ejecución de la suite.
- Temperatura afecta variabilidad; Top-p limita candidatos por probabilidad acumulada, no mide la probabilidad de verdad de una respuesta.
- El flujo de trabajo más útil combina contexto, petición acotada, cambios revisables, pruebas y decisión humana.

## MicroTest 1.8
