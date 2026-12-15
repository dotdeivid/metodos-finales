# Unidad 3: Raíces de Ecuaciones

## 1. Raíces de ecuaciones

### ¿Qué es una raíz de $f(x) = 0$?
Dada una ecuación de la forma: $f(x) = 0$, donde $f(x)$ es una función de variable real $x$ con coeficientes reales, resolverla consiste en hallar los valores de $x$ —llamados **raíces**— que la anulan ($f(r) = 0$).

- **Interpretación gráfica:** abscisa ($x$) donde la curva $y = f(x)$ corta al eje $x$.

### ¿Cuándo no existen métodos exactos? (Ecuaciones algebraicas · trascendentes)
El álgebra provee fórmulas exactas solo para polinomios hasta grado 4 inclusive. Para grados mayores o para **ecuaciones trascendentes** (ej. $\ln x^2 - 1 = 0$ o $e^{-0{,}2x}\sin(3x - 0{,}5) = 0$), se requieren métodos numéricos que aproximen las raíces.

---

## 2. Etapas de resolución

### Acotación · Separación · Aproximación: ¿En qué consiste cada una?
Para resolver numéricamente $f(x) = 0$, se siguen tres etapas en orden:

1. **Acotación:** determinar un intervalo abierto (**intervalo de acotación**) que contenga todas las raíces de interés.
2. **Separación:** particionar el intervalo de acotación en subintervalos cerrados con **una única raíz** en cada uno.
3. **Aproximación:** calcular el valor numérico de cada raíz separada con la precisión preestablecida (mediante métodos generales para ecuaciones algebraicas y trascendentes, o especiales para algebraicas).

### ¿Por qué es fundamental separar las raíces?
Porque muchos métodos numéricos solo garantizan convergencia o detectan una raíz si el intervalo contiene **una única raíz** (un número par de raíces dentro de un mismo intervalo oculta el cambio de signo y puede hacer que se salteen raíces).

---

## 3. Comportamiento de las ecuaciones

### ¿Qué establecen los teoremas sobre el signo de $f$ en los extremos de un intervalo, la monotonía y las raíces de $f'$?
Sea $f(x)$ **continua** en $(a; b)$ y sea $AB$ su arco en coordenadas cartesianas:

### Caso I: Signos distintos en los extremos
> *Si $f(x)$ tiene distintos signos en $a$ y $b$, se anula **por lo menos una vez** en $(a; b)$ y, en general, un **número impar de veces**.*

![Comportamiento de las ecuaciones — Figura 4.1 (pág. 12)](../imagenes/u3_pag12-12.png)

- **Interpretación (Figura 4.1):** $A$ está por debajo del eje $x$ ($f(a) < 0$) y $B$ por encima ($f(b) > 0$). Al ser continua y cambiar de signo, la curva cruza el eje $x$ al menos una vez (en el dibujo, **3 veces**, un número impar).

---

### Caso II: Igual signo en los extremos
> *Si $f(x)$ tiene igual signo en $a$ y $b$, o bien se anula un **número par de veces** en $(a; b)$, o bien **no tiene ninguna raíz** en el intervalo.*

![Comportamiento de las ecuaciones — Figura 4.2 (pág. 14)](../imagenes/u3_pag14-14.png)

- **Interpretación (Figura 4.2):** en $(a; b)$, $f(a) > 0$ y $f(b) > 0$ y la curva cruza al eje $x$ **4 veces** (cantidad par). En $(c; d)$, ambos extremos también son positivos pero la curva queda por encima del eje $x$ (**0 raíces**). Igual signo en los extremos **no garantiza** ausencia de raíces.

---

