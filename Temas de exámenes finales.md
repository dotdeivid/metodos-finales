# Métodos Computacionales — Finales


## 1. Examen Final Regular: Modalidad y Criterios
- **Formato (escrito + coloquio oral):**
  - Se asignan **3 temas** diferentes para desarrollar por escrito (en algunas mesas permiten elegir un papel entre varios).
  - En el oral, el tribunal (habitualmente **Flavia Pucheta** y/o la decana **Guglielmone**) prácticamente no lee la hoja, sino que pide explicar con tus palabras lo escrito y realiza preguntas puntuales sobre esos mismos 3 temas (no suelen preguntar temas fuera de los asignados).
- **Estructura exigida en cada tema:**
  1. Definición y para qué se utiliza el método.
  2. Deducción o demostración analítica completa de cómo se llega a la fórmula (insisten en mostrar todos los pasos intermedios, cómo comienza el desarrollo y el desarrollo completo de las integrales, no solo el resultado final de las filminas).
  3. Gráfico explicativo con una función de ejemplo genérica (prestan especial atención en métodos de raíces e interpolación y hacen preguntas sobre el dibujo).
  4. Condiciones de aplicabilidad/convergencia (por ejemplo, condiciones de Fourier en Newton-Raphson) y restricciones.
  5. Tratamiento del error (si aplica).
  6. Ventajas, desventajas y comparación con otros métodos (con las que figuran en las filminas suele alcanzar).
- **Criterios de aprobación y bibliografía:**
  - Con desarrollar **2 temas bien** (o 1 bien y 2 medio bien) se aprueba.
  - En algunas mesas priorizan la comprensión y explicación conceptual antes que la memoria exacta, pero presentar las demostraciones completas predispone mucho mejor al tribunal.
  - Para estudiar las demostraciones se recomienda el **libro de Pacce**, ya que las filminas a veces omiten pasos o tienen errores de despeje.

---

## 2. Listado de Temas Tomados en Finales Regulares (Por Mesa)
- **Errores y Aproximación:**
  - **Errores básicos:** errores de redondeo (y sus tipos), error de truncamiento, error total, propagación de errores y estabilidad del método (programación y estabilidad).
  - **Cálculo y aritmética:** épsilon de la computadora, cálculo de errores mediante fórmulas diferenciales, Teorema / Fórmula Fundamental del Cálculo de Errores y problema inverso (cálculo inverso del error).
- **Raíces de Ecuaciones:**
  - *Pregunta oral:* qué es una raíz.
  - **Método de Newton-Raphson:** definición, pasos / deducción analítica completa de la fórmula desde el inicio y convergencia, gráfico explicativo, condiciones de aplicación (Fourier), ejemplos, ventajas y desventajas.
  - **Método de Interpolación Lineal (falsa posición):** deducción analítica de la fórmula (y justificación), gráfica, condiciones de aplicabilidad, ventajas y desventajas frente a otros métodos similares.
  - **Método del Intervalo Medio:** desarrollo, graficar, ventajas y desventajas.
    - *Pregunta oral:* cálculo de $n$ (cantidad de iteraciones).
- **Sistemas de Ecuaciones No Homogéneos:**
  - Definición / conceptualización y clasificación.
  - **Método de Eliminación de Gauss:** desarrollo, demostración, fórmula, ventajas y desventajas.
  - **Método de Gauss-Seidel:** desarrollo, cuándo se usa / aplicabilidad, ventajas y desventajas.
- **Sistemas de Ecuaciones Homogéneos:**
  - Conceptualización (*pregunta oral:* qué es un sistema homogéneo).
  - **Método de Faddeev-LeVerrier:** deducción de la fórmula, ventajas y desventajas.
    - *Pregunta oral:* cuál es el otro método de resolución de sistemas homogéneos y qué ventaja tiene Faddeev-LeVerrier sobre el método de las potencias.
  - **Método de las Potencias:** desarrollo, ventajas y desventajas.
- **Interpolación y Diferenciación Numérica:**
  - **Método de Lagrange.**
  - **Interpolación inversa lineal:** demostración, fórmula y ejemplos.
  - **Diferenciación numérica:** para qué se utiliza, desarrollo y obtención de fórmulas de derivación a partir de la fórmula de Newton-Gregory (Ascendente o Descendente).
- **Integración Numérica:**
  - **Método de Simpson 1/3:** para qué sirve, desarrollo completo de la fórmula y de la integral, demostración, fórmulas, ejemplos, limitaciones/condiciones y cómo resolver en caso de no poder integrar / si no se aplica.
  - **Método de Simpson 3/8:** cuándo se utiliza, desarrollo completo de la fórmula, restricciones/limitaciones y qué hacer si no se puede aplicar.
    - *Preguntas orales:* ventaja de Simpson respecto al método de los trapecios y cómo resolver si se tienen 10 puntos.
- **Ecuaciones Diferenciales:**
  - *Pregunta oral:* qué es una ecuación diferencial.
  - Problemas de valores iniciales, error en las variables iniciales y métodos para comenzar por sí mismos.
  - **Método de Euler Modificado:** desarrollo, clasificación y tratamiento del error.
    - *Pregunta oral:* relación del error con la serie de Taylor.

---

## 3. Guía de Estudio — Listado Unificado de Temas Tomados

### Unidad 1: Introducción a los Métodos Numéricos
- Sin temas específicos registrados de forma aislada en los finales *(convergencia y Series de Taylor se evalúan integrados en las unidades siguientes)*

### Unidad 2: Aproximación y Error
- Error de redondeo (y sus tipos)
- Error de truncamiento
- Error total y propagación de errores
- Estabilidad en los métodos numéricos y condición (programación y estabilidad)
- Épsilon de la computadora
- Cálculo de errores mediante fórmulas diferenciales
- Fórmula Fundamental del Cálculo de Errores
- Problema inverso del cálculo de errores

### Unidad 3: Raíces de Ecuaciones
- Concepto de raíz
- Método del Intervalo Medio o Bisección (y cálculo de $n$)
- Método de Interpolación Lineal o de Regula Falsi
- Método de Newton-Raphson (deducción, convergencia, gráfico y condiciones de Fourier)

### Unidad 4: Ecuaciones Lineales Simultáneas (Sistemas de Ecuaciones)
- **Sistemas No Homogéneos:**
  - Definición y clasificación
  - Método de Eliminación de Gauss
  - Método de Gauss-Seidel
- **Sistemas Homogéneos:**
  - Definición
  - Método de Faddeev-LeVerrier
  - Método de las Potencias

### Unidad 5: Interpolación Numérica
- Método de interpolación de Lagrange
- Interpolación inversa lineal

### Unidad 6: Diferenciación e Integración Numérica
- Diferenciación numérica a partir de Newton-Gregory (Ascendente o Descendente)
- Método de Simpson 1/3
- Método de Simpson 3/8
- Combinación de métodos de integración (y comparación con Trapecios)

### Unidad 7: Integración de Ecuaciones Diferenciales
- Concepto de ecuación diferencial
- Problemas de valores iniciales
- Error en las variables iniciales
- Métodos para comenzar por sí mismos
- Método de Euler Modificado (clasificación y relación del error con la serie de Taylor)

