# Unidad 1: Introducción a los Métodos Numéricos

## 1. Métodos numéricos

### ¿Por qué se utilizan?
Mientras que la matemática pura busca **soluciones exactas** por vía analítica, en la práctica resulta necesario recurrir a métodos numéricos cuando ocurre alguna de las siguientes situaciones:
1. La matemática pura **no provee ningún método analítico deductivo** capaz de resolver el problema.
2. Aun existiendo un método analítico exacto, su aplicación es **tan extensa** que resulta poco práctica.
3. Por las características propias del problema, **es necesario resolverlo mediante computadoras**.

### ¿Qué hacen?
Los **métodos numéricos** (o computacionales) constituyen técnicas mediante las cuales es posible formular problemas matemáticos de tal forma que puedan resolverse utilizando **operaciones aritméticas** básicas (Chapra y Canale, 2007).

### ¿Qué grado de aproximación se puede alcanzar?
Al tratarse de **métodos aproximados**, en la práctica es posible alcanzar **el grado de aproximación que se desee**, siempre que se satisfagan ciertas condiciones particulares propias de cada método y problema (las cuales se estudian en cada caso).

> **Para el oral:** Si te preguntan qué diferencia hay entre matemática pura y métodos numéricos, respondé que la matemática pura obtiene soluciones exactas mediante deducción analítica, mientras que los métodos numéricos reformulan el problema para resolverlo con operaciones aritméticas y obtienen soluciones aproximadas, pudiendo alcanzar la precisión deseada bajo ciertas condiciones.

---

## 2. Resolución de problemas

La resolución de problemas mediante métodos computacionales comprende **cuatro etapas fundamentales**:

1. **Estudio y formulación precisa del problema:** analizar el fenómeno, sus variables, parámetros y relaciones para evitar errores groseros en todo el desarrollo posterior.
2. **Desarrollo de un modelo:** construir una abstracción matemática que represente el problema real.
3. **Validación y optimización del modelo:** comprobar que el modelo describe correctamente el fenómeno y simplificarlo para lograr un procesamiento más eficiente.
4. **Codificación y procesamiento:** traducir el modelo a un lenguaje de programación o software científico (MATLAB, Scilab, etc.) para ejecutarlo en la computadora.

> **Para el oral:** Recordá las 4 etapas en orden: *1) Estudio y formulación*, *2) Desarrollo del modelo*, *3) Validación y optimización*, *4) Codificación y procesamiento*. Destacá por qué la etapa 1 es clave (evita errores groseros) y la diferencia entre validar (verificar que represente la realidad) y optimizar (simplificar para procesar más rápido y mejor).

---

## 3. Modelo matemático

### ¿Qué es un modelo?
Un **modelo matemático** es una formulación que expresa las características esenciales de un fenómeno real en términos matemáticos (desde una relación algebraica hasta ecuaciones diferenciales), con el fin de **comprenderlo, predecirlo y controlarlo** dentro de un grado de aproximación elegido.

### ¿Qué elementos lo componen? ¿Qué forma tiene la relación funcional?
Un modelo matemático se expresa mediante una relación funcional de la forma:

$$\text{Variable dependiente} = f(\text{variables independientes};\; \text{parámetros};\; \text{funciones de fuerza})$$

- **Variable dependiente:** refleja el estado del sistema.
- **Variables independientes:** dimensiones del sistema, tales como el tiempo y el espacio.
- **Parámetros:** propiedades propias del sistema.
- **Funciones de fuerza:** influencias externas que actúan sobre el sistema.

### ¿Cómo se pasa de la ecuación diferencial a operaciones aritméticas?

- **¿Qué es una ecuación diferencial ordinaria (EDO) y qué significa cada palabra?** Es una relación que vincula una función desconocida con sus derivadas respecto de una sola variable independiente: **ecuación** (es una igualdad cuya incógnita es una **función** $y(t)$), **diferencial** (contiene **derivadas** como $\frac{dy}{dt}$) y **ordinaria** (depende de **una única variable independiente**; con varias sería *en derivadas parciales*).
- **¿En qué consiste?** En transformar una ecuación diferencial en una fórmula algebraica que pueda calcularse usando operaciones aritméticas básicas ($+, -, \times, /$).
- **¿Cómo se hace?** (tomando la ecuación del paracaidista $\frac{dv}{dt} = g - \frac{c}{m}v$):
  1. Se reemplaza la derivada $\frac{dv}{dt}$ en un instante $t_i$ por una **diferencia finita dividida** sobre un paso finito $t_{i+1} - t_i$:
     $$\frac{dv}{dt} \approx \frac{\Delta v}{\Delta t} = \frac{v(t_{i+1}) - v(t_i)}{t_{i+1} - t_i}$$
  2. Se sustituye esa aproximación en la ecuación diferencial y se despeja el valor siguiente $v(t_{i+1})$ (**Método de Euler**):
     $$v(t_{i+1}) = v(t_i) + \left[g - \frac{c}{m}v(t_i)\right]\,(t_{i+1} - t_i)$$
  3. De este modo, el cálculo continuo se reduce a la regla:
     $$\text{valor nuevo} = \text{valor anterior} + \text{pendiente} \times \text{tamaño de paso}$$

