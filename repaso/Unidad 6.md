# Unidad 6: Derivación e Integración Numérica

> Resumen basado en [3_Diferenciación numérica.pdf](file:///Users/deivid/Documents/Documentos/Facultad/Métodos/Finales/Unidad%205%20y%206_Teor%C3%ADa/3_Diferenciaci%C3%B3n%20num%C3%A9rica.pdf), [4_Integración_numérica (1).pdf](file:///Users/deivid/Documents/Documentos/Facultad/Métodos/Finales/Unidad%205%20y%206_Teor%C3%ADa/4_Integraci%C3%B3n_num%C3%A9rica%20%281%29.pdf) y [5_Integración_numérica(2).pdf](file:///Users/deivid/Documents/Documentos/Facultad/Métodos/Finales/Unidad%205%20y%206_Teor%C3%ADa/5_Integraci%C3%B3n_num%C3%A9rica%282%29.pdf).

---

## 1. Diferenciación numérica

### ¿Qué se evalúa y a partir de qué datos?
La **diferenciación numérica** evalúa la derivada $f'(x)$ (o derivadas de orden superior) a partir de **valores discretos** de $f(x)$, sin derivar analíticamente su expresión. Partiendo de la definición clásica:

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

al tomar un incremento finito $h > 0$, se aproxima la derivada mediante la pendiente de una recta secante.

### ¿Cuáles son las tres variantes geométricas (avanzada, atrasada y centrada)?
Según los puntos utilizados alrededor de $x$:

1. **Fórmula avanzada:** pendiente de la secante por $(x, f(x))$ y $(x+h, f(x+h))$:
   $$f'(x) \approx \frac{f(x+h) - f(x)}{h}$$
2. **Fórmula atrasada:** pendiente de la secante por $(x-h, f(x-h))$ y $(x, f(x))$:
   $$f'(x) \approx \frac{f(x) - f(x-h)}{h}$$
3. **Fórmula centrada:** pendiente de la secante por los puntos simétricos $(x-h, f(x-h))$ y $(x+h, f(x+h))$:
   $$f'(x) \approx \frac{f(x+h) - f(x-h)}{2h}$$

### ¿Cómo se deducen las fórmulas con la serie de Taylor? ¿Qué orden de error tiene cada una?
Con $h = x_{i+1} - x_i$, la serie de Taylor expresa:

$$f(x_{i+1}) = f(x_i) + f'(x_i)h + \frac{f''(x_i)}{2!}h^2 + \dots + \frac{f^{(n)}(x_i)}{n!}h^n + R_n, \qquad R_n = \frac{f^{(n+1)}(\xi)}{(n+1)!}h^{n+1}$$

donde $\xi$ está entre $x_i$ y $x_{i+1}$.

- **Fórmula avanzada:** desarrollando $f(x+h)$ hasta el resto de segundo orden y despejando $f'(x)$:
  $$f(x+h) = f(x) + f'(x)h + \frac{f''(\xi)}{2!}h^2 \implies f'(x) = \frac{f(x+h) - f(x)}{h} - \frac{f''(\xi)}{2!}h = \frac{f(x+h) - f(x)}{h} - O(h)$$
  Error de truncamiento de **orden 1**, **$O(h)$**.

- **Fórmula atrasada:** desarrollando $f(x-h)$ y despejando $f'(x)$:
  $$f(x-h) = f(x) - f'(x)h + \frac{f''(\xi)}{2!}h^2 \implies f'(x) = \frac{f(x) - f(x-h)}{h} + \frac{f''(\xi)}{2!}h = \frac{f(x) - f(x-h)}{h} + O(h)$$
  Error de truncamiento de **orden 1**, **$O(h)$**.

- **Fórmula centrada:** desarrollando $f(x+h)$ y $f(x-h)$ hasta el resto de tercer orden:
  $$f(x+h) = f(x) + f'(x)h + \frac{f''(x)}{2!}h^2 + \frac{f'''(\xi_1)}{3!}h^3$$
  $$f(x-h) = f(x) - f'(x)h + \frac{f''(x)}{2!}h^2 - \frac{f'''(\xi_2)}{3!}h^3$$
  Restando miembro a miembro y suponiendo $f'''$ continua (existe $\varepsilon$ entre $x-h$ y $x+h$ tal que $f'''(\xi_1) + f'''(\xi_2) = 2f'''(\varepsilon)$):
  $$f(x+h) - f(x-h) = 2hf'(x) + \left(f'''(\xi_1) + f'''(\xi_2)\right)\frac{h^3}{3!} = 2hf'(x) + 2f'''(\varepsilon)\frac{h^3}{3!}$$
  Dividiendo por $2h$:
  $$f'(x) = \frac{f(x+h) - f(x-h)}{2h} - f'''(\varepsilon)\frac{h^2}{3!} = \frac{f(x+h) - f(x-h)}{2h} - O(h^2)$$
  Error de truncamiento de **orden 2**, **$O(h^2)$**.