### Caso III: Función monótona en $(a; b)$
> *Si $f(x)$ es **monótona creciente** o **monótona decreciente** en $(a; b)$ ($f'(x)$ mantiene un mismo signo en todo el intervalo):*
> - $\operatorname{sg} f(a) \neq \operatorname{sg} f(b) \implies$ existe **una única raíz** $r$ de $f(x) = 0$.
> - $\operatorname{sg} f(a) = \operatorname{sg} f(b) \implies$ **con seguridad no hay ninguna raíz**.

![Comportamiento de las ecuaciones — Figura 4.3 (pág. 16)](../imagenes/u3_pag16-16.png)

- **Interpretación (Figura 4.3):** **(1)** creciente con signos opuestos ($f(a) < 0 < f(b)$) corta **1 vez**; **(2)** decreciente con signos opuestos ($f(a) > 0 > f(b)$) corta **1 vez**; **(3)** decreciente con igual signo positivo ($f(a), f(b) > 0$) **no tiene raíces**; **(4)** igual signo negativo ($f(a), f(b) < 0$) queda por debajo del eje $x$ **sin raíces**.

---

### Caso IV: Entre raíces consecutivas de $f'(x)$
> *Entre cada par de raíces consecutivas de $f'(x)$, $f(x)$ es monótona; aplicando el Caso III, en cada subintervalo tiene **una sola raíz o ninguna**.*

![Comportamiento de las ecuaciones — Figura 4.4 (pág. 18)](../imagenes/u3_pag18-18.png)

- **Interpretación (Figura 4.4):** al particionar $(a; b)$ por sus puntos críticos ($f'(x) = 0$, tangente horizontal), cada tramo monótono corta al eje $x$ a lo sumo una vez (ej. raíz simple en $a_2$; entre $a_3$ y $a_4$ decrece sobre el eje sin raíces).

### ¿Qué es una raíz múltiple? ¿Y un punto de ensilladura?
- **Raíz múltiple ($a_6$):** Punto donde se anula simultaneamente la función y su derivada $f(x_0) = f'(x_0) = 0$.
- **Punto de ensilladura ($a_8$):** Punto donde la tangente es horizontal $f'(x_0) = 0$, pero la función conserva su crecimiento o decrecimiento antes y después.

---

## 4. Métodos gráficos

### ¿Cómo se estima la raíz gráficamente?
- **Gráfica directa de $f(x)$:** se tabula y traza $y = f(x)$; la raíz es la abscisa de corte con el eje $x$.
- **Método de las dos curvas:** se reescribe $f(x) = 0$ como $f_1(x) = f_2(x)$ y se lee la abscisa de intersección.

### ¿Qué ventajas y limitaciones tiene?
- **Ventajas:** visual e intuitivo; da una comprensión global para **acotar y separar raíces**, detectar raíces múltiples o discontinuidades, y obtener buenas estimaciones iniciales ($x_0$) para métodos abiertos como Newton-Raphson.
- **Limitaciones:** **baja precisión** (depende de la escala y el paso de tabulación) y poco práctico para automatizar o lograr varias cifras exactas.

## 4. Tanteos y criterios de detención

### ¿En qué consiste el método de tanteos?
Método elemental de búsqueda directa para localizar raíces:
1. Evaluar $f(x)$ con un incremento fijo hasta detectar un **cambio de signo** (indica que se atravesó una raíz).
2. Retroceder al último $x$ previo al cambio de signo y repetir el recorrido con un **incremento menor**.
3. Reiterar con incrementos cada vez más chicos hasta alcanzar la precisión deseada.

### ¿Qué precauciones deben tomarse?
Acotar y separar las raíces antes de aplicarlo, y elegir un incremento inicial pequeño para no saltear dos raíces próximas (un número par de raíces en un mismo paso oculta el cambio de signo).

### ¿Qué criterios de detención existen? ¿Qué dificultades presenta cada uno?
Como es un algoritmo infinito, se detiene fijando una tolerancia admisible $E > 0$:
1. **Sobre la variable independiente:** $|x_i - x_{i-1}| \le E$ *(dificultad: si converge lento, dos pasos seguidos pueden diferir poco estando lejos de la raíz)*.
2. **Sobre el valor de la función:** $|f(x_i)| \le E$ *(dificultad: si la curva es muy chata cerca de la raíz, $|f(x_i)|$ puede ser chico aunque $x_i$ esté lejos de la raíz; si es muy empinada, puede ocurrir lo inverso)*.

### ¿Por qué se fija un máximo de iteraciones?
Para evitar **lazos infinitos** si el método diverge, oscila o converge demasiado lento sin alcanzar nunca la tolerancia fijada.

---

## 5. Bisección o intervalo medio
Es un método cerrado que divide repetidamente por la mitad un intervalo que encierra una raíz.

### Fórmula y parámetros

$$p_i = \frac{a_i + b_i}{2}$$

- **$a_i$:** extremo **inferior** del subintervalo actual.
- **$b_i$:** extremo **superior** del subintervalo actual.
- **$p_i$:** **punto medio** del subintervalo, tomado como nueva aproximación.
- **Condición inicial:** $f(x)$ continua en $[a_1; b_1]$ con $f(a_1)\cdot f(b_1) < 0$.

### ¿Cuál es su interpretación geométrica? ¿Qué establece el teorema de Bolzano?
1. **Teorema de Bolzano:** si $f(x)$ es continua en $[a; b]$ y $f(a)\cdot f(b) < 0$, existe al menos una raíz $u \in (a; b)$ con $f(u) = 0$.
2. **Cómo se obtiene la fórmula $p_i = \dfrac{a_i + b_i}{2}$:** en cada paso $i$, para dividir el subintervalo vigente $[a_i; b_i]$ (partiendo de $[a_1; b_1] = [a; b]$) en **dos mitades iguales**, al extremo inferior $a_i$ se le suma la mitad de su amplitud $\frac{b_i - a_i}{2}$:

   $$p_i = a_i + \frac{b_i - a_i}{2} = \frac{2a_i + b_i - a_i}{2} = \frac{a_i + b_i}{2}$$

   *(es decir, el promedio aritmético de ambos extremos).*
3. Si $f(p_i) \neq 0$, exactamente una de las dos mitades ($[a_i; p_i]$ o $[p_i; b_i]$) conserva el cambio de signo y pasa a ser el nuevo intervalo $[a_{i+1}; b_{i+1}]$. Repitiendo el proceso, se construyen dos sucesiones monótonas que acorralan a $u$:

   $$a \le a_1 \le a_2 \le \dots \le a_n \le \dots \le u \le \dots \le b_n \le \dots \le b_2 \le b_1 \le b$$

4. Como en cada paso la amplitud se reduce a la mitad ($b_1 - a_1 = \frac{b-a}{2}$, $b_2 - a_2 = \frac{b-a}{2^2}$, etc.), tras $n$ bisecciones vale:

   $$b_n - a_n = \frac{b - a}{2^n}$$

5. Tomando límite para $n \to \infty$:

   $$\lim_{n \to \infty} (b_n - a_n) = \lim_{n \to \infty} \frac{b - a}{2^n} = 0$$

   Como la amplitud tiende a cero y $u \in [a_n; b_n]$, ambos extremos y el punto medio $p_n = \dfrac{a_n + b_n}{2}$ convergen a la raíz $u$.

### ¿Cuáles son los pasos del algoritmo?
1. **Paso 1:** Elegir $a_1$ y $b_1$ que encierren la raíz verificando $f(a_1)\cdot f(b_1) < 0$.
2. **Paso 2:** Calcular el punto medio $p_i = \dfrac{a_i + b_i}{2}$.
3. **Paso 3:** Evaluar $f(a_i)\cdot f(p_i)$:
   - Si $< 0$: la raíz está en la mitad inferior $\implies b_{i+1} = p_i$ ($a_{i+1} = a_i$) y volver al Paso 2.
   - Si $> 0$: la raíz está en la mitad superior $\implies a_{i+1} = p_i$ ($b_{i+1} = b_i$) y volver al Paso 2.
   - Si $= 0$: $p_i$ es la raíz exacta y termina.

*(En programación se agrega tolerancia $\varepsilon$ y máximo de iteraciones $N_0$).*

### Condiciones de convergencia
1. **$f(x)$ continua** en el intervalo cerrado $[a; b]$.
2. **Signos opuestos en los extremos:** $f(a)\cdot f(b) < 0$ (Teorema de Bolzano).
3. **Intervalo de separación:** contener una única raíz simple para no pasar por alto raíces ni fallar en raíces múltiples de orden par.

### Gráfico e interpretación

![Método del intervalo medio — Figura 4.6 (pág. 31)](../imagenes/u3_pag31-31.png)

- **Interpretación (Figura 4.6):** $y = f(x)$ es continua y corta al eje $x$ en $p$. Partiendo de $[a_1; b_1]$ con $f(a_1) < 0 < f(b_1)$, en el punto medio $p_1$ resulta $f(p_1) > 0$, por lo que la raíz está a la izquierda y el nuevo intervalo es $[a_2; b_2] = [a_1; p_1]$. En $p_2$ resulta $f(p_2) < 0$, pasando a $[a_3; b_3] = [p_2; b_2]$, cuyo punto medio $p_3$ queda más cerca de $p$.

> **Cómo explicarlo con tus palabras:** El método achica a la mitad el intervalo que encierra a la raíz $p$. Arranca con $[a_1; b_1]$ donde la función cambia de signo, evalúa el punto medio $p_1$ y conserva la mitad con cambio de signo ($[a_2; b_2]$). Al repetirlo en $p_2$ y $p_3$, los subintervalos se cierran alrededor de $p$.

### ¿Qué ventajas y limitaciones tiene? ¿Puede pasar por alto raíces?
- **Ventajas:** **converge siempre** si $f$ es continua con cambio de signo; **no requiere derivabilidad** ($f'(x)$); permite **calcular de antemano el número de iteraciones $n$** para un error menor que $E$.
- **Limitaciones:** **convergencia lenta** (muchas iteraciones para alta precisión); falla si no hay cambio de signo (raíces múltiples de orden par); si se parte de un intervalo de acotación con varias raíces, **puede pasar algunas por alto**.
- **Cuándo usarlo:** cuando $f$ es continua en un intervalo de separación con $f(a)\cdot f(b) < 0$, cuando $f'(x)$ es difícil de calcular o se anula cerca de la raíz, o como paso previo seguro antes de cambiar a un método más rápido (como Newton-Raphson).

### ¿Cómo se deduce la cota del error y el número de iteraciones necesarias?
Como la raíz siempre pertenece a $[a_n; b_n]$, el error máximo en el paso $n$ no supera su amplitud. Para garantizar un error $\le E > 0$:

$$b_n - a_n \le E \implies \frac{b - a}{2^n} \le E$$

Despejando $n$:
1. $\dfrac{b - a}{E} \le 2^n$
2. Aplicando logaritmo natural: $\ln(b - a) - \ln E \le n \ln 2$
3. Dividiendo por $\ln 2 > 0$:

$$n \ge \frac{\ln(b - a) - \ln E}{\ln 2}$$

*(Se toma el primer entero mayor o igual al valor obtenido).*

- **Criterios generales de detención (pág. 40):** con tolerancia $\varepsilon > 0$, se detiene si $|p_n - p_{n-1}| < \varepsilon$, $\dfrac{|p_n - p_{n-1}|}{|p_n|} < \varepsilon$ *(el más recomendable por evaluar error relativo)* o $|f(p_n)| < \varepsilon$, siempre con un tope $N_0$ de iteraciones.

---

## 6. Interpolación lineal
También llamado de **Regula Falsi** o de las **Partes Proporcionales**. Es un método cerrado que traza una recta secante entre los extremos del intervalo y toma su intersección con el eje $x$.

### Fórmula y parámetros

$$x_3 = \frac{x_1 y_2 - x_2 y_1}{y_2 - y_1}$$

- **$x_1, x_2$:** extremos del subintervalo $(x_1; x_2)$ donde $f(x_1)\cdot f(x_2) < 0$.
- **$y_1 = f(x_1)$, $y_2 = f(x_2)$:** valores de la función en dichos extremos (signos opuestos).
- **$x_3$:** abscisa donde la secante que une $P_1(x_1; y_1)$ y $P_2(x_2; y_2)$ corta al eje $x$.

### ¿Cómo se deduce la fórmula (recta por dos puntos)?
1. Se parte de la **ecuación de la recta** por $P_1(x_1; y_1)$ y $P_2(x_2; y_2)$:

   $$\frac{y - y_1}{y_2 - y_1} = \frac{x - x_1}{x_2 - x_1}$$

2. Haciendo $y = 0$ y $x = x_3$ (corte con el eje $x$):

   $$\frac{0 - y_1}{y_2 - y_1} = \frac{x_3 - x_1}{x_2 - x_1}$$

3. Multiplicando por $(x_2 - x_1)$ y despejando $x_3$:

   $$x_3 = x_1 - y_1\cdot\frac{x_2 - x_1}{y_2 - y_1}$$

4. Llevando a denominador común $(y_2 - y_1)$:

   $$x_3 = \frac{x_1(y_2 - y_1) - y_1(x_2 - x_1)}{y_2 - y_1} = \frac{x_1 y_2 - x_1 y_1 - x_2 y_1 + x_1 y_1}{y_2 - y_1} = \frac{x_1 y_2 - x_2 y_1}{y_2 - y_1}$$

### ¿Cuáles son los pasos del algoritmo? ¿Qué punto se descarta? ¿Qué condiciones garantizan la convergencia?
- **Algoritmo:** 
1) partir de $[x_1; x_2]$ con $f(x_1)\cdot f(x_2) < 0$; 
2) calcular $x_3 = \dfrac{x_1 y_2 - x_2 y_1}{y_2 - y_1}$ y $y_3 = f(x_3)$; 
3) **se descarta el extremo cuyo signo coincida con $f(x_3)$** (si $f(x_1)\cdot f(x_3) < 0$, queda $[x_1; x_3]$; si no, $[x_3; x_2]$); 
4) repetir hasta lograr la precisión deseada.
- **Condiciones de convergencia en $(x_1; x_2)$:** 
1) $f(x_1)\cdot f(x_2) < 0$; 
2) $f'(x) \neq 0$ en $(x_1; x_2)$; 
3) $f(x)$ **monótona** y continua en $(x_1; x_2)$.

