# Unidad 2: Aproximación y Error

## Aritmética de la computadora

### ¿En qué se diferencia de la aritmética del Álgebra y el Cálculo?
El Álgebra y el Cálculo trabajan con números reales o complejos como **fracciones decimales infinitas**, mientras que la computadora representa todo número con una **cantidad finita y fija de cifras**, introduciendo diferencias inevitables entre los resultados reales y los calculados.

### ¿Qué es una fracción terminal finita?
Es la aproximación de un número real o complejo mediante una **cantidad finita de cifras decimales** para poder representarlo y operarlo en la computadora.

### ¿De qué depende la eficiencia del cálculo?
Depende de tres factores: 
1) la **facilidad de implementación** del algoritmo, 
2) las **limitaciones del hardware** de cálculo y 
3) el uso de un **subconjunto finito de los reales** (únicamente racionales) para representar a todos los reales.

---

## 1. Números exactos y aproximados

### ¿Qué es un número exacto? ¿Y uno aproximado?
Las magnitudes se clasifican en **constantes** (absolutas y relativas) y **variables**:
- **Número exacto (entero o decimal):** no sufre modificación por causas operativas al usarse en un modelo (ej. el $2$ en $L = 2\pi R$).
- **Número aproximado:** surge cuando no puede representarse de forma exacta (ej. $1/3$, $\sqrt{157}$, $e$, $\pi$ o mediciones físicas como $R$ en $L = 2\pi R$). En expresiones con varios elementos, el mejor resultado se logra con aproximaciones **homogéneas**.

### ¿Qué causas operativas los producen?
Se producen cuando el **hardware no soporta el número completo** (cifras infinitas o más de 64 bits) o por la imprecisión propia de las **mediciones físicas**.

### ¿Qué rango tienen los enteros cortos y largos?
- **Enteros cortos (2 bytes / 16 bits):** $(-2^{15},\, 2^{15} - 1)$.
- **Enteros largos (4 bytes / 32 bits):** $(-2^{31},\, 2^{31} - 1)$.
- *(Reales: simple precisión de 4 bytes / 32 bits y doble precisión de 8 bytes / 64 bits).*

---

## 2. Clasificación de los errores

### ¿Cómo se define el error? ¿Cuáles son sus causas? Tipos de error
El **error** es la diferencia entre el valor verdadero de una magnitud ($X_v$) y un valor aproximado ($X_c$):

$$E = X_v - X_c$$

Se clasifica según su **causa** y **etapa**:
1. **Por aproximación matemática forzada a la realidad física (inicio, una sola vez):** **abstracción** e **inherencia**.
2. **Por imposibilidad de cálculo exacto (durante el procesamiento):** **truncamiento** y **redondeo**.

### Abstracción

#### ¿Qué diferencia mide? ¿Cuándo se introduce?
Mide la diferencia entre el **fenómeno real** y su **modelo matemático simplificado**. Se introduce al **inicio**, una sola vez, al plantear el modelo.

### Inherencia

#### ¿Qué errores son?
Son los errores presentes en los **datos de entrada** respecto de sus valores reales, introducidos al **inicio** del problema.

#### ¿Por qué son inevitables?
Porque provienen de mediciones físicas, constantes aproximadas o datos externos cuyo valor exacto es desconocido.

#### ¿Qué es la cota de error?
Es el límite máximo conocido dentro del cual se acota el error inherente cuando su valor exacto es desconocido.

### Truncamiento y error del método

#### ¿Cuándo se produce?
Durante el **procesamiento**, al aproximar ecuaciones o cortar un proceso infinito en un número finito de pasos.

#### ¿Cómo se disminuye?
Aumentando el número de iteraciones o reduciendo el tamaño del incremento $h$.

#### ¿Cómo se expresa en función del incremento $h$?
$$E \approx O(h^n)$$

#### ¿Qué es el residuo de una serie?
Es el **error del método** dado por la suma de todos los términos despreciados al truncar una serie infinita en orden $n$. Tomando como ejemplo $e^x$:

- **Método Exacto** *(serie infinita)*:
  $$e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots + \frac{x^n}{n!} + \dots = \sum_{i=0}^{\infty} \frac{x^i}{i!}$$
- **Método Numérico** *(serie truncada hasta orden $n$)*:
  $$e^x \approx 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots + \frac{x^n}{n!} = \sum_{i=0}^{n} \frac{x^i}{i!}$$
