¡Claro que sí! Con gusto resolveré el ejercicio 8 paso a paso y te explicaré cómo puedes abordar problemas similares por tu cuenta.

### **Resolución del Ejercicio 8**

Este problema nos pide calcular la esperanza y la varianza de una variable aleatoria X, y luego usar esos valores para encontrar la esperanza y varianza de transformaciones de X.

**Datos iniciales del problema:**
*   E[(X − 1)²] = 10
*   E[(X − 2)²] = 6

---

#### **a) Calcule E(X) y σ²ₓ**

Para encontrar la Esperanza (E(X)) y la Varianza (σ²ₓ), primero debemos trabajar con los datos que nos dieron. La clave es expandir los cuadrados y usar las propiedades de la esperanza.

**Paso 1: Expandir las expresiones y aplicar la propiedad de linealidad de la esperanza.**

La esperanza de una suma es la suma de las esperanzas (E[A+B] = E[A] + E[B]) y las constantes pueden salir fuera (E[c*A] = c*E[A]).

*   Para la primera ecuación:
    E[(X - 1)²] = E[X² - 2X + 1]
    Usando la linealidad: E[X²] - E[2X] + E = 10
    Simplificando: **E[X²] - 2E[X] + 1 = 10**  (Ecuación 1)

*   Para la segunda ecuación:
    E[(X - 2)²] = E[X² - 4X + 4]
    Usando la linealidad: E[X²] - E[4X] + E = 6
    Simplificando: **E[X²] - 4E[X] + 4 = 6** (Ecuación 2)

**Paso 2: Resolver el sistema de ecuaciones.**

Ahora tenemos un sistema de dos ecuaciones con dos incógnitas (E[X] y E[X²]):

1.  E[X²] - 2E[X] = 9
2.  E[X²] - 4E[X] = 2

Para resolverlo, restamos la Ecuación 2 de la Ecuación 1:
(E[X²] - 2E[X]) - (E[X²] - 4E[X]) = 9 - 2
2E[X] = 7
**E(X) = 7/2 = 3,5**

Ya tenemos el valor de la esperanza.

**Paso 3: Calcular E[X²].**

Sustituimos el valor de E(X) en cualquiera de las dos ecuaciones originales. Usemos la Ecuación 1:
E[X²] - 2(7/2) = 9
E[X²] - 7 = 9
**E[X²] = 16**

**Paso 4: Calcular la Varianza (σ²ₓ).**

Usamos la fórmula fundamental de la varianza: σ²ₓ = E[X²] - (E[X])²
σ²ₓ = 16 - (7/2)²
σ²ₓ = 16 - 49/4
σ²ₓ = 64/4 - 49/4 = 15/4
**σ²ₓ = 3,75**

**Respuesta a):**
*   **E(X) = 3,5**
*   **σ²ₓ = 3,75**

---

#### **b) Calcule las siguientes expresiones**

Aquí aplicaremos las propiedades de la esperanza y la varianza para una transformación lineal de la forma `aX + b`.

*   **Propiedades a utilizar:**
    *   `E[aX + b] = aE[X] + b`
    *   `σ²ₐₓ₊♭ = a²σ²ₓ`
    *   La desviación estándar (σ) es la raíz cuadrada de la varianza (σ²).

**I) E(3X - 2)**
Aplicamos la propiedad de la esperanza con a=3 y b=-2:
E[3X - 2] = 3 * E[X] - 2
E[3X - 2] = 3 * (3,5) - 2 = 10,5 - 2 = **8,5**

**II) σ²₃ₓ₋₂**
Aplicamos la propiedad de la varianza con a=3 y b=-2:
σ²₃ₓ₋₂ = 3² * σ²ₓ
σ²₃ₓ₋₂ = 9 * (3,75) = **33,75**

**III) σ₃ₓ₋₂**
Es la raíz cuadrada del resultado anterior (la desviación estándar):
σ₃ₓ₋₂ = √33,75 ≈ **5,81**

**IV) σ²₋ₓ**
Podemos escribir `-X` como `(-1)X + 0`. Aplicamos la propiedad de la varianza con a=-1:
σ²₋ₓ = (-1)² * σ²ₓ
σ²₋ₓ = 1 * σ²ₓ = **3,75**
(La varianza no cambia al multiplicar la variable por -1).

**V) σ₋ₓ**
Es la raíz cuadrada del resultado anterior:
σ₋ₓ = √3,75 ≈ **1,94**

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

Para resolver este tipo de problemas, sigue estos pasos y ten claros los siguientes conceptos:

1.  **Entiende los datos que te dan:** El problema te da valores de "momentos". Un momento es la esperanza de una potencia de la variable aleatoria. E[(X-c)²] es un "momento central de segundo orden" si c fuera la media, pero aquí es simplemente la esperanza de una expresión cuadrática.

2.  **Usa la Linealidad de la Esperanza:** Esta es tu herramienta más importante al principio.
    *   Recuerda siempre que puedes "separar" las sumas y restas dentro de una `E[...]`.
    *   `E[expresión1 + expresión2] = E[expresión1] + E[expresión2]`
    *   Recuerda que puedes "sacar" las constantes que multiplican.
    *   `E[constante * X] = constante * E[X]`
    *   La esperanza de una constante es la propia constante. `E[constante] = constante`.
    *   **Acción clave:** Si ves una expresión como `E[(X - c)²]`, tu primer instinto debe ser **expandir el cuadrado** (`X² - 2cX + c²`) y luego aplicar la linealidad.

3.  **Plantea un Sistema de Ecuaciones:** Al aplicar el paso anterior a los datos que te dan, a menudo obtendrás varias ecuaciones con las mismas incógnitas (casi siempre `E(X)` y `E(X²)`). Resuelve este sistema como lo harías en álgebra.

4.  **Conoce la Fórmula Clave de la Varianza:** La varianza (σ²ₓ) se define como `E[(X - E[X])²]`, pero casi siempre es más fácil de calcular con su fórmula alternativa:
    **σ²ₓ = E[X²] - (E[X])²**
    Esta fórmula conecta directamente las dos incógnitas que calculaste en el paso anterior.

5.  **Domina las Propiedades de Transformación Lineal (aX+b):** Una vez que tienes `E(X)` y `σ²ₓ`, los problemas suelen pedirte que calcules la esperanza o varianza de una versión modificada de X.
    *   **Para la Esperanza:** Es muy intuitiva. `E[aX + b] = aE[X] + b`. La esperanza se escala y se desplaza igual que la variable.
    *   **Para la Varianza:** ¡Cuidado! `σ²ₐₓ₊♭ = a²σ²ₓ`. La constante que suma (`b`) no afecta a la dispersión (varianza). La constante que multiplica (`a`) afecta a la dispersión al cuadrado. Piensa que si duplicas todos los valores (`a=2`), la dispersión se cuadruplica (`a²=4`).