### ¿Cuál es su interpretación geométrica?

![Método de interpolación lineal o de Regula Falsi — Figura 4.7 (pág. 3)](../imagenes/u3_2_pag3-03.png)

- **Interpretación (Figura 4.7):** $P_1(x_1; y_1)$ está debajo del eje $x$ ($y_1 < 0$) y $P_2(x_2; y_2)$ encima ($y_2 > 0$). La secante corta al eje $x$ en $x_3$; como $y_3 = f(x_3) > 0$ tiene igual signo que $y_2$, se descarta $P_2$ y queda $[x_1; x_3]$. La siguiente secante une $P_1$ con $P_3(x_3; y_3)$ dando $x_4$ más cerca de la raíz, mientras $P_1$ permanece fijo.

> **Cómo explicarlo con tus palabras:** A diferencia de intervalo medio (que parte por la mitad a ciegas), Regula Falsi traza la secante entre $P_1$ y $P_2$ (de signo opuesto) y toma como aproximación $x_3$ su corte con el eje $x$. Luego descarta el extremo de igual signo que $f(x_3)$ y repite.

### ¿Qué ventajas y limitaciones tiene frente al método de tanteos?
- **Ventajas:** más rápido que tanteos (y suele superar a bisección en funciones casi lineales); mantiene siempre la raíz encerrada (no diverge); no usa derivadas.
- **Desventajas:** si la función es muy curva, **uno de los extremos queda fijo** (como $P_1$ en la Fig. 4.7), volviendo lineal y lenta la convergencia.
- **Cuándo usarlo:** con $f$ continua y monótona en un intervalo de separación con $f(x_1)\cdot f(x_2) < 0$, sin derivadas y buscando convergencia segura.
- **Control de error:** como un extremo puede quedar estancado y la amplitud no tiende a cero, se detiene con tolerancia $\varepsilon > 0$ mediante $|x_{\text{nuevo}} - x_{\text{anterior}}| < \varepsilon$, error relativo $\dfrac{|x_{\text{nuevo}} - x_{\text{anterior}}|}{|x_{\text{nuevo}}|} < \varepsilon$ o $|f(x_{\text{nuevo}})| < \varepsilon$.

