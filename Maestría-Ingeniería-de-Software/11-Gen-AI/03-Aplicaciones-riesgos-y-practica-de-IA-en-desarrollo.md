# Aplicaciones, riesgos y práctica de IA en el desarrollo de software

## 1. De completar código a participar en el flujo de trabajo

La tercera sesión cierra el primer tema. Los modelos ya pueden producir funciones, corregir fallos, generar pruebas y editar varios archivos. La IA empieza a intervenir en distintas fases del desarrollo, así que la pregunta no es solo si puede escribir código, sino en qué tareas resulta fiable y dónde hace falta control humano.

Una respuesta plausible no necesariamente es correcta, segura o mantenible. El desarrollador aporta requisitos, contexto y criterio; decide qué tareas delegar y revisa los cambios antes de integrarlos. Es probable que escribir cada línea manualmente tenga menos peso, mientras que supervisar, depurar y comparar alternativas gane importancia.

Los modelos especializados en código combinan técnicas generativas y procesamiento del lenguaje natural con corpus de programas. Aprenden sintaxis y patrones frecuentes de solución. Los asistentes conectados a herramientas también pueden consultar archivos, ejecutar pruebas o modificar el proyecto.

## 2. Áreas de aplicación

### 2.1 Asistentes de codificación en el IDE

Un asistente en el entorno de desarrollo puede completar líneas, proponer bloques, explicar archivos, contestar preguntas sobre el repositorio y ayudar con pruebas o correcciones. La sugerencia puede usar el archivo abierto, comentarios y el proyecto como contexto. Esto hace que escribir código sea más iterativo: el desarrollador recibe una propuesta, la revisa y la ajusta.

Un comentario que describa primero la función puede darle al asistente una intención explícita para completar. La clase observa que muchos desarrolladores escriben el comentario después del código, aunque invertir ese orden puede mejorar el contexto disponible para la sugerencia.

La sesión menciona GitHub Copilot, Gemini Code Assist y Claude Code como ejemplos. Sus funciones varían, pero el punto común es que no se limitan a completar palabras: algunos trabajan con varios archivos y herramientas. La sugerencia sigue siendo una propuesta, no una orden que deba aceptarse.

#### Agentes y Model Context Protocol

Un agente de programación es un modelo de lenguaje especializado en código conectado a herramientas. Para resolver una tarea necesita contexto del proyecto, como convenciones, requisitos y documentación. Si modifica un sistema de reservas, por ejemplo, debe conocer cuándo se acepta o cancela una reserva.

El Model Context Protocol (MCP) aparece en la sesión como una forma común de conectar un agente con herramientas y fuentes externas. Puede permitir consultar incidencias, buscar código relacionado en un repositorio o ejecutar pruebas. MCP conecta el agente con esos recursos; no decide qué cambio es correcto ni garantiza que la respuesta cumpla el requisito.

El ciclo descrito es:

~~~mermaid
flowchart LR
    A[Recibir objetivo y límites] --> B[Consultar proyecto y herramientas]
    B --> C[Proponer o realizar cambios]
    C --> D[Ejecutar pruebas y observar resultados]
    D --> E[Revisar cambios y requisitos]
    E -->|Aprobado| F[Integrar]
    E -->|Falta información o falla| B
~~~

La persona que desarrolla define el objetivo, los permisos del agente y los criterios de aceptación. También revisa qué archivos cambió, qué pruebas ejecutó y qué quedó sin verificar.

### 2.2 Código repetitivo y estructuras iniciales

Crear esqueletos de servicios, controladores, formularios o pantallas puede tomar tiempo sin añadir la lógica propia del producto. Un asistente puede generar esas estructuras y permitir que el equipo dedique más atención a decisiones de negocio, arquitectura y seguridad.

La sesión usa Android Studio con Gemini para ilustrar la creación de pantallas, clases iniciales o un formulario de registro. La revisión sigue siendo necesaria: el código generado debe coincidir con la arquitectura y las convenciones del proyecto.

Una petición vaga como «hazme una aplicación para reservar salas» puede hacer que el modelo añada cuentas de usuario, recuperación de contraseña, notificaciones, estadísticas y varias dependencias. Algunas funciones podrían servir, pero cada una añade alcance y mantenimiento. Más funciones no significan automáticamente una solución mejor.

Para acotar la respuesta, la petición debe precisar requisitos, tipos de datos, límites y exclusiones. Si solo se necesita reservar una sala, se puede pedir una aplicación mínima que gestione disponibilidad y reservas, enumerar los roles y reglas, y prohibir funciones fuera del alcance. Antes de pedir un sistema complejo, el equipo también necesita decidir qué quiere construir.

### 2.3 Adaptación y migración entre plataformas