Siguiendo estos 5 pasos, podrás resolver la gran mayoría de problemas que involucran el cálculo de momentos, esperanza y varianza a partir de información inicial similar.

---


¡Por supuesto! Analicemos y resolvamos el ejercicio 9. Este es un problema clásico de un modelo de probabilidad muy común.

### **Resolución del Ejercicio 9**

Este problema describe un proceso en el que se repiten pruebas (preguntas) hasta que ocurre un evento específico (una respuesta incorrecta).

**Datos iniciales del problema:**
*   Probabilidad de que el estudiante responda correctamente a una pregunta = 0.9.
*   El examen se detiene cuando el estudiante responde incorrectamente.
*   La variable aleatoria `X` es el número de preguntas suplementarias formuladas.

---

#### **a) Obtenga la distribución de probabilidades de la variable aleatoria X**

**Paso 1: Identificar el modelo de probabilidad.**
El escenario describe una serie de ensayos de Bernoulli independientes (cada pregunta es un ensayo con dos resultados: correcta o incorrecta) que se detienen cuando ocurre el primer "éxito". En este contexto, el "éxito" que detiene el proceso es que el estudiante responda **incorrectamente**.

Este es el escenario exacto de una **Distribución Geométrica**.

**Paso 2: Definir los parámetros.**
*   Un "ensayo" es hacer una pregunta.
*   El "éxito" (evento que buscamos y que detiene todo) es una respuesta **incorrecta**.
*   La probabilidad de "éxito" en un ensayo es `p`.
    `p = P(respuesta incorrecta) = 1 - P(respuesta correcta) = 1 - 0.9 = 0.1`
*   La probabilidad de "fracaso" (respuesta correcta) es `q = 1 - p = 0.9`.

La variable `X` cuenta el número de ensayos necesarios para obtener el primer éxito.
*   `X = 1` significa que la primera pregunta fue respondida incorrectamente.
*   `X = 2` significa que la primera fue correcta (fracaso) y la segunda fue incorrecta (éxito).
*   `X = k` significa que hubo `k-1` respuestas correctas seguidas de 1 respuesta incorrecta.

**Paso 3: Escribir la función de probabilidad.**
La fórmula de la función de masa de probabilidad para una distribución geométrica es:
`P(X = k) = q^(k-1) * p`

Sustituyendo nuestros valores:
**P(X = k) = (0.9)^(k-1) * (0.1)** , para k = 1, 2, 3, ...

Esta es la distribución de probabilidad de X.

---

#### **b) Determine si la siguiente información es verdadera o falsa**

**1) El número más probable de preguntas suplementarias hechas al estudiante es 2.**

"El número más probable" se refiere a la **moda** de la distribución. Para una distribución geométrica, la probabilidad es máxima cuando `k` es el menor posible, es decir, `k=1`.
Vamos a calcularlo para verificar:
*   `P(X = 1) = (0.9)⁰ * (0.1) = 1 * 0.1 = 0.1`
*   `P(X = 2) = (0.9)¹ * (0.1) = 0.9 * 0.1 = 0.09`
*   `P(X = 3) = (0.9)² * (0.1) = 0.81 * 0.1 = 0.081`

Como `0.1 > 0.09 > 0.081`, la probabilidad disminuye a medida que `k` aumenta. El valor más probable es X=1.
Por lo tanto, la afirmación es **FALSA**.

**2) P(X > 5) ≈ 0,59**

Podríamos calcular `P(X=6) + P(X=7) + ...`, pero es infinito. Una forma mucho más fácil es usar una propiedad de la distribución geométrica o el evento complementario.

*   **Método del evento complementario:** `P(X > 5) = 1 - P(X ≤ 5)`. Esto implica calcular P(1), P(2), P(3), P(4) y P(5) y sumarlos.
*   **Método de la propiedad de la cola (más rápido):** La probabilidad de que el primer éxito ocurra *después* del ensayo `k` es la probabilidad de tener `k` fracasos seguidos. La fórmula es `P(X > k) = q^k`.

Apliquemos el segundo método con `k=5`:
`P(X > 5) = (0.9)⁵ = 0.59049`
Aproximando, `0.59049 ≈ 0.59`.
Por lo tanto, la afirmación es **VERDADERA**.

**3) P(1 < X ≤ 3) = 0,171**

Esta expresión nos pide la probabilidad de que X sea 2 o 3.
`P(1 < X ≤ 3) = P(X = 2) + P(X = 3)`
Ya calculamos estos valores en el punto 1:
*   `P(X = 2) = 0.09`
*   `P(X = 3) = 0.081`

Sumándolos: `0.09 + 0.081 = 0.171`.
Por lo tanto, la afirmación es **VERDADERA**.

---

#### **c) ¿Cómo calcularía el número esperado de respuestas suplementarias formuladas al estudiante?**

"Número esperado" es otra forma de decir **Esperanza Matemática** o **Valor Esperado (E[X])**.
Para una distribución geométrica con probabilidad de éxito `p`, la fórmula de la esperanza es:
**E[X] = 1 / p**

Para calcularla, simplemente sustituimos nuestro valor de `p`:
`E[X] = 1 / 0.1 = 10`

**Significado:** En promedio, a lo largo de muchos exámenes de este tipo, el examinador esperaría formular 10 preguntas hasta que un estudiante responda incorrectamente.

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

Resolver estos problemas se reduce a un proceso de 4 pasos:

1.  **Identificar el Modelo de Probabilidad:** Este es el paso más crucial. Hazte estas preguntas sobre el problema:
    *   **¿Se repite un experimento una y otra vez?** (Sí, hacer preguntas).
    *   **¿Hay solo dos resultados posibles para cada experimento?** (Sí, respuesta correcta o incorrecta).
    *   **¿La probabilidad de cada resultado es constante?** (Sí, siempre 0.9 para correcta).
    *   **¿La variable cuenta el número de intentos HASTA que ocurre un evento por primera vez?** (Sí, hasta la primera respuesta incorrecta).

    Si la respuesta a todas estas preguntas es "sí", el modelo es una **Distribución Geométrica**. (Si la pregunta fuera "¿cuántas respuestas incorrectas hay en 10 preguntas?", sería una Distribución Binomial, porque el número de intentos es fijo).