> **Para el oral:** La clave para pasar de una EDO a operaciones aritméticas es discretizar la derivada reemplazando $\frac{dv}{dt}$ por el cociente incremental $\frac{v(t_{i+1}) - v(t_i)}{t_{i+1} - t_i}$ y despejar $v(t_{i+1})$.

---

## 4. Tipos de problemas

Los problemas que resuelven los métodos numéricos se agrupan en cinco grandes categorías:

1. **Raíces de ecuaciones:** hallar el valor de una variable que satisface una ecuación no lineal ($f(x) = 0$), muy útil cuando no puede despejarse analíticamente.
2. **Sistemas de ecuaciones algebraicas lineales:** buscar valores que satisfagan simultáneamente un conjunto de ecuaciones lineales.
3. **Interpolación:** determinar valores intermedios entre datos conocidos y relativamente libres de errores, como en una tabla (fuera del rango conocido se habla de extrapolación).
4. **Integración numérica:** determinar aproximadamente el área bajo la curva de una función en un intervalo dado.
5. **Ecuaciones diferenciales ordinarias (EDO):** resolver problemas de ciencia e ingeniería que modelan tasas de cambio.

---

## 5. Algoritmos

### ¿Qué es un algoritmo?
Un **algoritmo** es un procedimiento que describe de manera **inambigua** una sucesión **finita** de pasos, en un **orden específico**, para resolver un problema o aproximar una solución mediante un método numérico.

### Propiedades que debe tener
Para que una lista de instrucciones sea considerada un algoritmo matemático debe cumplir cuatro propiedades:
1. Estar compuesto por instrucciones **lógicamente ejecutables**.
2. Las instrucciones deben estar dadas en un **orden estricto** tal que permita resolver el problema.
3. Las decisiones lógicas y operaciones aritméticas de cada instrucción deben estar **libres de toda ambigüedad**.
4. Poseer un **final cierto**.

### Clasificación de los algoritmos
Según la cantidad de **pasos elementales** (operaciones aritméticas básicas: $+, -, \times, /$ y comparaciones: $>, =, <$) que requieren:

| Tipo | Definición | Ejemplo / Característica |
| :--- | :--- | :--- |
| **Directos** | Su resultado final se alcanza tras ejecutar un **número fijo y determinado** de pasos elementales, conocidos y bien definidos. | Resolver la ecuación de primer grado $ax + b = 0$. |
| **Indirectos** | Su resultado final se alcanza luego de procesar un **número de pasos elementales desconocido de antemano**. | Varias partes del algoritmo se repiten un número desconocido de veces. |
| **Infinitos** | Su resultado final **no es alcanzado jamás**, por larga que sea la ejecución (teóricamente requerirían infinitos pasos elementales). | Para ser útiles, deben producir **aproximaciones intermedias** cada vez más precisas a medida que avanza el procesamiento. |

### ¿Cómo se describen? (Pseudocódigo)
Para describir un algoritmo se utiliza **pseudocódigo**, el cual especifica claramente la forma de la entrada (`INPUT`) y la salida deseada (`OUTPUT`).

- **Símbolos y formato:**
  - El punto (`.`) indica la terminación de un paso.
  - El punto y coma (`;`) separa tareas dentro de un mismo paso.
  - La **indentación y sangrado** indican que un grupo de instrucciones se trata como una sola entidad.
- **Estructuras de control:**
  - Ciclos por contador: `Para i = 1, 2, ..., n`
  - Ciclos por condición: `Mientras i < N realizar los pasos 3-6`
  - Ejecución condicional: `Si ... Entonces` / `Si ... Entonces ... de lo contrario`
  - Finalización: `STOP.`

> **Para el oral:** Tené presente la diferencia entre algoritmo **indirecto** (termina en un número finito pero desconocido de pasos) e **infinito** (teóricamente nunca termina de alcanzar el valor exacto; por eso en la práctica se corta por tolerancia y necesita producir aproximaciones intermedias cada vez mejores).

---

## 6. Formas de resolución

