# Extremos relativos y teoremas del valor medio

Transcripción de las páginas 18 a 23 de
`Teoria Análisis Matemáticos 1 V2.0.pdf`, un apunte manuscrito escaneado que no
indica autor ni fecha. Se leyó visualmente (no por OCR) y no tiene una segunda
revisión humana. Los diagramas son recortes del escaneo. Procedencia,
convenciones y observaciones en
[fuentes](../../../resources/2017/fuentes.md#transcripci%C3%B3n-del-apunte-manuscrito).

<!-- Página 18 -->

## Criterios para determinar extremos relativos

### Variación del signo de la derivada primera

Si f(x) es una función derivable, $`x_0`$ punto interior a su dominio donde
$`f'(x)`$ se anula: $`f'(x_0) = 0`$, y $`\exists E(x_0)`$

```math
\exists E(x_0; \delta) \;/\; \forall x: \Big( x \in \underbrace{(x_0 - \delta; x_0)}_{E(x_0^-)} \Rightarrow F'(x) \gt 0 \Big) \wedge \Big( x \in \underbrace{(x_0; x_0 + \delta)}_{E(x_0^+)} \Rightarrow f'(x) \lt 0 \Big) \Rightarrow f(x_0) \text{ es máximo relativo.}
```

![Máximo relativo en x0, con las tangentes a izquierda y derecha dentro del entorno de radio δ](../../../resources/2017/extremos-y-teoremas-del-valor-medio/maximo-relativo.png)

Demostración: sabemos que:

$`f'(x) \gt 0`$ en $`E(x_0^-) \Rightarrow f(x)`$ es creciente en $`E(x_0^-)`$
(1) $`\wedge`$

$`f'(x) \lt 0`$ en $`E(x_0^+) \Rightarrow f(x)`$ es decreciente $`E(x_0^+)`$ (2)

Luego, por (1): $`\forall x \in E(x_0^-): F(x) \lt f(x_0) \wedge`$ Por (2):
$`\forall x \in E(x_0^+): f(x_0) \gt f(x)`$

$`\therefore \forall x \in E(x_0): f(x) \lt f(x_0)`$, y de acuerdo con la
definición $`f(x_0)`$ es máximo relativo

En forma análoga para determinar un mínimo relativo.

### Signo de la derivada segunda

Si f(x) es derivable, $`x_0`$ punto interior a su dominio donde $`F'(x_0) = 0`$
y $`F''(x_0) \lt 0`$, Entonces $`F(x_0)`$ es un máximo relativo de F(x).

En este criterio debe considerarse el signo de la derivada segunda en un punto
sin analizar su entorno

Demostración: sea

```math
f''(x_0) = \lim_{x \to x_0} \frac{f'(x) - f'(x_0)}{x - x_0} \lt 0.
```

Por una propiedad de límite finito
$`\exists E'(x_0) \;/\; \forall x \in E'(x_0): \dfrac{f'(x) - f'(x_0)}{x - x_0} \lt 0`$
Como $`f'(x_0) = 0`$, es $`\dfrac{f'(x)}{x - x_0} \lt 0`$

Para que un cociente sea negativo numerador y denominador deben tener distinto
signo, o sea:

a izquierda de $`x_0`$: $`x - x_0 \lt 0 \Rightarrow f'(x) \gt 0`$

a derecha de $`x_0`$: $`x - x_0 \gt 0 \Rightarrow f'(x) \lt 0`$

Luego, por el criterio de la derivada primera, $`f(x_0)`$ es máximo relativo.

En las mismas condiciones puede probarse que si $`f'(x_0) \gt 0`$; $`f(x_0)`$ es
mínimo relativo.

<!-- Página 19 -->

## Teorema de Rolle

Si una función f(x) continua en el intervalo [a;b] tiene derivada finita en el
intervalo (a;b), y además f(a)=f(b), entonces existe por lo menos un punto
$`\varepsilon`$ en el intervalo (a;b) donde $`f'(\varepsilon) = 0`$

### Demostración

De acuerdo con el segundo Teorema de Weierstrass, al ser f(x) continua en el
intervalo [a;b] alcanzará en este un máximo absoluto M y un mínimo absoluto m

A los efectos de la demostración, analizaremos las dos posibilidades que se
pueden presentar

a) Si M=m, La función f(x) es constante, es decir tiene un valor constante
f(x)=m=M $`\forall x \in (a; b)`$ es $`f'(x) = 0`$