2.  **Definir el "Éxito" y su Probabilidad (p):** En probabilidad, "éxito" no significa algo bueno. Es simplemente el evento que estás buscando o que detiene el proceso. En este caso, el proceso se detiene con una respuesta incorrecta, por lo tanto:
    *   **Éxito = Respuesta Incorrecta**
    *   **p = P(Éxito) = 1 - 0.9 = 0.1**

3.  **Aplicar las Fórmulas Correctas:** Una vez que sabes que es una Geométrica con p=0.1, solo necesitas recordar (o tener a mano) sus fórmulas principales:
    *   **Probabilidad de un valor exacto:** `P(X = k) = q^(k-1) * p` (La probabilidad de `k-1` fracasos seguidos de 1 éxito).
    *   **Valor Esperado (promedio):** `E[X] = 1 / p`
    *   **Probabilidad de que tarde "más de k" intentos:** `P(X > k) = q^k` (Esta es la probabilidad de tener `k` fracasos seguidos, lo que obliga al primer éxito a ser después).

4.  **Traducir la Pregunta a una Fórmula:** Entiende lo que te están pidiendo en términos matemáticos.
    *   "Distribución de probabilidad" -> Pide la fórmula general `P(X=k)`.
    *   "El número más probable" -> Pide la **moda**. Para la geométrica, siempre es 1.
    *   "La probabilidad de que X esté entre a y b" -> Suma las `P(X=k)` para todos los `k` en ese rango.
    *   "Número esperado" o "promedio" -> Pide la **Esperanza** `E[X]`.

Si sigues esta lógica (Identificar -> Definir -> Aplicar Fórmula -> Traducir), podrás resolver con confianza problemas de este tipo.
---
¡Excelente! El ejercicio 10 es un ejemplo perfecto para entender las variables aleatorias continuas, específicamente la distribución uniforme.

Vamos a resolverlo paso a paso.

### **Resolución del Ejercicio 10**

**Información Clave:** La variable aleatoria X tiene una **distribución uniforme** en el intervalo ****.
Esto significa que cualquier valor entre 3 y 6 tiene la misma probabilidad de ocurrir.

**Paso Fundamental: Definir las funciones de la distribución.**
Antes de responder cualquier pregunta, lo primero que debemos hacer es escribir la **función de densidad (f(x))** y la **función de distribución (F(x))**.

Para una distribución uniforme en `[a, b]`:
*   `a = 3`
*   `b = 6`

1.  **Función de Densidad (f(x))**: Su valor es `1 / (b - a)` dentro del intervalo y 0 fuera.
    `f(x) = 1 / (6 - 3) = 1/3`
    Entonces, la función es:
    `f(x) = { 1/3 si 3 ≤ x ≤ 6`
    `f(x) = { 0 en otro caso`
    Esto representa un rectángulo de base (6-3)=3 y altura 1/3. El área total es 3 * (1/3) = 1, como debe ser.

2.  **Función de Distribución (F(x))**: Representa `P(X ≤ x)`. Es el área acumulada.
    *   Si `x < 3`, el área acumulada es 0.
    *   Si `3 ≤ x ≤ 6`, el área es `(x - 3) * (1/3)`.
    *   Si `x > 6`, ya hemos acumulado toda el área, que es 1.
    Entonces, la función es:
    `F(x) = { 0 si x < 3`
    `F(x) = { (x - 3) / 3 si 3 ≤ x ≤ 6`
    `F(x) = { 1 si x > 6`

Ahora que tenemos nuestras herramientas, podemos resolver el ejercicio.

---

#### **a) Calcule:**

**1) P(X = 3)**
Para cualquier variable aleatoria continua, la probabilidad de que tome un valor *exacto* es siempre **0**. Imagina una línea infinitamente delgada; no tiene área.
**P(X = 3) = 0**

**2) P(X < 3)**
La variable está definida en el intervalo. Por lo tanto, la probabilidad de que tome un valor menor a 3 es **0**.

**3) P(|X| ≤ 4)**
Primero, resolvemos la desigualdad: `|X| ≤ 4` es lo mismo que `-4 ≤ X ≤ 4`.
Ahora, intersectamos este rango con el dominio de nuestra variable, que es `[3, 6]`.
La intersección de `[-4, 4]` y `[3, 6]` es el intervalo ****.
Nos piden calcular `P(3 ≤ X ≤ 4)`. Para una distribución uniforme, la probabilidad es el área del rectángulo correspondiente.
*   Base del intervalo = `4 - 3 = 1`
*   Altura (valor de f(x)) = `1/3`
*   Probabilidad = Base × Altura = `1 * (1/3) = 1/3`
**P(|X| ≤ 4) = 1/3**

**4) P(|X - 2| ≤ 3)**
Primero, resolvemos la desigualdad: `-3 ≤ X - 2 ≤ 3`.
Sumamos 2 a todas las partes: `-1 ≤ X ≤ 5`.
Ahora, intersectamos este rango `[-1, 5]` con el dominio de la variable `[3, 6]`.
La intersección es el intervalo ****.
Nos piden calcular `P(3 ≤ X ≤ 5)`.
*   Base del intervalo = `5 - 3 = 2`
*   Altura = `1/3`
*   Probabilidad = Base × Altura = `2 * (1/3) = 2/3`
**P(|X - 2| ≤ 3) = 2/3**

---

#### **b) Halle el valor de t para que P(X ≥ t) = 1/3.**

`P(X ≥ t)` es lo mismo que `P(t ≤ X ≤ 6)`.
Sabemos que esta probabilidad se calcula como `(Base) * (Altura)`.
*   Base = `6 - t`
*   Altura = `1/3`
La ecuación es: `(6 - t) * (1/3) = 1/3`.
Dividiendo ambos lados por 1/3, obtenemos `6 - t = 1`.
Resolviendo para t: **t = 5**.

---

#### **c) Represente gráficamente las funciones de densidad y distribución.**

*   **Gráfica de la Función de Densidad f(x):**
    Es un rectángulo. El eje horizontal es 'x'. El eje vertical es 'f(x)'.
    *   La gráfica es una línea horizontal en `y=0` hasta `x=3`.
    *   En `x=3`, salta a una altura de `y=1/3`.
    *   Se mantiene como una línea horizontal en `y=1/3` hasta `x=6`.
    *   En `x=6`, baja de nuevo a `y=0` y continúa así.

