# Unidad 4: Sistemas de ecuaciones lineales

## 1. Rouché-Frobenius

### ¿Cómo se escribe un sistema $n \times m$ en forma matricial?
Un sistema de $n$ ecuaciones lineales con $m$ incógnitas (orden $n \times m$):

$$\begin{cases}
a_{11}x_1 + a_{12}x_2 + \dots + a_{1m}x_m = C_1 \\
a_{21}x_1 + a_{22}x_2 + \dots + a_{2m}x_m = C_2 \\
\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots \\
a_{n1}x_1 + a_{n2}x_2 + \dots + a_{nm}x_m = C_n
\end{cases}
\quad \Longleftrightarrow \quad
\sum_{j=1}^{m} a_{ij} x_j = C_i \quad (i = 1, 2, \dots, n)$$

se escribe en **forma matricial** como $A X = C$, donde $A \in \mathbb{R}^{n \times m}$ es la **matriz de coeficientes**, $X \in \mathbb{R}^{m \times 1}$ el **vector columna de incógnitas** y $C \in \mathbb{R}^{n \times 1}$ el **vector columna de términos independientes**.

### ¿Qué diferencia hay entre sistemas homogéneos y no homogéneos?
- **Sistema No Homogéneo ($C \neq 0$):** los $C_i$ no son simultáneamente nulos; para admitir solución única, las ecuaciones deben ser linealmente independientes (LI) y cumplirse $r = m$.
- **Sistema Homogéneo ($C = 0$, es decir $A X = 0$):** todos los $C_i$ valen $0$; siempre es compatible ($r = r'$) porque agregar una columna de ceros no altera la independencia lineal de las filas, siempre admite la **solución trivial** y solo tiene **soluciones no triviales** si $r < m$ (en sistemas cuadrados $n \times n$, cuando $r < n \iff \det(A) = 0$).
  - **Solución trivial:** la solución obvia donde **todas las incógnitas valen cero** ($x_1 = x_2 = \dots = x_m = 0$); siempre satisface $A X = 0$.
  - **Solución no trivial:** cualquier solución donde **al menos una incógnita es distinta de cero** ($X \neq 0$).
  - **Determinante ($\det(A)$ o $|A|$):** número escalar único asociado a toda matriz cuadrada $A$. Si $\det(A) \neq 0$, la matriz es invertible y $A X = C$ tiene solución única; si $\det(A) = 0$, es singular (no tiene inversa) y el sistema homogéneo $A X = 0$ admite soluciones no triviales.

### ¿Qué son la matriz ampliada y el rango?
- **Matriz ampliada ($A'$, u orlada):** matriz obtenida al agregar a $A$ la columna $C$: $A' = [A \mid C]$.
- **Rango ($r$, o característica):** máximo número de filas linealmente independientes; $r$ para $A$ y $r'$ para $A'$.

### ¿Qué establece Rouché-Frobenius? ¿Cómo se clasifican los sistemas?
> **Teorema de Rouché-Frobenius:** *"La condición necesaria y suficiente para que un sistema de $n$ ecuaciones y $m$ incógnitas sea **compatible**, es que la matriz $A$ y la matriz orlada $A'$ tengan la misma característica ($r = r'$)."*

Sean $r$ el rango de $A$, $r'$ el rango de $A'$, $m$ el número de incógnitas y $n$ el número de ecuaciones:

- **$r \neq r' \implies$ Sistema Incompatible:** no tiene solución.
- **$r = r' \land r = m \implies$ Compatible Determinado:** tiene **1 única solución**.
- **$r = r' \land r < m \implies$ Compatible Indeterminado:** tiene **$\infty$ soluciones**, siendo $(m - r)$ el **grado de indeterminación** (cantidad de variables libres que deben fijarse para expresar las demás).

*(Nota: si hay exceso de ecuaciones respecto de las incógnitas, indicado simbólicamente como $r > m$, caso no contemplado en el teorema de Rouché-Frobenius, el sistema se denomina **sobredeterminado**).*

---

## 2. Métodos de resolución

### ¿Qué son los métodos directos? ¿Y los iterativos? ¿En qué se diferencian?
- **Métodos Directos** *(Gauss, Gauss-Jordan, Factorización LU, Cramer)*: conducen a la solución exacta (en aritmética exacta) en un **número finito de pasos** que depende solo de $n$; su principal limitación práctica es la acumulación de errores de redondeo cuando $n$ es grande.
- **Métodos Iterativos** *(Gauss-Seidel)*: obtienen una **solución aproximada** iterando desde un vector inicial hasta cumplir una tolerancia prefijada; reducen la propagación de redondeos y son ideales para sistemas grandes y matrices dispersas (con muchos ceros), aunque no siempre convergen.

### ¿Por qué no se utiliza la regla de Cramer en sistemas grandes?
Calculando los determinantes mediante desarrollo por menores, la regla de Cramer requiere:

$$(n - 1) \cdot (n + 1)! \text{ productos}$$

Debido al crecimiento factorial, el número de operaciones se vuelve astronómico incluso para valores moderados de $n$, resultando impráctica para sistemas grandes.

### ¿De dónde proviene el error en los métodos directos?
Sin errores inherentes en los datos de entrada ($a_{ij}$ y $C_i$), el error de los métodos directos proviene **únicamente de los redondeos** durante los cálculos aritméticos en punto flotante (no hay error de truncamiento del método).

---

## 3. Eliminación de Gauss

- **Tipo:** Método **directo**.
- **Cuándo usarlo:** para resolver un **único sistema** lineal cuadrado $n \times n$ de tamaño pequeño o mediano (hasta ~20–25 ecuaciones) con matriz densa y no singular.
- **Error del método:** sin error de truncamiento (en aritmética exacta da la solución exacta); solo **error de redondeo** acumulado en punto flotante, que crece con $O(n^3)$.
- **Significado de los parámetros:** $a_{ij}$ (coeficientes de la matriz), $C_i = a_{i,n+1}$ (términos independientes), $a_{kk}$ (elemento pivote de la etapa $k$), $m_{ji} = a_{ji}/a_{ii}$ (multiplicadores de eliminación), $x_i$ (incógnitas).

### ¿En qué consisten la eliminación hacia adelante y la sustitución hacia atrás?
Dado un sistema cuadrado $n \times n$ de ecuaciones linealmente independientes, la técnica consta de dos fases:

1. **Eliminación hacia adelante:** reducir el sistema original a un **sistema triangular superior equivalente** eliminando sucesivamente las incógnitas debajo de la diagonal principal mediante combinaciones lineales.
2. **Sustitución hacia atrás (inversa):** la última ecuación da directamente $x_n$, que se sustituye en la penúltima para hallar $x_{n-1}$, y así sucesivamente hasta obtener $x_1$.

### ¿Qué son la ecuación pivote y el elemento pivote?
- **Ecuación pivote:** ecuación utilizada en cada etapa como referencia para eliminar una incógnita de todas las ecuaciones siguientes.
- **Elemento pivote:** coeficiente de la incógnita a eliminar dentro de la ecuación pivote (en la etapa $k$, el elemento diagonal $a_{kk}^{(k-1)}$).

### ¿Cómo se deducen las fórmulas de eliminación y de sustitución inversa?

Tomando como referencia un **sistema general $3 \times 3$**:

$$\begin{cases}
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = C_1 \\
a_{21}x_1 + a_{22}x_2 + a_{23}x_3 = C_2 \\
a_{31}x_1 + a_{32}x_2 + a_{33}x_3 = C_3
\end{cases}$$

**1. Eliminación hacia adelante:**
Para eliminar $x_1$ de la segunda ecuación ($a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n = C_2$), se multiplica la primera ecuación por el multiplicador $\frac{a_{21}}{a_{11}}$:

$$a_{21}x_1 + \frac{a_{21}}{a_{11}}a_{12}x_2 + \dots + \frac{a_{21}}{a_{11}}a_{1n}x_n = \frac{a_{21}}{a_{11}}C_1$$

y se resta de la segunda ecuación:

$$\left(a_{22} - \frac{a_{21}}{a_{11}}a_{12}\right)x_2 + \dots + \left(a_{2n} - \frac{a_{21}}{a_{11}}a_{1n}\right)x_n = C_2 - \frac{a_{21}}{a_{11}}C_1$$

Repitiendo esto para todas las filas $i = 2, \dots, n$ (con $C_i = a_{i,n+1}$ y $m = n+1$ columnas en la matriz orlada), se obtiene la fórmula para el primer paso:

$$a'_{ij} = a_{ij} - \frac{a_{ik}}{a_{kk}} a_{kj} \quad \text{para } \begin{cases} k \le j \le m \\ k+1 \le i \le n \end{cases}$$

Aplicando reiteradamente el proceso para cada etapa $k = 1, \dots, n-1$ sobre la matriz orlada, se generaliza como:

$$a_{ij}^{(k)} = a_{ij}^{(k-1)} - \frac{a_{ik}^{(k-1)}}{a_{kk}^{(k-1)}}\, a_{kj}^{(k-1)} \quad \text{para } \begin{cases} k+1 \le j \le m \\ k+1 \le i \le n \end{cases}$$

alcanzando el sistema triangular superior:

$$\begin{cases}
a_{11}x_1 + a_{12}x_2 + \dots + a_{1,n-1}x_{n-1} + a_{1n}x_n = C_1 \\
\phantom{a_{11}x_1 + {}} a'_{22}x_2 + \dots + a'_{2,n-1}x_{n-1} + a'_{2n}x_n = C'_2 \\
\qquad\qquad\qquad\qquad \ddots \\
\phantom{a_{11}x_1 + a_{12}x_2 + \dots + {}} a_{n,n}^{(n-1)} x_n = C_n^{(n-1)}
\end{cases}$$

**2. Sustitución inversa:**
De la última ecuación se despeja $x_n = \frac{a_{nm}}{a_{nn}}$ (con $m = n+1$), y de la $i$-ésima ecuación ($a_{ii}x_i + \sum_{j=i+1}^{n} a_{ij}x_j = a_{im}$) se despeja $x_i$:

$$x_n = \frac{a_{nm}}{a_{nn}}, \qquad x_i = \frac{a_{im} - \displaystyle\sum_{j=i+1}^{n} a_{ij}x_j}{a_{ii}} \quad \text{para } i = n-1, n-2, \dots, 1$$

### ¿Cuáles son los pasos del algoritmo?
**Entrada:** $n$; matriz ampliada $A = (a_{ij})$ con $1 \le i \le n$ y $1 \le j \le n+1$.  
**Salida:** soluciones $x_1, \dots, x_n$ o mensaje de que no existe solución única.

1. **Para** $i = 1, \dots, n-1$ realizar los pasos 2–4 *(eliminación)*:
2. Sea $p$ el menor entero con $i \le p \le n$ tal que $a_{pi} \neq 0$. Si no existe tal $p$, mostrar *"no existe solución única"* y detener.
3. Si $p \neq i$, intercambiar las filas $(E_p) \leftrightarrow (E_i)$.
4. **Para** $j = i+1, \dots, n$ realizar los pasos 5 y 6:
5. Calcular el multiplicador $m_{ji} = a_{ji} / a_{ii}$.
6. Realizar $(E_j - m_{ji} E_i) \to (E_j)$.
7. Si $a_{nn} = 0$, mostrar *"no existe solución única"* y detener.
8. Calcular $x_n = a_{n,n+1} / a_{nn}$ *(comienza sustitución inversa)*.
9. **Para** $i = n-1, \dots, 1$, calcular $x_i = \left[ a_{i,n+1} - \sum_{j=i+1}^{n} a_{ij} x_j \right] / a_{ii}$.
10. Mostrar $(x_1, \dots, x_n)$ y detener.

### ¿Qué ventajas y limitaciones tiene? ¿Cuántas ecuaciones puede resolver?
- **Costo computacional:** $\dfrac{2n^3 + 3n^2 - 5n}{6} + \dfrac{n^2 + n}{2} = \dfrac{n^3}{3} + n^2 - \dfrac{n}{3} \approx \dfrac{n^3}{3}$ multiplicaciones/divisiones y $\dfrac{n^3 - n}{3} + \dfrac{n^2 - n}{2} = \dfrac{n^3}{3} + \dfrac{n^2}{2} - \dfrac{5n}{6} \approx \dfrac{n^3}{3}$ adiciones/sustracciones, es decir, orden **$O(n^3)$**.
- **Cantidad de ecuaciones:** resuelve satisfactoriamente del orden de **20 a 25 ecuaciones**, limitado por la propagación de errores de redondeo.
- **Ventajas:** es el algoritmo directo más básico y requiere menos operaciones que Gauss-Jordan para un único sistema.
- **Limitaciones:** resuelve un único vector de términos independientes a la vez; falla ante un pivote nulo (requiere intercambio de filas) y pierde precisión si el pivote es muy pequeño.

---

## 4. Gauss-Jordan

- **Tipo:** Método **directo**.
- **Cuándo usarlo:** cuando se necesita calcular la **matriz inversa $A^{-1}$** ($[A \mid I] \to [I \mid A^{-1}]$) o resolver **múltiples sistemas con la misma matriz $A$ y distintos vectores independientes** simultáneamente (en sistemas de hasta ~20–25 ecuaciones).
  - **Matriz identidad ($I$):** matriz cuadrada con **$1$ en la diagonal principal** y **$0$ en el resto**; es el neutro del producto matricial ($A \cdot I = I \cdot A = A$).
  - **Matriz inversa ($A^{-1}$):** para una matriz cuadrada $A$ con $\det(A) \neq 0$, es la única matriz tal que $A \cdot A^{-1} = A^{-1} \cdot A = I$ (permite despejar $X = A^{-1}C$).
- **Error del método:** sin error de truncamiento; solo **error de redondeo** en punto flotante (costo $O(n^3)$, con más operaciones que Gauss).
- **Significado de los parámetros:** $a_{ij}$ (elementos de la matriz ampliada $[A \mid C]$), $a_{11}$ o $a_{kk}$ (elemento pivote), $b_{ij}$ (elementos de la matriz transformada en cada paso), $I$ (matriz identidad), $X$ (vector solución).

### ¿En qué se diferencia del método de Gauss?
En Gauss-Jordan, cada incógnita se elimina de **todas las ecuaciones restantes** (tanto las anteriores como las posteriores a la ecuación pivote), llevando la matriz de coeficientes a la identidad. Así, **no requiere sustitución inversa** y las soluciones se leen directamente en la columna de términos independientes.

### ¿Cuáles son los pasos? ¿Cómo se deducen las fórmulas del método?
En la formulación rotativa sobre la matriz ampliada $A$ ($n$ filas y $m = n+1$ columnas):

1. **Normalizar la primera ecuación** dividiéndola por el pivote $a_{11} \neq 0$, y pasarla a la última fila de la nueva matriz:
   $$b_{n;\, j-1} = \frac{a_{1j}}{a_{11}} \quad \text{para } 1 < j \le m,\; a_{11} \neq 0$$
2. **Eliminar la primera incógnita de las ecuaciones restantes** ($1 < i \le n$), multiplicando la ecuación normalizada por $a_{i1}$ y restándola de cada fila $i$, desplazando las filas hacia arriba y eliminando la primera columna:
   $$b_{i-1;\, j-1} = a_{ij} - \frac{a_{1j}\, a_{i1}}{a_{11}} \quad \text{para } 1 < i \le n,\; 1 < j \le m$$
3. **Repetir** el procedimiento $n$ veces hasta que todas las incógnitas queden despejadas en la última columna.

*(Equivalentemente, en notación matricial estándar, en cada paso $k$ se normaliza la fila $k$ por $a_{kk}$ y se anulan todos los $a_{ik}$ para $i \neq k$, transformando $[A \mid C] \to [I \mid X]$).*

### ¿Qué precauciones deben tomarse (pivote nulo o muy pequeño)?
- **Pivote nulo ($a_{11} = 0$):** verificar en cada paso que el pivote sea distinto de cero; si es nulo, hacer un **intercambio de filas** (no altera el orden de las incógnitas en la solución final).
- **Pivote muy pequeño:** si $a_{11}$ es muy pequeño frente al resto de la columna, dividir por él amplifica los errores de redondeo y reduce la precisión.
- **Estrategia de pivoteo parcial:** para maximizar la precisión, conviene colocar como ecuación pivote la fila que tenga el **mayor coeficiente en valor absoluto** en la columna pivote.

### ¿Qué ventajas y limitaciones tiene frente a Gauss?
- **Ventajas:** es la base para calcular la **matriz inversa** ($[A \mid I] \to [I \mid A^{-1}]$) y resuelve **conjuntos múltiples de ecuaciones** (varios vectores independientes a la vez) de forma directa sin sustitución inversa.
- **Limitaciones:** es **menos eficiente** (realiza más operaciones) que la eliminación de Gauss para un único sistema y, al igual que Gauss, solo resuelve satisfactoriamente hasta **20 o 25 ecuaciones** por propagación de redondeos.

---

## 5. Gauss-Seidel

- **Tipo:** Método **iterativo**.
- **Cuándo usarlo:** en **sistemas grandes** (centenares de ecuaciones) o **matrices dispersas** (alto porcentaje de ceros), especialmente cuando la matriz es **diagonalmente dominante** (convergencia asegurada).
- **Error del método:** error por **truncamiento de iteraciones** (se detiene cuando $\|x - XO\| < TOL$, verificable mediante residuos en las ecuaciones originales); presenta muy baja propagación de redondeos porque cada iteración corrige la anterior.
- **Significado de los parámetros:** $a_{ij}$ (coeficientes de $A$, con $a_{ii} \neq 0$), $b_i$ (términos independientes), $x_i$ (aproximación en la iteración actual $k$), $XO_j = x_j^{(k-1)}$ (aproximación de la iteración anterior), $TOL$ o $E$ (tolerancia de parada), $N$ (máximo de iteraciones).

Tomando como referencia un **sistema general $3 \times 3$**:

$$\begin{cases}
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = b_1 \\
a_{21}x_1 + a_{22}x_2 + a_{23}x_3 = b_2 \\
a_{31}x_1 + a_{32}x_2 + a_{33}x_3 = b_3
\end{cases}$$

### ¿Qué es la incógnita dominante? ¿Cómo se despeja cada incógnita?
En cada ecuación, la **incógnita dominante** es la de mayor coeficiente en valor absoluto; conviene reordenar las filas para ubicar estos coeficientes sobre la diagonal principal ($a_{ii}$).

Para el sistema $3 \times 3$, despejando cada incógnita y usando **inmediatamente los valores ya actualizados** en la iteración $k$:

$$\begin{aligned}
x_1^{(k)} &= \frac{b_1 - a_{12}\,x_2^{(k-1)} - a_{13}\,x_3^{(k-1)}}{a_{11}} \\
x_2^{(k)} &= \frac{b_2 - a_{21}\,x_1^{(k)} - a_{23}\,x_3^{(k-1)}}{a_{22}} \\
x_3^{(k)} &= \frac{b_3 - a_{31}\,x_1^{(k)} - a_{32}\,x_2^{(k)}}{a_{33}}
\end{aligned}$$

En forma general para $n$ ecuaciones ($j < i$ usa el valor nuevo $x_j$; $j > i$ usa el valor anterior $XO_j = x_j^{(k-1)}$):

$$x_i = \frac{b_i - \displaystyle\sum_{j=1}^{i-1} a_{ij} x_j - \displaystyle\sum_{j=i+1}^{n} a_{ij} XO_j}{a_{ii}} \quad (a_{ii} \neq 0)$$

### ¿Qué es una matriz diagonalmente dominante? ¿Es condición necesaria o suficiente de convergencia?
> **Definición:** Una matriz cuadrada $A$ es **diagonalmente dominante** si para cada fila $i$:
> $$|a_{ii}| \ge \sum_{j \neq i} |a_{ij}| \quad \forall i$$
> con **desigualdad estricta ($>$)** para por lo menos una fila $i$.

- **¿Es condición necesaria o suficiente?** Que $A$ sea diagonalmente dominante es **condición SUFICIENTE** para asegurar la convergencia de Gauss-Seidel (para cualquier vector inicial), **pero NO es condición NECESARIA** (existen sistemas no diagonalmente dominantes que igualmente convergen).

### ¿Cuáles son los pasos del algoritmo? ¿Qué criterio de detención se utiliza y qué limitaciones tiene? ¿Cómo se acota el error?
**Entrada:** $n$, matriz $A$, vector $b$, aproximación inicial $XO = x^{(0)}$, tolerancia $TOL$ ($E$), máximo de iteraciones $N$.

1. Tomar $k = 1$.
2. Mientras $k \le N$, ejecutar pasos 3–6:
3. Para $i = 1, \dots, n$, actualizar:
   $$x_i = \frac{-\displaystyle\sum_{j=1}^{i-1} a_{ij} x_j - \displaystyle\sum_{j=i+1}^{n} a_{ij} XO_j + b_i}{a_{ii}}$$
4. **Criterio de detención:** si $\|x - XO\| < TOL$, devolver $(x_1, \dots, x_n)$ y detener.
5. Incrementar $k = k + 1$.
6. Actualizar $XO_i = x_i$ para $i = 1, \dots, n$ y volver al paso 2.
7. Si $k > N$, informar *"Número máximo de iteraciones excedido"* y detener.

**Limitación del criterio de detención y acotación del error:** la precisión también depende de la **velocidad de convergencia**; si el método converge lento, dos iteraciones consecutivas pueden diferir en menos que $E$ estando aún lejos de la solución verdadera. Por ello se recomienda usar las **ecuaciones de error** (evaluar los residuos al sustituir la aproximación en las ecuaciones originales) para concluir.

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** adecuado para sistemas con **centenares de ecuaciones** (reduce operaciones y propagación de redondeos) y muy eficiente en memoria y tiempo para **matrices dispersas** (alto porcentaje de ceros).
- **Limitaciones:** **no siempre converge** o puede hacerlo muy lentamente, y requiere que ningún elemento diagonal sea nulo ($a_{ii} \neq 0$, de lo contrario hay que reordenar las ecuaciones).
---

## 6. Factorización LU

- **Tipo:** Método **directo**.
- **Cuándo usarlo:** cuando deben resolverse **múltiples sistemas con la misma matriz $A$ y distintos vectores $b$** (la factorización cuesta $O(n^3)$ una sola vez y cada nuevo $b$ se resuelve en $O(n^2)$), o para calcular $A^{-1}$ y $\det(A)$.
- **Error del método:** sin error de truncamiento; solo **error de redondeo** acumulado en la descomposición $O(n^3)$ y las sustituciones $O(n^2)$ (requiere pivoteo $PA = LU$ si hay pivotes nulos o muy pequeños).
- **Significado de los parámetros:** $A$ (matriz de coeficientes), $L$ (triangular inferior con $1$ en la diagonal y multiplicadores $f_{ij}$ debajo), $U$ (triangular superior resultante de la eliminación), $y$ (vector auxiliar tal que $Ux = y$ y $Ly = b$), $b$ (términos independientes), $x$ (vector incógnita).

Tomando como referencia un **sistema general $3 \times 3$**:

$$\begin{cases}
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = b_1 \\
a_{21}x_1 + a_{22}x_2 + a_{23}x_3 = b_2 \\
a_{31}x_1 + a_{32}x_2 + a_{33}x_3 = b_3
\end{cases}
\quad \Longleftrightarrow \quad
\begin{bmatrix} a_{11} & a_{12} & a_{13} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}
=
\begin{bmatrix} b_1 \\ b_2 \\ b_3 \end{bmatrix}$$

### ¿Para qué sirve? ¿Cuándo conviene frente a Gauss?
Consiste en descomponer la matriz $A$ como el producto de dos matrices triangulares:

$$A = L U$$

donde $L$ es una **matriz triangular inferior con $1$ en la diagonal principal** y $U$ es una **matriz triangular superior**.

- **Cuándo conviene frente a Gauss:** cuando deben resolverse múltiples sistemas con la **misma matriz $A$ pero distintos vectores $b$**, ya que la factorización de $A$ se hace una sola vez en $O(n^3)$ y cada nuevo $b$ se resuelve en apenas $O(n^2)$.

### ¿Cómo se obtienen las matrices $L$ y $U$?
Se obtienen directamente mediante la fase de **eliminación hacia adelante de Gauss** aplicada a $A$: **$U$** es la matriz triangular superior resultante y **$L$** se forma colocando $1$ en la diagonal principal y los **multiplicadores de eliminación** $f_{ij}$ debajo de ella. Para un sistema $3 \times 3$:

$$f_{21} = \frac{a_{21}}{a_{11}}, \qquad f_{31} = \frac{a_{31}}{a_{11}}, \qquad f_{32} = \frac{a'_{32}}{a'_{22}}
\quad \implies \quad
L = \begin{bmatrix} 1 & 0 & 0 \\ f_{21} & 1 & 0 \\ f_{31} & f_{32} & 1 \end{bmatrix}, \quad
U = \begin{bmatrix} a_{11} & a_{12} & a_{13} \\ 0 & a'_{22} & a'_{23} \\ 0 & 0 & a''_{33} \end{bmatrix}$$

### ¿Cuáles son los pasos de la solución (descomposición y sustituciones)?
Para resolver $A x = b \iff L (U x) = b$, se define el vector intermedio $y = U x$ y se ejecutan dos etapas:

1. **Paso de descomposición LU:** factorizar $A = L U$ (costo $O(n^3)$).
2. **Paso de sustitución:** primero **sustitución hacia adelante** resolviendo $L y = b$ para obtener $y$ (costo $O(n^2)$), y luego **sustitución inversa** resolviendo $U x = y$ para despejar $x$ (costo $O(n^2)$).

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** reutiliza la factorización $A = LU$ para múltiples vectores $b$ en $O(n^2)$ cada uno, y permite calcular $A^{-1}$ y $\det(A) = \prod u_{ii}$.
- **Limitaciones:** requiere pivoteo ($P A = L U$) si aparecen pivotes nulos o muy pequeños; no ahorra operaciones frente a Gauss para un único sistema $A x = b$; sujeto a propagación de redondeos en sistemas grandes.

---

## 7. Autovalores y autovectores

### ¿Qué son autovalores y autovectores? ¿Cómo se plantea $(A - \lambda I)X = 0$?
Dado el sistema lineal homogéneo con parámetro $\lambda$:

$$\begin{cases}
(a_{11} - \lambda)x_1 + a_{12}x_2 + \dots + a_{1n}x_n = 0 \\
a_{21}x_1 + (a_{22} - \lambda)x_2 + \dots + a_{2n}x_n = 0 \\
\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots \\
a_{n1}x_1 + a_{n2}x_2 + \dots + (a_{nn} - \lambda)x_n = 0
\end{cases}
\quad \Longleftrightarrow \quad
(A - \lambda I) X = 0 \quad \Longleftrightarrow \quad A X = \lambda X$$

- **Autovalores:** valores del escalar $\lambda$ para los cuales $(A - \lambda I) X = 0$ admite **soluciones no triviales** ($X \neq 0$).
- **Autovectores:** vectores columna no nulos $X$ que satisfacen $(A - \lambda I) X = 0$ para un autovalor $\lambda$ dado.

### ¿Qué es el polinomio característico?
Para que $(A - \lambda I) X = 0$ tenga soluciones no triviales, el rango $r$ de $(A - \lambda I)$ debe ser menor que $n$, es decir, su determinante debe ser nulo:

$$D = |A - \lambda I| = 0$$

Su desarrollo algebraico produce un polinomio de grado $n$ llamado **polinomio característico**:

$$\lambda^n + p_1 \lambda^{n-1} + \dots + p_{n-1}\lambda + p_n = 0$$

Sus $n$ raíces son los autovalores $\lambda_i$. Sustituyendo cada $\lambda_i$ en $(A - \lambda_i I)X = 0$ se obtienen las relaciones entre las componentes del autovector según el rango $r$ (si $r = n - 1$, se fija una componente libre; si $r = n - 2$, se fijan dos, etc.). *(Como calcular un determinante $n \times n$ por menores requiere del orden de $n!$ operaciones, para $n > 3$ se usan métodos numéricos como Faddeev-Leverrier o el método de las potencias).*

---

## 8. Método de Faddeev-Leverrier

- **Tipo:** Método **directo**.
- **Cuándo usarlo:** cuando se necesita obtener el **polinomio característico completo** (para hallar todos los autovalores) y la **matriz inversa $A^{-1}$** de una matriz cuadrada pequeña (simétrica o no) sin desarrollar determinantes por menores.
- **Error del método:** sin error de truncamiento en los coeficientes (solo **error de redondeo** en las $n-1$ multiplicaciones matriciales, costo $O(n^4)$); la búsqueda posterior de raíces del polinomio característico es muy sensible a pequeños redondeos en $b_k$.
- **Significado de los parámetros:** $A$ (matriz cuadrada $n \times n$), $I$ (matriz identidad), $B_k$ (sucesión de matrices auxiliares), $b_k = \frac{1}{k}\operatorname{tr}(B_k)$ (coeficientes del polinomio característico), $\operatorname{tr}(B_k)$ (traza: suma de la diagonal principal).

### ¿Para qué sirve? ¿Qué es la traza de una matriz?
- **Utilidad:** genera los coeficientes $p_i$ del **polinomio característico** de cualquier matriz cuadrada $A$ (simétrica o no) y obtiene automáticamente la **matriz inversa $A^{-1}$** al finalizar.
- **Traza de una matriz ($\operatorname{tr} A$):** suma de los elementos de la diagonal principal: $\operatorname{tr} A = a_{11} + a_{22} + \dots + a_{nn}$.

### ¿Cómo se generan las matrices $B_k$ y los coeficientes $b_k$?
Se genera una sucesión de matrices $B_1, B_2, \dots, B_n$ y de escalares $b_1, b_2, \dots, b_n$ mediante:

$$\begin{aligned}
B_1 &= A & b_1 &= \operatorname{tr} B_1 \\
B_2 &= A(B_1 - b_1 I) & b_2 &= \frac{1}{2} \operatorname{tr} B_2 \\
&\;\;\vdots & &\;\;\vdots \\
B_k &= A(B_{k-1} - b_{k-1} I) & b_k &= \frac{1}{k} \operatorname{tr} B_k \qquad (k = 2, \dots, n)
\end{aligned}$$

*(Control de cálculo: al finalizar la iteración $n$ se obtiene una matriz escalar $B_n = b_n I$).*

### ¿Cómo se obtienen el polinomio característico y la matriz inversa?
- **Polinomio de Faddeev-Leverrier** (el factor $(-1)^n$ ajusta los signos para coincidir con $|A - \lambda I| = 0$):
  $$(-1)^n \left( \lambda^n - b_1 \lambda^{n-1} - b_2 \lambda^{n-2} - \dots - b_{n-1}\lambda - b_n \right) = 0$$
- **Matriz inversa:** si $b_n \neq 0$, se obtiene directamente del penúltimo paso:
  $$A^{-1} = \frac{1}{b_n} (B_{n-1} - b_{n-1} I)$$

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** aplicable a cualquier matriz cuadrada (simétrica o no); evita el desarrollo simbólico de determinantes $n \times n$; entrega $A^{-1}$ como subproducto directo; fácil de programar.
- **Limitaciones:** requiere $n-1$ multiplicaciones de matrices $n \times n$ (alto costo computacional, $O(n^4)$, para $n$ grande); solo da los coeficientes del polinomio característico, por lo que luego requiere buscar raíces (etapa sensible a redondeos); si $b_n = 0$, la matriz es singular y no existe $A^{-1}$.

---

## 9. Método de las potencias

- **Tipo:** Método **iterativo**.
- **Cuándo usarlo:** en **matrices grandes y dispersas** cuando solo interesa el **autovalor de mayor magnitud** (o el de **menor magnitud** usando $A^{-1}$) junto con su autovector asociado, sin calcular el polinomio característico completo.
- **Error del método:** error por **truncamiento de iteraciones** (controlado deteniendo cuando dos aproximaciones sucesivas difieren en menos que la tolerancia $E$; la convergencia es más lenta cuanto más cercano a $1$ sea $|\lambda_2 / \lambda_1|$).
- **Significado de los parámetros:** $A$ (matriz cuadrada $n \times n$, o $A^{-1}$ para hallar $\lambda_{\min}$), $X_0$ (vector inicial arbitrario no nulo), $X_k$ (vector normalizado en la iteración $k$), $\bar{\lambda}$ (aproximación al autovalor dominante), $E$ (tolerancia de parada).

Obtiene el **autovalor de mayor magnitud** o el **de menor magnitud**, junto con sus autovectores asociados **simultáneamente**.

### ¿Qué autovalores permite obtener? ¿Cómo se determina el más pequeño?
- **Autovalor máximo ($\bar{\lambda}$):** se trabaja directamente con $A X = \bar{\lambda} X$.
- **Autovalor mínimo ($\lambda_{\min}$):** se premultiplica $A X = \lambda X$ por $A^{-1}$:
  $$A^{-1} A X = A^{-1} \lambda X \implies X = \lambda A^{-1} X \implies A^{-1} X = \frac{1}{\lambda} X$$
  Aplicando el método sobre $A^{-1}$, la sucesión converge al mayor autovalor de $A^{-1}$, que es $\frac{1}{\lambda_{\min}}$, obteniendo $\lambda_{\min}$ y su autovector asociado.

### ¿Cuáles son los pasos del método?
1. Asignar un vector inicial arbitrario $X_0$ (por ejemplo, $x_i = 1$ para $i = 1, \dots, n$, o $x_i = 1, 2, \dots, n$).
2. Sustituir en el primer miembro de $A X = \bar{\lambda} X$ para obtener $A X_0 = \bar{\lambda} X_1$.
3. **Normalizar** el vector resultante dividiendo todas sus componentes por la primera (para reducirla a $1$). El divisor es la aproximación de $\bar{\lambda}$ y el vector normalizado es $X_1$.
4. Usar el vector normalizado como nueva aproximación en $A X_1$ y repetir los pasos 2 y 3, generando la sucesión $A X_0,\; A^2 X_0,\; \dots,\; A^k X_0$ *(potencias de $A$)*.
5. Detener cuando dos aproximaciones sucesivas satisfagan la tolerancia $E$ prefijada.

### ¿Cuándo la convergencia es lenta?
Ocurre cuando el autovalor máximo y el inmediatamente menor en magnitud tienen **valores similares** ($|\lambda_1| \approx |\lambda_2|$), o análogamente entre el mínimo y el inmediatamente mayor.

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** calcula simultáneamente el autovalor extremo y su autovector; muy simple y eficiente para matrices grandes y dispersas cuando solo interesa el autovalor dominante (o el mínimo) sin calcular todo el espectro ni el polinomio característico.
- **Limitaciones:** solo encuentra un autovalor a la vez (máximo o mínimo); converge lentamente si los autovalores extremos están próximos en módulo a los siguientes; requiere disponer de $A^{-1}$ para hallar el autovalor mínimo.