---

## 7. Newton-Raphson
Método iterativo abierto muy utilizado para mejorar rápidamente una primera aproximación de la raíz $r$ de $f(x) = 0$.

### Fórmula y parámetros

$$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

- **$x_n$:** aproximación actual (inicialmente $x_0$).
- **$f(x_n)$:** valor de la función en $x_n$.
- **$f'(x_n)$:** pendiente de la recta tangente en $x_n$ (requiere $f'(x_n) \neq 0$).
- **$x_{n+1}$:** nueva aproximación (abscisa donde la tangente corta al eje $x$).

### ¿Cómo se deduce la fórmula? ¿Cuáles son los pasos del algoritmo?
1. **Deducción geométrica (pág. 11):** en el triángulo rectángulo bajo la tangente a $y = f(x)$ en $(x_n; f(x_n))$ hasta su corte con el eje $x$ en $x_{n+1}$, la pendiente vale:

   $$\operatorname{tg}\alpha = f'(x_n) = \frac{f(x_n)}{x_n - x_{n+1}}$$

   Despejando $x_{n+1}$:

   $$x_n - x_{n+1} = \frac{f(x_n)}{f'(x_n)} \implies x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$$

2. **Deducción por Serie de Taylor (págs. 17–19):** desarrollando $f(x)$ hasta orden 2 en un entorno de $x = a$:

   $$f(x) = f(a) + f'(a)(x - a) + \frac{f''(\xi)}{2!}(x - a)^2 \qquad (a < \xi < x)$$

   Evaluando en la raíz exacta $x = r$ ($f(r) = 0$) con $f'(a) \neq 0$:

   $$0 = f(a) + f'(a)(r - a) + \frac{1}{2}(r - a)^2 f''(\xi)$$

   Despejando $r$:

   $$r = a - \frac{f(a)}{f'(a)} - \frac{1}{2}(r - a)^2\frac{f''(\xi)}{f'(a)}$$

   Tomando los dos primeros términos como la aproximación $a'$ de $r$:

   $$a' = a - \frac{f(a)}{f'(a)}$$

