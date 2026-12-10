# Integración de IA en entornos de desarrollo integrados

## 1. Propósito de la sesión

La sesión inicia el tema de integrar inteligencia artificial en los entornos de desarrollo integrados (IDE, por sus siglas en inglés). Presenta cómo han evolucionado las ayudas de programación y cómo distintos IDE incorporan autocompletado, chat, edición asistida, depuración, pruebas, documentación y agentes.

El foco está en reconocer las capacidades disponibles y entender cómo se integran en el trabajo cotidiano. La sesión muestra ejemplos de IntelliJ IDEA y PyCharm, Eclipse con herramientas como GitHub Copilot, y menciona Visual Studio Code. Las interfaces y productos se describen según lo presentado en la clase; sus funciones y planes pueden cambiar entre versiones.

## 2. Qué integra un IDE

Un IDE reúne en una misma aplicación varias herramientas que antes podían usarse por separado. Según el lenguaje y el producto, puede incluir:

- editor de código y autocompletado;
- gestión de proyectos y archivos;
- herramientas para diseñar o visualizar estructuras, incluidos diagramas UML;
- compilación y ejecución;
- depuración;
- integración con sistemas de control de versiones;
- gestión de pruebas;
- documentación y extensiones o plugins.

La ventaja de esa integración es que muchas acciones pueden utilizar el estado del proyecto sin cambiar de aplicación: el archivo abierto, la selección actual, los errores, las pruebas o el historial de cambios pueden aportar contexto. La calidad de la asistencia depende de qué información recibe el modelo y de cómo se limita su acceso.

## 3. Evolución de las ayudas de programación

### 3.1 Autocompletado basado en reglas y heurísticas

Los IDE tradicionales ya podían sugerir nombres, métodos y estructuras antes de los modelos generativos. Esas ayudas aplicaban reglas, heurísticas y conocimiento del lenguaje o del proyecto. Siguen siendo útiles para completar elementos conocidos de forma rápida y predecible.

Por ejemplo, el IDE puede sugerir un método de una clase después de escribir el separador de acceso o completar un identificador que ya existe. La sugerencia se basa en reglas del lenguaje, el análisis del código y símbolos disponibles.

### 3.2 Asistente conversacional con modelos de lenguaje

Con los modelos Transformer y los LLM, los IDE incorporaron asistentes que aceptan preguntas en lenguaje natural. El usuario puede pedir una explicación de una función, consultar el proyecto, preguntar por un error o solicitar un ejemplo.

El modelo puede relacionar la petición con el lenguaje de programación y con los archivos que el IDE le proporciona. Esto permite respuestas más adaptadas a la aplicación que una búsqueda genérica en documentación o foros, aunque no las hace infalibles.

### 3.3 Edición y agentes

La progresión descrita en clase distingue tres niveles:

1. **Sugerencia:** el sistema propone texto o código y la persona decide si lo acepta.
2. **Edición asistida:** se propone un cambio en uno o varios archivos y la persona lo revisa o confirma.
3. **Agente:** recibe un objetivo, decide una secuencia de pasos y usa herramientas para investigar, editar, ejecutar pruebas o modificar el entorno, dentro de los permisos otorgados.

La sesión comenta la competencia entre JetBrains y Microsoft alrededor de la integración de agentes. En la cronología expuesta, JetBrains aparece con una versión beta temprana de su agente y Visual Studio Code con una integración posterior; esa observación refleja el momento del material, no un ranking actual.

~~~mermaid
flowchart LR
  A[Reglas y heurísticas] --> B[Autocompletado contextual]
  B --> C[Chat con el modelo]
  C --> D[Edición de código con revisión]
  D --> E[Agente con herramientas y permisos]
  E --> F[Pruebas, diffs y decisión humana]
~~~

## 4. Cómo se integra el modelo en el IDE

### 4.1 Modelos locales y servicios remotos

El IDE es la interfaz y el entorno de trabajo; el modelo es el componente que genera o interpreta contenido. El asistente puede conectarse a modelos de nube, usar modelos disponibles en el propio ecosistema del IDE o conectarse a un servidor local mediante herramientas como Ollama o LM Studio.

La sesión menciona servicios externos de OpenAI, Gemini y Claude, junto con opciones locales. La posibilidad de elegir modelo permite experimentar con capacidades y proveedores distintos. La elección práctica también depende de coste, latencia, licencia, privacidad, límites de uso y políticas de la organización.

Un modelo local puede evitar que el código salga del equipo si toda la cadena funciona localmente. Hay que verificar que plugins, telemetría, extensiones u otras conexiones no transmitan datos por separado. La ejecución local también depende de la memoria y capacidad de cómputo del equipo.

