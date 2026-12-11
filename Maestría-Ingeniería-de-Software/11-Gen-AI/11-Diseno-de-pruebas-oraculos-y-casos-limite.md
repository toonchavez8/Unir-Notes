# Diseño de pruebas, oráculos y casos límite

## 1. Diseñar la prueba antes de ejecutarla

El tema 5 introduce las pruebas de software asistidas por IA. El equipo debe decidir qué comportamiento importa, qué entradas lo ejercitan y cuál es el resultado correcto. Un **oráculo** es la fuente o regla con la que se determina ese resultado. Puede provenir del requisito, un cálculo independiente, una referencia contrastada o una propiedad matemática. Una **aserción** convierte una condición del oráculo en una comprobación ejecutable.

La diferencia es crucial cuando el código ya contiene un defecto. Si una función calcula mal un descuento y se usa su salida para definir el valor esperado, la suite puede aprobar el mismo error. Una salida verde solo aporta evidencia sobre los casos y condiciones que la prueba verifica.

La sesión separa **diseño**, que decide qué probar, de **generación**, que traduce los casos a código, **ejecución**, que produce resultados, y **evaluación**, que interpreta esos resultados. Para un precio de 100 € y un descuento del 20 %, el valor esperado de 80 € puede fijarse con un cálculo independiente. El ejecutor compara el resultado del programa con ese valor de forma repetible.

### 1.1 Niveles de prueba y ejecución frecuente

| Tipo | Qué comprueba | Ejemplo |
|---|---|---|
| Unitaria | Una unidad de comportamiento aislada | Calcular un importe |
| Integración | El intercambio entre componentes o servicios | Guardar y recuperar un registro |
| Funcional o de aceptación | Una capacidad esperada por el usuario | Registrarse, acceder y modificar datos |
| Extremo a extremo | Un recorrido completo, desde la acción inicial hasta su efecto final | Completar una operación y comprobar el estado resultante |
| Regresión | Persistencia de un comportamiento válido después de cambios | Conservar un caso que encontró un defecto |
| No funcional | Un atributo del sistema | Carga, tiempos de respuesta y seguridad |

Las categorías pueden solaparse. Una prueba unitaria puede ser también de regresión. La ejecución automatizada tras cambios y commits acorta el tiempo entre introducir y detectar un defecto. pytest y JUnit permiten organizar y ejecutar pruebas. Selenium automatiza interacciones de navegador.

En el ejemplo inicial, el cálculo del nuevo saldo es correcto, pero el movimiento aparece dos veces en la base de datos. La prueba de integración verifica que se persiste un único movimiento. Si la operación también escribe un archivo o un registro, se comprueba el efecto correspondiente cuando forma parte del requisito.

### 1.2 Técnicas de diseño

| Técnica | Cómo selecciona casos | Ejemplo de la sesión |
|---|---|---|
| Partición de equivalencia | Agrupa entradas con la misma respuesta prevista y elige representantes | Edades por debajo de 18, entre 18 y 65, y por encima de 65 |
| Análisis de valores límite | Ejerce los valores anterior, igual y posterior a cada frontera | 17, 18, 19 y 64, 65, 66 |
| Tabla de decisión | Relaciona combinaciones de condiciones con las acciones previstas | Cliente habitual, cupón e importe mínimo para conceder un descuento |
| Pruebas de estados | Comprueba transiciones válidas y rechazos de transiciones inválidas | Pedido pendiente, confirmado, enviado o cancelado |
| Pruebas basadas en propiedades | Verifica invariantes sobre numerosas entradas generadas | Una transformación válida conserva un resultado |
| Pruebas por mutación | Introduce cambios pequeños para ver si la suite detecta el defecto | Cambiar una comparación de frontera y volver a ejecutar |

Una mutación que sobrevive puede indicar una entrada ausente o una comprobación débil. Algunas mutaciones son equivalentes y conservan el comportamiento observable. El análisis de cobertura indica qué partes se ejecutaron. Las aserciones y el oráculo determinan qué se comprobó.

## 2. Funciones de la IA y validación de lo que genera