Por lo tanto la tesis se verifica para cualquier punto interior del intervalo
especificado

![Función constante en el intervalo de a hasta b](../../../resources/2017/extremos-y-teoremas-del-valor-medio/rolle-funcion-constante.png)

```math
\exists \varepsilon \in (a; b) \;/\; f'(\varepsilon) = 0
```

b) Si $`m \neq M`$, entonces, uno de los valores es distinto de f(a)=f(b), se
pueden encontrar 3 casos

(1) Si $`m \neq f(a)`$ y M=f(a)

En este caso, como m es el mínimo absoluto de f(x) en [a;b]; será $`m \lt f(a)`$
por lo tanto f(x) alcanzará el mínimo absoluto en un punto $`\varepsilon`$
interior al intervalo, luego $`f(\varepsilon)`$ es un mínimo absoluto.

Como F(x) es derivable tendremos $`f'(\varepsilon) = 0`$,

![Curva con mínimo interior en ε y f(a) = f(b) = M](../../../resources/2017/extremos-y-teoremas-del-valor-medio/rolle-minimo-interior.png)

(2) Si $`M \neq f(a)`$ y m=f(a)

En este caso, como M es el máximo absoluto de f(x) en [a;b]; será:
$`M \gt f(a)`$. $`f(\varepsilon) = M`$, es el máximo absoluto y por lo tanto
$`f'(\varepsilon) = 0`$

![Curva con máximo interior en ε y f(a) = f(b) = m](../../../resources/2017/extremos-y-teoremas-del-valor-medio/rolle-maximo-interior.png)

(3) Si $`M \neq f(a)`$ y $`m \neq f(a)`$

En este caso, la función alcanzará el mínimo m en un punto $`\varepsilon`$
interior al intervalo y el máximo M en un punto $`\varepsilon'`$ tambien
interior al intervalo [a;b]. En esta situación ambos extremos absolutos son
tambien relativos. Luego $`f'(\varepsilon) = 0`$ y $`f'(\varepsilon') = 0`$