### 4.2 Planes y acceso

En la sesión se indica que algunas funciones avanzadas de los IDE se ofrecían en planes de pago y que una cuenta universitaria podía permitir solicitar una licencia de estudiante. Se advierte que el acceso podía tener límites de uso o tokens, sin equivaler necesariamente a un servicio ilimitado. Estas condiciones dependen de la fecha, el proveedor y el plan vigente, por lo que conviene consultarlas antes de elegir una herramienta.

### 4.3 Contexto del proyecto

Un asistente integrado puede trabajar con el archivo abierto, el código seleccionado y otros archivos que se añaden al chat. Esa información le permite:

- reconocer clases, métodos y nombres del proyecto;
- seguir convenciones ya utilizadas;
- localizar relaciones entre componentes;
- interpretar un error en el contexto de la aplicación;
- proponer una edición que encaje mejor con el código existente.

El usuario puede seleccionar archivos concretos para evitar enviar contexto innecesario. Un contexto demasiado pequeño puede omitir dependencias importantes; uno demasiado grande puede consumir más recursos, agregar ruido o alcanzar límites de ventana de contexto.

### 4.4 Prompts predefinidos y personalización

Algunos IDE permiten guardar instrucciones o prompts reutilizables. Sirven para establecer una forma constante de trabajar, por ejemplo:

- pedir respuestas en formato de explicación breve;
- seguir las convenciones de nombres del equipo;
- solicitar pruebas junto con una implementación;
- pedir que el asistente explique antes de proponer cambios;
- indicar qué tipos de archivos puede modificar.

El prompt reutilizable reduce la necesidad de repetir instrucciones. No reemplaza requisitos específicos de cada tarea y tampoco garantiza que el modelo los siga en todas las respuestas.

También se pueden ajustar las herramientas activas, el tipo de sugerencia y los archivos o extensiones a los que se aplica la asistencia. Estas opciones ayudan a reducir propuestas irrelevantes y a adaptar el asistente al proyecto.

## 5. Funciones habituales de asistencia en el código

### 5.1 Autocompletado y generación en línea

El asistente puede sugerir la continuación de una línea, una expresión, un bloque o incluso una estructura más amplia. Mientras el desarrollador escribe o modifica la propuesta, el modelo puede recalcular la sugerencia para adaptarla al nuevo contexto.

Algunos entornos ofrecen más de una alternativa. El usuario puede comparar las opciones y aceptar la que mejor se ajuste al diseño. La sugerencia puede ser útil para evitar escribir estructuras repetitivas, pero se debe comprobar que el bloque completo respete tipos, excepciones y reglas del proyecto.

En un mismo IDE pueden coexistir el autocompletado tradicional, basado en reglas, y las sugerencias generativas. A veces ambas herramientas proponen algo similar; en otros casos pueden entrar en conflicto o sugerir soluciones distintas.

### 5.2 Generación de estructuras y código mecánico

Los modelos pueden crear cuerpos iniciales para clases, métodos o funciones. La clase da como ejemplo trabajo con bases de datos: cada operación puede requerir un método distinto, pero muchos pasos se repiten, como preparar consultas SQL y transformar resultados entre el formato de la base de datos y el de los objetos del programa.

La variación entre métodos exige revisar cada implementación. La automatización es más útil cuando se proporciona el patrón correcto del proyecto y se valida la consulta, el mapeo de tipos y los casos de error.

### 5.3 Traducción y actualización de bibliotecas

Traducir código entre lenguajes existe como tarea, aunque la sesión destaca como más frecuente actualizar un programa para utilizar versiones nuevas de bibliotecas o plataformas.

El desarrollo móvil ilustra el problema: iOS y Android cambian con regularidad, y métodos que funcionaban en versiones antiguas pueden quedar obsoletos, desaparecer o ser rechazados por razones de seguridad. Una aplicación antigua puede dejar de compilar o no ser compatible con dispositivos actuales.

Un asistente puede proponer reemplazos y explicar cambios, pero se deben verificar las APIs actuales, el comportamiento y la compatibilidad. Una traducción sintáctica no garantiza equivalencia de comportamiento.

## 6. Usos más allá del autocompletado