*   **Gráfica de la Función de Distribución F(x):**
    Es una rampa. El eje horizontal es 'x'. El eje vertical es 'F(x)'.
    *   La gráfica es una línea horizontal en `y=0` hasta `x=3`.
    *   En `x=3`, empieza a subir como una línea recta.
    *   En `x=6`, alcanza el valor `y=1` (puedes verificar: F(6) = (6-3)/3 = 1).
    *   A partir de `x=6`, se mantiene como una línea horizontal en `y=1`.

---

#### **d) Calcule los momentos ordinarios de orden menor o igual que 3.**

Esto significa calcular E[X¹], E[X²], y E[X³].

*   **Momento de orden 1 (Esperanza, E[X]):**
    Para una uniforme, la esperanza es simplemente el punto medio del intervalo.
    `E[X] = (a + b) / 2 = (3 + 6) / 2 = 9 / 2 = 4.5`

*   **Momento de orden 2 (E[X²]):**
    Aquí sí debemos usar la integral: `E[X²] = ∫ x² * f(x) dx`
    `E[X²] = ∫³⁶ x² * (1/3) dx = (1/3) * [x³/3]³⁶ = (1/9) * [6³ - 3³]`
    `E[X²] = (1/9) * [216 - 27] = 189 / 9 = 21`

*   **Momento de orden 3 (E[X³]):**
    `E[X³] = ∫ x³ * f(x) dx`
    `E[X³] = ∫³⁶ x³ * (1/3) dx = (1/3) * [x⁴/4]³⁶ = (1/12) * [6⁴ - 3⁴]`
    `E[X³] = (1/12) * [1296 - 81] = 1215 / 12 = 405 / 4 = 101.25`

---

#### **e) Calcule la varianza y el coeficiente de asimetría.**

*   **Varianza (σ²):**
    Podemos usar la fórmula `σ² = E[X²] - (E[X])²`.
    `σ² = 21 - (4.5)² = 21 - 20.25 = 0.75`
    Alternativamente, para una uniforme existe una fórmula directa:
    `σ² = (b - a)² / 12 = (6 - 3)² / 12 = 3² / 12 = 9 / 12 = 3/4 = 0.75`

*   **Coeficiente de Asimetría:**
    La distribución uniforme es perfectamente **simétrica**. Su gráfica de densidad es un rectángulo. Para cualquier distribución simétrica, el coeficiente de asimetría es **0**.

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

1.  **Paso 1: Identificar el Modelo.** Lo primero es leer el problema y reconocer las palabras clave. Si dice "**distribución uniforme** en un intervalo **[a, b]**", ya tienes el 90% del camino hecho.

2.  **Paso 2: Escribir tus Herramientas (f(x) y F(x)).** Antes de hacer cualquier cálculo, escribe las fórmulas de la función de densidad `f(x) = 1/(b-a)` y la de distribución `F(x)`. Esto te da la base para todo lo demás.

3.  **Paso 3: Pensar en Áreas, no solo en Fórmulas.** Para una distribución uniforme, **la probabilidad es el área de un rectángulo**.
    *   `P(c ≤ X ≤ d) = (d - c) * (1 / (b - a))`
    *   `Base = (d - c)`
    *   `Altura = 1 / (b - a)`
    Esta simple idea resuelve la mayoría de las preguntas de probabilidad (como las del punto `a` y `b`) sin necesidad de integrar. Recuerda siempre que la probabilidad de un punto exacto (`P(X=c)`) en una distribución continua es cero.

4.  **Paso 4: Usar las Fórmulas de Atajo.** Para la media y la varianza de distribuciones comunes (como la uniforme), existen fórmulas directas que son mucho más rápidas que calcularlas a través de las integrales de los momentos.
    *   **Media (Esperanza):** `E[X] = (a + b) / 2` (el punto medio)
    *   **Varianza:** `σ² = (b - a)² / 12`
    Aprende estas dos fórmulas de memoria para la distribución uniforme.

5.  **Paso 5: Recordar los Conceptos.** Ciertas preguntas apelan a tu comprensión conceptual.
    *   "Asimetría": Si la gráfica de `f(x)` es simétrica (como un rectángulo, una campana de Gauss, un triángulo isósceles), el coeficiente de asimetría es 0. No necesitas calcular nada.

Siguiendo estos 5 pasos—**Identificar, Escribir Herramientas, Pensar en Áreas, Usar Atajos y Recordar Conceptos**—podrás abordar cualquier problema de distribución uniforme con confianza.

---

¡Claro que sí! Este ejercicio es un excelente ejemplo de cómo trabajar con una variable aleatoria continua que no sigue una distribución "famosa" como la uniforme o la normal. La clave es dominar el concepto de integración.

Vamos a resolverlo.

### **Resolución del Ejercicio 11**

**Datos iniciales del problema:**
*   Variable aleatoria `X`: tiempo de vida útil en días de un medicamento.
*   Función de densidad de probabilidad (f(x)):
    *   `f(x) = 20000 / (x + 100)³` si `x > 0`
    *   `f(x) = 0` en otro caso

---

#### **a) Obtenga la función de distribución de la variable aleatoria X.**

La función de distribución, `F(x)`, representa la probabilidad acumulada hasta un valor `x`, es decir, `P(X ≤ x)`. Se calcula integrando la función de densidad `f(t)` desde el límite inferior del dominio (en este caso, 0) hasta `x`.

**Paso 1: Plantear la integral.**
`F(x) = ∫₀ˣ f(t) dt = ∫₀ˣ [20000 / (t + 100)³] dt`

**Paso 2: Resolver la integral.**
Podemos sacar la constante 20000 fuera de la integral. Para la parte restante, usamos una sustitución:
*   Sea `u = t + 100`, entonces `du = dt`.
*   La integral se convierte en: `∫ u⁻³ du = u⁻² / -2 = -1 / (2u²)`.

Sustituimos `u` de nuevo por `t + 100`:
`∫ [1 / (t + 100)³] dt = -1 / (2(t + 100)²) `

**Paso 3: Evaluar la integral definida.**
Ahora aplicamos los límites de integración (de 0 a x) a nuestro resultado:
`F(x) = 20000 * [ -1 / (2(t + 100)²) ]` evaluado de `t=0` a `t=x`.
`F(x) = -10000 * [ 1 / (t + 100)² ]` evaluado de `t=0` a `t=x`.
`F(x) = -10000 * [ (1 / (x + 100)²) - (1 / (0 + 100)²) ]`
`F(x) = -10000 * [ (1 / (x + 100)²) - (1 / 10000) ]`
`F(x) = -10000 / (x + 100)² + 1`