### ¿Por qué la fórmula centrada es más precisa?
Al restar los desarrollos en $x+h$ y $x-h$, los términos de potencia par —en particular $\frac{f''(x)}{2!}h^2$— tienen igual signo y **se cancelan exactamente**, pasando el error principal de $O(h)$ a $O(h^2)$. Para $h < 1$, se cumple $h^2 \ll h$, por lo que resulta más precisa que las fórmulas avanzada y atrasada.

### ¿Qué ocurre con el error al disminuir $h$?
Al reducir $h$ intervienen dos errores opuestos:
1. **Error de truncamiento:** disminuye al reducir $h$ (proporcional a $h$ o $h^2$).
2. **Error de redondeo:** para $h$ muy pequeño, $f(x+h)$ y $f(x)$ son casi iguales; su resta produce **cancelación de cifras significativas**, amplificada al dividir por $h$.

Por ello, al disminuir $h$, el error total **baja inicialmente**, alcanza un mínimo y **luego vuelve a crecer** dominado por el redondeo. En el ejemplo del apunte (derivada de $e^x$ en $x=1$, valor exacto $2{,}71828182845905$), el error baja desde $-0{,}14056$ en $h = 10^{-1}$ hasta un mínimo de $5{,}1 \times 10^{-10}$ en $h = 10^{-8}$, y desde $h = 10^{-9}$ crece hasta $0{,}05375$ en $h = 10^{-14}$.

---

## 2. Derivación con fórmulas de interpolación

### ¿Cómo se obtienen las derivadas a partir de un polinomio de interpolación?
Dada una tabla de valores, se construye un **polinomio de interpolación** que aproxime a $f(x)$, se calculan sus derivadas sucesivas respecto de $x$ (o de $u$) y se evalúan en el punto buscado.

### ¿Cómo se deducen las derivadas primera y segunda con Newton-Gregory ascendente?
Con el cambio $x = x_0 + hu$ ($u = \frac{x - x_0}{h}$, $\frac{du}{dx} = \frac{1}{h}$):

$$f(x) = f(x_0 + hu) = f(x_0) + \Delta f(x_0)u + \Delta^2 f(x_0)\frac{u(u-1)}{2!} + \Delta^3 f(x_0)\frac{u(u-1)(u-2)}{3!} + \Delta^4 f(x_0)\frac{u(u-1)(u-2)(u-3)}{4!} + \dots$$

- **Primera derivada:** por regla de la cadena, $f'(x) = \frac{df}{du}\cdot\frac{du}{dx} = \frac{1}{h}\frac{df}{du}$. Derivando cada factor en $u$ ($\frac{d}{du}[u] = 1$, $\frac{d}{du}[u(u-1)] = 2u - 1$, $\frac{d}{du}[u(u-1)(u-2)] = 3u^2 - 6u + 2$, $\frac{d}{du}[u(u-1)(u-2)(u-3)] = 4u^3 - 18u^2 + 22u - 6$):
  $$h f'(x_0 + hu) = \Delta f(x_0) + \Delta^2 f(x_0)\frac{2u - 1}{2} + \Delta^3 f(x_0)\frac{3u^2 - 6u + 2}{6} + \Delta^4 f(x_0)\frac{4u^3 - 18u^2 + 22u - 6}{24} + \dots$$
  Evaluando en $x = x_0$ ($u = 0$):
  $$h f'(x_0) = \Delta f(x_0) - \frac{1}{2}\Delta^2 f(x_0) + \frac{1}{3}\Delta^3 f(x_0) - \frac{1}{4}\Delta^4 f(x_0) + \dots$$

- **Segunda derivada:** derivando nuevamente respecto de $u$ y multiplicando por $\frac{1}{h}$:
  $$h^2 f''(x_0 + hu) = \Delta^2 f(x_0) + \Delta^3 f(x_0)(u - 1) + \Delta^4 f(x_0)\frac{6u^2 - 18u + 11}{12} + \dots$$
  Evaluando en $x = x_0$ ($u = 0$):
  $$h^2 f''(x_0) = \Delta^2 f(x_0) - \Delta^3 f(x_0) + \frac{11}{12}\Delta^4 f(x_0) - \dots$$