| Tarea | Cómo puede ayudar el asistente | Comprobación necesaria |
|---|---|---|
| Explicar código | Describir funciones, clases, dependencias y flujo de datos. | Confirmar la explicación contra los archivos y rutas de ejecución reales. |
| Incorporación de nuevos miembros | Responder preguntas sobre estructura, convenciones y decisiones del proyecto. | Contrastar reglas informales con documentación vigente y consultar al equipo cuando haya ambigüedad. |
| Documentación | Redactar comentarios, descripciones, guías o documentación de API. | Verificar que la documentación corresponda al comportamiento actual. |
| Pruebas | Proponer casos de prueba para funciones, páginas o bases de datos; en el video se muestra la ampliación de pruebas de una aplicación web y su base de datos. | Revisar que las aserciones representen los requisitos y ejecutar la suite. |
| Depuración | Interpretar excepciones y sugerir causas o cambios; un video muestra la detección de un error web y sugerencias de corrección. | Reproducir el problema y comprobar la causa raíz. |
| Seguridad | Señalar fragmentos posiblemente vulnerables o entradas problemáticas. | Usar herramientas especializadas y revisión de seguridad; una alerta del modelo no es un análisis completo. |
| Refactorización | Mejorar nombres, estructura, patrones y legibilidad. | Asegurar que el comportamiento observable se conserva con pruebas. |
| Control de versiones | Preparar mensajes de commit más completos a partir de varios cambios. | Revisar que el mensaje describa realmente el diff y no invente trabajo. |

### 6.1 Asistencia para aprender y compartir conocimiento

El asistente puede cumplir un papel explicativo y formativo. En una empresa, una persona que se incorpora a un proyecto puede preguntarle cómo está organizada la aplicación o qué hace un componente. Eso puede reducir las interrupciones que recaen en desarrolladores con más experiencia y facilitar la comprensión inicial.

No obstante, el asistente puede reproducir documentación desactualizada o inferir una convención equivocada. Para decisiones importantes, su explicación debe complementarse con fuentes del proyecto y revisión del equipo.

### 6.2 Depuración contextual

Un error puede ser difícil de entender incluso cuando el mensaje de excepción es claro: el desarrollador puede no saber qué condición lo produce. El asistente integrado puede considerar el lenguaje, los archivos relevantes y el código de la aplicación para ofrecer hipótesis más específicas que una búsqueda genérica en documentación o foros.

La contextualización puede reducir el tiempo de búsqueda, pero la respuesta no demuestra causalidad. Se debe reproducir el error, revisar trazas y entradas, probar la hipótesis y confirmar que la corrección no introduce otro defecto.

### 6.3 Refactorización y mantenibilidad

El asistente puede sugerir nombres de variables y métodos, simplificar bloques, reorganizar código o proponer patrones de diseño. Su conocimiento general puede aportar opciones y su contexto de proyecto puede ayudar a que esas propuestas encajen con el estilo existente.

Refactorizar significa mejorar la estructura interna manteniendo el comportamiento observable. Por ello, se debe comparar el diff y ejecutar pruebas antes y después. Una propuesta que se vea más elegante no es una mejora si cambia silenciosamente las reglas del negocio.

### 6.4 Mensajes de commit y documentación de cambios

Los cambios suelen acumularse en varios archivos. Describirlos manualmente puede resultar tedioso y, por cansancio o falta de tiempo, los mensajes de commit terminan siendo demasiado breves. Un asistente puede resumir y ordenar el propósito de los cambios, dejando un historial más claro.

El mensaje generado debe corresponder con lo que realmente se modificó. La misma capacidad puede ayudar a producir documentación que suele aplazarse o quedar incompleta.

## 7. Ejemplos de IDE y complementos presentados

### 7.1 IntelliJ IDEA y PyCharm

La sesión muestra herramientas de asistencia dentro de IDE de JetBrains, entre ellas IntelliJ IDEA y PyCharm. Se observan acciones desde una selección de código —por ejemplo, explicar, documentar, generar pruebas o modificar— y una interfaz de chat.

También se distinguen modos de edición y agente. En el modo de edición, la herramienta propone cambios para que la persona los revise; en el modo de agente puede llevar a cabo más pasos si recibe autorización.

Los IDE de JetBrains se presentan en la clase como una integración relativamente nativa y trabajada. Es una valoración del material mostrado y del momento de la sesión, no una comparación permanente entre productos.

### 7.2 Visual Studio Code

Visual Studio Code se menciona como un IDE popular con asistentes y capacidades de agente. La sesión no desarrolla su demostración principal en esta herramienta; anticipa una sesión posterior para profundizar en el uso de agentes dentro de Visual Studio Code.

### 7.3 Eclipse y GitHub Copilot