La IA puede ayudar a llevar una aplicación entre sistemas operativos, versiones, lenguajes o ecosistemas. La sesión menciona migrar aplicaciones .NET que dependen de Windows para ejecutarlas en Linux, además de trasladar aplicaciones móviles entre Android e iOS.

La migración rara vez consiste en traducir instrucciones una por una. El sistema de destino puede tener APIs, bibliotecas, interfaces, gestión de recursos y restricciones diferentes. El asistente puede reducir trabajo de adaptación, pero hace falta comprobar dependencias y preservar el comportamiento de negocio. Un proyecto grande puede requerir conocimiento de ambos entornos.

También se menciona AWS Transform como herramienta para ayudar a modernizar aplicaciones y cambiar plataformas. El ejemplo sirve para mostrar una tarea de migración; no implica que cualquier proyecto pueda portarse automáticamente sin revisión.

### 2.4 Generación de pruebas

Los asistentes pueden proponer pruebas unitarias, de integración, de extremo a extremo y, según la necesidad, pruebas de rendimiento. También pueden explorar una aplicación, preparar un plan de pruebas, ejecutar los casos y sugerir correcciones. La sesión presenta Playwright y asistentes de código como ejemplos de apoyo para pruebas web.

La velocidad de generación no determina si una prueba es útil. El equipo debe identificar comportamientos críticos, límites, errores esperados y requisitos que la prueba debe proteger. Una idea discutida en clase es volver a ejecutar la suite después de cada commit y añadir análisis de vulnerabilidades; la automatización informa de fallos, mientras que una persona decide si el cambio y la corrección son válidos.

#### Caso límite: cancelar una reserva exactamente 24 horas antes

El requisito de la clase permite cancelar una reserva hasta 24 horas antes, incluyendo el instante exacto de las 24 horas. La condición descrita en el código compara con mayor que 24, que excluye ese límite:

~~~python
def puede_cancelar(horas_restantes):
    return horas_restantes > 24
~~~

- La primera línea declara una función que recibe el tiempo restante, en horas.
- La segunda devuelve verdadero solo si faltan más de 24 horas.
- Con exactamente 24 horas, el resultado es falso, aunque el requisito permite cancelar.

La condición compatible con el requisito sería:

~~~python
def puede_cancelar(horas_restantes):
    return horas_restantes >= 24
~~~

La regla se expresa así:

$$
\operatorname{puedeCancelar}(h)=
\begin{cases}
\text{verdadero}, & h \geq 24 \\
\text{falso}, & h < 24
\end{cases}
$$

- \(h\) es el número de horas que faltan.
- El límite de 24 pertenece al conjunto permitido porque el requisito incluye ese momento exacto.
- La regla se usa al validar una solicitud de cancelación.
- Las pruebas mínimas comprueban más de 24 horas, exactamente 24 y menos de 24.

Si el asistente genera pruebas basándose solo en el código existente, puede producir una prueba que confirme el error. Es mejor darle los requisitos o una descripción independiente del comportamiento esperado. Las pruebas sirven de oráculo solo si representan la regla correcta.

### 2.5 Refactorización y optimización

La IA puede sugerir dividir o unir clases, eliminar duplicación, simplificar funciones, cambiar algoritmos o adaptar el código a patrones y normas del proyecto. Por ejemplo, puede proponer guardar resultados en un diccionario en vez de repetir búsquedas lineales en una lista. La propuesta debe medirse y contrastarse con las pruebas.

Optimizar no significa únicamente reducir el tiempo de ejecución. Legibilidad, memoria, concurrencia y consistencia también importan. La sesión propone una caché temporal de disponibilidad de salas para acelerar consultas. Esa decisión puede producir datos desactualizados: dos personas podrían intentar reservar la misma sala y una vería una disponibilidad que ya cambió. Antes de aceptar la caché se revisan sincronización, invalidación y consistencia de las reservas.

Una mejora local puede romper el comportamiento del sistema. Por eso una refactorización debe conservar los requisitos, superar pruebas válidas y compararse en el entorno donde se usará.

### 2.6 Documentación

El código necesita explicaciones para que otras personas puedan comprenderlo y mantenerlo. Un asistente puede generar comentarios, describir parámetros y valores de retorno, redactar una guía de uso, añadir ejemplos, dar soporte en varios idiomas y producir documentación en formatos como Javadoc.

La documentación generada debe revisarse igual que el código. Si afirma que una función admite una situación que el programa no maneja, induce a errores. El objetivo es compartir el conocimiento técnico con el equipo, no producir texto por sí mismo.

## 3. Límites y riesgos

### 3.1 Privacidad del código y los datos

Enviar código o información interna a un servicio en la nube puede exponer datos según la configuración, el contrato y las políticas del servicio. La sesión plantea ejecutar modelos en local o en servidores internos de la empresa para mantener las interacciones dentro de un entorno controlado.