![Curva con máximo en ε', mínimo en ε y f(a) = f(b)](../../../resources/2017/extremos-y-teoremas-del-valor-medio/rolle-extremos-interiores.png)

Sintetizando (1)(2)(3): Si $`m \neq M`$, por lo menos uno de ellos alcanza un
extremo absoluto $`\varepsilon`$ interior al intervalo y $`f(\varepsilon)`$ es,
al mismo tiempo extremo absoluto y relativo por $`f'(\varepsilon) = 0`$

<!-- Página 20 -->

## Teorema del valor medio del cálculo diferencial

Teorema de Lagrange

Si f(x) es una función continua en el intervalo [a;b] y tiene derivada finita en
el (a;b) entonces existe al menos un punto $`\varepsilon \in (a; b)`$ tal que:

```math
f'(\varepsilon) = \frac{f(b) - f(a)}{b - a}.
```

### Demostración

Consideramos la recta r(x) determinada por los Puntos P[a;f(a)] y Q[b;f(b)]

![Curva y = f(x), secante r(x) por P y Q, tangente T paralela en ε y segmento h(x)](../../../resources/2017/extremos-y-teoremas-del-valor-medio/teorema-de-lagrange.png)

Por la ecuación de la recta que pasa por dos puntos

```math
y - f(a) = \frac{f(b) - f(a)}{b - a} \cdot (x - a)
```

Luego la recta r(x) es de tipo r(x)=mx+b

```math
\forall x \in \mathbb{R} \quad r(x) = \frac{f(b) - F(a)}{b - a} \cdot x \underbrace{- \frac{f(b) - f(a)}{b - a} \cdot a + f(a)}_{K} \Rightarrow r(x) = \frac{f(b) - f(a)}{b - a} \cdot x + K
```

Determinemos una función auxiliar h(x)=f(x)-r(x)

La función h(x) es derivable en (a;b) por ser resta de dos funciones derivables

```math
h'(x) = f'(x) - r'(x) \Rightarrow F'(x) - \frac{f(b) - f(a)}{b - a}
```

La función h(x) es continua en [a;b], por ser resta de dos funciones continuas

```math
h(a) = f(a) - r(a) = 0 \quad \text{y} \quad h(b) = f(b) - r(b) = 0
```

Por lo tanto h(x) cumple con las conciones de la hipótesis del teorema de Rolle
y entonces $`\exists \varepsilon \in (a; b) \;/\; h'(\varepsilon) = 0`$

Pero:

```math
h'(\varepsilon) = f'(\varepsilon) - r'(\varepsilon) = 0 \Rightarrow h'(\varepsilon) = f'(\varepsilon) - \frac{f(b) - f(a)}{b - a} = 0
```

luego:

```math
\exists \varepsilon \in (a, b) \;/\; f'(\varepsilon) = \frac{f(b) - f(a)}{b - a} \quad (1)
```

Gráficamente puede observarse que la recta que une los puntos P y Q es paralela
a la recta tangente a la función F(x) en $`[\varepsilon; f(\varepsilon)]`$.
Según el teorema demostrado ambas tienen igual pendiente.

### Significado geométrico

La magnitud $`\dfrac{F(b) - f(a)}{b - a}`$ es la pendiente de la recta secante
r(x) que pasa por P(a) y P(b) y $`f'(\varepsilon)`$ es la pendiente de la recta
tangente a la curva en $`[\varepsilon, f(\varepsilon)]`$. De la expresión (1):
Si por cada punto entre el arco PQ puede trazarse una tangente, existirá sobre
ese arco al menos un punto $`\varepsilon`$ tal que a su tangente la
corresponderá una recta secante paralela que una los puntos PQ.

<!-- Página 21 -->

## Consecuencias del teorema de Lagrange

### 1º demostración

Si f(x) es una función derivable en un intervalo I, y en todos los puntos del
intervalo la derivada de f(x) es nula, entonces f(x) es constante en I.

#### Demostración

Considerando un intervalo cualquiera $`[x_1; x_2] \subseteq I`$

La función f(x) satisface la Hipótesis del Teorema del valor Medio en
$`[x_1; x_2]`$

```math
\exists \varepsilon \in (x_1; x_2) \;/\; f'(\varepsilon) = \frac{f(x_2) - f(x_1)}{x_2 - x_1}; \quad f'(\varepsilon) = 0, \text{ resulta } \frac{f(x_2) - f(x_1)}{x_2 - x_1} = 0
```

$`\therefore f(x_2) = f(x_1)`$. Como $`x_1`$ y $`x_2`$ son dos puntos cualquiera
de I

```math
\forall x \in I: f(x) = f(x_1) = f(x_2) = K
```

Luego tenemos probado que

```math
\forall x \in I: (f'(x) = 0 \Rightarrow \exists K \in \mathbb{R} \;/\; f(x) = K)
```

Este teorema es el reciproco del teorema que afirma que la derivada de una
constante es nula.

### 2º demostración

Si dos funciones tienen la misma derivada en cada punto de un intervalo,
entonces dichas funciones difieren en una constante. (Teorema fundamental del
cálculo Integral)

Si f(x) y g(x) son derivables en un intervalo I y

```math
\forall x \in I: f'(x) = g'(x) \Rightarrow \exists K \in \mathbb{R} \;/\; \forall x \in I \; f(x) - g(x) = K
```

#### Demostración

$`\forall x \in I: f'(x) - g'(x) = (f - g)'(x) = 0`$ por la consecuencia
anterior

```math
\exists K \in \mathbb{R} \;/\; \forall x \in I: (f - g) = K \Leftrightarrow f(x) - g(x) = K \therefore \forall x \in I: f(x) = g(x) + K
```

Este condición es necesaria y suficiente $`f'(x) = g'(x)`$.

<!-- Página 22 -->

## Teorema de Cauchy

Si f(x) y g(x) son dos funciones continuas en [a;b] y derivables en (a;b) y
$`g'(x) \neq 0`$ $`\forall x \in (a; b) \Rightarrow`$ existirá un punto
$`\varepsilon \in (a; b)`$ tal que

```math
\frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(\varepsilon)}{g'(\varepsilon)}
```

### Demostración

Consideremos una función h(x) que es combinación lineal de dos funciones f(x) y
g(x) continuas y derivables.

$`h(x) = f(x) + K \cdot g(x)`$ (1), K es constante tal que h(x) toma valores
iguales en los extremos del intervalo h(a)=h(b)

Determinaremos K para que en $`x = a \wedge x = b`$ la expresión h(x) tome
valores iguales.

```math
\left. \begin{aligned} h(a) &= f(a) + K \cdot g(a) \\ h(b) &= f(b) + K \cdot g(b) \end{aligned} \right\} \text{como } h(a) = h(b) \Rightarrow f(a) + K \cdot g(a) = f(b) + K \cdot g(b)
```

despejamos

```math
K = \frac{f(a) - f(b)}{g(b) - g(a)} \Rightarrow K = -\frac{f(b) - f(a)}{g(b) - g(a)}
```

reemplazamos K en h(x)

```math
h(x) = f(x) - \frac{f(b) - f(a)}{g(b) - g(a)} \cdot g(x)
```

h(x) es función continua en [a;b] y además derivable en (a;b), además
$`h(a) = 0 \wedge h(b) = 0`$

$`\therefore h(x)`$ en el intervalo especificado cumple el teorema de Rolle

o sea

```math
h'(\varepsilon) = f'(\varepsilon) - \frac{f(b) - f(a)}{g(b) - g(a)} \cdot g'(\varepsilon) = 0 \Rightarrow \frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(\varepsilon)}{g'(\varepsilon)}
```

escribiendo x en lugar de b tenemos el Teorema de Cauchy

```math
\frac{f(x) - f(a)}{g(x) - g(a)} = \frac{f'(\varepsilon)}{g'(\varepsilon)} \qquad a \lt \varepsilon \lt x
```

<!-- Página 23 -->

## Regla de L'Hopital

Si f(x) y g(x) son dos funciones en $`E'(a)`$ tales que
$`f(a) = g(a) = 0 \wedge g'(x) \neq 0`$; $`\forall x \in E'(a)`$ se verifica que
si existe el $`\lim_{x \to a} \dfrac{F'(x)}{g'(x)}`$, Existe tambien
$`\lim_{x \to a} \dfrac{F(x)}{g(x)}`$ y se cumple que

```math
\lim_{x \to a} \frac{F(x)}{g(x)} = \lim_{x \to a} \frac{F'(x)}{g'(x)}
```

### Demostración

Tomemos en el intervalo [a;x] un punto $`x \neq a`$; aplicamos la fórmula de
Cauchy

```math
\frac{f(x) - f(a)}{g(x) - g(a)} = \frac{f'(\varepsilon)}{g'(\varepsilon)}; \quad \text{donde } a \lt \varepsilon \lt x
```

![Recta numérica con a − δ, a, ε, x y a + δ](../../../resources/2017/extremos-y-teoremas-del-valor-medio/recta-numerica-lhopital.png)

Por hipótesis:

```math
f(a) = g(a) = 0 \Rightarrow \frac{f(x)}{g(x)} = \frac{f'(\varepsilon)}{g'(\varepsilon)}
```

Si $`x \to a`$ tambien $`\varepsilon \to a`$ por estar sumamente próximos en un
entorno de a

### En consecuencia

```math
\lim_{x \to a} \frac{F(x)}{g(x)} = \lim_{x \to a} \frac{F'(x)}{g'(x)}
```

si $`f'(a) = 0 \wedge g'(a) = 0`$ seguiremos aplicando la regla hasta destruir
la indeterminación $`\dfrac{0}{0}`$ y obtener el límite

```math
\lim_{x \to a} \frac{F(x)}{g(x)} = \lim_{x \to a} \frac{F'(x)}{g'(x)} = \lim_{x \to a} \frac{F''(x)}{g''(x)}
```

## Observaciones sobre el original

Se conservan sin corregir.

- Página 18: junto a la $`f`$ de «$`f(x)`$ es creciente» hay una marca tapada
  con corrector; se transcribe $`f(x)`$. En la última oración figura
  $`f'(x_0) \gt 0`$, con un solo apóstrofo, dentro del criterio de la derivada
  segunda.
- Página 18: se alternan $`F`$ y $`f`$ para la misma función. Lo mismo ocurre en
  las páginas 19, 20 y 23.
- Página 20: la constante $`K`$ marcada por la llave incluye el signo menos y el
  término $`+f(a)`$. Figuran «conciones», «la corresponderá» y «P(a) y P(b)».
- Página 21: figura «Este condición».
- Página 22: el apunte afirma $`h(a) = 0 \wedge h(b) = 0`$; con la $`h(x)`$
  definida arriba, la condición construida es $`h(a) = h(b)`$.