**Paso 4: Escribir la función de distribución completa.**
Debemos incluir el caso para `x ≤ 0`, donde la probabilidad acumulada es 0.
`F(x) = { 0 si x ≤ 0`
`F(x) = { 1 - 10000 / (x + 100)² si x > 0`

---

#### **b) Calcule la probabilidad de que un frasco de este medicamento tenga una vida útil de:**

Ahora que tenemos la función de distribución `F(x)`, calcular probabilidades es mucho más fácil, ya que evita tener que integrar cada vez.

**1) 200 días** (se interpreta como "a lo sumo 200 días" o `P(X ≤ 200)`)
Esto es, por definición, `F(200)`.
`F(200) = 1 - 10000 / (200 + 100)² = 1 - 10000 / (300)²`
`= 1 - 10000 / 90000 = 1 - 1/9 = 8/9`
**Probabilidad ≈ 0.8889 o 88.89%**

**2) al menos 200 días** (`P(X ≥ 200)`)
Podemos usar la regla del complemento: `P(X ≥ a) = 1 - P(X < a)`. Para variables continuas, esto es igual a `1 - P(X ≤ a) = 1 - F(a)`.
`P(X ≥ 200) = 1 - F(200) = 1 - (8/9) = 1/9`
**Probabilidad ≈ 0.1111 o 11.11%**

**3) cualquier duración entre 80 y 120 días** (`P(80 ≤ X ≤ 120)`)
Usamos la propiedad `P(a ≤ X ≤ b) = F(b) - F(a)`.
*   `F(120) = 1 - 10000 / (120 + 100)² = 1 - 10000 / 220² = 1 - 10000 / 48400 = 1 - 25/121 = 96/121`
*   `F(80) = 1 - 10000 / (80 + 100)² = 1 - 10000 / 180² = 1 - 10000 / 32400 = 1 - 25/81 = 56/81`

`P(80 ≤ X ≤ 120) = F(120) - F(80) = 96/121 - 56/81 ≈ 0.7934 - 0.6914 = 0.102`
**Probabilidad ≈ 0.102 o 10.2%**

**4) entre 80 y 120 días, si se sabe que dura más de 80 días**
Esta es una **probabilidad condicional**: `P(80 < X ≤ 120 | X > 80)`.
La fórmula es: `P(A | B) = P(A ∩ B) / P(B)`.
*   Evento A: `80 < X ≤ 120`
*   Evento B: `X > 80`
*   La intersección (A ∩ B) es que ocurran ambos eventos, lo cual es simplemente `80 < X ≤ 120`.

Entonces, la fórmula se convierte en: `P(80 < X ≤ 120) / P(X > 80)`.
*   **Numerador:** Ya lo calculamos en el punto 3: `F(120) - F(80)`.
*   **Denominador:** `P(X > 80) = 1 - F(80)`.

Vamos a calcularlo usando las fracciones para mayor precisión:
*   `F(120) - F(80) = (1 - 25/121) - (1 - 25/81) = 25/81 - 25/121`
*   `1 - F(80) = 1 - (1 - 25/81) = 25/81`

Dividiendo: `(25/81 - 25/121) / (25/81) = 1 - (25/121) / (25/81) = 1 - (81/121) = 40/121`
**Probabilidad ≈ 0.3306 o 33.06%**

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

Para resolver cualquier problema que te da una función de densidad `f(x)`:

1.  **Paso 1: El Objetivo Principal - Encontrar la Función de Distribución F(x).**
    Casi siempre, tu primer paso debe ser calcular `F(x)`. Es la "llave maestra" para resolver el resto del problema. Recuerda siempre que **F(x) es la integral de f(x)**. Una vez que la tienes, evitas tener que hacer integrales una y otra vez.

2.  **Paso 2: Domina las Tres Reglas de Probabilidad con F(x).**
    Toda pregunta sobre probabilidad se puede traducir a una de estas tres operaciones con `F(x)`:
    *   **Probabilidad "menor o igual que" a:** `P(X ≤ a) = F(a)`
    *   **Probabilidad "mayor o igual que" a:** `P(X ≥ a) = 1 - F(a)`
    *   **Probabilidad "entre" a y b:** `P(a ≤ X ≤ b) = F(b) - F(a)`

3.  **Paso 3: Desglosa la Probabilidad Condicional.**
    Cuando veas las palabras "si se sabe que", "dado que", o "a condición de que", es una señal de alerta para la probabilidad condicional.
    *   Recuerda la fórmula: `P(A | B) = P(A y B ocurren juntos) / P(B)`.
    *   **Traduce** los eventos A y B a desigualdades matemáticas (ej: `X > 80`).
    *   **Calcula** la probabilidad del denominador (`P(B)`) usando una de las tres reglas del Paso 2.
    *   **Calcula** la probabilidad del numerador (`P(A ∩ B)`), que a menudo se simplifica. En nuestro ejemplo, la probabilidad de que la vida esté entre 80 y 120, *y* que sea mayor que 80, es simplemente la probabilidad de que esté entre 80 y 120.

Siguiendo esta estrategia—**1. Integrar para hallar F(x), 2. Usar las 3 reglas de F(x) para probabilidades, y 3. Desglosar la fórmula condicional**—estarás equipado para resolver la mayoría de los problemas de variables aleatorias continuas.

---
¡Excelente! Me alegra que sigamos avanzando.

Sin embargo, hay una pequeña corrección importante en tu premisa. El ejercicio 10 era sobre la distribución uniforme, pero **el ejercicio 12 trata sobre una distribución continua general**, definida por una función cuadrática. No es uniforme. Este tipo de problema es fundamental para entender cómo funcionan las variables continuas en general.

Vamos a resolverlo paso a paso.

### **Resolución del Ejercicio 12**

**Datos iniciales del problema:**
*   `X` es una variable aleatoria continua.
*   Función de distribución: `F(x) = x²/12 + kx` para `0 < x < a`.
*   Se sabe que `P(X ≥ 2) = 1/2`.

El objetivo es encontrar los parámetros `k` y `a`, y luego calcular la función de densidad, la esperanza y la varianza.

---

#### **a) y b) Calcule el valor de k y el extremo superior del intervalo (a)**

Para encontrar dos incógnitas (`k` y `a`), necesitamos dos ecuaciones. Las obtendremos de las propiedades fundamentales de una función de distribución y de la información que nos da el problema.

