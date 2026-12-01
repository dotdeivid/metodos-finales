# Unidad 5: Interpolación Numérica

## 1. Interpolación numérica

### ¿Qué es interpolar? ¿Cuándo se interpola?
Dados $n+1$ valores $y_0; y_1; \dots; y_n$ de $f(x)$ para abscisas distintas $x_0; x_1; \dots; x_n$, **interpolar** es estimar $y$ para un $x \in [x_0; x_n]$ que **no figura en la tabla**. *(Fuera de $[x_0; x_n]$ es extrapolación).*

### ¿Por qué existe uno y solo un polinomio de grado a lo sumo $n$ que pasa por $n + 1$ puntos?
> **Teorema fundamental:** Dados $n+1$ puntos $A_0(x_0, y_0), A_1(x_1, y_1), \dots, A_n(x_n, y_n)$ con **abscisas distintas**, existe un **único polinomio** $P_n(x)$ de grado **a lo sumo $n$** que pasa por todos esos puntos.

- **Casos particulares:** por $2$ puntos pasa una única **recta** (grado $1$), por $3$ puntos una única **parábola** (grado $2$) y por $4$ puntos una única **parábola cúbica** (grado $3$).
- **Por qué es único:** $P_n(x) = c_0 + c_1 x + \dots + c_n x^n$ tiene $n+1$ coeficientes; al imponer $P_n(x_i) = y_i$ ($i = 0, \dots, n$), se obtiene un sistema lineal con matriz de Vandermonde no singular (por ser todos los $x_i$ distintos), lo que garantiza solución única.
- **Interpretación gráfica (Figura 7.1):** $P_n(x)$ pasa exactamente por $A_0, A_1, \dots, A_n$ sobre $[x_0; x_n]$, asignando a cualquier $x \in [x_0; x_n]$ el valor aproximado $y \approx P_n(x)$.

### ¿Qué diferencia hay entre tablas con valores equidistantes y no equidistantes?
| Característica | Tablas con valores equidistantes | Tablas con valores no equidistantes |
| :--- | :--- | :--- |
| **Espaciamiento** | Paso constante: $x_1 - x_0 = x_2 - x_1 = \dots = x_n - x_{n-1} = h$. | Incremento variable entre abscisas consecutivas ($x_{k+1} - x_k \neq \text{cte}$). |
| **Origen típico** | Tablas matemáticas o mediciones regulares. | Tablas experimentales o por interpolación inversa. |
| **Métodos aplicables** | **Newton-Gregory** (ascendente y descendente), **Gauss**, **Lagrange** con coeficientes lagrangianos. | **Fórmula de Lagrange** e **Interpolación Parabólica Progresiva**. |

---

## 2. Diferencias avanzadas

### ¿Cómo se construye la tabla de diferencias avanzadas?
En tablas con valores **equidistantes** de paso $h$, cada columna de **diferencias avanzadas** se construye restando valores consecutivos de la columna anterior:

- **Diferencias primeras:** $\Delta y_k = y_{k+1} - y_k$
- **Diferencias segundas:** $\Delta^2 y_k = \Delta y_{k+1} - \Delta y_k$
- **Diferencias de orden $r$:** $\Delta^r y_k = \Delta^{r-1} y_{k+1} - \Delta^{r-1} y_k$

### Tabla de diferencias avanzadas (ejemplo $y = x^2$ para $x = 0, 1, 2, 3, 4$)

| $x$ | $y$ | $\Delta y$ | $\Delta^2 y$ | $\Delta^3 y$ |
| :---: | :---: | :---: | :---: | :---: |
| $0$ | $0$ | | | |
| | | $\Delta y_0 = 1 - 0 = 1$ | | |
| $1$ | $1$ | | $\Delta^2 y_0 = 3 - 1 = 2$ | |
| | | $\Delta y_1 = 4 - 1 = 3$ | | $\Delta^3 y_0 = 2 - 2 = 0$ |
| $2$ | $4$ | | $\Delta^2 y_1 = 5 - 3 = 2$ | |
| | | $\Delta y_2 = 9 - 4 = 5$ | | $\Delta^3 y_1 = 2 - 2 = 0$ |
| $3$ | $9$ | | $\Delta^2 y_2 = 7 - 5 = 2$ | |
| | | $\Delta y_3 = 16 - 9 = 7$ | | |
| $4$ | $16$ | | | |