- **Residuo (Error del Método):**
  $$R_e(x) = \sum_{i=n+1}^{\infty} \frac{x^i}{i!} = \frac{x^{n+1}}{(n+1)!}\, e^{\xi} \qquad (\xi \text{ entre } 0 \text{ y } x)$$

### Redondeo

#### ¿De dónde proviene? ¿Cómo puede minimizarse? ¿Cuándo puede ser catastrófico?
- **De dónde proviene:** de limitar los números a cierta cantidad de cifras significativas en las operaciones aritméticas elementales.
- **Cómo minimizarse:** usando más dígitos decimales (mayor precisión).
- **Cuándo es catastrófico:** frente a un problema difícil (mal condicionado) o un mal algoritmo que amplifica el error.

---

## 3. Aritmética de punto flotante

### Números de máquina

#### ¿Qué es la representación de punto flotante normalizada?
Como la computadora tiene memoria finita y el sistema binario encubre las dificultades numéricas, se estudia el modelo en **punto flotante decimal normalizado**:
- **Punto flotante ($\mathrm{fl}(y)$):** representación con **mantisa finita ($k$ dígitos)** y **exponente ($10^n$)** acotado; al convertir un real $y$, limita la mantisa a $k$ cifras (generando error de redondeo).
- **Normalización:** regla previa que corre el punto decimal ajustando $n$ para obtener una forma estándar única sin parte entera ($0.$) y con el primer dígito significativo ($1 \le d_1 \le 9$, salvo el $0$, ej. $0{,}3 \times 10^{-4}$); no recorta cifras por sí sola, solo evita ceros a la izquierda para aprovechar los $k$ dígitos.

#### ¿Qué forma tienen los números de máquina de $k$ dígitos?
$$\pm\, 0.d_1 d_2 \dots d_k \times 10^n$$
con $1 \le d_1 \le 9$, $0 \le d_i \le 9$ ($i = 2, \dots, k$), y $M_1 \le n \le M_2$.

#### ¿De qué dependen $k$, $M_1$ y $M_2$?
Dependen exclusivamente de la **máquina** (arquitectura y precisión del hardware).

### Truncar y redondear: $\mathrm{fl}(y)$

#### ¿En qué consiste cada método? ¿En qué se diferencian?
Para convertir $y = 0.d_1 d_2 \dots d_k d_{k+1} d_{k+2} \dots \times 10^n$ a $\mathrm{fl}(y)$ de $k$ dígitos:
- **Truncamiento:** descarta directamente los dígitos desde $d_{k+1}$ en adelante: $\mathrm{fl}(y) = 0.d_1 d_2 \dots d_k \times 10^n$.
- **Redondeo:** suma $5 \times 10^{n-(k+1)}$ a $y$ y luego trunca (si $d_{k+1} \ge 5$ suma $1$ a $d_k$; si $d_{k+1} < 5$ trunca directamente). Se diferencian en que el redondeo aproxima al número de máquina más cercano y reduce el error máximo a la mitad.

**Ejemplo:** $\pi = 3{,}14159265\dots = 0{,}314159265\dots \times 10^1$ con $k = 5$ dígitos:
- **Truncamiento:** $\mathrm{fl}(\pi) = 0{,}31415 \times 10^1 = 3{,}1415$.
- **Redondeo:** como $d_6 = 9 \ge 5$, $\mathrm{fl}(\pi) = (0{,}31415 + 0{,}00001) \times 10^1 = 0{,}31416 \times 10^1 = 3{,}1416$.

### Cotas del error relativo

#### ¿Cómo se deducen las cotas por truncamiento y por redondeo?
Dado $y = 0.d_1 d_2 \dots d_k d_{k+1} \dots \times 10^n$ en punto flotante $\mathrm{fl}(y)$ de $k$ dígitos:
- **Por truncamiento:**
  $$\left|\frac{y - \mathrm{fl}(y)}{y}\right| = \frac{0.d_1 d_2 \dots d_k d_{k+1} \dots \times 10^n - 0.d_1 d_2 \dots d_k \times 10^n}{0.d_1 d_2 \dots \times 10^n} = \frac{0.d_{k+1} d_{k+2} \dots}{0.d_1 d_2 \dots} \times 10^{-k}$$
  Como $d_1 \neq 0$, el denominador mínimo es $0{,}1$ y el numerador es menor que $1$:
  $$\left|\frac{y - \mathrm{fl}(y)}{y}\right| \le \frac{1}{0{,}1} \times 10^{-k} = 10^{-k+1}$$
