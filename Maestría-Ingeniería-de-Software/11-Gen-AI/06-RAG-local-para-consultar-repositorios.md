# RAG local para consultar repositorios

## 1. Objetivo de la demostración

La sesión construye un asistente local especializado en un repositorio Django. El propósito es hacer preguntas sobre un proyecto real y aportar al modelo fragmentos pertinentes de su código, documentación y pruebas. No se entrena un modelo nuevo ni se modifican sus pesos: se recupera contexto del repositorio en el momento de la consulta.

La idea responde a una limitación de los modelos generales: un modelo puede conocer Python o Django y, aun así, no conocer la estructura, convenciones y decisiones de un repositorio específico. Adjuntar el proyecto entero a cada pregunta puede ser ineficiente y superar el contexto disponible. La recuperación busca solo los fragmentos relacionados con la consulta.

## 2. Tres formas de adaptar un modelo

| Enfoque | Qué cambia | Uso típico | Coste y limitación |
|---|---|---|---|
| Contextualización mediante RAG | Se recupera información relevante y se añade a la petición. Los pesos permanecen iguales. | Consultar código, documentación o políticas de un proyecto. | Depende de la calidad y actualidad del índice y de la recuperación. |
| Ajuste fino (*fine-tuning*) | Se continúa el entrenamiento con ejemplos nuevos y se actualizan pesos. | Adaptar estilo o patrones de respuesta repetidos. | Requiere preparar datos y entrenamiento; no es necesario para la demostración. |
| Entrenamiento desde cero | Se aprenden los pesos a partir de grandes corpus. | Construcción de un modelo base, con recursos sustanciales. | Mucho más costoso y fuera del alcance de un proyecto normal. |

RAG adapta la información disponible para una consulta; no convierte automáticamente al modelo en experto ni garantiza que la respuesta sea correcta.

## 3. Arquitectura del sistema

El flujo tiene dos etapas: preparar el índice y responder preguntas. La preparación puede hacerse una vez y repetirse cuando cambie sustancialmente el repositorio.

~~~mermaid
flowchart LR
  A[Repositorio: código, pruebas y documentación] --> B[Selección y división en fragmentos]
  B --> C[Modelo de embeddings]
  C --> D[(ChromaDB: vectores, texto y metadatos)]
  Q[Pregunta del usuario] --> E[Embedding de la pregunta]
  E --> F[Recuperación de fragmentos similares]
  D --> F
  F --> G[Pregunta + contexto recuperado]
  G --> H[Modelo local vía Ollama]
  H --> I[Respuesta que debe verificarse]
~~~

### 3.1 Componentes de la clase

- **Ollama:** ejecuta y sirve el modelo de lenguaje localmente.
- **Qwen2.5-Coder 7B:** modelo de código empleado en la demostración. El archivo descargado rondaba 4.7 GB en ese entorno; el tamaño real depende de la cuantización y del empaquetado.
- **Nomic Embed Text:** modelo de embeddings para convertir textos y consultas en vectores.
- **ChromaDB:** almacén vectorial local que guarda fragmentos, representaciones y metadatos, como la ruta del archivo.
- **LM Studio:** también se menciona como alternativa para gestionar y ejecutar modelos locales.
- **Scripts de ingesta y consulta:** la clase describe scripts equivalentes a **ingest_repo.py** y **ask_repo.py**, sin presentar listados de código fuente completos.

## 4. Embeddings, fragmentos y recuperación

Un *embedding* es un vector numérico que representa un texto o fragmento de código en un espacio donde contenidos relacionados pueden quedar próximos. El proceso no busca necesariamente la misma cadena literal: puede recuperar fragmentos que tratan un concepto parecido aunque usen palabras distintas.

La ingesta recorre los archivos seleccionados, los divide en fragmentos y calcula un embedding para cada uno. En la demostración, los fragmentos tenían alrededor de 1800 caracteres y un solapamiento de 250. El solapamiento conserva parte del contexto entre bloques contiguos, reduciendo la posibilidad de cortar una explicación, clase o función justo en una frontera.

Cada registro puede conservar:

- texto del fragmento;
- vector de embedding;
- ruta del archivo u otros metadatos.

Al consultar, se calcula el embedding de la pregunta y se buscan vectores cercanos. Los fragmentos recuperados se añaden a una petición aumentada. La respuesta puede citar la ruta del archivo para ayudar a localizar la evidencia.

### Algoritmo conceptual de RAG

$$
\begin{aligned}
&\textbf{Preparación:}\\
&\quad \text{para cada archivo } f \in R: \\
&\qquad \text{si } f \text{ es relevante y no pertenece a una carpeta excluida:}\\
&\qquad\quad C_f \leftarrow \operatorname{Dividir}(f, \text{tamaño}=1800,\ \text{solapamiento}=250)\\
&\qquad\quad \text{para cada fragmento } c \in C_f:\\
&\qquad\qquad v_c \leftarrow \operatorname{Embedding}(c)\\
&\qquad\qquad \operatorname{Guardar}(v_c, c, \operatorname{ruta}(f))\\[4pt]
&\textbf{Consulta:}\\
&\quad v_q \leftarrow \operatorname{Embedding}(q)\\
&\quad C_q \leftarrow \operatorname{Recuperar}(v_q, k)\\
&\quad p \leftarrow \operatorname{ConstruirPrompt}(q, C_q)\\
&\quad a \leftarrow \operatorname{ModeloLocal}(p)\\
&\quad \operatorname{Devolver}(a, \operatorname{rutas}(C_q))
\end{aligned}
$$