### ¿Hasta cuándo se completa la tabla?
Hasta obtener diferencias **nulas** ($\Delta^3 y = 0$ en $y = x^2$), **despreciables** para la precisión buscada o hasta agotar los puntos (con $n+1$ puntos se llega como máximo a $\Delta^n y_0$).

---

## 3. Newton-Gregory ascendente

### ¿Cuál es el polinomio de partida y cómo se determinan sus coeficientes?
Para $n+1$ valores equidistantes $x_0, x_1, \dots, x_n$ con ordenadas $y_0, y_1, \dots, y_n$, se propone (ec. 7.2):

$$P_n(x) = a_0 + a_1(x - x_0) + a_2(x - x_0)(x - x_1) + \dots + a_n(x - x_0)(x - x_1)\dots(x - x_{n-1})$$

Imponiendo $P_n(x_k) = y_k$ para $k = 0, 1, \dots, n$:

1. Para $x = x_0$:
   $$P_n(x_0) = y_0 = a_0 \implies a_0 = y_0$$
2. Para $x = x_1$ (como $x_1 - x_0 = h$):
   $$P_n(x_1) = y_1 = a_0 + a_1(x_1 - x_0) = y_0 + a_1 h \implies a_1 = \frac{y_1 - y_0}{h} = \frac{\Delta y_0}{h}$$
3. Para $x = x_2$ (como $x_2 - x_0 = 2h$ y $x_2 - x_1 = h$):
   $$P_n(x_2) = y_2 = y_0 + \frac{\Delta y_0}{h}(2h) + a_2(2h)(h) \implies 2h^2 a_2 = y_2 - y_0 - 2(y_1 - y_0) = y_2 - 2y_1 + y_0 = \Delta^2 y_0$$
   $$\implies a_2 = \frac{\Delta^2 y_0}{2!\, h^2}$$
4. Generalizando para cualquier orden $k$ (ec. 7.3):
   $$a_k = \frac{\Delta^k y_0}{k!\, h^k} \qquad \left(\text{en particular, } a_n = \frac{\Delta^n y_0}{n!\, h^n}\right)$$

### ¿Cómo se deduce la fórmula? ¿Qué se obtiene con $x = x_0 + hu$? ¿Cómo se expresa con números combinatorios?
Sustituyendo en (7.2) se obtiene la **Fórmula de Newton-Gregory Ascendente** (ec. 7.4):

$$P_n(x) = y_0 + \frac{\Delta y_0}{h}(x - x_0) + \frac{\Delta^2 y_0}{2!\, h^2}(x - x_0)(x - x_1) + \dots + \frac{\Delta^n y_0}{n!\, h^n}(x - x_0)(x - x_1)\dots(x - x_{n-1})$$

Introduciendo el cambio de variable:

$$x = x_0 + hu \quad \Longleftrightarrow \quad u = \frac{x - x_0}{h}$$

Como $x_k = x_0 + kh$, los factores quedan $x - x_0 = hu$, $x - x_1 = h(u - 1)$, $x - x_2 = h(u - 2)$, $\dots$, $x - x_{n-1} = h(u - n + 1)$. Al reemplazar en (7.4) y simplificar las potencias de $h$, resulta (ec. 7.5):

$$P_n(x) = P_n(x_0 + hu) = y_0 + u\,\Delta y_0 + \frac{u(u-1)}{2!}\Delta^2 y_0 + \frac{u(u-1)(u-2)}{3!}\Delta^3 y_0 + \dots + \frac{u(u-1)\dots(u-n+1)}{n!}\Delta^n y_0$$