- **Por redondeo:** el numerador queda acotado por $0{,}5$:
  $$\left|\frac{y - \mathrm{fl}(y)}{y}\right| \le 0{,}5 \times 10^{-k+1}$$

#### ¿Por qué son independientes del número representado?
Porque la distribución exponencial normalizada asigna la misma cantidad de números de máquina en cada intervalo $[10^n; 10^{n+1}]$, por lo que la cota depende únicamente de $k$.

### Aritmética de máquina

#### ¿Cómo se definen las operaciones $+, -, \times, /$ con $\mathrm{fl}$?
En aritmética de $k$ cifras, operar sobre $\mathrm{fl}(x)$ y $\mathrm{fl}(y)$ equivale a operar exactamente y luego convertir el resultado a punto flotante:
$$x + y = \mathrm{fl}\big(\mathrm{fl}(x) + \mathrm{fl}(y)\big), \qquad x - y = \mathrm{fl}\big(\mathrm{fl}(x) - \mathrm{fl}(y)\big)$$
$$x \times y = \mathrm{fl}\big(\mathrm{fl}(x) \times \mathrm{fl}(y)\big), \qquad x / y = \mathrm{fl}\big(\mathrm{fl}(x) / \mathrm{fl}(y)\big)$$

#### El Épsilon de la computadora ($E$)
Es la magnitud del intervalo entre el $1$ y el menor número mayor que $1$, distinguible de $1$, representable en memoria. Ningún número entre $1$ y $1 + E$ puede representarse. Dado $1 + \alpha$: si $0 < \alpha < E/2$ se redondea a **$1$**; si $E > \alpha > E/2$ se redondea a **$1 + E$** *(en la filmina figura escrito $1 > \alpha > E/2$, pero el intervalo correcto del hueco es hasta $E$)*.

---

## 4. Medidas del error

### Error absoluto · relativo · porcentual
Si $p^*$ es una aproximación al valor verdadero $p$:
- **Error absoluto ($E_a$):** $E_a = |p - p^*|$
- **Error relativo ($E_r$):** $E_r = \dfrac{|p - p^*|}{|p|}$ *(con $p \neq 0$)*
- **Error porcentual ($E_p$):** $E_p = E_r \times 100\% = \dfrac{|p - p^*|}{|p|} \times 100\%$

### ¿Cuál es la desventaja del error absoluto?
Depende de la escala del número ($0{,}1$ es despreciable frente a $10\,000$, pero enorme frente a $0{,}3$).

### ¿Por qué el error relativo es más significativo?
Porque normaliza el error respecto al valor verdadero y permite comparar la precisión entre cantidades de distinta magnitud.

---

## 5. Cancelación y problemas mal planteados

### Cancelación de cifras significativas

#### ¿Cuándo ocurre? ¿Cuántas cifras significativas se pierden?
Ocurre al restar dos números casi iguales $x > y$ que coinciden en sus primeros $p$ dígitos en representación de $k$ cifras: $\mathrm{fl}(\mathrm{fl}(x) - \mathrm{fl}(y))$ conserva **a lo sumo $k - p$ cifras significativas** (las últimas $p$ se pierden).

#### ¿Qué le pasa al error al dividir por un número pequeño o multiplicar por uno grande?
Dividir un número aproximado $z + \delta$ por $\varepsilon = 10^{-n}$ ($n > 0$) o multiplicarlo por un número muy grande amplifica el error absoluto a $|\delta| \times 10^n$.

### Problemas mal planteados

#### ¿Cómo se evita la cancelación en la fórmula cuadrática?
Cuando $b^2 \ge 4ac$ y $\sqrt{b^2 - 4ac} \approx |b|$, se usa doble precisión o se racionaliza el numerador:
$$x_{1,2} = \frac{-2c}{-b \mp \sqrt{b^2 - 4ac}}$$

#### ¿Por qué conviene sumar de menor a mayor?
Porque sumar primero los términos más pequeños hacia los más grandes pierde menos cifras significativas.

---

## 6. Errores en métodos iterativos

### ¿Cómo se estima el error?
Como no se conoce el valor verdadero, se estima comparando la aproximación actual con la anterior obtenida en la iteración previa.

