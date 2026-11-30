# Sucesiones numéricas y límites

Transcripción de las páginas 1 a 9 de `Teoria Análisis Matemáticos 1 V2.0.pdf`,
un apunte manuscrito escaneado que no indica autor ni fecha. Se leyó visualmente
(no por OCR) y no tiene una segunda revisión humana. Los diagramas son recortes
del escaneo. Procedencia, convenciones y observaciones en
[fuentes](../../../resources/2017/fuentes.md#transcripci%C3%B3n-del-apunte-manuscrito).

<!-- Página 1 -->

## Sucesiones numéricas

### Definición

Una sucesión numérica es una función cuyo dominio pertenece a los números
Naturales $`\mathbb{N}`$ y su imagen al conjunto de los $`\mathbb{R}`$

```math
(S): \mathbb{N} \to \mathbb{R} \;/\; \forall n\ \mathbb{N} \Rightarrow \{S(n) = a_n \in \mathbb{R}\}
```

### Sucesiones acotadas

El número real K es una cota superior de la sucesión S(n) si y solo si
$`\forall n \in \mathbb{N}: S(n) \leqslant K`$

El número real K' es una cota inferior de la sucesión S(n) si y solo si
$`\forall n \in \mathbb{N}: S(n) \geqslant K'`$

### Punto de aglomeración

El punto "a" es punto de aglomeración de la sucesión S(n) si y solo si en un
entorno del punto "a" existen infinitos términos de la sucesión

```math
|S(n) - a| \lt \varepsilon \ \exists\ E(a, \varepsilon)
```

### Límite de la sucesión

#### Límite de la sucesión convergente

Una sucesión numérica S(n) es convergente si y solo si tiene límite finito (L) y
para cualquier $`\varepsilon`$ positivo existe un $`\delta`$ dependiente de
$`\varepsilon`$, tambien positivo, tal que para todo $`n`$ se verifica

```math
\lim_{n \to \infty} S(n) = L \Leftrightarrow \forall \varepsilon \gt 0\ \exists \delta(\varepsilon) \gt 0 \;/\; \forall n: (n \in N \wedge n \gt \delta \Rightarrow |S(n) - L| \lt \varepsilon
```

```math
|S(n) - L| \lt \varepsilon \Rightarrow L - \varepsilon \lt S(n) \lt L + \varepsilon
```

![Recta numérica con el intervalo rayado entre L − ε y L + ε y S(n) en su interior](../../../resources/2017/sucesiones-y-limites/sucesion-convergente.png)

#### Límite de la sucesión divergente

Una sucesión numérica S(n) es divergente si y solo si tiene límite infinito y
para cualquier $`\varepsilon`$ positivo existe un $`\delta`$ dependiente de
$`\varepsilon`$, tal que para todo n se verifica

```math
\lim_{n \to \infty} S(n) = \infty \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall n: (n \in N \wedge n \gt \delta \Rightarrow |S(n) - L| \lt \varepsilon)
```

```math
\lim_{n \to \infty} S(n) = +\infty \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall n: (n \in N \wedge n \gt 0 \Rightarrow S(n) \lt \varepsilon + L)
```

![Recta numérica con 0, S(n) y la zona rayada a la derecha de ε + L](../../../resources/2017/sucesiones-y-limites/sucesion-divergente-mas-infinito.png)

```math
\lim_{n \to \infty} S(n) = -\infty \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall n: (n \in N \wedge n \gt 0 \Rightarrow S(n) \lt \varepsilon - L
```

![Recta numérica con la zona rayada a la izquierda, S(n) y 0](../../../resources/2017/sucesiones-y-limites/sucesion-divergente-menos-infinito.png)

### Sucesión oscilante

Una sucesión es oscilante cuando no tiene límite finito, ni infinito

- Sucesión creciente $`a_n \leqslant a_{n+1}`$ $`\wedge`$ estrictamente
  creciente $`a_n \lt a_{n+1}`$
- Sucesión decreciente $`a_n \geqslant a_{n+1}`$ $`\wedge`$ estrictamente
  decreciente $`a_n \gt a_{n+1}`$

<!-- Página 2 -->

## Límite funcional

### Definición

```math
\lim_{x \to a} f(x) = L \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall x: (x \in Df \wedge 0 \lt |x - a| \lt \delta \Rightarrow |f(x) - L| \lt \varepsilon)
```

a debe ser punto de acumulación del dominio para evitar que la definición se
satisfaga TRIVIALMENTE EN PUNTOS AISLADOS

En la definición:
$`0 \lt |x - a| \lt \delta \Rightarrow x \in E'(a; \delta) \wedge |F(x) - L| \lt \varepsilon \Rightarrow f(x) \in E(L; \varepsilon)`$

### Representación gráfica e interpretación del límite

Gráficamente, trazamos paralelas al eje x por $`L + \varepsilon`$ y
$`L - \varepsilon`$ interceptando el gráfico de la función, Proyectamos esas
intersecciones sobre el eje x. Así quedan determinados dos $`\delta : \delta'`$
y $`\delta''`$, que los podemos pensar como radio del $`E'(a)`$.

![Gráfico de y = f(x) con las paralelas en L + ε y L − ε y los radios δ' y δ'' alrededor de a](../../../resources/2017/sucesiones-y-limites/interpretacion-grafica-del-limite.png)

\* Tomamos el $`\delta`$ menor ($`\delta''`$) para formar el intervalo

si analizamos el gráfico vemos que:
$`\forall x \in E'(a; \delta''): f(x) \in E(L; \varepsilon)`$

En general para cualquier número $`\varepsilon \gt 0`$ basta considerar
$`\varepsilon/2 = \delta`$

<!-- Página 3 -->

## Teoremas sobre límites

### Límite de la suma de dos funciones

El límite de la suma de dos funciones es igual a la suma de los límites de las
funciones dadas, siempre y cuando los límites existan.

#### Hipótesis

```math
\lim_{x \to a} f_1(x) = L_1 \Leftrightarrow \forall \varepsilon' \gt 0, \exists \delta'(\varepsilon') \gt 0 \;/\; \forall x: (x \in Df_1 \wedge 0 \lt |x - a| \lt \delta' \Rightarrow |f_1(x) - L_1| \lt \varepsilon'
```

```math
\lim_{x \to a} f_2(x) = L_2 \Leftrightarrow \forall \varepsilon'' \gt 0, \exists \delta''(\varepsilon'') \gt 0 \;/\; \forall x: (x \in Df_2 \wedge 0 \lt |x - a| \lt \delta'' \Rightarrow |f_2(x) - L_2| \lt \varepsilon''
```

#### Tesis

```math
\lim_{x \to a} (f_1(x) + f_2(x)) = \lim_{x \to a} f_1(x) + \lim_{x \to a} f_2(x) = (L_1 + L_2) \Leftrightarrow
```

```math
\Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall x: (x \in Df_1 \cap Df_2) \wedge 0 \lt |x - a| \lt \delta \Rightarrow |(f_1(x) + f_2(x)) - (L_1 + L_2)| \lt \varepsilon)
```

#### Demostración

Por hipótesis:
$`\lim_{x \to a} f_1(x) = L_1 \wedge \lim_{x \to a} f_2(x) = L_2`$

tomando un $`\delta = \text{mínimo}\{\delta'; \delta''\}`$

```math
\underbrace{|(f_1(x) + f_2(x)) - (L_1 + L_2)|}_{\text{(Tesis)}} \underbrace{=}_{\text{Prop. Asociativa}} \underbrace{|(f_1(x) - L_1) + (f_2(x) - L_2)|}_{\lt \varepsilon} \underbrace{\leqslant}_{\text{Por desigualdad Triangular}} \overbrace{\underbrace{|f_1(x) - L_1|}_{\lt \varepsilon'} + \underbrace{|f_2(x) - L_2|}_{\lt \varepsilon''}}^{\text{por Hipótesis}} \lt \varepsilon' + \varepsilon'' = \varepsilon \Rightarrow
```

```math
\Rightarrow |(f_1(x) + f_2(x))\ \text{[signo ilegible]}\ (L_1 + L_2)| \lt \varepsilon
```

**Luego:**

```math
\lim_{x \to a} [f_1(x) + f_2(x)] = (L_1 + L_2)
```

<!-- Página 4 -->

### Límite del producto de dos funciones

El límite del producto de dos funciones es igual al producto de los límites de
las funciones dadas, siempre y cuando los límites existan.

#### Hipótesis

```math
\lim_{x \to a} f_1(x) = L_1 \Leftrightarrow \forall \varepsilon_1 \gt 0, \exists \delta_1(\varepsilon_1) \gt 0 \;/\; \forall x: (x \in Df_1 \wedge 0 \lt |x - a| \lt \delta_1 \Rightarrow |f_1(x) - L_1| \lt \varepsilon_1) \quad (1)
```

```math
\lim_{x \to a} f_2(x) = L_2 \Leftrightarrow \forall \varepsilon_2 \gt 0, \exists \delta_2(\varepsilon_2) \gt 0 \;/\; \forall x: (x \in Df_2 \wedge 0 \lt |x - a| \lt \delta_2 \Rightarrow |f_2(x) - L_2| \lt \varepsilon_2) \quad (2)
```

#### Tesis

```math
\lim_{x \to a} [f_1(x) \cdot f_2(x)] = (L_1 \cdot L_2) \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall x: (x \in D(f_1 \cap f_2) \wedge 0 \lt |x - a| \lt \delta \Rightarrow |f_1(x) \cdot f_2(x) - L_1 \cdot L_2| \lt \varepsilon)
```

#### Demostración

Sin aplicar valor absoluto hacemos el producto

```math
(f_1(x) - L_1) \cdot (f_2(x) - L_2) = f_1(x) \cdot f_2(x) \underbrace{- f_1(x) \cdot L_2 - f_2(x) \cdot L_1}_{\text{al 1º miembro}} + L_1 \cdot L_2
```

```math
(f_1(x) - L_1) \cdot (f_2(x) - L_2) + f_1(x) \cdot L_2 + f_2(x) \cdot L_1 = f_1(x) \cdot f_2(x) + L_1 \cdot L_2 \quad \text{invertimos la igualdad}
```

```math
f_1(x) \cdot f_2(x) + L_1 \cdot L_2 = (f_1(x) - L_1)(f_2(x) - L_2) + f_1(x) \cdot L_2 + f_2(x) \cdot L_1 \quad \text{sumamos a ambos miembros } {-2} \cdot L_1 \cdot L_2
```

```math
f_1(x) \cdot f_2(x) + L_1 \cdot L_2 - 2 L_1 \cdot L_2 = (f_1(x) - L_1)(f_2(x) - L_2) + f_1(x) \cdot L_2 + f_2(x) \cdot L_1 - 2 L_1 \cdot L_2
```

En el original, en esta línea se tachan, para simplificar, parte del término
$`L_1 \cdot L_2`$ y el 2 de $`2 L_1 \cdot L_2`$.

```math
f_1(x) \cdot f_2(x) - L_1 \cdot L_2 = (f_1(x) - L_1)(f_2(x) - L_2) + f_1(x) \cdot L_2 + f_2(x) \cdot L_1 - 2 \cdot L_1 \cdot L_2
```

Descompongo: $`-2 \cdot L_1 \cdot L_2 = -L_1 \cdot L_2 - L_1 \cdot L_2`$ y
factor común por grupos 2do miembro

```math
f_1(x) \cdot f_2(x) - L_1 \cdot L_2 = (f_1(x) - L_1)(f_2(x) - L_2) + f_1(x) \cdot L_2 + f_2(x) \cdot L_1 - L_1 \cdot L_2 - L_1 \cdot L_2
```

En el original, llaves unen $`f_1(x) \cdot L_2`$ con el primer
$`-L_1 \cdot L_2`$ y $`f_2(x) \cdot L_1`$ con el segundo.

```math
f_1(x) \cdot f_2(x) - L_1 \cdot L_2 = (f_1(x) - L_1)(f_2(x) - L_2) + L_2 (f_1(x) - L_1) + L_1 (f_2(x) - L_2)
```

Aplicando valor absoluto a ambos miembros.

```math
|f_1(x) \cdot f_2(x) - L_1 \cdot L_2| = |(f_1(x) - L_1)(f_2(x) - L_2) + L_2 (f_1(x) - L_1) + L_1 (f_2(x) - L_2)| \leqslant \quad \text{Por propiedad del valor absoluto}
```

```math
\underbrace{|f_1(x) - L_1|}_{\lt \varepsilon_1 \text{ por }(1)} \underbrace{|f_2(x) - L_2|}_{\lt \varepsilon_2 \text{ por }(2)} + |L_2| \cdot \underbrace{|f_1(x) - L_1|}_{\lt \varepsilon_1 \text{ por }(1)} + |L_1| \cdot \underbrace{|f_2(x) - L_2|}_{\lt \varepsilon_2 \text{ por }(2)} \lt \varepsilon_1 \cdot \varepsilon_2 + |L_2| \cdot \varepsilon_1 + |L_1| \cdot \varepsilon_2 \lt \varepsilon
```

Luego: $`|f_1(x) \cdot f_2(x) - L_1 \cdot L_2| \lt \varepsilon`$, tomando un
$`\delta = \text{mínimo}\{\delta_1; \delta_2\}`$,

Cuando:

```math
x \in D(f_1 \cap f_2) \wedge 0 \lt |x - a| \lt \delta \Rightarrow \lim_{x \to a} [f_1(x) \cdot f_2(x)] = \lim_{x \to a} f_1(x) \cdot \lim_{x \to a} f_2(x) = L_1 \cdot L_2
```

<!-- Página 5 -->

### Límite de la recíproca de una función

El límite de la reciproca de una función es igual a la reciproca del límite,
siempre que dicho límite sea distinto de cero.

#### Hipótesis

```math
\lim_{x \to a} f(x) = (L \neq 0) \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta(\varepsilon) \gt 0 \;/\; \forall x: (x \in Df \wedge 0 \lt |x - a| \lt \delta \Rightarrow |f(x) - L| \lt \varepsilon)
```

#### Tesis

```math
\lim_{x \to a} \frac{1}{f(x)} = \frac{1}{\lim_{x \to a} f(x)} = \frac{1}{L} \Leftrightarrow \forall \varepsilon' \gt 0, \exists \delta'(\varepsilon') \gt 0 \;/\; \forall x: \left( x \in D\!\left(\frac{1}{f(x)}\right) \wedge 0 \lt |x - a| \lt \delta' \Rightarrow \left| \frac{1}{f(x)} - \frac{1}{L} \right| \lt \varepsilon' \right)
```

#### Demostración

Sea un número $`\varepsilon' \gt 0`$, debemos probar que existe un
$`\delta \gt 0`$ tal que:

```math
\text{si } x \in D\!\left(\frac{1}{f(x)}\right) \wedge 0 \lt |x - a| \lt \delta \Rightarrow \left| \frac{1}{f(x)} - \frac{1}{L} \right| \lt \varepsilon'
```

Calculemos cuanto vale

```math
\left| \frac{1}{f(x)} - \frac{1}{L} \right| = \left| \frac{L - f(x)}{f(x) \cdot L} \right| = \frac{|L - f(x)|}{|f(x)| \cdot |L|} = \underbrace{\frac{1}{|f(x)|} \cdot \frac{|L - f(x)|}{|L|}}_{\lt \varepsilon''} = \frac{\overbrace{|f(x) - L|}^{\lt \varepsilon \text{ Por Hipótesis}}}{|f(x)| \cdot |L|} \quad (1)
```

![Gráfico de una función creciente con K, L, a − δ, a y a + δ](../../../resources/2017/sucesiones-y-limites/limite-de-la-reciproca.png)

si K es una cota inferior de la función en el intervalo
$`(a - \delta; a + \delta)`$, podemos escribir

```math
f(x) \gt K \Rightarrow \frac{1}{f(x)} \lt \frac{1}{K} \Rightarrow \frac{1}{|f(x)|} \lt \frac{1}{|K|} \Rightarrow \frac{1}{|f(x)|} \lt \varepsilon'' \gt 0;
```

Reemplazando en (1) resulta:

```math
\frac{|f(x) - L|}{|f(x)| \cdot |L|} \lt \frac{\varepsilon}{|K| \cdot |L|} = \varepsilon'
```

Luego queda demostrado que

```math
\lim_{x \to a} \frac{1}{f(x)} = \frac{1}{L}
```

<!-- Página 6 -->

### Límite del cociente de funciones

El límite del cociente de dos funciones es igual al cociente de los límites,
siempre que el límite del denominador sea distinto de cero.

Si
$`\lim_{x \to a} f_1(x) = L_1 \wedge \lim_{x \to a} f_2(x) = L_2 \wedge L_2 \neq 0`$,
y si a es punto de acumulación del dominio de $`\dfrac{f_1(x)}{f_2(x)}`$
entonces $`\lim_{x \to a} \dfrac{f_1(x)}{f_2(x)}`$ existe y es

```math
\lim_{x \to a} \frac{f_1(x)}{f_2(x)} = \frac{L_1}{L_2}
```

```math
\lim_{x \to a} \frac{f_1(x)}{f_2(x)} = \lim_{x \to a} \left[ f_1(x) \cdot \frac{1}{f_2(x)} \right] = \lim_{x \to a} f_1(x) \cdot \lim_{x \to a} f_2(x) = L_1 \cdot \frac{1}{L_2} = \frac{L_1}{L_2}
```

## Límite importante: infinitésimos equivalentes

Demostraré que
$`\lim_{x \to 0} \dfrac{\mathop{\mathrm{sen}}\nolimits x}{x} = 1`$, puesto que
sen x y x son infinitésimos equivalentes cuando $`x \to 0`$

### Demostración

La demostración se basa en el cálculo de área de dos triángulos y un sector
circular de una circunsferencia trigométrica

```math
\text{Área } \overset{\triangle}{AOR} \leqslant \text{Área sector circular } \overset{\frown}{AOB} \leqslant \text{Área } \overset{\triangle}{TOB}
```

Recuadro: «Fórmulas de superficie»

```math
S\overset{\frown}{c} = \frac{x \cdot r^2}{2} \wedge S\triangle = \frac{x \cdot y}{2}
```

Las áreas se pueden expresar en función de x

```math
\frac{1}{2} \mathop{\mathrm{sen}}\nolimits x \cdot \cos x \leqslant \frac{1}{2} x \cdot 1^2 \leqslant \frac{1}{2} \cdot 1 \cdot \mathop{\mathrm{tg}}\nolimits x \quad \text{(operamos)}
```

```math
\frac{1}{2} \mathop{\mathrm{sen}}\nolimits x \cdot \cos x \leqslant \frac{1}{2} x \leqslant \frac{1}{2} \mathop{\mathrm{tg}}\nolimits x \quad \left(\text{dividimos por } \frac{\mathop{\mathrm{sen}}\nolimits x}{2}\right)
```

```math
\frac{1}{2} \mathop{\mathrm{sen}}\nolimits x \cdot \cos x \cdot \frac{2}{\mathop{\mathrm{sen}}\nolimits x} \leqslant \frac{1}{2} x \cdot \frac{2}{\mathop{\mathrm{sen}}\nolimits x} \leqslant \frac{1}{2} \frac{\mathop{\mathrm{sen}}\nolimits x}{\cos x} \cdot \frac{2}{\mathop{\mathrm{sen}}\nolimits x} \quad \left(\mathop{\mathrm{tg}}\nolimits x = \frac{\mathop{\mathrm{sen}}\nolimits x}{\cos x} \text{ por identidad trigonométrica}\right)
```

En el original se tachan los factores que se simplifican en la línea anterior.

```math
\cos x \leqslant \frac{x}{\mathop{\mathrm{sen}}\nolimits x} \leqslant \frac{1}{\cos x} \quad \text{invirtiendo la desigualdad (elevamos todo } (\ )^{-1})
```

```math
\frac{1}{\cos x} \geqslant \frac{\mathop{\mathrm{sen}}\nolimits x}{x} \geqslant \cos x \quad \text{Ordenando de menor a mayor la desigualdad}
```

```math
\cos x \leqslant \frac{\mathop{\mathrm{sen}}\nolimits x}{x} \leqslant \frac{1}{\cos x} \quad \text{aplico límite}
```

```math
\lim_{x \to 0} \cos x \leqslant \lim_{x \to 0} \frac{\mathop{\mathrm{sen}}\nolimits x}{x} \leqslant \lim_{x \to 0} \frac{1}{\cos x}
```

```math
1 \leqslant \lim_{x \to 0} \frac{\mathop{\mathrm{sen}}\nolimits x}{x} \leqslant 1 \Rightarrow \text{por teorema de Confrontación de límites } \lim_{x \to 0} \frac{\mathop{\mathrm{sen}}\nolimits x}{x} = 1
```

![Circunferencia trigonométrica con los puntos O, R, B, A y T y los segmentos cos x, sen x y Tg x](../../../resources/2017/sucesiones-y-limites/circunferencia-trigonometrica.png)

<!-- Página 7 -->

## Límite importante: infinitésimos equivalentes de la tangente

```math
\lim_{x \to 0} \frac{\mathop{\mathrm{tg}}\nolimits x}{x} = 1
```

Demostraré que el
$`\lim_{x \to 0} \dfrac{\mathop{\mathrm{tg}}\nolimits x}{x} = 1`$, puesto que tg
x y x son infinitésimos equivalentes cuando $`x \to 0`$

### Demostración

la demostración se basa en el cálculo de área de dos triángulos y un sector
circular de una circunsferencia trigonométrica

```math
\text{Área } \overset{\triangle}{AOR} \leqslant \text{Área sector circular. } \overset{\frown}{AOB} \leqslant \text{Área } \overset{\triangle}{TOB}
```

las áreas se pueden expresar en función de x

```math
\frac{1}{2} \mathop{\mathrm{sen}}\nolimits x \cdot \cos x \leqslant \frac{1}{2} x \cdot 1^2 \leqslant \frac{1}{2} \cdot 1 \cdot \mathop{\mathrm{tg}}\nolimits x \quad \text{(operamos)}
```

```math
\frac{1}{2} \mathop{\mathrm{sen}}\nolimits x \cdot \cos x \leqslant \frac{1}{2} x \leqslant \frac{1}{2} \mathop{\mathrm{tg}}\nolimits x \quad \left(\text{dividimos } \frac{\mathop{\mathrm{tg}}\nolimits x}{2}\right)
```

```math
\frac{1}{2} \mathop{\mathrm{sen}}\nolimits x \cdot \cos x \cdot \frac{2}{\left(\dfrac{\mathop{\mathrm{sen}}\nolimits x}{\cos x}\right)} \leqslant \frac{1}{2} x \cdot \frac{2}{\mathop{\mathrm{tg}}\nolimits x} \leqslant \frac{1}{2} \mathop{\mathrm{tg}}\nolimits x \cdot \frac{2}{\mathop{\mathrm{tg}}\nolimits x} \quad \left(\text{Por identidad trigonom. } \mathop{\mathrm{tg}}\nolimits x = \frac{\mathop{\mathrm{sen}}\nolimits x}{\cos x}\right)
```

En el original se tachan los factores que se simplifican en la línea anterior.

```math
\cos^2 x \leqslant \frac{x}{\mathop{\mathrm{tg}}\nolimits x} \leqslant 1 \quad \text{(invertimos la desigualdad)}
```

```math
\frac{1}{\cos^2 x} \geqslant \frac{\mathop{\mathrm{tg}}\nolimits x}{x} \geqslant 1 \quad \text{(ordenamos la desigualdad de menor a mayor)}
```

```math
1 \leqslant \frac{\mathop{\mathrm{tg}}\nolimits x}{x} \leqslant \frac{1}{\cos^2 x} \quad \text{(Aplicamos límite)}
```

```math
\lim_{x \to 0} 1 \leqslant \lim_{x \to 0} \frac{\mathop{\mathrm{tg}}\nolimits x}{x} \leqslant \lim_{x \to 0} \frac{1}{\cos^2 x}
```

```math
1 \leqslant \lim_{x \to 0} \frac{\mathop{\mathrm{tg}}\nolimits x}{x} \leqslant 1 \Rightarrow \text{Por teorema de confrontación de límites } \lim_{x \to 0} \frac{\mathop{\mathrm{tg}}\nolimits x}{x} = 1
```

<!-- Página 8 -->

## Límite infinito para x tendiendo a un número finito

La no existencia de límite finito puede significar:

- Límites distintos a izquierda y derecha del punto elegido.

- Que la función oscila en el punto.

  ![Trazo que dibuja una función oscilando en un punto](../../../resources/2017/sucesiones-y-limites/funcion-oscilante.png)

- Que los valores de la función superan en valor absoluto a cualquier número
  prefijado.

### Definición

```math
\lim_{x \to a} f(x) = \infty \Leftrightarrow \forall M \gt 0, \exists \delta \gt 0 \;/\; \forall x; (x \in Df \wedge 0 \lt |x - a| \lt \delta \Rightarrow |f(x)| \gt M)
```

En este caso interesa un M tan grande como se quiera

![Gráfico con asíntota vertical en x = a, con M, −M, f(x1), f(x2) y el intervalo de a − δ a a + δ](../../../resources/2017/sucesiones-y-limites/limite-infinito.png)

El concepto de límite $`\infty`$ puede diversificarse, considerando el signo de
los valores de la función

```math
\lim_{x \to a} f(x) = +\infty \Leftrightarrow \forall M \gt 0, \exists \delta \gt 0 \;/\; \forall x: (x \in Df \wedge 0 \lt |x - a| \lt \delta \Rightarrow f(x) \gt M)
```

![Gráfico de una función que tiende a más infinito en a](../../../resources/2017/sucesiones-y-limites/limite-mas-infinito.png)

```math
\lim_{x \to a} f(x) = -\infty \Leftrightarrow \forall M \gt 0, \exists \delta \gt 0 \;/\; \forall x: (x \in Df \wedge 0 \lt |x - a| \lt \delta \Rightarrow f(x) \lt -M)
```

![Gráfico de una función que tiende a menos infinito en a](../../../resources/2017/sucesiones-y-limites/limite-menos-infinito.png)

<!-- Página 9 -->

## Generalización del concepto de límite

### Definiciones de límite

#### Primer caso: límite finito para x tendiendo a más o menos infinito

Primer caso: Límite finito para $`x \to \pm\infty`$

a)

```math
\lim_{x \to \infty} f(x) = L \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta \gt 0 \;/\; \forall x \in Df \wedge |x| \gt \delta \Rightarrow |f(x) - L| \lt \varepsilon
```

La recta de ecuación y=L es Asintota Horizontal del gráfico de la función

![Gráfico con asíntota horizontal y = L, con L + ε, L − ε y los radios δ](../../../resources/2017/sucesiones-y-limites/asintota-horizontal.png)

b)