**Paso 1: Usar la información dada `P(X ≥ 2) = 1/2`**
Recordemos la regla del complemento: `P(X ≥ 2) = 1 - P(X < 2)`.
Para una variable continua, `P(X < 2)` es lo mismo que `P(X ≤ 2)`, que es `F(2)`.
Entonces, la ecuación es: `1 - F(2) = 1/2`, lo que simplifica a **`F(2) = 1/2`**.

Sustituyamos `x=2` en la fórmula de `F(x)`:
`F(2) = 2²/12 + k(2) = 1/2`
`4/12 + 2k = 1/2`
`1/3 + 2k = 1/2`
`2k = 1/2 - 1/3 = 3/6 - 2/6 = 1/6`
**k = 1/12**
¡Ya tenemos el valor de `k`!

**Paso 2: Usar la propiedad fundamental de F(x)**
Una función de distribución debe acumular una probabilidad total de 1 al final de su intervalo. Por lo tanto, **`F(a) = 1`**.

Ahora que conocemos `k`, podemos usar esta propiedad para encontrar `a`.
`F(a) = a²/12 + (1/12)a = 1`
Multiplicamos toda la ecuación por 12 para eliminar las fracciones:
`a² + a = 12`
Reordenamos para formar una ecuación cuadrática:
`a² + a - 12 = 0`

**Paso 3: Resolver la ecuación cuadrática**
Podemos factorizar la ecuación:
`(a + 4)(a - 3) = 0`
Las soluciones son `a = -4` y `a = 3`.
Como el intervalo de la variable es `(0, a)`, `a` debe ser un valor positivo.
Por lo tanto, **a = 3**.

**Respuesta a) y b):**
*   **k = 1/12**
*   **a = 3**

---

#### **c) Calcule la función de densidad de probabilidad (f(x))**

La función de densidad `f(x)` es la derivada de la función de distribución `F(x)`.
`F(x) = x²/12 + (1/12)x`
`f(x) = d/dx [x²/12 + x/12] = 2x/12 + 1/12 = x/6 + 1/12`

Escribimos la función completa, incluyendo su dominio:
`f(x) = { (x/6 + 1/12) si 0 < x < 3`
`f(x) = { 0 en otro caso`

---

#### **d) Calcule la esperanza, la varianza y la desviación típica**

**Paso 1: Calcular la Esperanza (E[X])**
La esperanza se calcula con la integral `E[X] = ∫ x * f(x) dx`.
`E[X] = ∫₀³ x * (x/6 + 1/12) dx = ∫₀³ (x²/6 + x/12) dx`
Integramos:
`= [x³/18 + x²/24]` evaluado de 0 a 3.
`= (3³/18 + 3²/24) - (0) = (27/18 + 9/24)`
Simplificamos las fracciones:
`= (3/2 + 3/8) = 12/8 + 3/8 = 15/8`
**E[X] = 1.875**

**Paso 2: Calcular E[X²] para hallar la Varianza**
Usaremos la fórmula `σ² = E[X²] - (E[X])²`. Primero necesitamos `E[X²]`.
`E[X²] = ∫ x² * f(x) dx = ∫₀³ x² * (x/6 + 1/12) dx = ∫₀³ (x³/6 + x²/12) dx`
Integramos:
`= [x⁴/24 + x³/36]` evaluado de 0 a 3.
`= (3⁴/24 + 3³/36) - (0) = (81/24 + 27/36)`
Simplificamos las fracciones:
`= (27/8 + 3/4) = 27/8 + 6/8 = 33/8`
**E[X²] = 4.125**

**Paso 3: Calcular la Varianza (σ²)**
`σ² = E[X²] - (E[X])² = 33/8 - (15/8)²`
`σ² = 33/8 - 225/64 = (33*8)/64 - 225/64 = 264/64 - 225/64 = 39/64`
**σ² = 0.609375**

**Paso 4: Calcular la Desviación Típica (σ)**
Es la raíz cuadrada de la varianza.
`σ = √(39/64) = √39 / 8`
**σ ≈ 0.7806**

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

Este problema parece complicado, pero se reduce a un método sistemático.

1.  **Buscar Incógnitas y Ecuaciones:** Si el problema tiene incógnitas en la definición de la función (como `k` y `a`), tu misión es encontrar el mismo número de ecuaciones. Las fuentes de estas ecuaciones son siempre:
    *   **Propiedades Fundamentales de F(x):** La más importante es que la probabilidad total es 1, lo que significa `F(extremo_superior) = 1`.
    *   **Información Explícita:** El problema te dará pistas, como `P(X ≥ 2) = 1/2`. Tu trabajo es traducir esta pista a una ecuación que use `F(x)`.

2.  **La Relación Central: Derivada e Integral:**
    *   Para ir de la distribución `F(x)` a la densidad `f(x)`, **derivas**. (`f(x) = F'(x)`)
    *   Para ir de la densidad `f(x)` a la distribución `F(x)`, **integras**. (`F(x) = ∫ f(t) dt`)

3.  **Calcular Esperanza y Varianza (Los Momentos):**
    *   **Esperanza E[X]:** Es el "promedio ponderado". La fórmula siempre es `∫ x * f(x) dx`.
    *   **Varianza σ²:** Nunca uses la definición `E[(X - E[X])²]`, es muy larga. Usa siempre la fórmula de cálculo: **`σ² = E[X²] - (E[X])²`**. Esto convierte el problema en dos integrales más sencillas: una para `E[X]` y otra para `E[X²] = ∫ x² * f(x) dx`.

El flujo de trabajo es casi siempre el mismo:
**Paso A:** Usa las propiedades de F(x) para encontrar todos los parámetros desconocidos (`k`, `a`, etc.).
**Paso B:** Deriva `F(x)` para obtener `f(x)`.
**Paso C:** Integra `x*f(x)` y `x²*f(x)` para obtener `E[X]` y `E[X²]`.
**Paso D:** Usa la fórmula `E[X²] - (E[X])²` para encontrar la varianza.
---
¡Absolutamente! El ejercicio 13 es un gran ejemplo de cómo se aplica una función de distribución continua a un problema de la vida real, como la fiabilidad de un componente electrónico.

Vamos a desglosarlo paso a paso.

### **Resolución del Ejercicio 13**

**Datos iniciales del problema:**
*   `X`: Período de funcionamiento (en **cientos de horas**) hasta la primera falla.
*   Función de distribución (CDF): `F(x) = { 1 - e^(-x²) si x > 0`
                                        `{ 0 si x ≤ 0`

---

#### **a) Obtenga f(x) y esboce la gráfica de F(x).**