Con números combinatorios generalizados $\binom{u}{0} = 1$, $\binom{u}{i} = \dfrac{u(u-1)\dots(u-i+1)}{i!}$ y $\Delta^0 y_0 = y_0$, se escribe en forma compacta (ec. 7.6):

$$P_n(x) = \binom{u}{0} y_0 + \binom{u}{1}\Delta y_0 + \binom{u}{2}\Delta^2 y_0 + \dots + \binom{u}{n}\Delta^n y_0 = \sum_{i=0}^{n} \binom{u}{i}\Delta^i y_0$$

### ¿Cuándo conviene utilizarla? ¿Qué ventajas y limitaciones tiene?
- **Cuándo conviene:** en tablas **equidistantes** cuando $x$ está **próximo al inicio** ($x_0$), pues emplea la diagonal superior ($\Delta y_0, \Delta^2 y_0, \dots$).
- **Ventajas:** cálculos simples una vez armada la tabla; construcción incremental (para subir el grado basta agregar el término siguiente sin recalcular los anteriores) y permite truncar cuando $\Delta^k y_0$ es nula o despreciable.
- **Limitaciones:** exige equidistancia ($h$ constante); si $x$ está cerca de $x_n$ conviene Newton-Gregory descendente (o Gauss en el sector medio).

---

## 4. Interpolación lineal y cuadrática

### ¿Cuándo la fórmula de Newton-Gregory se reduce a una recta? ¿Y a una parábola?
- **Interpolación lineal:** si las diferencias de orden $\ge 2$ son nulas o despreciables, Newton-Gregory se reduce a la recta por $A_0$ y $A_1$ (ec. 7.7), reemplazando la curva por una poligonal:
  $$P_1(x) = y_0 + \frac{\Delta y_0}{h}(x - x_0)$$
- **Interpolación cuadrática:** si las diferencias de orden $> 2$ son nulas o despreciables, se conserva hasta el segundo orden (ec. 7.8), obteniendo la parábola por $A_0, A_1$ y $A_2$:
  $$P_2(x) = y_0 + \frac{\Delta y_0}{h}(x - x_0) + \frac{\Delta^2 y_0}{2!\, h^2}(x - x_0)(x - x_1)$$

### ¿Cómo se deduce la fórmula cuadrática (con $x_0 = -h$, $x_1 = 0$, $x_2 = h$)?
Trasladando el origen al punto central $x_1$ ($x_0 = -h$, $x_1 = 0$, $x_2 = h$), se plantea la parábola (ec. 7.9):

$$y = ax^2 + bx + c$$

Imponiendo el paso por $A_0, A_1$ y $A_2$:

$$\begin{cases}
y_0 = a(-h)^2 + b(-h) + c = ah^2 - bh + c \\
y_1 = a(0)^2 + b(0) + c = c \\
y_2 = ah^2 + bh + c
\end{cases}$$

1. De la segunda ecuación: $c = y_1$.
2. Reemplazando $c = y_1$ en las otras dos:
   $$\begin{cases}
   ah^2 - bh + y_1 = y_0 \\
   ah^2 + bh + y_1 = y_2
   \end{cases}$$
3. Sumando ambas ecuaciones se elimina $b$:
   $$2ah^2 + 2y_1 = y_0 + y_2 \implies a = \frac{y_2 - 2y_1 + y_0}{2h^2}$$
4. Restando la primera de la segunda se elimina $a$:
   $$2bh = y_2 - y_0 \implies b = \frac{y_2 - y_0}{2h}$$

Sustituyendo $a$, $b$ y $c$ en $y = ax^2 + bx + c$, se obtiene la **Fórmula de Interpolación Cuadrática**:

$$y = \frac{y_2 - 2y_1 + y_0}{2h^2}x^2 + \frac{y_2 - y_0}{2h}x + y_1$$