```math
\lim_{x \to +\infty} f(x) = L \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta \gt 0 \;/\; \forall x \in Df \wedge x \gt \delta \Rightarrow |f(x) - L| \lt \varepsilon
```

c)

```math
\lim_{x \to -\infty} f(x) = L \Leftrightarrow \forall \varepsilon \gt 0, \exists \delta \gt 0 \;/\; \forall x \in Df \wedge x \lt -\delta \Rightarrow |f(x) - L| \lt \varepsilon
```

Luego de acuerdo al gráfico, se verifica

```math
\lim_{x \to +\infty} f(x) = L \wedge \lim_{x \to -\infty} f(x) = L \wedge \lim_{x \to \infty} f(x) = L
```

#### Segundo caso: límite infinito para x tendiendo a más o menos infinito

Segundo caso: Límite infinito para $`x \to \pm\infty`$

```math
\lim_{x \to \infty} f(x) = \infty \Leftrightarrow \forall M \gt 0, \exists \delta \gt 0 \;/\; \forall x \in Df \wedge |x| \gt \delta \Rightarrow |f(x)| \gt M
```

Ejemplo: $`y = x^3 + 1`$

Del gráfico se desprende:

```math
\lim_{x \to +\infty} (x^3 + 1) = +\infty \wedge \lim_{x \to -\infty} (x^3 + 1) = -\infty \wedge \lim_{x \to \infty} (x^3 + 1) = \infty
```