Este procedimiento se itera para obtener derivadas de orden superior.

### ¿Qué cambia si se parte de Newton-Gregory descendente?
Partiendo de $x = x_n + hu$:

$$f(x_n + hu) = f(x_n) + u\nabla f(x_n) + \frac{u(u+1)}{2!}\nabla^2 f(x_n) + \frac{u(u+1)(u+2)}{3!}\nabla^3 f(x_n) + \frac{u(u+1)(u+2)(u+3)}{4!}\nabla^4 f(x_n) + \dots$$

Al derivar respecto de $u$ e igualar $u = 0$ ($x = x_n$), se usan **diferencias atrasadas** ($\nabla$) en lugar de avanzadas ($\Delta$) y **todos los signos resultan positivos**:

$$h f'(x_n) = \nabla f(x_n) + \frac{1}{2}\nabla^2 f(x_n) + \frac{1}{3}\nabla^3 f(x_n) + \frac{1}{4}\nabla^4 f(x_n) + \dots$$

$$h^2 f''(x_n) = \nabla^2 f(x_n) + \nabla^3 f(x_n) + \frac{11}{12}\nabla^4 f(x_n) + \dots$$

### ¿De qué depende la precisión de la derivada?
Depende de la fórmula de interpolación elegida (Newton-Gregory ascendente/descendente, Gauss, Lagrange, Bessel, etc.) según la **posición de $x$ en la tabla** (ascendente al inicio, descendente al final, centradas en el medio), del paso $h$ y de la cantidad de diferencias consideradas.

---

## 3. Problemática de la integración numérica