**Variables:** \(R\) es el repositorio; \(f\), un archivo; \(C_f\), sus fragmentos; \(c\), un fragmento; \(v_c\), su embedding; \(q\), la pregunta; \(v_q\), el embedding de la pregunta; \(k\), el número de fragmentos recuperados; \(C_q\), los fragmentos seleccionados; \(p\), el prompt aumentado; \(a\), la respuesta.

**Funcionamiento paso a paso:** primero se filtran archivos útiles y se omiten carpetas irrelevantes; después se fragmentan los textos, se vectorizan y almacenan con su ruta. Cuando llega una pregunta, se vectoriza y se compara con el índice; los resultados relevantes se incorporan al prompt y el modelo local genera una respuesta.

**Cuándo se usa:** para preguntar por estructura, convenciones, pruebas o implementación de un repositorio cuyo contenido no está en el conocimiento general del modelo. También puede servir para bases de documentación o manuales internos. La búsqueda semántica complementa la búsqueda literal; no siempre la reemplaza.

## 5. Ingesta del repositorio

El índice debe representar las fuentes útiles, no cualquier archivo presente en disco. En el ejemplo se propone incluir código fuente, pruebas, documentación y configuraciones pertinentes, y excluir **.git**, cachés, entornos virtuales y carpetas que no aportan al tipo de consulta.

Una selección incorrecta perjudica las respuestas:

- Si se omiten pruebas o documentación, faltará evidencia importante.
- Si se indexa demasiado contenido irrelevante, la recuperación puede traer ruido.
- Si el repositorio cambia y el índice no se actualiza, se consultará una versión obsoleta.
- Si se mezclan secretos o datos sensibles en el índice, el almacenamiento y las consultas deben protegerse.

En la sesión se relata que indexar el repositorio Django de la demostración tomó unas tres horas en el equipo usado. Es una observación de esa máquina y de ese proyecto, no una duración universal. El tamaño del repositorio, hardware, modelo de embeddings, parámetros y configuración alteran el tiempo.

## 6. Consulta y respuesta aumentada

El script de consulta recibe una pregunta, crea su embedding y solicita al almacén los fragmentos más cercanos. Luego construye un prompt que incluye pregunta y contexto. Una instrucción útil al modelo es responder con base en el material recuperado, indicar cuándo no hay evidencia suficiente y mencionar archivos relevantes.

La clase compara la misma pregunta —por ejemplo, dónde están las pruebas— con el modelo sin recuperación y con el sistema RAG. El beneficio esperado es que el segundo pueda encontrar rutas y contenido específico que el modelo base no conoce.

En una demostración, el índice se interrumpió y la colección tuvo que rehacerse, por lo que la comparación completa no pudo mostrarse como se planeaba. El incidente ilustra una necesidad operativa: persistir y comprobar el índice, registrar el estado de la ingesta y poder reanudarla o reconstruirla.

## 7. Ejecución local: beneficios y límites

### Beneficios potenciales

- El código y las preguntas pueden permanecer en el equipo si todos los componentes trabajan localmente.
- No se depende de cuotas de tokens de un servicio en la nube; se depende de los recursos locales disponibles.
- Puede facilitar el análisis de repositorios internos bajo políticas que no permitan enviar su contenido a terceros.
- Se tiene control sobre el modelo y el almacén empleados.

La privacidad no es automática por decir “local”: deben comprobarse las conexiones, telemetría, sincronizaciones, extensiones y servicios usados por cada componente.

### Costes y limitaciones

- El hardware determina los modelos que pueden ejecutarse y su velocidad.
- La ingesta y el cálculo de embeddings pueden consumir bastante memoria, CPU y tiempo.
- En la demostración se observó un uso cercano a 27 GB de RAM y picos de CPU alrededor del 70 %; esas cifras describen ese equipo y esa ejecución.
- El modelo local sigue teniendo una ventana de contexto limitada. “Local” no significa contexto infinito.
- Un contexto recuperado es solo una selección, no necesariamente toda la información necesaria.
- La respuesta puede equivocarse, incluso con rutas y citas plausibles.

La recuperación puede reducir la cantidad de contexto que se incorpora frente a enviar el repositorio completo. No implica que el uso de tokens sea siempre cero, ni que el sistema no tenga límites.

## 8. Validación y mantenimiento

RAG mejora la posibilidad de aportar evidencia pertinente, pero no garantiza veracidad. Conviene verificar que:

1. Los fragmentos recuperados corresponden a la versión actual del proyecto.
2. Las rutas citadas realmente respaldan la respuesta.
3. No se confunde similitud semántica con equivalencia de comportamiento.
4. Las conclusiones sobre código se confirman con lectura, pruebas o herramientas deterministas.
5. El índice se reconstruye o actualiza cuando cambian los archivos relevantes.

El patrón aporta más valor cuando el repositorio tiene suficiente información, las consultas se repiten y la recuperación encuentra fragmentos concretos. Si la pregunta es genérica, si el proyecto es pequeño o si las reglas son exactas y deterministas, puede bastar una búsqueda tradicional o una herramienta estática.

## Resumen final

- RAG contextualiza un modelo mediante recuperación; no ajusta sus pesos ni lo entrena desde cero.
- La ingesta selecciona, fragmenta, vectoriza y guarda contenido con metadatos; la consulta vectoriza una pregunta y recupera fragmentos próximos.
- Ollama, Qwen2.5-Coder, Nomic Embed Text y ChromaDB son los componentes usados como ejemplo en clase; LM Studio se menciona como alternativa local.
- El tamaño de fragmento, solapamiento, filtros y actualidad del índice afectan la calidad de recuperación.
- Ejecutar localmente puede mejorar el control de privacidad, pero requiere hardware y no elimina los límites de contexto.
- RAG ofrece contexto útil, no una garantía: hay que inspeccionar fuentes y validar respuestas.

## MicroTest 1.6