### ¿Qué ventajas y limitaciones tiene cada una?
| Método | Ventajas | Limitaciones |
| :--- | :--- | :--- |
| **Lineal** | Simple; solo necesita $2$ puntos. | Ignora la curvatura; el error crece si $h$ es grande o la función es muy curva. |
| **Cuadrática** | Modela la curvatura local con $3$ puntos y mejora la precisión respecto de la lineal (ej. $\ln 2$). | Requiere $3$ puntos; la forma centrada supone equidistancia; no capta cambios de concavidad. |

---

## 5. Newton-Gregory descendente

### ¿Cuándo se utiliza? ¿Qué son las diferencias atrasadas y cómo se construye la tabla?
Se aplica en tablas **equidistantes** cuando $x$ está **próximo a $x_n$** (final de la tabla), usando diferencias referidas al último valor $y_n$. Se definen las **diferencias atrasadas** (ec. 7.11):

$$\nabla y_n = y_n - y_{n-1} = \Delta y_{n-1}, \qquad \nabla^r y_k = \nabla^{r-1} y_k - \nabla^{r-1} y_{k-1}$$

Sus valores coinciden con los de las diferencias avanzadas, indexados desde el extremo inferior (diagonal ascendente que parte de $y_n$):

| $x$ | $y$ | $\nabla y$ | $\nabla^2 y$ | $\nabla^3 y$ |
| :---: | :---: | :---: | :---: | :---: |
| $x_0$ | $y_0$ | | | |
| | | $\nabla y_1 = y_1 - y_0$ | | |
| $x_1 = x_0 + h$ | $y_1$ | | $\nabla^2 y_2 = \nabla y_2 - \nabla y_1$ | |
| | | $\nabla y_2 = y_2 - y_1$ | | $\nabla^3 y_3 = \nabla^2 y_3 - \nabla^2 y_2$ |
| $x_2 = x_1 + h$ | $y_2$ | | $\nabla^2 y_3 = \nabla y_3 - \nabla y_2$ | |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ |
| $x_{n-1} = x_{n-2} + h$ | $y_{n-1}$ | | $\nabla^2 y_n = \nabla y_n - \nabla y_{n-1}$ | $\nabla^3 y_n = \nabla^2 y_n - \nabla^2 y_{n-1}$ |
| | | $\nabla y_n = y_n - y_{n-1}$ | | |
| $x_n = x_{n-1} + h$ | $y_n$ | | | |

### ¿Cómo se deduce la fórmula? ¿Qué se obtiene con $x = x_n + hu$?
Se plantea el polinomio de grado $n$ ordenado desde $x_n$ hacia atrás (ec. 7.12):

$$P_n(x) = a_0 + a_1(x - x_n) + a_2(x - x_n)(x - x_{n-1}) + \dots + a_n(x - x_n)(x - x_{n-1})\dots(x - x_1)$$

Imponiendo $P_n(x_k) = y_k$ para $A_n, A_{n-1}, \dots, A_0$, se obtiene $a_0 = y_n$, $a_1 = \dfrac{\nabla y_n}{h}$, $a_2 = \dfrac{\nabla^2 y_n}{2!\, h^2}$, y en general $a_k = \dfrac{\nabla^k y_n}{k!\, h^k}$. Sustituyendo en (7.12):

$$P_n(x) = y_n + \frac{\nabla y_n}{h}(x - x_n) + \frac{\nabla^2 y_n}{2!\, h^2}(x - x_n)(x - x_{n-1}) + \dots + \frac{\nabla^n y_n}{n!\, h^n}(x - x_n)(x - x_{n-1})\dots(x - x_1)$$

Con $x = x_n + hu$ ($u = \dfrac{x - x_n}{h} < 0$ dentro de $[x_0; x_n]$), los factores quedan $x - x_n = hu$, $x - x_{n-1} = h(u + 1)$, $\dots$, $x - x_1 = h(u + n - 1)$. Cancelando $h$, resulta la **Fórmula de Newton-Gregory Descendente**:

$$P_n(x) = P_n(x_n + hu) = y_n + u\,\nabla y_n + \frac{u(u+1)}{2!}\nabla^2 y_n + \frac{u(u+1)(u+2)}{3!}\nabla^3 y_n + \dots + \frac{u(u+1)\dots(u+n-1)}{n!}\nabla^n y_n$$

### ¿En qué se diferencia de la ascendente?
- **Zona y diferencias:** la ascendente se usa cerca de $x_0$ con diferencias avanzadas ($\Delta^k y_0$); la descendente cerca de $x_n$ con diferencias atrasadas ($\nabla^k y_n$).
- **Cambio de variable:** la ascendente usa $x = x_0 + hu$ y factores $u(u-1)(u-2)\dots$; la descendente usa $x = x_n + hu$ y factores $u(u+1)(u+2)\dots$. *(Con todos los $n+1$ puntos ambas generan el mismo polinomio único; difieren en comodidad y precisión al truncar en grado $< n$).*

---

## 6. Fórmula de Lagrange

### ¿Cuándo se utiliza (tablas no equidistantes)?
Principalmente en **tablas con intervalos no equidistantes** (datos experimentales), aunque también es válida para tablas equidistantes.

### ¿Cómo se deduce el polinomio a partir de las $n + 1$ condiciones?
Para $n+1$ puntos $A_0, \dots, A_n$ de abscisas distintas, se propone un polinomio de grado $n$ con $n+1$ términos de grado $n$:

$$P_n(x) = a_0(x - x_1)(x - x_2)\dots(x - x_n) + a_1(x - x_0)(x - x_2)\dots(x - x_n) + \dots + a_n(x - x_0)(x - x_1)\dots(x - x_{n-1})$$

Imponiendo $P_n(x_r) = y_r$:
- Para $x = x_0$ (se anulan todos salvo el primero):
  $$y_0 = a_0(x_0 - x_1)(x_0 - x_2)\dots(x_0 - x_n) \implies a_0 = \frac{y_0}{(x_0 - x_1)(x_0 - x_2)\dots(x_0 - x_n)}$$
- Para $x = x_1$:
  $$y_1 = a_1(x_1 - x_0)(x_1 - x_2)\dots(x_1 - x_n) \implies a_1 = \frac{y_1}{(x_1 - x_0)(x_1 - x_2)\dots(x_1 - x_n)}$$
- $\dots$
- Para $x = x_n$:
  $$y_n = a_n(x_n - x_0)(x_n - x_1)\dots(x_n - x_{n-1}) \implies a_n = \frac{y_n}{(x_n - x_0)(x_n - x_1)\dots(x_n - x_{n-1})}$$

Sustituyendo los $a_r$ se obtiene la **Fórmula de Lagrange** (ec. 7.15):

$$P_n(x) = y_0\frac{(x - x_1)(x - x_2)\dots(x - x_n)}{(x_0 - x_1)(x_0 - x_2)\dots(x_0 - x_n)} + y_1\frac{(x - x_0)(x - x_2)\dots(x - x_n)}{(x_1 - x_0)(x_1 - x_2)\dots(x_1 - x_n)} + \dots + y_n\frac{(x - x_0)(x - x_1)\dots(x - x_{n-1})}{(x_n - x_0)(x_n - x_1)\dots(x_n - x_{n-1})}$$

### ¿Cuál es la expresión práctica de la fórmula? ¿Qué son los coeficientes lagrangianos en valores equidistantes? ¿Qué ventajas y limitaciones tiene?
Dividiendo ambos miembros de (7.15) por $(x - x_0)(x - x_1)\dots(x - x_n)$ se obtiene la forma práctica (ec. 7.16); tras sumar el segundo miembro, se multiplica por $(x - x_0)\dots(x - x_n)$:

$$\frac{P_n(x)}{(x - x_0)(x - x_1)\dots(x - x_n)} = \frac{y_0}{(x - x_0)(x_0 - x_1)\dots(x_0 - x_n)} + \frac{y_1}{(x - x_1)(x_1 - x_0)\dots(x_1 - x_n)} + \dots + \frac{y_n}{(x - x_n)(x_n - x_0)\dots(x_n - x_{n-1})}$$