### ¿Qué representa la integral definida? ¿Qué establece la regla de Barrow?
Calcular $I = \int_a^b f(x)\,dx$ equivale geométricamente a **determinar el área bajo la curva** de $f(x)$ entre $x = a$ y $x = b$. Si se conoce una primitiva $F(x)$ ($F'(x) = f(x)$), se resuelve exactamente con la **Regla de Barrow**:

$$I = \int_{x=a}^{x=b} f(x)\,dx = F(b) - F(a)$$

### ¿Por qué se necesitan métodos numéricos de integración? ¿Cuándo no puede aplicarse Barrow?
Se recurre a métodos numéricos en tres casos:
1. **Sin primitiva elemental:** no se conoce primitiva de $f(x)$.
2. **Primitiva compleja:** aun conociéndose, su aplicación resulta poco práctica.
3. **Solo tabla de valores:** se desconoce la expresión analítica de $f(x)$ y solo se dispone de datos discretos.

---

## 4. Fórmulas de Newton-Cotes

### ¿En qué idea se basan? ¿Qué polinomio se integra?
Reemplazan $f(x)$ por un **polinomio de aproximación** $f_n(x)$ de grado $n$ fácil de integrar:

$$I = \int_a^b f(x)\,dx \cong \int_a^b f_n(x)\,dx, \qquad f_n(x) = a_0 + a_1 x + \dots + a_{n-1}x^{n-1} + a_n x^n$$

Se construyen a partir del **polinomio de interpolación de Newton con puntos equidistantes** ($x_k = x_0 + kh$), aplicándose en todo el intervalo o por segmentos.

### Reglas: trapezoidal · Simpson 1/3 · Simpson 3/8 · Boole
Suponiendo $x_k = x_0 + kh$ y $f_k = f(x_k)$:

| Regla | Grado $n$ | Fórmula | Error de truncamiento |
| :--- | :---: | :--- | :--- |
| **Trapezoidal** | $1$ | $\displaystyle \int_{x_0}^{x_1} f(x)\,dx \approx \frac{h}{2}(f_0 + f_1)$ | $\displaystyle E = -\frac{h^3}{12}f''(\zeta)$ |
| **Simpson 1/3** | $2$ | $\displaystyle \int_{x_0}^{x_2} f(x)\,dx \approx \frac{h}{3}(f_0 + 4f_1 + f_2)$ | $\displaystyle E = -\frac{h^5}{90}f^{(iv)}(\zeta)$ |
| **Simpson 3/8** | $3$ | $\displaystyle \int_{x_0}^{x_3} f(x)\,dx \approx \frac{3h}{8}(f_0 + 3f_1 + 3f_2 + f_3)$ | $\displaystyle E = -\frac{3h^5}{80}f^{(iv)}(\zeta)$ |
| **Boole** | $4$ | $\displaystyle \int_{x_0}^{x_4} f(x)\,dx \approx \frac{2h}{45}(7f_0 + 32f_1 + 12f_2 + 32f_3 + 7f_4)$ | $\displaystyle E = -\frac{8h^7}{945}f^{(vi)}(\zeta)$ |

### ¿De qué depende el error de cada regla? ¿Por qué no se utilizan fórmulas de orden muy elevado?
- **Dependencia del error:** depende de **potencias de $h$** ($h^3, h^5, h^7$) y de derivadas de orden superior de $f$ evaluadas en un punto intermedio $\zeta$ del intervalo.
- **Simpson:** destaca por su **alta relación precisión/coste**.
- **Fórmulas de orden muy elevado:** no se usan porque aparecen **coeficientes negativos**, generando errores de redondeo por cancelación.

---

## 5. Regla de los trapecios

### ¿Cuál es su interpretación geométrica (simple y múltiple)?
- **Regla simple ($n = 1$):** aproxima el área bajo $f(x)$ entre $a$ y $b$ mediante un trapecio limitado por la cuerda entre $(a, f(a))$ y $(b, f(b))$.
- **Regla múltiple ($n \ge 2$):** subdivide $[x_0, x_n]$ en $n$ franjas de igual ancho $h = \frac{b-a}{n}$ y sustituye la curva por una **poligonal inscripta** (discretización).

### ¿Cómo se deduce la fórmula?
Dados $n+1$ puntos equidistantes $(x_0, y_0), \dots, (x_n, y_n)$ con $x_k - x_{k-1} = h = \frac{b - a}{n}$ ($k = 1, \dots, n$), el área de cada trapecio parcial es la semisuma de las bases por la altura $h$:

$$\text{área}(x_0; A_0; A_1; x_1) \approx \frac{1}{2}(y_0 + y_1)h, \quad \dots, \quad \text{área}(x_{n-1}; A_{n-1}; A_n; x_n) \approx \frac{1}{2}(y_{n-1} + y_n)h$$

Sumando las áreas parciales, las ordenadas interiores aparecen dos veces:

$$I = \int_{x_0}^{x_n} f(x)\,dx \cong \frac{h}{2}\left(y_0 + 2y_1 + 2y_2 + \dots + 2y_{n-1} + y_n\right)$$

### ¿Cómo se estima el error? ¿Cuándo la regla es exacta?
- **Error local (una aplicación):** $E_t = -\frac{1}{12}f''(\xi)(b - a)^3 = -\frac{h^3}{12}f''(\xi)$, con $\xi \in (a, b)$.
- **Error múltiple ($n$ franjas):** $E_a = -\frac{(b - a)^3}{12n^2}\,\bar{f}''$, donde $\bar{f}''$ es el promedio de la segunda derivada en $[a, b]$.
- **Exactitud:** es **exacta** para polinomios de grado $\le 1$ ($f''(x) = 0 \implies E_t = 0$); si hay curvatura ($f'' \neq 0$), hay error.

### ¿Qué ventajas y limitaciones tiene? ¿Cómo mejora al aumentar el número de segmentos?
- **Ventajas:** simple de implementar; admite cualquier $n \ge 1$.
- **Limitaciones:** error global grande ($O(h^2)$) al reemplazar la curva por una poligonal; insuficiente para alta precisión.
- **Convergencia al aumentar $n$:** el error decrece proporcionalmente a $1/n^2$. En la Tabla 21.1 del apunte para $f(x) = 0{,}2 + 25x - 200x^2 + 675x^3 - 900x^4 + 400x^5$ en $[0; 0{,}8]$ (valor exacto $1{,}640533$), con $n=2$ el error relativo es $34{,}9\%$ y con $n=10$ baja a $1{,}6\%$.

---

## 7. Fórmula de Simpson 1/3

### ¿Cuál es su interpretación geométrica?
Aproxima la curva mediante **arcos de parábola de segundo grado** que pasan por cada tres puntos consecutivos $(A_0, A_1, A_2)$, siguiendo la curvatura de $f(x)$ mucho mejor que una poligonal.

### ¿Cómo se deduce la fórmula (parábola con $x_0 = -h$, $x_1 = 0$, $x_2 = h$)?
Considerando tres puntos equidistantes $A_0, A_1, A_2$ ($x_1 - x_0 = x_2 - x_1 = h$) y ubicando el eje $y$ en $A_1$:

$$x_0 = -h, \qquad x_1 = 0, \qquad x_2 = h$$

Imponiendo que la parábola $y = ax^2 + bx + c$ pase por $(x_0, y_0)$, $(x_1, y_1)$ y $(x_2, y_2)$:

$$y_0 = ah^2 - bh + c, \qquad y_1 = c, \qquad y_2 = ah^2 + bh + c$$

De la segunda ecuación $c = y_1$. Sumando la primera y la tercera y sustituyendo $c = y_1$:

$$y_0 + y_2 = 2ah^2 + 2y_1 \implies a = \frac{y_0 - 2y_1 + y_2}{2h^2}$$

*(Restando la primera de la tercera se obtiene $b = \frac{y_2 - y_0}{2h}$, aunque $b$ no interviene en la integral simétrica).*

Integrando entre $-h$ y $h$:

$$I = \int_{-h}^{h} (ax^2 + bx + c)\,dx = \left[a\frac{x^3}{3} + b\frac{x^2}{2} + cx\right]_{-h}^{h} = \frac{2}{3}ah^3 + 2ch$$

Reemplazando $a$ y $c$:

$$I = \frac{2}{3}\left(\frac{y_2 - 2y_1 + y_0}{2h^2}\right)h^3 + 2y_1 h = \frac{h}{3}\left(y_2 - 2y_1 + y_0 + 6y_1\right) = \frac{h}{3}\left(y_0 + 4y_1 + y_2\right)$$

### ¿Cómo se obtiene la fórmula de aplicación múltiple? ¿Qué condición debe cumplir el número de franjas?
Requiere **$n$ par** ($n+1$ puntos **impar**). Sumando las integrales parciales:

$$I = \int_{x_0}^{x_n} f(x)\,dx \cong \frac{h}{3}(y_0 + 4y_1 + y_2) + \frac{h}{3}(y_2 + 4y_3 + y_4) + \dots + \frac{h}{3}(y_{n-2} + 4y_{n-1} + y_n) = \frac{h}{3}\left(E + 4I + 2P\right)$$

donde:
- **$E = y_0 + y_n$:** suma de ordenadas extremas.
- **$I = y_1 + y_3 + \dots + y_{n-1}$:** suma de ordenadas de índice impar.
- **$P = y_2 + y_4 + \dots + y_{n-2}$:** suma de ordenadas interiores de índice par.

### ¿Cómo se acota el error?
- **Error local (una aplicación, 2 franjas):** $E = -\frac{h^5}{90}f^{(iv)}(\xi)$ *(exacta hasta grado 3, pues $f^{(iv)} \equiv 0$)*.
- **Aplicación múltiple:** error global **$O(h^4)$**, acotado por $|E| \le \frac{b-a}{180}h^4 \max_{x\in[a,b]} |f^{(iv)}(x)|$.

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** excelente relación precisión/coste (orden $O(h^4)$ con las mismas evaluaciones que trapecios).
- **Limitaciones:** exige $n$ **par** (cantidad impar de puntos) y abscisas **equidistantes**.

---

## 8. Regla de Simpson 3/8

### ¿Cuándo se utiliza?
Se aplica cuando $n = 3$ (o múltiplo de $3$), o combinada con Simpson 1/3 separando 3 franjas cuando $n$ es impar.

### ¿Cómo se deduce la fórmula (parábola cúbica por cuatro puntos)?
Se aproximan cuatro puntos equidistantes $A_0, A_1, A_2, A_3$ mediante una **parábola cúbica** $y = ax^3 + bx^2 + cx + d$, ubicando el eje $y$ en el punto medio entre $A_1$ y $A_2$:

$$x_0 = -\frac{3h}{2}, \qquad x_1 = -\frac{h}{2}, \qquad x_2 = \frac{h}{2}, \qquad x_3 = \frac{3h}{2}$$

Integrando en $\left[-\frac{3h}{2}; \frac{3h}{2}\right]$, los términos impares ($ax^4/4$ y $cx^2/2$ en la primitiva son pares y se anulan; los de $bx^3/3$ y $dx$ se duplican):

$$I = \int_{-\frac{3h}{2}}^{\frac{3h}{2}} (ax^3 + bx^2 + cx + d)\,dx = \left[\frac{ax^4}{4} + \frac{bx^3}{3} + \frac{cx^2}{2} + dx\right]_{-\frac{3h}{2}}^{\frac{3h}{2}} = \frac{2 \cdot 3^3 b h^3}{3 \cdot 2^3} + \frac{2 \cdot 3 d h}{2} = \frac{9bh^3}{4} + 3dh$$

Imponiendo que pase por $(x_i, y_i)$:

$$\begin{pmatrix} -\frac{27h^3}{8} & \frac{9h^2}{4} & -\frac{3h}{2} & 1 \\ -\frac{h^3}{8} & \frac{h^2}{4} & -\frac{h}{2} & 1 \\ \frac{h^3}{8} & \frac{h^2}{4} & \frac{h}{2} & 1 \\ \frac{27h^3}{8} & \frac{9h^2}{4} & \frac{3h}{2} & 1 \end{pmatrix} \begin{pmatrix} a \\ b \\ c \\ d \end{pmatrix} = \begin{pmatrix} y_0 \\ y_1 \\ y_2 \\ y_3 \end{pmatrix}$$

Resolviendo el sistema:

$$a = \frac{-y_0 + 3y_1 - 3y_2 + y_3}{6h^3}, \qquad b = \frac{y_0 - y_1 - y_2 + y_3}{4h^2}, \qquad c = \frac{y_0 - 27y_1 + 27y_2 - y_3}{24h}, \qquad d = \frac{-y_0 + 9y_1 + 9y_2 - y_3}{16}$$

Reemplazando $b = \frac{2(y_0 + y_3) - 2(y_1 + y_2)}{8h^2}$ y $d = \frac{9(y_1 + y_2) - (y_0 + y_3)}{16}$ en $I$:

$$I = \frac{9h^3}{4}\left[\frac{2(y_0 + y_3) - 2(y_1 + y_2)}{8h^2}\right] + \frac{3h}{16}\left[9(y_1 + y_2) - (y_0 + y_3)\right]$$

Operando algebraicamente resulta la **Regla de los Tres Octavos de Simpson**:

$$I = \int_{-\frac{3h}{2}}^{\frac{3h}{2}} f(x)\,dx \cong \frac{3h}{8}\left(y_0 + 3y_1 + 3y_2 + y_3\right)$$

### ¿Cómo se acota el error?
- **Error local (una aplicación, 3 franjas):** $E = -\frac{3h^5}{80}f^{(iv)}(\xi)$, mismo orden ($O(h^5)$ local / $O(h^4)$ global) que Simpson 1/3.
- **Restricciones:** requiere **3 franjas (4 puntos)** equidistantes por aplicación ($n$ **múltiplo de 3** en aplicación múltiple).

---

## 9. Métodos combinados

### ¿En qué consiste combinar las reglas?
Cuando $n$ es impar y no múltiplo de 3 ($n \ge 5$), en lugar de usar trapecios en el tramo sobrante, se **dividen las franjas en subintervalos compatibles** y se suman **Simpson 1/3** y **Simpson 3/8**.

### ¿Cómo se combinan Simpson 1/3 y 3/8 según el número de franjas?
- **$n$ par ($n+1$ puntos impar):** se aplica **Simpson 1/3** en todo el intervalo.
- **$n = 3$ (4 puntos):** se aplica **Simpson 3/8**.
- **$n$ impar con $n \ge 5$:** al restar 3 franjas queda $n - 3$ **par**; se aplica **Simpson 3/8** a 3 franjas (4 puntos) y **Simpson 1/3** a las $n - 3$ restantes. Ejemplos: con **$n = 5$** ($6$ puntos), Simpson 1/3 a las primeras 2 franjas y Simpson 3/8 a las últimas 3; con **$n = 47$** ($48$ puntos), Simpson 3/8 a las primeras 3 y Simpson 1/3 a las 44 restantes; con **$10$ puntos ($n = 9$)**, Simpson 3/8 tres veces ($3 + 3 + 3$) o bien 6 franjas con Simpson 1/3 y 3 con Simpson 3/8.
- **$n = 1$:** único caso donde se usa la regla del trapecio, ya que degrada la precisión.

### ¿Qué ventajas tiene frente al método de trapecios?
- **Precisión uniforme:** al combinar **Simpson 1/3 y Simpson 3/8** —ambas de orden global $O(h^4)$— se mantiene alta precisión en todo $[a, b]$ sin introducir el error $O(h^2)$ del trapecio.