El modelo puede leer requisitos y código, sugerir situaciones que se pasaron por alto, señalar ambigüedades, redactar pruebas y revisar suites para buscar duplicados o huecos. En una retirada puede sugerir saldo insuficiente, importe negativo y límites de operación. Debe quedar claro si se prueba un resultado, una excepción o un efecto en otro componente.

| Herramienta citada | Uso en la sesión |
|---|---|
| pytest y JUnit | Escribir aserciones y ejecutar suites |
| Hypothesis | Generar entradas a partir de estrategias y buscar contraejemplos |
| GitHub Copilot y otros modelos generativos | Proponer casos y preparar borradores |
| Diffblue Cover | Generar pruebas unitarias de Java y ampliar la cobertura medida. [Documentación](https://cover-docs.diffblue.com/get-started/what-is-diffblue-cover) |
| Snyk Code | Analizar el código con fines de revisión de seguridad. [Documentación](https://docs.snyk.io/developer-tools/snyk-cli/commands/code-test) |

Más pruebas pueden repetir la misma partición o compartir la misma expectativa incorrecta. Para incorporar una propuesta al repositorio, se revisan los requisitos asociados, las aserciones, los datos y dependencias, los bordes que cubre y su comportamiento al ejecutar la suite. También se comprueba que APIs y librerías existan y que la prueba sea estable entre ejecuciones.

### Ejemplo de transferencia negativa

Para un intento de transferencia de −50 € entre cuentas válidas, la prueba debe partir de un saldo conocido. Se ejecuta la operación y se comprueba el rechazo, la conservación del saldo y la ausencia de un registro de transferencia válida. Un mensaje de error por sí solo dejaría abierta la posibilidad de que se actualizara el saldo. Si la prueba falla, se inspeccionan tanto la aplicación como los datos, expectativas y código de la prueba.

## 3. Contrato para resolver ecuaciones de segundo grado

Para $ax^2+bx+c=0$, la fórmula correcta resta $4ac$ en el discriminante. El ejemplo fija un contrato de raíces reales, declara inválido $a=0$ y devuelve una sola vez la raíz doble.

$$
\begin{aligned}
&\operatorname{resolver}(a,b,c):\\
&\quad \text{si }a=0,\ \text{lanzar ValueError}\\
&\quad \Delta\gets b^2-4ac\\
&\quad \text{si }\Delta<0,\ \text{devolver }[]\\
&\quad \text{si }\Delta=0,\ \text{devolver }\left[-\frac{b}{2a}\right]\\
&\quad \text{devolver }\left[\frac{-b-\sqrt{\Delta}}{2a},\frac{-b+\sqrt{\Delta}}{2a}\right]
\end{aligned}
$$

Los coeficientes son $a,b,c$, la incógnita es $x$ y $\Delta$ determina el número de raíces reales distintas. Primero se comprueba $a$, antes de dividir. Luego se calcula el discriminante y se elige la rama. El procedimiento se usa para ejercicios en los que la API devuelve raíces reales. Una API que resolviera también ecuaciones lineales o devolviera complejos tendría otro contrato.

| $a,b,c$ | Resultado esperado | Rama |
|---|---|---|
| $1,-3,2$ | $1$ y $2$ | Dos raíces |
| $1,2,1$ | $-1$ una sola vez | Raíz doble |
| $1,0,1$ | Lista vacía | Sin raíces reales |
| $0,2,1$ | `ValueError` | Coeficiente inválido |

Diez casos con dos raíces y $a\ne0$ dejan la división por cero sin verificar. Con números de punto flotante, se acuerdan tolerancias al comparar raíces y se consideran coeficientes muy grandes o discriminantes cercanos a cero. Si el orden de salida es indiferente, las pruebas comparan conjuntos o resultados ordenados de la misma forma.

## 4. Detectar observaciones atípicas en una serie temporal

La clase considera movimientos habituales de 80 a 120 € y una observación de 10 000 €. El detector marca observaciones que cumplen un criterio estadístico. Identificar fraude exige evidencia adicional. El orden temporal importa porque una subida gradual puede hacer que un importe reciente se parezca a los valores de su entorno, aunque resulte extremo frente a toda la serie.

### 4.1 Puntuación z global

$$
\mu=\frac1n\sum_{i=1}^n x_i,\qquad
\sigma=\sqrt{\frac1n\sum_{i=1}^n(x_i-\mu)^2},\qquad
z_i=\frac{x_i-\mu}{\sigma},\qquad
\text{marcar }i\text{ si }|z_i|>\tau.
$$

$x_i$ es la observación en posición $i$, $n$ es la longitud, $\mu$ es la media, $\sigma$ es la desviación poblacional y $\tau$ es el umbral. Se calculan ambas estadísticas, se comprueba la dispersión y se compara la distancia estandarizada de cada punto con el umbral. Se usa cuando una referencia global representa razonablemente a la serie.

Para $[10,10,10,10,1000]$, $\mu=208$, $\sigma=396$ y $z_{1000}=2$. El valor queda bajo un umbral de 3. Su influencia en la media y la desviación reduce su puntuación. Este fenómeno se llama **enmascaramiento**. Si se exige marcar el extremo, hay que revisar el criterio del detector o su umbral y derivar de esa decisión el oráculo.

### 4.2 Rango intercuartílico

$$
IQR=Q_3-Q_1,\qquad
L=Q_1-k\,IQR,\qquad U=Q_3+k\,IQR,\qquad
\text{marcar }i\text{ si }x_i<L\text{ o }x_i>U.
$$

$Q_1,Q_3$ son los cuartiles primero y tercero, $k$ es un factor positivo y $L,U$ son las vallas inferior y superior. Se ordenan los datos, se calculan los cuartiles según la convención acordada y se comprueba qué observaciones caen fuera. Los cuartiles suelen ser menos sensibles a los extremos que la media y la desviación. Conviene documentar cómo se calculan con pocos datos y qué hacer si $IQR=0$.

### 4.3 Puntuación z móvil

$$
z_i^{(w)}=\frac{x_i-\mu(W_i)}{\sigma(W_i)},\qquad
\text{marcar }i\text{ si }|z_i^{(w)}|>\tau.
$$

$W_i$ es la ventana de referencia de longitud $w$ que corresponde al índice $i$. Se recorre la serie en orden, se construye cada ventana, se calculan su media y desviación y se aplica el umbral donde exista una referencia válida. El contrato debe definir si el punto se incluye en su ventana, qué ocurre al principio de la serie y qué hacer si falta dispersión. Es útil cuando hay tendencias o cambios de nivel.

### 4.4 Contrato, propiedades y datos sintéticos

La operación conceptual `detect` recibe la serie, el método y parámetros como el umbral y la ventana. Puede devolver índices, puntuaciones y metadatos. Se deben decidir y probar los casos de serie vacía, serie constante, método inexistente, ventana menor que dos y ventana mayor que la serie. Según el diseño, una ventana demasiado grande puede rechazarse o ajustarse. La prueba expresa la decisión tomada.

Para z global y dispersión positiva, sumar una constante a toda la serie desplaza la media en la misma cantidad y conserva cada puntuación. Multiplicar por un factor positivo escala por igual las distancias y la desviación y también conserva las puntuaciones. Estas propiedades se pueden ensayar con entradas variadas y una tolerancia numérica apropiada. La serie constante exige un caso propio porque $\sigma=0$.

Los **datos sintéticos** permiten preparar series con tendencia o variabilidad conocida e insertar observaciones en índices registrados. Fijar una semilla ayuda a repetir el experimento. La ubicación de los valores inyectados y el criterio de detección se documentan por separado. Una suite que pasa para z global deja por comprobar las reglas del IQR y de las ventanas móviles.

## Resumen final

- Diseñar una prueba implica elegir entradas, un oráculo independiente y aserciones que comprueben el requisito.
- Las particiones, fronteras, decisiones, estados, propiedades y mutaciones buscan defectos de formas complementarias.
- La IA ayuda a explorar casos y escribir pruebas. El equipo define las expectativas y revisa la evidencia.
- La ecuación cuadrática muestra cómo un contrato separa cuatro ramas que requieren casos distintos.
- El detector de anomalías muestra por qué los resultados esperados deben calcularse conforme al método, el umbral y los casos especiales.

## MicroTest 1.11