En tablas **equidistantes** de paso $h$, con $x = x_0 + hu$, los factores que multiplican a cada $f_i$ dependen solo de $u$ y de la cantidad de puntos (independientes de $x_i$ y $h$), por lo que se tabulan como **Coeficientes Lagrangianos ($L_i$)**. Para $4$ puntos ($x_{-1}, x_0, x_1, x_2$):

$$f(x) = f(x_0 + hu) = L_{-1}f_{-1} + L_0 f_0 + L_1 f_1 + L_2 f_2$$

$$L_{-1} = -\frac{u(u-1)(u-2)}{6}, \quad L_0 = \frac{(u+1)(u-1)(u-2)}{2}, \quad L_1 = -\frac{(u+1)u(u-2)}{2}, \quad L_2 = \frac{(u+1)u(u-1)}{6}$$

- **Ventajas:** apta para tablas **no equidistantes**, no requiere tabla de diferencias y tiene estructura simétrica fácil de programar.
- **Limitaciones:** todos los términos tienen el mismo grado $n$; solo brinda una cota global del error (no término a término); agregar un nuevo punto obliga a **rehacer todo el cálculo**.

### Ejemplo
Dada la tabla no equidistante $(1, 2)$, $(3, 4)$ y $(6, 1)$, estimar $P_2(4)$:

$$P_2(4) = 2\cdot\frac{(4-3)(4-6)}{(1-3)(1-6)} + 4\cdot\frac{(4-1)(4-6)}{(3-1)(3-6)} + 1\cdot\frac{(4-1)(4-3)}{(6-1)(6-3)}$$

$$P_2(4) = 2\cdot\frac{-2}{10} + 4\cdot\frac{-6}{-6} + 1\cdot\frac{3}{15} = -0{,}4 + 4 + 0{,}2 = 3{,}8$$

---

## 7. Interpolación parabólica progresiva

### ¿Cómo se deducen los coeficientes $a_k$ imponiendo que pase por cada punto?
Se parte del mismo polinomio progresivo (ec. 7.2) sin suponer equidistancia:

$$P_n(x) = a_0 + a_1(x - x_0) + a_2(x - x_0)(x - x_1) + \dots + a_n(x - x_0)(x - x_1)\dots(x - x_{n-1})$$

Imponiendo sucesivamente el paso por $A_0, A_1, \dots, A_n$:

1. **Orden 0** (pasa por $A_0$):
   $$y_0 = a_0 \implies P_0(x) = y_0 \quad \text{(ec. 7.19)}$$
2. **Orden 1** (pasa además por $A_1$):
   $$y_1 = a_0 + a_1(x_1 - x_0) = P_0(x_1) + a_1(x_1 - x_0) \implies a_1 = \frac{y_1 - P_0(x_1)}{x_1 - x_0}$$
   $$P_1(x) = y_0 + \frac{y_1 - P_0(x_1)}{x_1 - x_0}(x - x_0)$$
3. **Orden 2** (pasa además por $A_2$):
   $$y_2 = a_0 + a_1(x_2 - x_0) + a_2(x_2 - x_0)(x_2 - x_1) = P_1(x_2) + a_2(x_2 - x_0)(x_2 - x_1)$$
   $$\implies a_2 = \frac{y_2 - P_1(x_2)}{(x_2 - x_0)(x_2 - x_1)}$$
   $$P_2(x) = y_0 + \frac{y_1 - P_0(x_1)}{x_1 - x_0}(x - x_0) + \frac{y_2 - P_1(x_2)}{(x_2 - x_0)(x_2 - x_1)}(x - x_0)(x - x_1)$$