La clase muestra complementos de IA en Eclipse, incluido GitHub Copilot para sugerencias de código y experiencias de chat. También observa que el autocompletado heurístico propio de Eclipse puede coexistir con las sugerencias de Copilot. El usuario puede recibir propuestas parecidas, redundantes o en conflicto.

Según la experiencia comentada en clase, el autocompletado de Copilot en Eclipse funcionaba bien durante la demostración, mientras que algunos complementos de chat probados parecían menos integrados que las experiencias nativas mostradas en JetBrains. Esta apreciación es subjetiva y depende de las versiones y plugins evaluados.

### 7.4 Ecosistema y preferencias de trabajo

La sesión compara IDE conocidos: Eclipse conserva una base de usuarios, Visual Studio Code aparece como una opción habitual y la suite de JetBrains se presenta como una alternativa que ha ganado presencia por sus productos y su integración de asistentes. Es una impresión de la clase, no una medición de cuota de mercado. La elección también depende del lenguaje, el equipo, las preferencias y el flujo de trabajo: una persona puede preferir un IDE completo y otra editar desde consola con Vim y herramientas de línea de comandos.

## 8. Modo agente y gestión del riesgo

Un agente integrado puede ir más allá de proponer una función. Con permisos suficientes podría editar código, ejecutar pruebas, instalar dependencias o paquetes, cambiar directorios e incluso modificar permisos del sistema. Esto aumenta la autonomía y también las consecuencias posibles de un error.

| Capacidad concedida | Riesgo asociado | Control útil |
|---|---|---|
| Leer archivos seleccionados | Contexto parcial o sensible | Limitar archivos y revisar políticas de datos. |
| Editar archivos | Cambio funcional incorrecto o excesivo | Revisar diffs y trabajar en ramas controladas. |
| Ejecutar pruebas y comandos | Uso de recursos o efectos no previstos | Revisar el comando y su alcance; observar la salida. |
| Instalar dependencias | Cambios de versión, vulnerabilidades o incompatibilidades | Revisar paquete, versión, origen y archivos de bloqueo. |
| Cambiar permisos o directorios | Afectación del entorno o del sistema | Restringir permisos y requerir autorización humana. |

El hecho de que una función pueda automatizarse no significa que deba ejecutarse sin supervisión. Los cambios que afectan el entorno, dependencias o permisos requieren controles más estrictos que una sugerencia de texto.

## 9. El papel del desarrollador

La sesión plantea que el trabajo del desarrollador puede desplazarse parcialmente desde escribir cada línea hacia tomar decisiones técnicas: definir qué debe hacer la aplicación, elegir estructuras y métodos, especificar cómo funciona el algoritmo y orientar al asistente sobre la implementación.

El asistente puede actuar como un “copista” rápido que transforma una indicación precisa en código. Pero delegar escritura no equivale a delegar comprensión ni responsabilidad. El desarrollador necesita:

- leer y entender el código producido;
- conservar el modelo mental de cómo funciona la aplicación;
- dar instrucciones técnicas suficientemente claras;
- evaluar nombres, algoritmos, clases y métodos;
- revisar pruebas, seguridad y compatibilidad;
- decidir si acepta, modifica o descarta la propuesta.

Si se permite que el agente tome todas las decisiones y se acepta el resultado sin comprenderlo, el equipo puede perder de vista lo que hace el software. La rapidez de generación no compensa una pérdida de control técnico.

## 10. No se incluye código fuente literal

La transcripción recoge demostraciones de interfaces y funciones, pero no contiene un fragmento completo de código fuente legible para reproducir. Por ello, estas notas describen los usos observados sin atribuir código que no aparece en el material.

## Resumen final

- Un IDE integra edición, ejecución, depuración, pruebas, control de versiones, documentación y extensiones.
- La asistencia evolucionó desde heurísticas de autocompletado hacia chat contextual, edición y agentes con herramientas.
- Los modelos pueden conectarse desde servicios remotos o entornos locales; la elección depende de calidad, coste, privacidad, latencia, licencia y políticas.
- Las funciones incluyen autocompletado, generación, explicación, formación, pruebas, depuración, seguridad, refactorización, migración y mensajes de commit.
- El contexto del proyecto puede hacer una respuesta más relevante, pero no garantiza que sea correcta ni que el asistente siga el alcance solicitado.
- Las herramientas basadas en reglas continúan siendo útiles y pueden coexistir con sugerencias generativas, incluso en conflicto.
- Un agente con permisos de edición, terminal o sistema requiere límites y revisión acordes con el impacto de sus acciones.
- El desarrollador puede delegar escritura mecánica, pero debe conservar comprensión del código y responsabilidad sobre las decisiones.

## MicroTest 1.9