**Paso 1: Obtener la función de densidad f(x).**
La función de densidad `f(x)` es la derivada de la función de distribución `F(x)`.
`f(x) = d/dx F(x) = d/dx [1 - e^(-x²)]`

Para derivar `e^(-x²)`, usamos la regla de la cadena:
*   La derivada de `e^u` es `e^u * u'`.
*   Aquí, `u = -x²`, por lo tanto `u' = -2x`.

La derivada es: `0 - [ e^(-x²) * (-2x) ] = 2x * e^(-x²)`

Escribimos la función de densidad completa con su dominio:
**`f(x) = { 2x * e^(-x²) si x > 0`**
**`f(x) = { 0 si x ≤ 0`**

**Paso 2: Esbozar la gráfica de F(x).**
Para esbozar `F(x) = 1 - e^(-x²)`, analizamos sus puntos clave:
*   **Cuando x = 0:** `F(0) = 1 - e⁰ = 1 - 1 = 0`. La gráfica empieza en el origen (0,0).
*   **Cuando x → ∞:** El término `e^(-x²)` se hace `e^(-∞)`, que tiende a 0. Por lo tanto, `F(x)` tiende a `1 - 0 = 1`. La gráfica tiene una asíntota horizontal en y=1.
*   **Comportamiento:** Como `f(x) = 2x * e^(-x²)` es siempre positiva para `x > 0`, la función `F(x)` es siempre creciente.

La gráfica es una curva en forma de "S" que empieza en (0,0), sube rápidamente y luego se aplana, acercándose cada vez más a la línea y=1 sin llegar a tocarla.

---

#### **b) Calcule: P(X > 2 / X ≤ 1);**

Esto es una probabilidad condicional: `P(A | B)`, donde:
*   Evento A: `X > 2` (el transistor dura más de 200 horas).
*   Evento B: `X ≤ 1` (el transistor falla antes o en las 100 horas).

La fórmula es: `P(A | B) = P(A ∩ B) / P(B)`.

Analicemos la intersección `A ∩ B`:
*   Nos piden la probabilidad de que `X` sea **mayor que 2** Y al mismo tiempo sea **menor o igual que 1**.
*   Es **imposible** que un número cumpla ambas condiciones. No existe ningún valor de X que esté en ambos conjuntos.
*   Por lo tanto, la intersección `A ∩ B` es el evento imposible, y su probabilidad es 0.

`P(A ∩ B) = 0`

Sustituyendo en la fórmula:
`P(X > 2 | X ≤ 1) = 0 / P(X ≤ 1) = 0`
**La probabilidad es 0.**

---

#### **c) Halle la probabilidad de que el transistor trabaje:**

**¡Importante!** La variable `X` está en **cientos de horas**. Debemos convertir los valores del problema a las unidades de `X`.

**1) 350 horas antes de sufrir su primera falla;**
*   **Traducción:** Buscamos la probabilidad de que el tiempo de falla sea menor o igual a 350 horas.
*   **Conversión a unidades de X:** `350 horas = 3.5 cientos de horas`.
*   **Cálculo:** `P(X ≤ 3.5)`. Esto es exactamente la definición de `F(3.5)`.

`F(3.5) = 1 - e^-(3.5)² = 1 - e^(-12.25)`
`e^(-12.25)` es un número extremadamente pequeño, muy cercano a 0 (aproximadamente 0.00000478).
`F(3.5) ≈ 1 - 0.00000478 ≈ 0.999995`
**La probabilidad es aproximadamente 0.999995 o 99.9995%.**

**2) Por lo menos durante 100 horas, pero no alcance las 250 horas de funcionamiento, hasta tener su primera falla.**
*   **Traducción:** Buscamos la probabilidad de que el tiempo de falla `X` esté entre 100 y 250 horas.
*   **Conversión a unidades de X:** `100 horas = 1`, `250 horas = 2.5`.
*   **Cálculo:** `P(1 ≤ X < 2.5)`. Usamos la regla `P(a ≤ X ≤ b) = F(b) - F(a)`.

Primero, calculamos los valores de `F(x)`:
*   `F(2.5) = 1 - e^-(2.5)² = 1 - e^(-6.25) ≈ 1 - 0.00193 = 0.99807`
*   `F(1) = 1 - e^-(1)² = 1 - e^(-1) ≈ 1 - 0.36788 = 0.63212`

Ahora, restamos:
`P(1 ≤ X < 2.5) = F(2.5) - F(1) ≈ 0.99807 - 0.63212 = 0.36595`
**La probabilidad es aproximadamente 0.366 o 36.6%.**

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

1.  **Identifica tu Herramienta Principal:** El problema te da `F(x)`, la función de distribución. Esta es tu herramienta más poderosa. Si te dieran `f(x)` (la densidad), tu primer paso casi siempre sería integrarla para encontrar `F(x)`. Como ya la tienes, el trabajo es más fácil.

2.  **Conoce la Relación `f(x)` vs. `F(x)`:**
    *   Para obtener la densidad `f(x)` a partir de la distribución `F(x)`, **derivas**.
    *   Para obtener la distribución `F(x)` a partir de la densidad `f(x)`, **integras**.

3.  **Traduce el Lenguaje a Fórmulas de Probabilidad:** La clave para resolver la parte (c) es convertir las frases en expresiones matemáticas.
    *   "Menor que", "antes de", "a lo sumo" `a` -> `P(X ≤ a)` -> `F(a)`
    *   "Mayor que", "al menos", "por lo menos" `a` -> `P(X ≥ a)` -> `1 - F(a)`
    *   "Entre `a` y `b`" -> `P(a ≤ X ≤ b)` -> `F(b) - F(a)`
    *   **¡Cuidado con las unidades!** Siempre asegúrate de que los valores que usas en tus cálculos coincidan con las unidades de la variable aleatoria (en este caso, cientos de horas).

4.  **Desglosa la Probabilidad Condicional:**
    *   Recuerda siempre la fórmula: `P(A | B) = P(A ∩ B) / P(B)`.
    *   El paso más importante es analizar la **intersección (A ∩ B)**. Pregúntate: "¿Es posible que ambos eventos ocurran al mismo tiempo?". Si la respuesta es no, la probabilidad de la intersección es 0 y el problema se resuelve instantáneamente. No te lances a calcular `P(B)` si el numerador ya sabes que es cero.

---

¡Por supuesto! El ejercicio 14 es un excelente problema porque nos enseña a manejar funciones de densidad que están definidas "por partes" o "a trozos". Es una habilidad fundamental.