![Gráfico de y = x al cubo más 1 con los puntos (δ', ε) y (δ, −ε)](../../../resources/2017/sucesiones-y-limites/ejemplo-x-cubica.png)

## Observaciones sobre el original

Se conservan sin corregir; las lecturas dudosas se indican como tales.

- Página 1: en la definición de sucesión falta el signo de pertenencia entre
  $`n`$ y $`\mathbb{N}`$. La definición de límite convergente no cierra el
  paréntesis abierto y la de sucesión divergente conserva $`|S(n) - L|`$ aunque
  trata un límite infinito. En el límite $`+\infty`$ figura
  $`S(n) \lt \varepsilon + L`$ y en el de $`-\infty`$,
  $`S(n) \lt \varepsilon - L`$. En este último hay un punto tapado con corrector
  delante del $`\infty`$ de $`n \to \infty`$; no se puede saber si había un
  signo.
- Página 3: en las hipótesis y en la tesis no se cierran todos los paréntesis.
  En la penúltima línea, el signo entre las dos sumas está sobrescrito y no se
  puede leer con seguridad; quedó marcado como ilegible.
- Página 4: el borde del escaneo corta la primera barra de valor absoluto de la
  desigualdad final; se la repone porque la barra de cierre es visible.
- Página 6: en el límite del cociente se escribe $`\lim f_2(x)`$ como segundo
  factor, aunque el factor transformado es $`1/f_2(x)`$.
- Páginas 6 y 7: el original usa «circunsferencia» y, en la página 6,
  «trigométrica».