### ¿Qué es el error relativo porcentual aproximado?
$$E_{rp} = \frac{\text{aproximación actual} - \text{aproximación anterior}}{\text{aproximación actual}} \times 100\%$$

### ¿Cuál es el criterio de parada?
Se itera hasta cumplir $|E_{rp}| < E_s$. Con el **criterio de Scarborough (1966)**, tomando $E_s = \left(0{,}5 \times 10^{2-n}\right)\%$, se garantiza que el resultado es correcto en **al menos $n$ cifras significativas** *(ej. en $e^{0{,}5}$ para $n = 3$, $E_s = 0{,}05\%$)*.

---

## 7. Propagación y estabilidad

### Propagación de errores

#### ¿Qué es el error total?
Es la suma de todas las fuentes de error presentes en el cálculo (inherencia, truncamiento y redondeo).

#### ¿Cuándo el crecimiento es lineal? ¿Y exponencial? ¿Qué ocurre si $K > 1$? ¿Y si $0 < K < 1$?
Tras $n$ operaciones sucesivas a partir de un error inicial $E_0$ (con $K$ constante independiente de $n$):
- **Crecimiento lineal ($|\varepsilon(n)| \approx K n E_0$):** inevitable y aceptable cuando $K$ y $E_0$ son pequeños; corresponde a un algoritmo **estable**.
- **Crecimiento exponencial ($|\varepsilon(n)| \approx K^n E_0$):**
  - Si **$K > 1$**, el error crece sin cota cuando $n \to \infty$ (incluso para $n$ pequeños y cualquier $E_0$), haciendo al algoritmo **inestable**.
  - Si **$0 < K < 1$**, el error tiende a $0$ cuando $n \to \infty$.

![Gráficos de crecimiento de errores en algoritmos (pág. 10)](../imagenes/propagacion_pag10-10.png)

- *Eje horizontal ($n$): cantidad de pasos; eje vertical ($E_n$): error acumulado; punto $E_0$: error inicial compartido.*

> **Para el oral:** El gráfico muestra cómo evoluciona un mismo error inicial $E_0$ en $n$ pasos. La serie de puntos de abajo ($C\,n\,E_0$) forma una recta: crecimiento lineal controlado, algoritmo **estable**. La serie de arriba ($C^n\,E_0$ con $C > 1$) parece chica al comienzo pero se dispara exponencialmente sin cota, volviendo al método **inestable** sin importar cuán chico sea $E_0$. (Solo si $0 < K < 1$ el crecimiento exponencial tiende a $0$).

### Estabilidad y condición

#### ¿Cuándo un método o algoritmo es estable?
Cuando, a pesar de la propagación de errores, éstos se mantienen acotados dentro de límites prefijados hasta completar el cálculo.

#### ¿Qué es la condición de un problema?
Es una propiedad del problema matemático que mide su **sensibilidad** frente a cambios en los datos de entrada (mal condicionado si pequeñas variaciones en los datos provocan grandes cambios en el resultado).

#### ¿Cuándo un cálculo es numéricamente inestable?
Cuando la inexactitud de los datos de entrada se amplifica considerablemente por culpa del método utilizado. Usando Taylor de primer orden $f(x) = f(\tilde{x}) + f'(\tilde{x})(x - \tilde{x})$, se compara el error relativo de $f(x)$ con el de $x$:

$$\frac{f(x) - f(\tilde{x})}{f(x)} \approx \frac{f'(\tilde{x})(x - \tilde{x})}{f(\tilde{x})} \qquad \text{vs.} \qquad \text{error relativo de } x = \frac{x - \tilde{x}}{\tilde{x}}$$

---

## 8. Fórmulas diferenciales

### Función de una variable

#### ¿Cómo se estima el error propagado en $y = f(x)$?
Para una función diferenciable $y = f(x)$:

$$k = f'(x)\,h + e\,h \implies \Delta f(\tilde{x}) \approx |f'(\tilde{x})|\,\Delta\tilde{x}$$

*(Se usa $\approx$ porque $k$ no coincide exactamente con el diferencial $dy$ y se evalúa en el valor medido $\tilde{x}$ porque $x$ es desconocido).*

![Representación gráfica de la propagación del error de primer orden (pág. 15)](../imagenes/formulas_dif_pag15-15.png)

- **Elementos del gráfico:** $\tilde{x}$ (medido), $x$ (verdadero) y $\Delta\tilde{x}$ (error de entrada $h$); curva negra $f(x)$ (la diferencia vertical entre $f(\tilde{x})$ y $f(x)$ es el **error verdadero** $k$); recta gris tangente en $\tilde{x}$ (su caída vertical $|f'(\tilde{x})|\,\Delta\tilde{x}$ es el **error estimado**); la brecha entre curva y tangente en $x$ representa $e\,h$.

> **Para el oral:** En lugar de medir la variación real sobre la curva $f(x)$, trazamos la recta tangente en $\tilde{x}$ (pendiente $f'(\tilde{x})$) y proyectamos $\Delta\tilde{x}$ sobre ella para obtener el **error estimado** $|f'(\tilde{x})|\,\Delta\tilde{x}$. La pequeña diferencia entre la curva y la tangente corresponde al término despreciable $e\,h$; cuanto más chico sea $\Delta\tilde{x}$, más se acercan ambos errores.

*(Ejemplo: para $f(x) = x^3$ con $\tilde{x} = 2{,}5$ y $\Delta\tilde{x} = 0{,}01$, $\Delta f(2{,}5) \approx 3(2{,}5)^2(0{,}01) = 0{,}1875 \implies f(2{,}5) = 15{,}625 \pm 0{,}1875$).*

#### ¿Qué representan $x$, $h$, $k$ y $e$?
- **$x$:** valor verdadero de la entrada.
- **$h$:** error inherente absoluto de $x$ *(sin redondeo del algoritmo)*.
- **$k$:** error absoluto resultante en $y$.
- **$e$:** infinitésimo que tiende a $0$ cuando $h \to 0$.

#### ¿Por qué se desprecia el término $e\,h$?
Porque al ser el producto de dos cantidades pequeñas ($e \to 0$ cuando $h \to 0$), es un infinitésimo de orden superior despreciable frente a $h$ y $k$.

### Función de varias variables

#### ¿Cuál es la fórmula fundamental del cálculo de errores?
Para $y = f(x_1, x_2, \dots, x_n)$ con errores absolutos $h_1, h_2, \dots, h_n$:

$$k \approx \sum_{i=1}^{n} f_{x_i}(x_1, x_2, \dots, x_n)\,h_i \implies \Delta f(\tilde{x}_1, \dots, \tilde{x}_n) \approx \sum_{i=1}^{n} \left|\frac{\partial f}{\partial x_i}\right|\Delta\tilde{x}_i$$

#### ¿Por qué se aplica la desigualdad triangular?
Porque en la práctica no se conoce el signo de cada término (si los errores se suman o se compensan), y la desigualdad triangular permite acotar el peor caso.

### Problema inverso

#### ¿Con qué aproximación deben tomarse los datos para acotar el error del resultado?
Se determina despejando las cotas $|h_i|$ desde la **Fórmula Fundamental** para garantizar que el error de $y$ no supere la cota prefijada (habitualmente imponiendo igual aporte absoluto por término o igual cota de error).

### Error estimado en operaciones

#### Adición · Sustracción · Multiplicación · División: ¿Cómo se propaga el error en cada una?
Con números inexactos $\tilde{u}$ y $\tilde{v}$:
- **Adición / Sustracción:** $\Delta(\tilde{u} \pm \tilde{v}) = \Delta\tilde{u} + \Delta\tilde{v}$
- **Multiplicación:** $\Delta(\tilde{u} \cdot \tilde{v}) = |\tilde{u}|\Delta\tilde{v} + |\tilde{v}|\Delta\tilde{u}$
- **División:** $\Delta\left(\dfrac{\tilde{u}}{\tilde{v}}\right) = \dfrac{|\tilde{u}|\Delta\tilde{v} + |\tilde{v}|\Delta\tilde{u}}{|\tilde{v}|^2}$

---

## 9. Exactitud y precisión

### ¿En qué se diferencian?
- **Precisión:** indica el número de cifras significativas usadas y **qué tan cercanas están las aproximaciones entre sí** (dispersión).
- **Exactitud:** indica **qué tan cerca está una aproximación del valor verdadero** (la inexactitud mide el alejamiento respecto del valor real).

### ¿Qué combinaciones pueden darse? (exactos / inexactos, precisos / imprecisos)
Según la analogía del tiro al blanco: inexacto e impreciso; exacto en promedio pero impreciso; inexacto pero preciso; o exacto y preciso (centrado en el valor real y con poca dispersión).