4. **Orden $r$** (general):
   $$P_r(x) = y_0 + \frac{y_1 - P_0(x_1)}{x_1 - x_0}(x - x_0) + \dots + \frac{y_r - P_{r-1}(x_r)}{(x_r - x_0)\dots(x_r - x_{r-1})}(x - x_0)\dots(x - x_{r-1})$$
   con coeficientes ($k \ge 1$):
   $$a_k = \frac{y_k - P_{k-1}(x_k)}{(x_k - x_0)(x_k - x_1)\dots(x_k - x_{k-1})}$$

### ¿Qué mide el numerador de cada coeficiente? ¿Cómo se obtiene una cota del error término a término?
- **Significado del numerador:** $y_k - P_{k-1}(x_k)$ mide el **error** cometido al aproximar $y_k$ mediante el polinomio de orden $(k-1)$ evaluado en $x_k$.
- **Control del error:** los numeradores $y_k - P_{k-1}(x_k)$ (y cada término agregado $a_k \prod_{j=0}^{k-1}(x - x_j)$) indican la precisión lograda en el paso anterior, permitiendo decidir si detenerse o agregar otro punto.

### ¿En qué se diferencia de Lagrange? ¿Qué ventajas y limitaciones tiene?
| Aspecto | Fórmula de Lagrange | Interpolación Parabólica Progresiva |
| :--- | :--- | :--- |
| **Grado de los términos** | Todos tienen el **mismo grado** $n$. | El grado **aumenta progresivamente** ($0, 1, 2, \dots, r$). |
| **Estimación del error** | Solo cota global del error. | Precisión observable paso a paso mediante $y_k - P_{k-1}(x_k)$. |
| **Ampliación de puntos** | Obliga a **rehacer integralmente** el cálculo. | Basta **agregar un término** aprovechando lo ya calculado. |

- **Ventajas:** apta para tablas no equidistantes, cálculo incremental y estimación directa del error en cada paso.
- **Limitaciones:** requiere evaluar $P_{k-1}(x_k)$ en cada paso para obtener $a_k$; grados muy altos pueden generar oscilaciones entre nodos.

---

## 8. Interpolación inversa

### ¿Qué problema resuelve? ¿Cómo se resuelve (función inversa)?
Mientras la interpolación directa busca $y = f(x)$ dado $x$, la **interpolación inversa** determina **$x$ dado $y = f(x)$** en una tabla empírica. Se resuelve intercambiando $x$ e $y$ para interpolar la **función inversa** (ec. 7.30):

$$x = f^{(-1)}(y)$$

*(Requiere que $f$ sea monótona en el intervalo para garantizar unicidad).*

### ¿Por qué se deben usar fórmulas para valores no equidistantes?
Aunque $x$ sea equidistante en la tabla original, los valores de $y = f(x)$ en general **no son equidistantes** (salvo en funciones lineales). Al tomar $y$ como variable independiente, la nueva tabla tiene abscisas no equidistantes y exige métodos como **Lagrange** o **Interpolación Parabólica Progresiva**.

### Ejemplo
Tabla de $y = x^2$ con $x$ equidistante:

| $x$ | $1$ | $2$ | $3$ |
| :---: | :---: | :---: | :---: |
| $y$ | $1$ | $4$ | $9$ |

Se busca $x$ para $y = 5$ (exacto: $\sqrt{5} \approx 2{,}2361$).
1. Intercambiando $x$ e $y$, los nodos $(y_i, x_i)$ son $(1, 1)$, $(4, 2)$ y $(9, 3)$ ($y$ no equidistante: $4 - 1 = 3 \neq 9 - 4 = 5$).
2. Aplicando **Lagrange** en $y = 5$:

$$x(5) \approx 1\cdot\frac{(5-4)(5-9)}{(1-4)(1-9)} + 2\cdot\frac{(5-1)(5-9)}{(4-1)(4-9)} + 3\cdot\frac{(5-1)(5-4)}{(9-1)(9-4)}$$

$$x(5) \approx \frac{-4}{24} + 2\cdot\frac{-16}{-15} + 3\cdot\frac{4}{40} = -\frac{1}{6} + \frac{32}{15} + \frac{3}{10} = \frac{34}{15} \approx 2{,}2667$$
