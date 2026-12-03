# Unidad 7: Ecuaciones diferenciales ordinarias

## 1. Ecuaciones diferenciales ordinarias: definiciones básicas

### ¿Qué es una ecuación diferencial ordinaria (EDO) y qué es su orden?
Una **ecuación diferencial ordinaria (EDO) de orden $n$** relaciona la variable independiente $x$, la función buscada $y = f(x)$ y sus derivadas hasta el orden $n$ ($y', y'', y''', \dots, y^{(n)}$):

$$F\left(x, y, y', y'', \dots, y^{(n)}\right) = 0$$

- **Significado de cada palabra:** **ecuación** (igualdad cuya incógnita es una **función** $y = f(x)$, no un número), **diferencial** (contiene **derivadas** de la función buscada) y **ordinaria** (existe **una sola variable independiente**; con más de una, serían *ecuaciones en derivadas parciales*).
- **Orden:** orden de la **derivada superior** de la función incógnita que aparece en la ecuación (ej.: $y'' + y = 0$ es de orden 2; $y' = y$ es de orden 1).

En los métodos numéricos se trabaja principalmente con EDOs de primer orden y primer grado en forma explícita:

$$y' = f(x; y)$$

> **Nota para el oral:** Toda EDO de orden $n > 1$ de la forma $\frac{d^n y}{dx^n} = f(x; y; y'; \dots; y^{(n-1)})$ puede transformarse en un **sistema de $n$ ecuaciones diferenciales de primer orden** sustituyendo las $n-1$ derivadas por nuevas variables dependientes.

### ¿Qué diferencia hay entre solución general y solución particular?
Toda función $y = f(x)$ que verifica $F(x, y, y', \dots, y^{(n)}) = 0$ es una **solución** de la ecuación diferencial.

| Concepto | Definición | Característica clave |
| :--- | :--- | :--- |
| **Solución general** | Familia de **todas** las funciones que verifican la ecuación diferencial. | Para una EDO de orden $n$, depende de **$n$ constantes arbitrarias**. |
| **Solución particular** | **Cualquiera** de las funciones individuales que verifican la ecuación. | Se obtiene al fijar valores específicos a las constantes arbitrarias mediante condiciones adicionales. |

*Ejemplo:* Para $y'x + y = 0$, la solución general es $y(x) = \frac{C}{x}$ ($C$ constante arbitraria); cada valor de $C$ define una solución particular.

### ¿Qué es un problema de Cauchy? ¿Y un problema de contorno?
Imponiendo **$n$ condiciones adicionales** sobre la solución general de una EDO de orden $n$ se determina una única solución particular:

1. **Problema de Cauchy (valores iniciales):** las $n$ condiciones se imponen sobre la función y sus derivadas **en un mismo punto $x_0$** (una por cada orden de derivación de $0$ a $n-1$):
   $$\begin{cases} F\left(x, y, y', \dots, y^{(n)}\right) = 0 \\ y(x_0) = y_0 \\ y'(x_0) = y_1 \\ \vdots \\ y^{(n-1)}(x_0) = y_{n-1} \end{cases}$$
   *Ejemplo:* $\begin{cases} y''(x) + y = 0 \\ y(0) = 0 \\ y'(0) = 3 \end{cases} \implies y(x) = 3\operatorname{sen}(x)$ (de la solución general $y(x) = C_1\operatorname{sen}(x) + C_2\cos(x)$).

2. **Problema de contorno:** las $n$ condiciones se imponen exclusivamente sobre la función solución **en $n$ puntos distintos** (sin condiciones sobre sus derivadas):
   $$\begin{cases} F\left(x, y, y', \dots, y^{(n)}\right) = 0 \\ y(x_0) = y_0 \\ y(x_1) = y_1 \\ \vdots \\ y(x_{n-1}) = y_{n-1} \end{cases}$$
   *Ejemplo:* $\begin{cases} y''(x) + y = 0 \\ y(0) = 1 \\ y\left(\frac{\pi}{2}\right) = 0 \end{cases} \implies y(x) = \cos(x)$.

### ¿Cuándo es necesario resolverlas numéricamente?
- **Integración exacta imposible:** en $y' = f(x; y)$ cuando $y'$ depende de $x$ y de la propia función desconocida $y$, y se buscan valores numéricos de $y$ con una aproximación preestablecida prescindiendo de la expresión analítica $y = y(x)$.
- **Solución exacta poco práctica:** cuando las expresiones analíticas resultan implícitas o intratables.
- **Gran cantidad de pasos:** cuando el volumen de cálculo exige el uso de computadoras.

---

## 2. Método de Euler

Consideramos el problema de valor inicial:
$$y' = f(x; y), \qquad y(x_0) = y_0$$

### ¿Cuál es su interpretación geométrica?
- **En el plano $(x, y')$:** como $y = y(x)$, resulta $y' = f[x; y(x)] = F(x)$. La variación $y_1 - y_0$ entre $x_0$ y $x_1 = x_0 + h$ es el **área bajo la curva $y'$** en $[x_0, x_1]$, la cual se aproxima mediante un **rectángulo** $A_1$ de base $h = x_1 - x_0$ y altura constante $y'_0 = f(x_0; y_0)$.
- **En el plano $(x, y)$:** avanzar desde $(x_i, y_i)$ hasta $x_{i+1} = x_i + h$ con pendiente constante $y'_i$ equivale a seguir la **recta tangente** en $(x_i, y_i)$, aproximando la curva solución exacta $y = y(x)$ mediante una **poligonal**.

### ¿Cómo se deduce la fórmula (área bajo $y'$)?
Integrando entre $x_0$ y $x_1 = x_0 + h$:
$$\int_{x_0}^{x_1} y'\,dx \cong A_1$$

Aproximando el área $A_1$ por el rectángulo de altura $y'_0 = f(x_0; y_0)$ y base $h = x_1 - x_0$:
$$[y]_{x_0}^{x_1} \cong y'_0\,(x_1 - x_0)$$
$$y(x_1) - y(x_0) = y_1 - y_0 \cong y'_0\,h$$

Despejando $y_1$:
$$y_1 = y_0 + y'_0\,h$$

*(Equivale a reemplazar la derivada por la diferencia finita hacia adelante $y'_0 \approx \frac{y_1 - y_0}{h}$).*

Con $y_1$ se calcula $y'_1 = f(x_1; y_1)$ para obtener $y_2 = y_1 + y'_1\,h$, y generalizando resulta la **fórmula de integración hacia adelante de Euler**:
$$y_{n+1} = y_n + y'_n\,h = y_n + f(x_n; y_n)\,h$$

### ¿Qué relación tiene con la serie de Taylor? ¿Cuál es el error por paso?
Desarrollando $y_{n+1} = y(x_n + h)$ en serie de Taylor alrededor de $x_n$:
$$y_{n+1} = y_n + y'_n\,h + \frac{y''_n}{2!}\,h^2 + \frac{y'''_n}{3!}\,h^3 + \dots$$

La fórmula de Euler retiene únicamente los **dos primeros términos** de la serie y desprecia los términos con $h^2$ y potencias superiores. Por lo tanto, el **error por truncamiento en cada paso** (error local) es:
$$E = O(h^2)$$
Para mantener este error acotado, el paso $h$ debe elegirse lo más pequeño posible.

### ¿Por qué se dice que empieza por sí mismo? ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** empieza por sí mismo (solo requiere $(x_0; y_0)$); muy simple de implementar; bajo costo computacional (una evaluación de $f$ por paso); aceptable en intervalos cortos.
- **Limitaciones:** poca precisión ($E = O(h^2)$); si $h$ es grande, la propagación de errores invalida rápidamente los resultados tras pocos pasos.

---

## 3. Método modificado de Euler

### ¿En qué consiste el esquema predictor-corrector?
Supera la baja precisión de Euler combinando dos etapas en cada paso:
1. **Predicción:** estima un valor provisorio de $y_{i+1}$ con la fórmula de Euler (área rectangular).
2. **Corrección:** con ese valor estima la pendiente en $x_{i+1}$ y recalcula $y_{i+1}$ aproximando el área bajo $y'$ mediante un **trapecio** (promedio de pendientes inicial y final), refinando el resultado iterativamente.

### ¿Cómo se deducen las ecuaciones de predicción y de corrección (área trapecial)?
Partiendo de $(x_0; y_0)$ donde $y'_0 = f(x_0; y_0)$:

1. **Ecuación de predicción:** se aplica Euler para obtener el *valor de predicción* $P(y_1)$:
   $$P(y_1) = y_0 + y'_0\,h$$
   Aquí $y'_0\,h$ es el área rectangular $A_1$, que difiere del área real bajo $y'$.

2. **Pendiente predicha:** sustituyendo $P(y_1)$ en $y' = f(x; y)$ se aproxima la derivada en $x_1$:
   $$P(y'_1) = f\big(x_1;\; P(y_1)\big)$$

3. **Ecuación de corrección (área trapecial):** se aproxima el área bajo $y'$ en $[x_0, x_1]$ con un **trapecio** de bases $y'_0$ y $P(y'_1)$ y altura $h$:
   $$A_{\text{trap}} = \frac{y'_0 + P(y'_1)}{2}\,h$$
   Sumando esta área a $y_0$ se obtiene el valor corregido:
   $$C(y_1) = y_0 + \frac{y'_0 + P(y'_1)}{2}\,h$$

### ¿Cuál es el proceso iterativo y el criterio de parada?
El valor corregido $C(y_1)$ permite recalcular $C(y'_1) = f[x_1; C(y_1)]$ y volver a corregir $y_1$. Para cualquier paso $i \to i+1$, el algoritmo es:

$$\begin{aligned}
\text{(a)}\quad & P(y_{i+1}) = y_i + y'_i\,h \\
\text{(b)}\quad & P(y'_{i+1}) = f\big[x_{i+1};\; P(y_{i+1})\big] \\
\text{(c)}\quad & C(y_{i+1}) = y_i + \frac{y'_i + P(y'_{i+1})}{2}\,h \\
\text{(d)}\quad & C(y'_{i+1}) = f\big[x_{i+1};\; C(y_{i+1})\big] \\
\text{(e)}\quad & C(y_{i+1}) = y_i + \frac{y'_i + C(y'_{i+1})}{2}\,h
\end{aligned}$$

- **Criterio de parada:** las ecuaciones **(d)** y **(e)** se iteran hasta que dos aproximaciones consecutivas difieran en menos de una tolerancia $E > 0$ prefijada:
  $$\left| C(y_{i+1})^{(k+1)} - C(y_{i+1})^{(k)} \right| < E$$
- **Clasificación:** método **predictor-corrector** que **empieza por sí mismo** para problemas de valores iniciales.

### ¿Cuál es el error por paso? ¿Qué mejora respecto de Euler?
- El error por truncamiento en cada paso es de orden:
  $$E = O(h^3)$$
- **Mejora respecto de Euler:** gana un orden de precisión completo ($O(h^3)$ frente a $O(h^2)$), ya que el promedio de pendientes en ambos extremos (regla del trapecio) compensa gran parte de la curvatura ignorada por Euler.

### Ejemplo
Resolver un paso de $y' = \dfrac{6x^2}{y}$ con $x_0 = 4$, $y_0 = 16$ y $h = 0{,}1$ (llevando a $x_1 = 4{,}1$):

1. **Pendiente inicial:** $y'_0 = \frac{6 \cdot 4^2}{16} = \frac{96}{16} = 6$.
2. **Predicción (Euler):**
   $$P(y_1) = 16 + 6 \cdot 0{,}1 = 16{,}6$$
   *(Este sería el resultado final de Euler simple).*
3. **Pendiente predicha:**
   $$P(y'_1) = \frac{6 \cdot (4{,}1)^2}{16{,}6} = \frac{100{,}86}{16{,}6} \approx 6{,}075904$$
4. **Primera corrección:**
   $$C(y_1)^{(1)} = 16 + \frac{6 + 6{,}075904}{2} \cdot 0{,}1 \approx 16{,}603795$$
5. **Segunda corrección (iteración):**
   $$C(y'_1)^{(1)} = \frac{100{,}86}{16{,}603795} \approx 6{,}074515$$
   $$C(y_1)^{(2)} = 16 + \frac{6 + 6{,}074515}{2} \cdot 0{,}1 \approx 16{,}603726$$

Como $\left|16{,}603726 - 16{,}603795\right| = 0{,}000069 < 0{,}0001$, el proceso se detiene.
*(Comparación: la solución exacta es $y(x) = 2x^{3/2}$, que en $x = 4{,}1$ vale $16{,}603734$; Euler simple daba $16{,}600000$ y Euler modificado logra $16{,}603726$).*

---

## 4. Método de Runge-Kutta

### ¿En qué consiste la metodología? ¿Qué son los $k_i$ y qué indica el orden?
Dada $y' = f(x; y)$, la **metodología de Runge-Kutta** abarca todo algoritmo con la fórmula de recurrencia:
$$y_{i+1} = y_i + a_1 k_1 + a_2 k_2 + \dots + a_n k_n$$
donde $a_i, p, q$ son constantes y los $k_i$ toman la forma:
$$\begin{aligned}
k_1 &= h\,f(x_i;\; y_i) \\
k_2 &= h\,f(x_i + p_1 h;\; y_i + q_{11} k_1) \\
k_3 &= h\,f(x_i + p_2 h;\; y_i + q_{21} k_1 + q_{22} k_2) \\
&\;\;\vdots \\
k_n &= h\,f(x_i + p_{n-1} h;\; y_i + q_{n-1,1} k_1 + \dots + q_{n-1,n-1} k_{n-1})
\end{aligned}$$

- **¿Qué son los $k_i$?** Cada $k_i$ es una evaluación funcional de $f$ multiplicada por $h$ (incremento estimado de $y$ a partir de la pendiente en un punto intermedio de $[x_i, x_i+h]$); la recurrencia de $k_1$ en $k_2$, $k_2$ en $k_3$, etc., los hace computacionalmente eficientes.
- **¿Qué indica el orden?** El valor de **$n$** establece el **orden** del método (hasta qué potencia de $h$ coincide con la serie de Taylor).
- **Inicio:** empiezan por sí mismos (solo necesitan $(x_0; y_0)$).

### ¿Cómo se obtiene el de primer orden?
Haciendo $n = 1$ en la expresión general:
$$y_{i+1} = y_i + a_1 k_1, \qquad k_1 = h\,f(x_i; y_i) = h\,y'_i$$
Tomando $a_1 = 1$, resulta:
$$y_{i+1} = y_i + h\,y'_i$$
que coincide exactamente con el **método de Euler**.

### ¿Cómo se deduce el de segundo orden (comparación con Taylor, sistema indeterminado)?
Para $n = 2$, se parte de:
$$y_{i+1} = y_i + a_1 k_1 + a_2 k_2$$
con:
$$k_1 = h\,f(x_i; y_i), \qquad k_2 = h\,f(x_i + p_1 h;\; y_i + q_{11} k_1)$$

Se determinan $a_1, a_2, p_1, q_{11}$ igualando la fórmula al desarrollo de Taylor en $(x_i; y_i)$ hasta el término en $h^2$:

1. **Desarrollo de Taylor de $y_{i+1}$:**
   $$y_{i+1} = y_i + h\,y'_i + \frac{h^2}{2!}\,y''_i + \dots$$
   Por diferencial total de la función compuesta $y' = f(x; y)$ con $y = y(x)$:
   $$y'_i = f(x_i; y_i), \qquad y''_i = \frac{dy'}{dx} = \frac{\partial f(x_i; y_i)}{\partial x} + \frac{\partial f(x_i; y_i)}{\partial y}\,f(x_i; y_i)$$
   Sustituyendo en Taylor:
   $$y_{i+1} = y_i + h\,f(x_i; y_i) + \frac{h^2}{2!}\left[\frac{\partial f(x_i; y_i)}{\partial x} + \frac{\partial f(x_i; y_i)}{\partial y}\,f(x_i; y_i)\right] + \dots \quad (*)$$

2. **Desarrollo de Taylor de $k_2$ (función de dos variables):**
   Aplicando Taylor para dos variables $f(x_i + b;\; y_i + c)$ con $b = p_1 h$ y $c = q_{11} k_1$:
   $$k_2 = h\left\{f(x_i; y_i) + p_1 h\,\frac{\partial f(x_i; y_i)}{\partial x} + q_{11} k_1\,\frac{\partial f(x_i; y_i)}{\partial y} + O(h^2)\right\}$$

3. **Sustitución en $y_{i+1} = y_i + a_1 k_1 + a_2 k_2$:**
   Reemplazando $k_1 = h\,f(x_i; y_i)$ y los primeros términos de $k_2$:
   $$y_{i+1} = y_i + (a_1 + a_2)\,h\,f(x_i; y_i) + a_2 h^2 \left[p_1\,\frac{\partial f(x_i; y_i)}{\partial x} + q_{11}\,\frac{\partial f(x_i; y_i)}{\partial y}\,f(x_i; y_i)\right] \quad (**)$$

4. **Comparación término a término entre $(*)$ y $(**)$:**
   Igualando coeficientes se obtiene un sistema indeterminado de grado uno (**3 ecuaciones con 4 incógnitas**):
   $$\begin{cases} a_1 + a_2 = 1 \\ a_2 p_1 = \dfrac{1}{2} \\ a_2 q_{11} = \dfrac{1}{2} \end{cases}$$

Asignando un valor arbitrario a una incógnita se obtiene una familia de métodos de 2do orden. La **mayor precisión** se alcanza con $a_1 = \frac{1}{2}$, lo que arroja:
$$a_1 = \frac{1}{2}, \qquad a_2 = \frac{1}{2}, \qquad p_1 = 1, \qquad q_{11} = 1$$
Resultando el **método de Runge-Kutta de segundo orden**:
$$y_{i+1} = y_i + \frac{1}{2}(k_1 + k_2), \qquad k_1 = h\,f(x_i; y_i), \qquad k_2 = h\,f(x_i + h;\; y_i + k_1)$$
*(Equivale al método modificado de Euler cuando se omiten las iteraciones sucesivas en cada paso).*

### ¿Cuáles son las fórmulas de tercer y cuarto orden? ¿Cómo se interpretan las pendientes?
Siguiendo el mismo procedimiento hasta $h^3$ o $h^4$:

- **Runge-Kutta de 3er orden** ($n=3$, sistema de 6 ecuaciones con 8 incógnitas):
  $$y_{i+1} = y_i + \frac{1}{6}(k_1 + 4k_2 + k_3)$$
  $$\begin{aligned}
  k_1 &= h\,f(x_i;\; y_i) \\
  k_2 &= h\,f\left(x_i + \frac{h}{2};\; y_i + \frac{k_1}{2}\right) \\
  k_3 &= h\,f(x_i + h;\; y_i - k_1 + 2k_2)
  \end{aligned}$$

- **Runge-Kutta de 4to orden** ($n=4$, el más utilizado en la práctica):
  $$y_{i+1} = y_i + \frac{1}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$
  $$\begin{aligned}
  k_1 &= h\,f(x_i;\; y_i) \\
  k_2 &= h\,f\left(x_i + \frac{h}{2};\; y_i + \frac{k_1}{2}\right) \\
  k_3 &= h\,f\left(x_i + \frac{h}{2};\; y_i + \frac{k_2}{2}\right) \\
  k_4 &= h\,f(x_i + h;\; y_i + k_3)
  \end{aligned}$$

**Interpretación de las pendientes:**
- **RK2:** $k_1/h$ es la pendiente inicial $(x_i, y_i)$ y $k_2/h$ la pendiente estimada al final $(x_i+h, y_i+k_1)$ (dos áreas rectangulares bajo $y'$ cuyo promedio aproxima la integral).
- **RK4:** $k_1/h$ evalúa la pendiente al inicio ($x_i$); $k_2/h$ y $k_3/h$ dan dos estimaciones sucesivas de la pendiente en el punto medio ($x_i + h/2$) usando $k_1$ y $k_2$ respectivamente; y $k_4/h$ evalúa la pendiente al final ($x_i + h$) usando $k_3$. La fórmula $\frac{1}{6}(k_1 + 2k_2 + 2k_3 + k_4)$ realiza un **promedio ponderado** dando doble peso al punto medio.

### ¿Qué error tiene cada orden?
- **1er orden (Euler):** $E = O(h^2)$
- **2do orden:** $E = O(h^3)$
- **3er orden:** $E = O(h^4)$
- **4to orden:** $E = O(h^5)$
- **General (orden $n$):** $E = O(h^{n+1})$

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** empiezan por sí mismos; permiten alcanzar teóricamente cualquier precisión aumentando $n$; fáciles de programar (RK4 es estándar en ingeniería); se extienden directamente a sistemas de EDOs y EDOs de orden superior.
- **Limitaciones:** requieren evaluar $f(x; y)$ varias veces por paso en puntos cercanos, resultando **más lentos** que métodos multipaso de igual orden (Milne, Hamming); además, es **difícil estimar el error por paso** en soluciones intermedias de orden superior.

---

## 5. Método de Milne

### ¿Qué significa que no empiece por sí mismo? ¿Cómo se obtienen los valores iniciales?
Los métodos que **no empiezan por sí mismos** (multipaso) requieren conocer **más de un punto previo** (en general 3, 4 o más) para iniciar la integración.

El **método de Milne** necesita **cuatro valores iniciales**: $y_0, y_1, y_2, y_3$ (y sus derivadas $y'_0, y'_1, y'_2, y'_3$). Dado $(x_0; y_0)$, los puntos $y_1, y_2, y_3$ se obtienen previamente mediante **serie de Taylor** alrededor de $x_0$ (si se conocen las derivadas sucesivas) o **Runge-Kutta** (típicamente RK4, por empezar por sí mismo y tener alta precisión).

### ¿Cómo se deducen la ecuación de predicción (parábola) y la de corrección (Simpson)?
Sea $y' = f(x; y)$. Se divide el arco de $y'(x)$ entre $x_{i-3}$ y $x_{i+1}$ en **cuatro franjas** de amplitud $h$.

#### 1. Ecuación de predicción (parábola de 2do grado)
Se aproxima el área bajo $y'$ sobre las cuatro franjas mediante una **parábola de segundo grado** $y' = ax^2 + bx + c$ que pasa por $(x_{i-2}, y'_{i-2})$, $(x_{i-1}, y'_{i-1})$ y $(x_i, y'_i)$.

Trasladando el eje de ordenadas a $x_{i-1}$, las abscisas pasan a ser $-h$, $0$ y $h$, y el intervalo de integración va de $-2h$ a $2h$:
$$A = \int_{-2h}^{2h} (ax^2 + bx + c)\,dx = \left[\frac{a x^3}{3} + \frac{b x^2}{2} + c x\right]_{-2h}^{2h} = \frac{16}{3}a h^3 + 4 c h$$
*(El término $bx$ es impar y su integral entre $-2h$ y $2h$ es nula).*

Imponiendo el paso por $(-h; y'_{i-2})$, $(0; y'_{i-1})$ y $(h; y'_i)$:
$$\begin{cases} y'_{i-2} = ah^2 - bh + c \\ y'_{i-1} = c \\ y'_i = ah^2 + bh + c \end{cases}$$
De la segunda ecuación: $c = y'_{i-1}$. Sumando la primera y la tercera (se cancela $b$) y sustituyendo $c$:
$$y'_i + y'_{i-2} = 2ah^2 + 2y'_{i-1} \implies a = \frac{y'_i - 2y'_{i-1} + y'_{i-2}}{2h^2}$$

Sustituyendo $a$ y $c$ en $A$:
$$\begin{aligned}
A &= \frac{16}{3}h^3 \left(\frac{y'_i - 2y'_{i-1} + y'_{i-2}}{2h^2}\right) + 4h\,y'_{i-1} \\
  &= \frac{8h}{3}(y'_i - 2y'_{i-1} + y'_{i-2}) + 4h\,y'_{i-1} \\
  &= \frac{8h}{3}y'_i + \left(-\frac{16h}{3} + \frac{12h}{3}\right)y'_{i-1} + \frac{8h}{3}y'_{i-2} \\
  &= \frac{4}{3}h\left[2y'_i - y'_{i-1} + 2y'_{i-2}\right]
\end{aligned}$$

Como $y_{i+1} - y_{i-3} \approx A$, resulta la **ecuación de predicción de Milne**:
$$P(y_{i+1}) = y_{i-3} + \frac{4}{3}h\left[2y'_i - y'_{i-1} + 2y'_{i-2}\right]$$

#### 2. Ecuación de corrección (regla de Simpson)
Con $P(y_{i+1})$ y su derivada $P(y'_{i+1}) = f\big(x_{i+1}; P(y_{i+1})\big)$, se corrige integrando sobre las últimas **dos franjas** $[x_{i-1}, x_{i+1}]$ mediante la **regla de Simpson**:
$$C(y_{i+1}) = y_{i-1} + \frac{h}{3}\left[y'_{i-1} + 4y'_i + P(y'_{i+1})\right]$$

### ¿Cuál es el procedimiento paso a paso?
1. Calcular $y_0, y_1, y_2, y_3$ (por Taylor o Runge-Kutta) y sus derivadas $y'_0, y'_1, y'_2, y'_3$ con $y' = f(x; y)$.
2. Con $i = 3$ (para hallar $y_4$), calcular $P(y_{i+1})$ con la ecuación de predicción.
3. Evaluar la derivada predicha: $P(y'_{i+1}) = f\big(x_{i+1}; P(y_{i+1})\big)$.
4. Calcular $C(y_{i+1})$ con la ecuación de corrección (Simpson).
5. Evaluar $C(y'_{i+1}) = f\big(x_{i+1}; C(y_{i+1})\big)$ e iterar la ecuación de corrección hasta que dos valores consecutivos de $C(y_{i+1})$ difieran en menos de un error $E$ prefijado.
6. Avanzar al siguiente punto ($i \leftarrow i+1$) y repetir desde el paso 2.

### ¿Cómo se acota el error?
El error por truncamiento de las ecuaciones de Milne es:
$$E = -\frac{1}{90}\,h^5\,f^{IV}(\theta), \qquad x_{i-3} < \theta < x_{i-1}$$
Como $\theta$ es desconocido, el error **se acota** tomando el máximo de la derivada cuarta en el intervalo:
$$|E| \le \frac{1}{90}\,h^5\,\max_{\theta \in [x_{i-3},\,x_{i-1}]} \left|f^{IV}(\theta)\right|$$

### ¿Qué ventajas y limitaciones tiene? ¿Cómo se generaliza?
- **Ventajas:** menor tiempo de procesamiento que RK4 (con el mismo orden $O(h^5)$) y estimación del error más sencilla y precisa.
- **Limitaciones:** no empieza por sí mismo; en intervalos muy largos puede presentar **inestabilidad** (en cuyo caso se recurre al método de Hamming).
- **Generalización (6 franjas):** usar más franjas aumenta la precisión a costa de más puntos iniciales:
  $$P(y_{i+1}) = y_{i-5} + \frac{3}{10}h\left[11y'_{i-4} - 14y'_{i-3} + 26y'_{i-2} - 14y'_{i-1} + 11y'_i\right]$$
  $$C(y_{i+1}) = y_{i-3} + \frac{2}{45}h\left[7y'_{i-3} + 32y'_{i-2} + 12y'_{i-1} + 32y'_i + 7P(y'_{i+1})\right]$$
  con cota de error:
  $$E \le \left|-\frac{8}{945}\,h^7\,f^{VII}(\theta)\right|, \qquad x_{i-5} < \theta < x_{i-2}$$

---

## 6. Estabilidad de los métodos

### ¿Qué son el error local y el error total?
- **Paso:** conjunto de operaciones aritméticas y decisiones lógicas destinadas a calcular el valor de la variable en un punto del intervalo.
- **Error local:** error por paso introducido en ese paso específico de la integración.
- **Error total:** diferencia entre el valor verdadero y el calculado en un paso particular; depende tanto de los errores locales como de la **propagación** de los errores de pasos previos.

### ¿Cuándo un método es estable? ¿Y relativamente estable?
Sea la EDO $y' = f(x; y)$ y sea $f_y = \frac{\partial f}{\partial y}$:

- **Método estable:** al integrar una EDO con $f_y < 0$, el **error total tiende a disminuir en magnitud** conforme progresa la integración.
- **Método relativamente estable:** la **velocidad de crecimiento del error total** es **menor** que la velocidad de crecimiento del valor absoluto de la solución.

> Ambos conceptos son **independientes**: la estabilidad no implica estabilidad relativa, ni la estabilidad relativa invalida la estabilidad.

### ¿Cómo se comporta el error según el signo de $f_y$?
- **$f_y < 0$:** la solución tiende asintóticamente a un valor estable o a cero (ej.: $y = A e^{-x}$). Un método estable hace disminuir la magnitud del error total; si además interesa la precisión cerca de cero, se requiere **estabilidad relativa**, es decir, que el error total disminuya más rápido que la solución (si $y = A e^{-x}$ y $E = B e^{-mx}$, debe cumplirse **$m > 1$**).
- **$f_y > 0$:** **no se define estabilidad absoluta** porque tanto la solución (ej.: $y = A e^x$) como el error total crecen exponencialmente ($E = B e^{mx}$). En rangos extendidos se exige **estabilidad relativa** (**$m < 1$**), para que el error total crezca más lento que la solución.

*Nota práctica:* Con $h$ suficientemente pequeño la propagación no suele ser un problema en intervalos cortos, pero en **intervalos muy grandes** son indispensables métodos estables o relativamente estables (como **Hamming**, estable y relativamente estable para $f_y < 0$ con $h < \frac{0{,}75}{|f_y|}$, y relativamente estable para $f_y > 0$ con $h < \frac{0{,}4}{f_y}$).

---

## 7. Análisis del error

El objetivo primordial del análisis del error es **controlar el error total**.

### ¿Cuáles son las fuentes del error total? ¿Cómo depende cada error del tamaño del paso?
El error total en cualquier paso proviene de tres fuentes (además de posibles **errores inherentes** en los datos iniciales):
- **Error por redondeo:** depende de la precisión del soporte de la computadora; es **independiente de $h$** en cada operación, pero **aumenta proporcionalmente al número de pasos** (a menor $h$, más pasos y mayor redondeo acumulado).
- **Error por truncamiento:** propio de cada paso y **función directa de $h$** según el orden del método ($O(h^n)$ o $O(h^{n+1})$); disminuye al reducir $h$.
- **Error acumulado:** propagación de los errores de pasos anteriores.

### ¿Cómo se controla el error total? ¿Por qué no conviene un paso demasiado pequeño?
- **Control del error total:** la única forma de controlarlo por paso es **controlar el error por truncamiento** (mediante el orden del método y el tamaño de $h$); al reducirse el truncamiento por paso, disminuye el error total.
- **Por qué no conviene un $h$ demasiado pequeño:** primero, si los datos iniciales tienen **errores inherentes**, carece de sentido calcular con mayor precisión que la justificada por los datos; segundo, un $h$ excesivamente pequeño multiplica el **número de pasos**, aumentando el **error por redondeo acumulado** y el tiempo de procesamiento, lo que puede empeorar el error total.

---

## 8. Selección de un método de integración

### ¿Qué criterios se consideran para elegir un método?
Para elegir el método adecuado se evalúan: la **longitud del intervalo de integración** (corto, intermedio, largo, muy grande), el **error por truncamiento por paso** admisible, la **estabilidad** y acumulación de errores, y el **tiempo de procesamiento**.

### ¿Qué método conviene en intervalos cortos? ¿Y en intervalos largos? ¿Cuándo se prefiere Runge-Kutta de cuarto orden?
| Situación | Método recomendado | Fundamento |
| :--- | :--- | :--- |
| **Intervalo relativamente corto** | **Euler** o **Euler modificado** | La estabilidad difícilmente sea un problema; un método simple es aceptable. |
| **Intervalo intermedio** | **Euler modificado** o **Runge-Kutta de orden 3** | Se consideran la acumulación del error y el tiempo de procesamiento, pero ninguno es factor crítico. |
| **Intervalo largo** (gran número de pasos) | **Milne** o **Hamming** | El error por truncamiento por paso debe mantenerse pequeño con menor tiempo de cálculo que RK4. |
| **Intervalo muy grande** | **Hamming** (con $h$ estable) + análisis de error por paso | Garantiza estabilidad y estabilidad relativa a lo largo de muchos pasos. |
| **Se busca error por truncamiento pequeño sin importar el tiempo de procesamiento** | **Runge-Kutta de 4to orden (RK4)** | Ofrece $E = O(h^5)$, empieza por sí mismo y es simple de programar, aunque evalúa $f$ cuatro veces por paso. |