### Algoritmo
1. Elegir $x_0$ (que cumpla Fourier), tolerancia $\mathrm{TOL}$ y máximo de iteraciones $N_0$.
2. Comprobar $f'(x_n) \neq 0$ y calcular $x_{n+1} = x_n - \dfrac{f(x_n)}{f'(x_n)}$.
3. Si $|x_{n+1} - x_n| < \mathrm{TOL}$ *(o criterio elegido)*, devolver $x_{n+1}$ y finalizar.
4. De lo contrario, actualizar $x_n \leftarrow x_{n+1}$ y repetir hasta $N_0$.

### ¿Qué establece la condición de Fourier? ¿Cómo se demuestra la convergencia (Taylor)?
Sea $f(x) = 0$ definida, monótona y $f \in C^2$ en $(a; b)$. Converge a la única raíz $r \in (a; b)$ si se cumplen:
1. **I)** $f(a)\cdot f(b) < 0$ *(cambio de signo en los extremos)*.
2. **II)** $f'(x) \neq 0$ para todo $x \in (a; b)$ *(la tangente nunca es horizontal)*.
3. **III)** $f(x_0)\cdot f''(x_0) > 0$ con $x_0 \in [a; b]$ *(la función y su derivada segunda tienen **igual signo** en $x_0$)*.

