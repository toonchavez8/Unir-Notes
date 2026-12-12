# Optimización de algoritmos con IA y evaluación experimental

## 1. Formular el problema de optimización

Optimizar un programa consiste en buscar una solución factible que mejore una función objetivo. Las **variables de decisión** son las características que se pueden cambiar, como el tipo de estructura de datos, el número de procesos concurrentes o el tamaño de un lote. La **función objetivo** asigna un valor a cada alternativa. Las **restricciones** delimitan las alternativas válidas, por ejemplo, la memoria disponible, los requisitos funcionales y las condiciones de despliegue.

$$
x^\star\in\arg\min_{x\in\mathcal F} f(x),\qquad
f(x)=(x-3)^2+2,\quad \mathcal F=[2,8],\quad
x^\star=3,\quad f(x^\star)=2.
$$

$x$ es la decisión, $\mathcal F$ es el conjunto factible, $f$ es el objetivo y $x^\star$ representa una solución que lo minimiza. En el ejemplo, el cuadrado solo vale cero en $x=3$, un punto admitido. Un **óptimo local** es el mejor punto de un entorno. Un **óptimo global** es el mejor del conjunto factible. Una función con muchos valles puede conducir a soluciones locales que dependen de dónde empieza la búsqueda.

| Métrica | Qué mide | Cuándo importa |
|---|---|---|
| Tiempo total | Duración de una tarea completa | Procesamiento de un archivo o lote |
| Latencia | Tiempo de respuesta a una solicitud | Aplicaciones interactivas |
| Rendimiento de procesamiento | Operaciones completadas por unidad de tiempo | Servicios concurrentes |
| Memoria y energía | Recursos durante la ejecución | Dispositivos móviles o cargas intensivas |
| Coste computacional | Recursos facturados o limitados | Servicios desplegados en la nube |
| Calidad de la predicción | Métricas como exactitud, precisión o F1 | Aplicaciones que incorporan modelos |

Un método **exacto** busca una solución cuya optimalidad se puede demostrar bajo determinados supuestos. Los métodos **aproximados** buscan alternativas de buena calidad con un coste manejable. Una **heurística** aprovecha una regla práctica o conocimiento del problema para orientar la búsqueda. Una **metaheurística** ofrece un esquema general adaptable, como un algoritmo genético. Un mismo proceso puede combinar búsqueda global y refinamiento local.

## 2. Tres estrategias de referencia

$$
\begin{aligned}
\text{Malla } &:\ \hat x\gets \arg\min_{x\in G} f(x),\quad G\subseteq\mathcal F.\\
\text{Aleatoria } &:\ x_1,\ldots,x_B\sim q(\mathcal F),\qquad
                    \hat x\gets \arg\min_{1\le i\le B} f(x_i).\\
\text{Descenso del gradiente } &:\ x_{t+1}\gets
       \Pi_{\mathcal F}\bigl(x_t-\eta\nabla f(x_t)\bigr).
\end{aligned}
$$

- **Malla.** $G$ contiene las combinaciones predefinidas. Se recorren, se comparan los valores de $f$ y se conserva el mejor punto. Reducir la separación mejora la resolución, pero el número de combinaciones crece con las dimensiones. Se usa como referencia en dominios pequeños.
- **Aleatoria.** $B$ es el presupuesto, $q$ la distribución de muestreo sobre $\mathcal F$ y $x_i$ cada candidato. Se sortea un candidato, se evalúa y se conserva el mejor resultado hasta gastar el presupuesto. Sirve como referencia y para explorar espacios amplios.
- **Gradiente.** $t$ es la iteración, $x_t$ es el punto actual, $\eta>0$ es el tamaño de paso, $\nabla f$ es el gradiente y $\Pi_{\mathcal F}$ representa una proyección cuando es aplicable. Se parte de un punto factible, se avanza en dirección opuesta al gradiente y se repite hasta alcanzar un criterio de parada. Requiere información de la pendiente o una aproximación. En la cuadrática anterior, $f'(x)=2(x-3)$, que orienta la búsqueda hacia $x=3$ con un paso adecuado.

Con 100 evaluaciones y muchos mínimos locales, cabe comparar la malla, el muestreo y el descenso. La malla reparte puntos con regularidad, la búsqueda aleatoria puede alcanzar regiones distintas con poco presupuesto y el descenso puede refinar muy bien una región. Para comparar resultados hay que fijar qué cuenta como evaluación, incluidas las necesarias para estimar un gradiente numérico.

## 3. Algoritmos bioinspirados

### 3.1 Algoritmo genético

Representa las alternativas como una población de individuos. Cada individuo puede ser un vector de parámetros, un conjunto de opciones discretas u otra codificación del problema. La selección da preferencia a candidatos con buen valor objetivo. El cruce combina características de progenitores y la mutación introduce variación.

