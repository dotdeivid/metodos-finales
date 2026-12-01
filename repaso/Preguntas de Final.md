# Preguntas de Examen Final — Métodos Numéricos / Computacionales

Guía de autoevaluación basada en [Preguntas orientadoras.pdf](file:///Users/deivid/Documents/Documentos/Facultad/Métodos/Finales/Preguntas%20orientadoras.pdf) y los resúmenes de `repaso/`. Ideal para practicar el examen oral unidad por unidad sin mirar los apuntes.

---

## Unidad 1: Introducción a los Métodos Numéricos
1. ¿Qué son los métodos numéricos, qué hacen y por qué se utilizan frente a la matemática pura? ¿Qué grado de aproximación se puede alcanzar? *(Punto 1)*
2. Nombrá y explicá brevemente las **4 etapas** de la resolución de problemas computacionales. *(Punto 2)*
3. ¿Qué es un **modelo matemático**? ¿Qué elementos lo componen y qué forma tiene su relación funcional? *(Punto 3)*
4. Explicá conceptualmente cómo se pasa de una **ecuación diferencial** a operaciones aritméticas básicas (discretización / método de Euler). *(Punto 3)*
5. ¿Cuáles son los **5 tipos de problemas** que resuelven los métodos numéricos? *(Punto 4)*
6. ¿Qué es un **algoritmo** y qué 4 propiedades debe cumplir? *(Punto 5)*
7. ¿Cómo se clasifican los algoritmos según la cantidad de pasos elementales? Diferenciá **indirecto** de **infinito**. *(Punto 5)*
8. ¿Cómo se describen los algoritmos (pseudocódigo: entrada, salida, puntuación y estructuras de control)? *(Punto 5)*
9. Explicá las **formas de resolución**: métodos gráficos, enumeración, tanteos, discretización, simulación e iterativos (dando un ejemplo de cada uno). *(Punto 6)*
10. En **métodos iterativos**: ¿qué etapas requiere su implementación, cuándo se detiene el proceso y en qué se diferencian de la **recursión**? *(Punto 6)*
11. ¿Qué es la **convergencia** (definición formal) y qué es el **grado de convergencia**? ¿Cómo se decide si una estimación es buena? *(Punto 7)*

---

## Unidad 2: Aproximación y Error
1. ¿En qué se diferencia la aritmética de la computadora de la del Álgebra y el Cálculo? ¿Qué es una **fracción terminal finita** y de qué depende la eficiencia del cálculo? *(Aritmética de la computadora)*
2. Diferenciá **número exacto** de **número aproximado**, qué causas operativas los producen y qué rango tienen los enteros cortos y largos. *(Punto 1)*
3. ¿Cómo se define el **error**? Clasificalo según causa y etapa (**abstracción**, **inherencia**, **truncamiento / error del método** y **redondeo**). ¿Qué es la cota de error y qué es el **residuo de una serie**? *(Punto 2)*
4. Diferenciá **punto flotante** de **normalización**. ¿Qué forma tienen los números de máquina de $k$ dígitos y de qué dependen $k$, $M_1$ y $M_2$? *(Punto 3)*
5. ¿En qué consisten **truncar** y **redondear** $\mathrm{fl}(y)$? Deducí las **cotas del error relativo** para ambos y explicá por qué son independientes del número representado. *(Punto 3)*
6. ¿Cómo se definen las operaciones $+, -, \times, /$ en aritmética de máquina con $\mathrm{fl}$? ¿Qué es el **Épsilon de la computadora ($E$)** y cómo se redondea $1 + \alpha$? *(Punto 3)*
7. Definí **error absoluto**, **error relativo** y **error porcentual**. ¿Cuál es la desventaja del error absoluto y por qué el relativo es más significativo? *(Punto 4)*
8. ¿Cuándo ocurre la **cancelación de cifras significativas** y cuántas cifras se pierden? ¿Qué pasa al dividir por un número pequeño o multiplicar por uno grande? *(Punto 5)*
9. ¿Cómo se evita la cancelación en la **fórmula cuadrática** y por qué conviene sumar de menor a mayor? *(Punto 5)*
10. En **métodos iterativos**, ¿qué es el $E_{rp}$, cuál es el criterio de parada y qué garantiza el **criterio de Scarborough**? *(Punto 6)*
11. ¿Qué es el **error total**? Explicá la **propagación** lineal vs. exponencial ($K > 1$ vs. $0 < K < 1$) y el gráfico de crecimiento de errores. *(Punto 7)*
12. Diferenciá **estabilidad** (del método) de **condición** (del problema). ¿Cuándo un cálculo es numéricamente inestable? *(Punto 7)*
13. ¿Cómo se estima el error propagado en $y = f(x)$ mediante **fórmulas diferenciales**? Explicá el gráfico de la tangente, qué representan $x, h, k, e$ y por qué se desprecia $e\,h$. *(Punto 8)*
14. Enunciá la **Fórmula Fundamental del Cálculo de Errores** para varias variables y explicá por qué se aplica la desigualdad triangular. ¿Qué plantea el **problema inverso**? *(Punto 8)*
15. ¿Cómo se propaga el error estimado en adición, sustracción, multiplicación y división? *(Punto 8)*
16. Diferenciá **exactitud** de **precisión** y mencioná las 4 combinaciones posibles (tiro al blanco). *(Punto 9)*

---

## Unidad 3: Raíces de Ecuaciones
1. ¿Qué es una raíz de $f(x) = 0$ y cuándo no existen métodos exactos? *(Punto 1)*
2. Explicá las **3 etapas** para resolver una ecuación (acotación, separación, aproximación) y por qué es fundamental **separar** las raíces. *(Punto 2)*
3. Enunciá los **4 teoremas de comportamiento** de $f(x)$ (signos en los extremos, monotonía y raíces de $f'$). ¿Qué son una **raíz múltiple** y un **punto de ensilladura**? *(Punto 3)*
4. ¿Cómo se estima una raíz gráficamente y qué ventajas y limitaciones tiene? *(Punto 4: Métodos gráficos)*
5. ¿En qué consiste el **método de tanteos**? ¿Qué precauciones requiere, qué criterios de detención existen (y sus dificultades) y por qué se fija un máximo de iteraciones? *(Punto 4: Tanteos y criterios de detención)*
6. **Bisección (intervalo medio):** interpretación geométrica, Teorema de Bolzano, algoritmo, deducción de la cota de error y del número de iteraciones $n$, ventajas/limitaciones y si puede pasar por alto raíces. *(Punto 5)*
7. **Interpolación lineal (Regula Falsi):** interpretación geométrica, deducción de la fórmula (recta por dos puntos), algoritmo (qué punto se descarta), condiciones de convergencia y comparación frente a tanteos. *(Punto 6)*
8. **Newton-Raphson:** interpretación geométrica, deducción de la fórmula (geométrica y por Taylor), algoritmo, **condiciones de Fourier** y demostración de convergencia, cota del error, ventajas/limitaciones y dificultad de la derivada. *(Punto 7)*
9. **Iteración y punto fijo:** cómo se reescribe $f(x) = 0$, qué son la **escalera** y la **espiral**, algoritmo, demostración de convergencia por Teorema del Valor Medio ($|g'(x)| < 1$) y qué ocurre si $|g'(x)| \ge 1$. *(Punto 8)*
10. **Proceso $\Delta^2$ de Aitken:** ¿para qué sirve, a qué métodos se aplica, en qué hipótesis se basa (progresión geométrica de errores), cómo se deduce la fórmula y cuál es su metodología paso a paso? *(Punto 10)*

---

## Unidad 4: Sistemas de Ecuaciones Lineales
1. ¿Cómo se escribe un sistema $n \times m$ en forma matricial? Diferenciá sistemas **homogéneos** de **no homogéneos**. *(Punto 1)*
2. ¿Qué son la **matriz ampliada** y el **rango**? Enunciá el **Teorema de Rouché-Frobenius** y clasificá los sistemas según $r$, $r'$ y $m$. *(Punto 1)*
3. Diferenciá **métodos directos** de **iterativos**. ¿Por qué no se usa la **regla de Cramer** en sistemas grandes y de dónde proviene el error en los métodos directos? *(Punto 2)*
4. **Eliminación de Gauss:** ¿en qué consisten la eliminación hacia adelante y la sustitución hacia atrás? Definí ecuación pivote y elemento pivote, deducí las fórmulas, indicá los pasos, ventajas/limitaciones y cuántas ecuaciones puede resolver. *(Punto 3)*
5. **Gauss-Jordan:** ¿en qué se diferencia de Gauss? Explicá pasos y fórmulas, precauciones (pivote nulo o muy pequeño / pivoteo parcial) y ventajas/limitaciones frente a Gauss. *(Punto 4)*
6. **Gauss-Seidel:** ¿qué es la incógnita dominante y cómo se despeja cada incógnita? Definí **matriz diagonalmente dominante** e indicá si es condición necesaria o suficiente de convergencia. Explicá pasos, criterio de detención, acotación del error y ventajas/limitaciones. *(Punto 5)*
7. **Factorización LU:** ¿para qué sirve y cuándo conviene frente a Gauss? ¿Cómo se obtienen $L$ y $U$, cuáles son los pasos para resolver $Ax = b$ y qué ventajas/limitaciones tiene? *(Punto 6)*
8. ¿Qué son **autovalores** y **autovectores**? ¿Cómo se plantea $(A - \lambda I)X = 0$ y qué es el **polinomio característico**? *(Punto 7)*
9. **Faddeev-Leverrier:** ¿para qué sirve, qué es la traza de una matriz, cómo se generan $B_k$ y $b_k$, cómo se obtienen el polinomio característico y $A^{-1}$, y qué ventajas/limitaciones tiene? *(Punto 8)*
10. **Método de las potencias:** ¿qué autovalores permite obtener y cómo se determina el más pequeño? Explicá sus pasos, cuándo la convergencia es lenta y sus ventajas/limitaciones. *(Punto 9)*

---

## Unidad 5: Interpolación Numérica
1. ¿Qué es **interpolar** y cuándo se interpola? ¿Por qué existe **uno y solo un polinomio** de grado $\le n$ que pasa por $n+1$ puntos? *(Punto 1)*
2. ¿Qué diferencia hay entre tablas con valores **equidistantes** y **no equidistantes**? *(Punto 1)*
3. **Diferencias avanzadas:** ¿cómo se construye la tabla y hasta cuándo se completa? *(Punto 2)*
4. **Newton-Gregory ascendente:** ¿cuál es el polinomio de partida y cómo se determinan sus coeficientes? Deducí la fórmula, hacé el cambio $x = x_0 + hu$, expresala con números combinatorios e indicá cuándo conviene y sus ventajas/limitaciones. *(Punto 3)*
5. **Interpolación lineal y cuadrática:** ¿cuándo Newton-Gregory se reduce a una recta y cuándo a una parábola? Deducí la fórmula cuadrática centrada ($x_0 = -h, x_1 = 0, x_2 = h$) y compará ventajas y limitaciones. *(Punto 4)*
6. **Newton-Gregory descendente:** ¿cuándo se utiliza, qué son las **diferencias atrasadas**, cómo se deduce la fórmula con $x = x_n + hu$ y en qué se diferencia de la ascendente? *(Punto 5)*
7. **Fórmula de Lagrange:** ¿cuándo se utiliza? Deducí el polinomio desde las $n+1$ condiciones, escribí su expresión práctica, explicá los **coeficientes lagrangianos** en valores equidistantes y sus ventajas/limitaciones. *(Punto 6)*
8. **Interpolación parabólica progresiva:** ¿cómo se deducen los coeficientes $a_k$ imponiendo que pase por cada punto? ¿Qué mide el numerador, cómo se acota el error término a término y en qué se diferencia de Lagrange? *(Punto 7)*
9. **Interpolación inversa:** ¿qué problema resuelve, cómo se aplica (función inversa) y por qué exige fórmulas para valores **no equidistantes**? *(Punto 8)*

---

## Unidad 6: Derivación e Integración Numérica
1. **Diferenciación numérica:** ¿qué se evalúa y a partir de qué datos? Explicá las tres variantes geométricas (**avanzada**, **atrasada**, **centrada**), deducilas con **Taylor** y compará su orden de error. *(Punto 1)*
2. ¿Por qué la fórmula **centrada** es más precisa? ¿Qué ocurre con el error total (truncamiento vs. redondeo) al disminuir $h$? *(Punto 1)*
3. **Derivación con interpolación:** ¿cómo se obtienen derivadas de un polinomio de interpolación? Deducí $f'(x_0)$ y $f''(x_0)$ con **Newton-Gregory ascendente**, ¿qué cambia con **descendente** y de qué depende la precisión? *(Punto 2)*
4. **Problemática de la integración numérica:** ¿qué representa la integral definida, qué establece la **regla de Barrow** y cuándo no puede aplicarse? *(Punto 3)*
5. **Fórmulas de Newton-Cotes:** ¿en qué idea se basan y qué polinomio se integra? Nombrá las reglas (trapezoidal, Simpson 1/3, Simpson 3/8, Boole), de qué depende el error de cada una y por qué no se usan órdenes muy elevados. *(Punto 4)*
6. **Regla de los trapecios:** interpretación geométrica (simple y múltiple), deducción de la fórmula, estimación del error, cuándo es exacta, ventajas/limitaciones y cómo mejora al aumentar $n$. *(Punto 5)*
7. **Simpson 1/3:** interpretación geométrica, deducción de la fórmula (parábola en $-h, 0, h$), fórmula múltiple y condición sobre $n$, cota del error y ventajas/limitaciones. *(Punto 7)*
8. **Simpson 3/8:** ¿cuándo se utiliza, cómo se deduce (parábola cúbica por 4 puntos) y cómo se acota su error? *(Punto 8)*
9. **Métodos combinados:** ¿en qué consiste combinar Simpson 1/3 y 3/8 según el número de franjas $n$ y qué ventajas tiene frente a trapecios? *(Punto 9)*

---

## Unidad 7: Ecuaciones Diferenciales Ordinarias (EDO)
1. ¿Qué es una **EDO** y qué es su **orden**? Diferenciá **solución general** de **solución particular**, **problema de Cauchy** de **problema de contorno**, y explicá cuándo es necesario resolverlas numéricamente. *(Punto 1)*
2. **Método de Euler:** interpretación geométrica, deducción de la fórmula (área bajo $y'$), relación con Taylor y error por paso, por qué empieza por sí mismo y ventajas/limitaciones. *(Punto 2)*
3. **Método modificado de Euler:** esquema **predictor-corrector**, deducción de predicción y corrección (área trapecial), proceso iterativo y criterio de parada, error por paso y mejora respecto de Euler. *(Punto 3)*
4. **Runge-Kutta:** metodología, qué son los $k_i$ y qué indica el orden. Cómo se obtiene el de 1er orden, deducción del de 2do orden (comparación con Taylor de 2 variables, sistema indeterminado), fórmulas de 3er y 4to orden, interpretación de las pendientes, error de cada orden y ventajas/limitaciones. *(Punto 4)*
5. **Método de Milne:** ¿qué significa que no empiece por sí mismo y cómo se obtienen los valores iniciales? Deducí predicción (parábola) y corrección (Simpson), explicá el procedimiento paso a paso, cota del error, ventajas/limitaciones y generalización. *(Punto 5)*
6. **Estabilidad:** diferenciá **error local** de **error total**, **método estable** de **relativamente estable**, y explicá cómo se comporta el error según el signo de $f_y$. *(Punto 6)*
7. **Análisis del error:** ¿cuáles son las fuentes del error total, cómo depende cada una de $h$, cómo se controla el error total y por qué no conviene un paso $h$ demasiado pequeño? *(Punto 7)*
8. **Selección del método:** ¿qué criterios se consideran? ¿Qué conviene en intervalos cortos, qué en intervalos largos y cuándo se prefiere **RK4**? *(Punto 8)*

---

## Preguntas Integradoras Típicas de Final
- Compará **Bisección**, **Regula Falsi**, **Newton-Raphson** y **Punto Fijo** en: datos iniciales requeridos, orden de convergencia, si usan derivadas y si garantizan convergencia. *(Unidad 3 — Puntos 5–9)*
- Compará **Eliminación de Gauss**, **Gauss-Jordan**, **Factorización LU** y **Gauss-Seidel**: ¿cuándo elegir cada uno? *(Unidad 4 — Puntos 2–6)*
- Compará **Newton-Gregory (ascendente/descendente)**, **Lagrange** e **Interpolación Parabólica Progresiva**: ¿cuándo usar cada uno y qué pasa al agregar un punto nuevo? *(Unidad 5 — Puntos 3, 5, 6 y 7)*
- Compará **Trapecios**, **Simpson 1/3** y **Simpson 3/8** en orden de error, requisitos sobre $n$ y si sirven con una tabla fija de datos. *(Unidad 6 — Puntos 5, 7 y 8)*
- Compará **Euler**, **Euler Modificado**, **RK4** y **Milne** en orden de error, evaluaciones de $f$ por paso, si empiezan por sí mismos y estabilidad en intervalos largos. *(Unidad 7 — Puntos 2–6 y 8)*