*(Justificación analítica de III, pág. 20: de $r - a' = -\frac{1}{2}(r - a)^2\frac{f''(\xi)}{f'(a)}$, dividiendo por $a - a' = \frac{f(a)}{f'(a)}$ queda $\frac{r - a'}{a - a'} = \frac{1}{2}(r - a)^2\frac{f''(\xi)}{f(a)} > 0$ si $f(a)$ y $f''$ tienen el mismo signo; esto asegura que $a'$ queda siempre entre $a$ y $r$, acercándose a la raíz).*

### ¿Cuál es su interpretación geométrica?

![Método de Newton-Raphson — Figura 4.8 (pág. 9)](../imagenes/u3_2_pag9-09.png)

- **Figura 4.8 (esquema del método):** partiendo de $x_n = b$, la tangente corta al eje $x$ en $x_{n+1}$; desde allí la nueva tangente da $x_{n+2}$, luego $x_{n+3}$, acercándose rápidamente a $r$.

![Divergencia en Newton-Raphson — Figura 4.9 (pág. 14)](../imagenes/u3_2_pag14-14.png)

- **Figura 4.9 (sin cumplir Fourier):** en $x_n = b$, $f(b) > 0$ pero $f'' < 0$ (**distinto signo**); la tangente corta en $x_{n+1}$ **fuera del intervalo** (y hacia $a$ también falla), provocando divergencia.

![Casos convergentes según Fourier — Figura 4.10 (pág. 16)](../imagenes/u3_2_pag16-16.png)

- **Figura 4.10 (los 4 casos convergentes):** combinaciones de concavidad y monotonía con $f(x_0)\cdot f''(x_0) > 0$ que garantizan que la tangente caiga dentro del intervalo.

> **Cómo explicarlo con tus palabras:** Newton-Raphson reemplaza la curva en cada paso por su tangente en $x_n$ y toma su corte con el eje $x$. Para evitar que diverja (Fig. 4.9), Fourier exige arrancar en el extremo donde $f$ y $f''$ tengan igual signo, asegurando que las tangentes avancen hacia la raíz.

### ¿Cómo se acota el error? ¿Qué ventajas y limitaciones tiene? ¿Qué dificultad plantea la derivada?
- **Ventajas:** **convergencia cuadrática (2do orden)** (duplica aproximadamente las cifras exactas por paso); requiere muy pocas iteraciones con un buen $x_0$.
- **Desventajas y dificultad de la derivada:** exige calcular $f'(x)$ en cada paso (puede ser analíticamente costosa o difícil); falla si $f'(x_n) \approx 0$; puede **divergir** si no se cumplen las condiciones de Fourier o si $x_0$ está lejos de la raíz.
- **Cuándo usarlo:** cuando $f \in C^2$, $f'(x) \neq 0$ es fácil de calcular cerca de la raíz y $x_0$ cumple Fourier.
- **Error:** de la ecuación de Taylor, el error absoluto en un paso cumple:

$$E = |r - a'| = \left|\frac{(r - a)^2\,f''(\xi)}{2\,f'(a)}\right|$$

Con $h = b - a$ y $K$ cota superior de $|f''(x)|$ en $[a; b]$, la **cota superior del error** es:

$$E < \left|\frac{K\,h^2}{2\,f'(a)}\right|$$

*(El exponente $2$ refleja la **convergencia cuadrática**; el algoritmo se detiene con tolerancia $\varepsilon > 0$ por error absoluto, relativo o $|f(p_n)| < \varepsilon$).*

---

## 8. Iteración y punto fijo
Método iterativo abierto que transforma $f(x) = 0$ en un problema de **punto fijo** despejando $x$.

### ¿Cómo se reescribe $f(x) = 0$ ($x = g(x)$)?
Se despeja $x$ de $f(x) = 0$ en la forma $x = g(x)$, generando la fórmula iterativa:

$$x_{n+1} = g(x_n)$$

- **$x_0$:** aproximación inicial a la raíz $r$.
- **$x_n, x_{n+1}$:** aproximación actual y siguiente.
- **$g(x)$:** función de iteración obtenida al despejar $x$ de $f(x) = 0$.

### ¿Cómo se demuestra la condición de convergencia (teorema del valor medio)?
1. En la raíz $r$ se cumple $r = g(r)$, y en cada paso vale $x_{n+1} = g(x_n)$.
2. Restando miembro a miembro:

   $$r - x_{n+1} = g(r) - g(x_n)$$

3. Aplicando el **Teorema del Valor Medio** en el intervalo entre $x_n$ y $r$ (existe $\xi$ entre $x_n$ y $r$):

   $$r - x_{n+1} = g'(\xi)(r - x_n) \implies |r - x_{n+1}| = |g'(\xi)|\,|r - x_n|$$

4. Para que el error disminuya en cada iteración ($|r - x_{n+1}| < |r - x_n|$), debe cumplirse en un entorno de $r$:

   $$|g'(x)| < 1$$

### ¿Cuáles son los pasos del algoritmo?
1. Despejar $x = g(x)$ verificando $|g'(x)| < 1$ cerca de la raíz.
2. Elegir un valor inicial $x_0$.
3. Calcular $x_{n+1} = g(x_n)$.
4. Detener cuando $|x_{n+1} - x_n| < \varepsilon$ (o error relativo $< \varepsilon$) sin superar un máximo $N_0$ de iteraciones.

### ¿Qué ocurre si $|g'(x)| \ge 1$?
El método **diverge** (o no converge a la raíz):
- **Si $|g'(x)| > 1$:** como $|r - x_{n+1}| = |g'(\xi)|\,|r - x_n| > |r - x_n|$, el error aumenta en cada paso y las aproximaciones se alejan de la raíz $r$ (divergencia monótona si $g'(x) > 1$, o en espiral oscilante si $g'(x) < -1$).
- **Si $|g'(x)| = 1$:** no se garantiza contracción del error ($|r - x_{n+1}| \approx |r - x_n|$), por lo que el proceso puede oscilar indefinidamente o quedar estancado sin converger. En ambos casos debe elegirse otro despeje $x = g(x)$ que cumpla $|g'(x)| < 1$.

### ¿Qué son la escalera y la espiral?

![Convergencia y divergencia del método de punto fijo (pág. 18)](../imagenes/u3_3_pag18-18.png)

Buscando la intersección de $y = g(x)$ con la recta $y = x$:
- **Escalera convergente ($0 < g'(x) < 1$):** las aproximaciones se acercan a la raíz $r$ desde un mismo lado formando una escalera.
- **Espiral convergente ($-1 < g'(x) < 0$):** las aproximaciones alternan a ambos lados de $r$ formando una espiral que se cierra hacia la raíz.
- **Divergencia ($|g'(x)| > 1$):** si $g'(x) > 1$ diverge de forma monótona; si $g'(x) < -1$ diverge en espiral abierta.

> **Cómo explicarlo con tus palabras:** El método busca la intersección de $y = g(x)$ con $y = x$. Desde $x_0$, sube hasta $g(x_0)$, va horizontalmente hasta $y = x$ para obtener $x_1$, y repite. Si $|g'(x)| < 1$, los pasos convergen a la raíz (en escalera si $g' > 0$, en espiral si $g' < 0$); si $|g'(x)| > 1$, diverge.

### Ventajas, desventajas, cuándo usarlo y error
- **Ventajas:** fácil de programar; arranca con un solo $x_0$; no evalúa derivadas en el ciclo.
- **Desventajas:** **convergencia lineal (1er orden)**, lenta si $|g'(r)|$ es cercano a $1$; depende totalmente de elegir un despeje $g(x)$ convergente.
- **Cuándo usarlo:** cuando $f(x) = 0$ admite un despeje fácil $x = g(x)$ con $|g'(x)| < 1$ y se evita derivar en cada paso (ideal para combinar con **Aitken**).
- **Error:** definiendo $E_k = x_k - r$ y desarrollando $g(r + E_n)$ por Taylor ($g(r) = r$):

$$E_{n+1} = g'(r)\,E_n + \frac{g''(r)}{2!}E_n^2 + \frac{g'''(r)}{3!}E_n^3 + \dots \implies E_{n+1} \approx g'(r)\,E_n$$

El error decrece linealmente multiplicado por $|g'(r)| < 1$.

---

## 10. Proceso $\Delta^2$ de Aitken

### ¿Para qué sirve? ¿A qué métodos se aplica?
Técnica diseñada para **acelerar la convergencia** de cualquier método iterativo de **1er orden** (como punto fijo).

$$r \approx x_{n+1} - \frac{(x_{n+1} - x_n)^2}{x_{n+1} - 2x_n + x_{n-1}}$$

- **$x_{n-1}, x_n, x_{n+1}$:** tres aproximaciones sucesivas obtenidas con un método de 1er orden *(terna base)*.
- **Resultado:** cuarta aproximación acelerada mucho más cercana a $r$.

### ¿En qué hipótesis se basa (progresión geométrica de los errores)? ¿Cómo se deduce la fórmula?
1. En un método de **1er orden**, $E_{k+1} \approx \varphi'(r)\,E_k$, por lo que los errores forman aproximadamente una **progresión geométrica**:

   $$\frac{E_{n+1}}{E_n} \approx \frac{E_n}{E_{n-1}} \implies \frac{x_{n+1} - r}{x_n - r} \approx \frac{x_n - r}{x_{n-1} - r}$$

2. Multiplicando cruzado:

   $$(x_{n+1} - r)(x_{n-1} - r) \approx (x_n - r)^2$$
   $$x_{n+1}x_{n-1} - r(x_{n+1} + x_{n-1}) + r^2 \approx x_n^2 - 2 r x_n + r^2$$

3. Cancelando $r^2$ y despejando $r$:

   $$r \approx \frac{x_{n-1}x_{n+1} - x_n^2}{x_{n+1} - 2x_n + x_{n-1}}$$

4. Sumando y restando $x_{n+1}$ en el segundo miembro:

   $$r \approx x_{n+1} + \frac{x_{n-1}x_{n+1} - x_n^2}{x_{n+1} - 2x_n + x_{n-1}} - x_{n+1} = x_{n+1} - \frac{x_{n+1}^2 - 2x_{n+1}x_n + x_n^2}{x_{n+1} - 2x_n + x_{n-1}}$$

5. Factorizando el numerador como cuadrado perfecto:

   $$r \approx x_{n+1} - \frac{(x_{n+1} - x_n)^2}{x_{n+1} - 2x_n + x_{n-1}}$$

### ¿Cuál es la metodología paso a paso?
1. Partir de $x_0$ con un método de 1er orden y calcular $x_1, x_2$ para formar la **terna base** $(x_0, x_1, x_2)$.
2. Aplicar Aitken sobre $(x_0, x_1, x_2)$ para obtener $x_3$.
3. Si $x_3$ cumple la tolerancia, finalizar; si no, calcular **dos iteraciones más** ($x_4, x_5$) desde $x_3$ con el método base y volver a aplicar Aitken sobre $(x_3, x_4, x_5)$, repitiendo hasta converger.

- **Condiciones:** aplicarse sobre un **método convergente de 1er orden** (ej. punto fijo con $|g'(x)| < 1$) y tener denominador $x_{n+1} - 2x_n + x_{n-1} \neq 0$.

### Gráfico e interpretación
*(En [Unidad_3_(3).pdf](file:///Users/deivid/Documents/Documentos/Facultad/Métodos/Finales/Unidad%203%20y%204_Teor%C3%ADa/Unidad_3_%283%29.pdf), págs. 27–34, no figura un gráfico propio porque Aitken es una técnica algebraica de extrapolación sobre una sucesión previa).*

> **Cómo explicarlo con tus palabras:** Como en un método de 1er orden el error se reduce en proporción casi constante (progresión geométrica), Aitken usa tres valores seguidos ($x_0, x_1, x_2$) para medir ese ritmo y extrapolar directamente hacia el límite, acercándose de golpe a $r$.

### Ventajas, desventajas, cuándo usarlo y error
- **Ventajas:** acelera cualquier método de 1er orden sin derivadas ni cambiar $g(x)$; sencillo de aplicar.
- **Desventajas:** no es autónomo (requiere método base convergente de 1er orden); cerca de la raíz el denominador se vuelve muy pequeño y puede haber cancelación numérica por resta.
- **Cuándo usarlo:** cuando un método de **1er orden** converge lento (ej. punto fijo con $|g'(x)|$ no muy cercano a $0$) y se busca alta precisión en pocos pasos.
- **Error:** al asumir $E_{n+1}/E_n \approx E_n/E_{n-1}$ y despejar $r$, se cancela el término dominante del error lineal; se detiene cuando el valor acelerado y las iteraciones siguientes dejan de cambiar dentro de la tolerancia.