$$
\begin{aligned}
P_0 &\gets \operatorname{Inicializar}(N,\mathcal F)\\
&\text{mientras quede presupuesto:}\\
S_t &\gets \operatorname{Seleccionar}(P_t,f)\\
Q_t &\gets \operatorname{Mutar}(\operatorname{Cruzar}(S_t))\\
P_{t+1} &\gets \operatorname{Reemplazar}(P_t,\operatorname{Ajustar}(Q_t,\mathcal F),f)\\
&\text{devolver el mejor candidato factible evaluado.}
\end{aligned}
$$

$N$ es el tamaño de población, $P_t$ es la generación actual, $S_t$ son los padres elegidos y $Q_t$ son sus descendientes. $f$ mide la calidad y $\mathcal F$ delimita candidatos factibles. Se genera una población, se evalúa, se selecciona y se crean descendientes. Las variantes deciden cómo conservar buenos individuos y tratar soluciones que incumplen restricciones. Se usa cuando hay combinaciones numerosas o una función sin gradiente útil. La diversidad facilita explorar y su coste depende del número de evaluaciones disponibles.

### 3.2 Optimización por enjambre de partículas

El **PSO** (*Particle Swarm Optimization*) mantiene una población de partículas que se mueven por el espacio. Cada una conserva su mejor ubicación anterior. El movimiento combina esa memoria con información compartida por el enjambre.

$$
\begin{aligned}
v_i^{t+1}&=w v_i^t+c_1r_1\odot(p_i-x_i^t)+c_2r_2\odot(g-x_i^t),\\
x_i^{t+1}&=x_i^t+v_i^{t+1}.
\end{aligned}
$$

$i$ identifica la partícula. $x_i^t$ y $v_i^t$ son su posición y velocidad. $p_i$ es su mejor posición, $g$ la mejor conocida por el grupo, $w$ regula la inercia, $c_1,c_2$ son pesos y $r_1,r_2$ son factores aleatorios que en esta formulación actúan por componente mediante $\odot$.

1. Distribuir partículas y evaluar sus posiciones iniciales.
2. Guardar los mejores valores individuales y del grupo.
3. Actualizar velocidad y posición y aplicar el tratamiento de límites del dominio.
4. Evaluar las nuevas posiciones, actualizar memorias y repetir hasta agotar el presupuesto o alcanzar el criterio de parada.

Se usa para explorar vectores de parámetros, especialmente si evaluar el objetivo es más directo que derivarlo. En el genético se crean nuevos individuos por recombinación y mutación. En PSO una partícula conserva su identidad y cambia de posición usando su propia memoria y la del grupo.

### 3.3 Funciones con varios valles y comparación

La sesión presenta una función con tendencia cuadrática y oscilaciones. **Rastrigin** es un ejemplo de esa forma, útil para estudiar un escenario similar:

$$
f_{\mathrm R}(\mathbf x)=10d+\sum_{i=1}^{d}\left[x_i^2-10\cos(2\pi x_i)\right].
$$

$d$ es el número de dimensiones y $x_i$ la coordenada $i$. El término cuadrático crea la tendencia general y el coseno produce múltiples valles. Una población explora varias regiones a la vez, aunque también puede concentrarse pronto en una región subóptima.

Para comparar un genético, PSO y una búsqueda aleatoria se fija el mismo objetivo, dominio y presupuesto. Se repite con varias semillas, se registran el mejor valor obtenido, el tiempo y la variabilidad y se comparan los resultados bajo las mismas condiciones. Una ejecución favorable puede deberse al azar. Una buena presentación da valores agregados y permite ver su dispersión.

## 4. Aplicaciones en ingeniería de software

En búsqueda y ordenación influyen el tamaño de los datos, su orden inicial y las restricciones de memoria. En planificación interesa distribuir tareas, aprovechar recursos y reducir esperas. En procesamiento se pueden usar cachés para evitar cálculos repetidos, agrupar operaciones para reducir comunicaciones o ajustar la concurrencia.

### 4.1 Asociar pedidos y clientes por identificador

$$
\begin{aligned}
I&\gets \{\operatorname{id}(c)\mapsto c\mid c\in\mathcal C\};\\
&\text{para cada }p\in\mathcal P,\quad
  \operatorname{asociar}\bigl(p,I[\operatorname{idCliente}(p)]\bigr).
\end{aligned}
$$

$\mathcal C$ es la colección de clientes, $\mathcal P$ la de pedidos e $I$ un diccionario. Se recorre una vez la colección de clientes para construir el índice. Después se busca para cada pedido el cliente por su identificador. Con $P$ pedidos y $C$ clientes, recorrer toda la lista para cada pedido cuesta $O(PC)$ en el peor caso. El índice con tabla hash permite un coste esperado de $O(C+P)$ con $O(C)$ de espacio adicional. Sirve cuando se realizan muchas consultas al mismo conjunto. Los requisitos deben indicar qué se hace con identificadores duplicados, inexistentes o inválidos.

### 4.2 A* y A* ponderado