Los modelos utilizados para resolver problemas se dividen en **modelos exactos** (provistos por la matemática pura) y **modelos aproximados**, que se clasifican en **gráficos** y **numéricos**:

### a) Métodos gráficos
- **Métodos gráficos:** obtienen soluciones rápidas a partir de dibujos a escala (decimal, logarítmica o mixta), aunque con poca precisión.

### b) Métodos numéricos
1. **Métodos de enumeración:** resuelven problemas combinatorios evaluando sistemáticamente un número bajo de soluciones posibles o un subconjunto crítico (ej. programación por camino crítico **PERT**).
2. **Métodos de tanteos:** buscan la solución mediante ensayos sistemáticos y repetidos ejecutados en computadora (útiles en ecuaciones algebraicas, trascendentes, diferenciales y simulación).
3. **Métodos de discretización:** reemplazan variables continuas por valores discretos o sustituyen curvas por poligonales finitas según la precisión deseada (ej. trapecios y diferencias finitas).
4. **Métodos de simulación:** procedimientos artificiales que reproducen características del estado real para imitar su comportamiento (ej. **método de Montecarlo** con números aleatorios).
5. **Métodos iterativos:** generan una sucesión de aproximaciones ($x_{k+1} = f(x_k)$) partiendo de un valor inicial $x_0$ hasta alcanzar la precisión deseada.

### Métodos iterativos
- **¿Qué etapas requiere su implementación?** 
1) definir la función $x = f(x)$, 
2) adoptar una solución inicial $x_0$, 
3) reiterar el algoritmo usando cada resultado como entrada del siguiente paso ($x_0 \to x_1 \to \dots$) y 
4) aplicar una parada programada.

- **¿Cuándo se detiene el proceso?** Cuando la diferencia entre dos aproximaciones consecutivas no supera la tolerancia fijada: $|x_{k+1} - x_k| \le \varepsilon$.
- **¿En qué se diferencian de la recursión?** La **iteración** repite un ciclo actualizando paso a paso una aproximación hasta cumplir un criterio de parada, mientras que la **recursión** define una función en términos de sí misma reduciendo el problema hasta un caso base (ej. $n! = n(n-1)!$ con $0! = 1$).

> **Para el oral:** Sabete dar un ejemplo concreto de cada forma de resolución (gráfico $\to$ escala logarítmica; enumeración $\to$ PERT; discretización $\to$ trapecios o diferencias finitas; simulación $\to$ Montecarlo; iterativo $\to$ $x_{k+1}=f(x_k)$). Y marcá bien que la iteración avanza por pasos desde un $x_0$ con criterio de parada, mientras que la recursión se autodefine hasta un caso base.

---

## 7. Convergencia

### ¿Qué es la convergencia?
En términos conceptuales, la **convergencia** está ligada al grado de discrepancia entre la solución aproximada y la solución real.

**Definición formal:** Sea $v$ la respuesta correcta de un problema y $x_1, x_2, \dots, x_k$ las aproximaciones sucesivas obtenidas en cada paso. Si para todo número arbitrario $\varepsilon > 0$ (por pequeño que sea) es posible encontrar un número $\delta = \delta(\varepsilon)$ tal que, para todo $k > \delta$, se cumple:
$$|x_k - v| < \varepsilon$$
entonces se dice que la sucesión $x_1, x_2, \dots, x_k$ **tiende al límite $v$** cuando $k \to \infty$.

Los procesos iterativos que generan sucesiones que cumplen esta definición se denominan **convergentes**. Para que un proceso iterativo sea útil, debe acercarse al verdadero valor mediante aproximaciones sucesivas.

### ¿Qué es el grado de convergencia?
El **grado de convergencia** está relacionado con la **velocidad** con la que un algoritmo se aproxima a la solución verdadera.

### ¿Cómo se decide si una estimación es buena?
Para decidir si una estimación es buena o si un algoritmo iterativo resulta útil, es necesario contar con dos elementos:
1. Una **medida del error** de cualquier estimación en particular.
2. Una **idea de la velocidad** con la que las estimaciones se vuelven buenas (grado de convergencia).

Además, **no existen reglas generales** sobre cuántos términos deben tomarse o cuántas iteraciones deben realizarse para que un método sea útil: **cada caso debe estudiarse en particular**.

> **Para el oral:** Distinguí claramente **convergencia** (que la sucesión se acerque al valor real $v$, formalmente $|x_k - v| < \varepsilon$ para $k > \delta$) de **grado de convergencia** (qué tan rápido se acerca). Si te preguntan cuántos pasos o términos hacen falta en general, la respuesta es que no hay regla general: se analiza cada caso particular.