El trabajo local tiene costes: requiere equipo con memoria y procesamiento suficientes, y puede responder más despacio o dar acceso a modelos con menor capacidad que los servicios remotos. La organización debe comparar privacidad, coste y rendimiento, además de verificar qué datos salen del equipo por telemetría, extensiones u otras integraciones.

La sesión explica que el usuario puede descargar un modelo y cambiarlo o actualizarlo cuando lo considere conveniente; no plantea una actualización forzada con calendario fijo. Menciona repositorios de modelos como Hugging Face como fuente para explorar opciones. La posibilidad concreta depende de la licencia y de los requisitos de hardware de cada modelo.

### 3.2 Dependencia y pérdida de práctica

Si un desarrollador deja de escribir y entender código, puede perder práctica y criterio. Este riesgo pesa más para quien está aprendiendo: si delega toda la resolución, tendrá menos oportunidades de construir modelos mentales y diagnosticar problemas cuando el asistente falle.

Una forma de comprobar comprensión consiste en pedir que se explique un fragmento, modificar un requisito y revisar si la persona puede adaptar el código. Leer una salida y decir «parece correcta» requiere menos conocimiento que producirla y justificarla.

### 3.3 Código inseguro y dependencias inventadas

Un modelo puede generar vulnerabilidades, divulgar información sensible o recomendar una biblioteca incorrecta. La sesión relaciona este problema con OWASP, que advierte sobre los riesgos de confiar en salidas de modelos sin validar y de exponer datos sensibles. La salida debe pasar revisión y análisis antes de ejecutarse o integrarse. [OWASP: Top 10 para aplicaciones con LLM](https://owasp.org/projects/top-10-for-large-language-model-applications/)

También se menciona *slopsquatting*: un atacante registra un paquete con un nombre inventado por un modelo y espera a que un desarrollador o agente lo instale. El riesgo surge cuando se confía en una dependencia que parece plausible sin comprobar que existe, quién la mantiene y qué código contiene. [Investigación sobre slopsquatting](https://arxiv.org/abs/2608.23897)

### 3.4 Permisos excesivos para los agentes

Un agente que puede borrar archivos, instalar paquetes, cambiar configuraciones o ejecutar comandos puede causar daños si recibe una instrucción ambigua o interpreta mal el contexto. La sesión alude a casos de pérdida de código y copias de seguridad tras permitir que un agente actuara sin supervisión.

Una política segura pide aprobación antes de borrar, instalar o reemplazar componentes centrales. Los cambios se revisan en un diff, se conservan copias recuperables y se limita el acceso a lo que la tarea necesita. La autonomía se concede por acción y por riesgo, no como permiso general.

## 4. Actividad de aplicación explicada en clase

La primera actividad pide diseñar una aplicación sencilla, de unas cinco o seis clases y con interacción con el usuario, y generar su código con un asistente. La temática puede elegirse libremente, pero el estudiante prepara antes los requisitos, un diagrama de clases y un esquema de datos para acotar lo que solicitará.

La sesión distingue el uso de un asistente conversacional o integrado en el IDE del modo agente completamente autónomo. Para esta actividad se pide no usar el modo agente. Se busca que, en lo posible, el asistente genere todo el código a partir de peticiones paso a paso: solicitar una biblioteca, una clase o parte de una clase, revisar lo que vuelve, reportar errores y ajustar instrucciones. Los requisitos, diagramas y otros archivos de contexto pueden enviarse junto con la conversación. La meta formativa es practicar el diálogo técnico y evaluar el resultado, no solo obtener una aplicación.

La entrega descrita incluye:

- El código de la aplicación y, de ser posible, un repositorio con instrucciones para compilarla o ejecutarla.
- Una copia de la conversación con el asistente.
- Una memoria breve que explique la aplicación y valore el proceso.
- Un análisis crítico: dónde ayudó el asistente, dónde el trabajo manual habría sido más rápido y qué errores hubo que corregir.

La fecha y las condiciones de entrega deben comprobarse en el campus del curso, porque la transcripción menciona una fecha concreta y una recomendación de avance que dependen de esa edición de la asignatura.

## Resumen final

- Los asistentes pueden participar en escritura, mantenimiento, migración, pruebas y documentación.
- El resultado mejora cuando los requisitos, límites y contexto del proyecto se expresan antes de pedir código.
- Las pruebas deben partir del comportamiento requerido, no de copiar sin crítica el comportamiento actual.
- Las optimizaciones se miden en contexto y deben conservar consistencia, seguridad y mantenibilidad.
- La privacidad, la pérdida de práctica, las dependencias inventadas y los permisos excesivos son riesgos que requieren controles.
- La persona que desarrolla conserva la responsabilidad de revisar, validar y decidir qué se integra.

## MicroTest 1.3