$$
F_w(n)=g(n)+w\,h(n),\qquad w=1\ \text{para A* ordinario}.
$$

$n$ es un nodo, $g(n)$ el coste de la mejor ruta encontrada desde el origen hasta él, $h(n)$ una estimación del coste restante y $w$ el peso de la heurística.

1. Insertar el origen en la frontera con coste acumulado cero.
2. Extraer el nodo de menor $F_w$.
3. Si es la meta, reconstruir la ruta según los predecesores.
4. Si aún quedan caminos, relajar costes por los arcos salientes y actualizar los vecinos cuya ruta mejoró.
5. Repetir hasta encontrar una ruta o agotar la frontera.

Con costes no negativos y una implementación que administra correctamente las reaperturas, una heurística admisible que no sobreestima el coste permite preservar la optimalidad de A* bajo sus condiciones habituales. Una heurística consistente permite simplificar el tratamiento de los nodos cerrados. Con $w>1$, la búsqueda da mayor prioridad a lo que queda por recorrer y puede explorar menos nodos. La ruta puede costar más. Se pueden explorar valores de $w$ con grafos representativos y elegir según costes de ruta, tiempo y nodos expandidos.

## 5. Dónde interviene la IA

| Enfoque | Entrada | Salida que se debe validar |
|---|---|---|
| Asistente generativo | Código, tamaños de entrada y restricciones | Alternativas de estructura, algoritmo o simplificación |
| Búsqueda automatizada | Función objetivo, espacio de parámetros y presupuesto | Configuración de lotes, pesos, concurrencia u otros parámetros |
| Modelo predictivo | Datos medidos de diferentes configuraciones | Predicción de qué estrategia conviene para un tamaño, perfil o entorno |

El criterio se fija antes de buscar. Se puede pedir reducir tiempo, recursos o complejidad del código. La herramienta propone cambios. Una medición repetible decide si aportan una mejora en el contexto del proyecto.

## 6. Cómo comprobar que una optimización funciona

```mermaid
flowchart LR
    B["Medir la versión inicial"] --> P["Localizar cuello de botella"]
    P --> A["Proponer cambio acotado"]
    A --> C{"¿Se conserva la corrección?"}
    C -->|Sí| M["Repetir mediciones comparables"]
    C -->|No| A
    M --> D["Evaluar tiempo, memoria y mantenimiento"]
```

1. Establecer una **línea base** para las operaciones relevantes y localizar qué funciones concentran el coste.
2. Definir cargas representativas, tamaños distintos y casos exigentes, así como restricciones de memoria o de calidad. Proporcionar ese contexto al asistente.
3. Implementar una alternativa y verificar que conserva resultados y errores esperados. Las pruebas deben derivarse del contrato, incluso cuando el asistente recibe el código actual para entender interfaces.
4. Medir con el mismo entorno, versiones y carga. Controlar calentamiento y estado de caché, repetir y registrar variabilidad.
5. Comparar tiempo, memoria y complejidad. Decidir si el beneficio compensa el coste de mantenimiento y si es viable en los equipos objetivo.

| Herramienta de Python | Qué aporta |
|---|---|
| `cProfile` | Perfil temporal por función para localizar cuellos de botella |
| `timeit` | Medición repetida de fragmentos pequeños |
| `tracemalloc` | Rastreo de asignaciones de memoria de Python |
| `scipy.optimize` | Algoritmos de optimización numérica |
| Optuna | Búsqueda automatizada de combinaciones de parámetros |

Una reducción de tiempo del 30 % a cambio de duplicar memoria ilustra la **optimización multiobjetivo**. Puede ser factible en un servidor con margen y quedar fuera del presupuesto en un móvil. En una comparación de Pareto, una alternativa domina a otra si mejora al menos un objetivo sin empeorar ninguno. Si cada opción mejora un objetivo y perjudica otro, mandan los límites y prioridades del despliegue.

La conversación final vuelve sobre las pruebas generadas. El requisito aporta la expectativa y el código ayuda a conocer las interfaces. Perseguir el 100 % de cobertura puede orientar nuevas pruebas, pero el valor de la suite depende de los comportamientos y riesgos comprobados. Se menciona Diffblue Cover como una herramienta para pruebas y cobertura en Java. Para afirmar una mejora de rendimiento se necesita una medición separada.

## Resumen final

- Optimizar exige definir variables, métricas y restricciones. La solución debe seguir siendo funcional y factible.
- Malla, muestreo aleatorio y gradiente ofrecen referencias con costes y supuestos distintos.
- Genéticos y PSO exploran con poblaciones. Se comparan con un presupuesto común y varias semillas.
- Un diccionario reduce búsquedas repetidas con un coste de memoria. A* ponderado ajusta el compromiso entre tiempo y coste de ruta.
- La IA puede sugerir alternativas, buscar configuraciones o predecir rendimiento. El perfilado, las pruebas y las mediciones comparables determinan el resultado.

## MicroTest 1.14