Vamos a resolverlo paso a paso.

### **Resolución del Ejercicio 14**

**Datos iniciales del problema:**
*   `X` es una variable aleatoria continua.
*   Función de densidad `f(x)` definida a trozos:
    *   `f(x) = ax` si `0 ≤ x ≤ 1`
    *   `f(x) = a` si `1 < x ≤ 2`
    *   `f(x) = 0` en otro caso

---

#### **a) Determine el valor de la constante a.**

**Concepto Clave:** Para cualquier función de densidad de probabilidad, el área total bajo la curva debe ser exactamente 1. Esto representa el 100% de la probabilidad total.

**Paso 1: Plantear la integral para el área total.**
El área total es la integral de `f(x)` sobre todo su dominio. Como la función está definida en dos trozos (de 0 a 1 y de 1 a 2), debemos sumar las integrales de cada trozo.

`∫₀¹ f(x) dx + ∫₁² f(x) dx = 1`

**Paso 2: Sustituir la definición de f(x) en cada integral.**
`∫₀¹ (ax) dx + ∫₁² (a) dx = 1`

**Paso 3: Resolver las integrales.**
`a * [x²/2]` evaluado de 0 a 1   +   `a * [x]` evaluado de 1 a 2   = 1

**Paso 4: Evaluar los límites.**
`a * (1²/2 - 0²/2) + a * (2 - 1) = 1`
`a * (1/2) + a * (1) = 1`
`a/2 + a = 1`

**Paso 5: Resolver para a.**
`3a / 2 = 1`
**`a = 2/3`**

Ahora ya conocemos la función de densidad completa:
`f(x) = { 2x/3 si 0 ≤ x ≤ 1`
`f(x) = { 2/3 si 1 < x ≤ 2`

---

#### **b) Determine F(x).**

La función de distribución `F(x)` es la probabilidad acumulada, `P(X ≤ x)`. La calculamos integrando `f(t)` desde el inicio del dominio hasta `x`. Como `f(x)` está definida a trozos, `F(x)` también lo estará.

**Caso 1: x < 0**
No hay probabilidad acumulada.
**`F(x) = 0`**

**Caso 2: 0 ≤ x ≤ 1**
Integramos en el primer trozo:
`F(x) = ∫₀ˣ f(t) dt = ∫₀ˣ (2t/3) dt = (2/3) * [t²/2]` evaluado de 0 a x.
`= (1/3) * [x² - 0²] = x²/3`
**`F(x) = x²/3`**

**Caso 3: 1 < x ≤ 2**
Aquí debemos sumar **toda** la probabilidad del primer intervalo MÁS la probabilidad acumulada en el segundo intervalo (desde 1 hasta x).
`F(x) = (Área total hasta 1) + (Área desde 1 hasta x)`
`F(x) = F(1) + ∫₁ˣ f(t) dt`

*   Primero, `F(1)` se calcula usando la fórmula del caso 2: `F(1) = 1²/3 = 1/3`.
*   Ahora la integral: `∫₁ˣ (2/3) dt = (2/3) * [t]` evaluado de 1 a x `= (2/3) * (x - 1)`.

Sumamos ambos resultados:
`F(x) = 1/3 + (2/3)(x - 1) = 1/3 + 2x/3 - 2/3 = (2x - 1) / 3`
**`F(x) = (2x - 1) / 3`**

**Caso 4: x > 2**
Ya hemos acumulado toda la probabilidad posible.
**`F(x) = 1`**

**Resumen de F(x):**
`F(x) = { 0 si x < 0`
`F(x) = { x²/3 si 0 ≤ x ≤ 1`
`F(x) = { (2x - 1)/3 si 1 < x ≤ 2`
`F(x) = { 1 si x > 2`

---

#### **c) Calcule: P(X < 2/3); P(X < 1,5).**

Ahora que tenemos `F(x)`, que es nuestra "llave maestra", estos cálculos son directos.

**1) P(X < 2/3)**
Esto es, por definición, `F(2/3)`.
El valor `2/3` (≈ 0.67) cae en el primer intervalo (`0 ≤ x ≤ 1`), así que usamos la fórmula `F(x) = x²/3`.
`F(2/3) = (2/3)² / 3 = (4/9) / 3 = 4/27`
**`P(X < 2/3) ≈ 0.148`**

**2) P(X < 1,5)**
Esto es, por definición, `F(1,5)`.
El valor `1,5` cae en el segundo intervalo (`1 < x ≤ 2`), así que usamos la fórmula `F(x) = (2x - 1)/3`.
`F(1,5) = (2 * 1,5 - 1) / 3 = (3 - 1) / 3 = 2/3`
**`P(X < 1,5) ≈ 0.667`**

---

### **¿Cómo puedes hacerlo por tu mismo? (Guía conceptual)**

Manejar funciones a trozos siempre sigue el mismo patrón.

1.  **El Fundamento: El Área Total es 1.**
    Si tienes una constante desconocida (`a`, `k`, `c`...), tu punto de partida es siempre la "propiedad de normalización": la integral total de `f(x)` es 1. Para una función a trozos, esto significa **sumar las integrales de cada trozo** y igualar esa suma a 1.

2.  **Construye F(x) Ladrillo a Ladrillo.**
    Piensa en `F(x)` como un contador de probabilidad acumulada.
    *   **Primer trozo:** Integras desde el inicio (ej: 0) hasta `x`.
    *   **Segundo trozo:** Aquí está el paso clave. La probabilidad acumulada es la suma de **toda la probabilidad del primer trozo** (`F(punto_de_corte)`) más la probabilidad que acumulas en el segundo trozo (la integral desde el punto de corte hasta `x`). Es un **total acumulado**. Nunca integres desde cero en el segundo trozo, porque estarías contando el área dos veces.
    *   **Después del último trozo:** La probabilidad acumulada es 1.

3.  **Usa F(x) como tu Llave Maestra.**
    Una vez que has construido `F(x)`, es la herramienta más fácil y rápida para calcular cualquier probabilidad. Te ahorra tener que hacer más integrales. Simplemente identifica en qué intervalo cae tu valor y usa la fórmula correcta de `F(x)`.

4.  **Localización, Localización, Localización.**
    Antes de usar cualquier fórmula (ya sea para `f(x)` o `F(x)`), el primer paso es siempre el mismo: mira tu valor `x` y determina **en qué trozo del dominio se encuentra**. Esto te dirá cuál de las "mini-fórmulas" debes aplicar.
