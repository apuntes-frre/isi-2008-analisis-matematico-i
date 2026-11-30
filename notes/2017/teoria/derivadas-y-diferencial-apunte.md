# Derivadas y diferencial

Transcripción de las páginas 10 a 17 de
`Teoria Análisis Matemáticos 1 V2.0.pdf`, un apunte manuscrito escaneado que no
indica autor ni fecha. Se leyó visualmente (no por OCR) y no tiene una segunda
revisión humana. Los diagramas son recortes del escaneo. Procedencia,
convenciones y observaciones en
[fuentes](../../../resources/2017/fuentes.md#transcripci%C3%B3n-del-apunte-manuscrito).

<!-- Página 10 -->

## Derivada y diferencial

### La tangente

Sea una función continua y=f(x) de coordenadas rectangulares (x,y), trazamos la
curva y una recta tangente en el punto $`P(x_0, y_0)`$, además considerando otro
punto $`Q(x, y)`$ de la curva

Los puntos P y Q determinan una secante cuya pendiente es
$`\mathop{\mathrm{tg}}\nolimits \theta = \dfrac{y - y_0}{x - x_0}`$

![Curva y = f(x) con la secante S por P y Q y la tangente T en P; ángulos theta y alfa](../../../resources/2017/derivadas-y-diferencial/recta-tangente-y-secante.png)

Recuadro junto al gráfico:

```math
\lim_{Q \to P} S = T
```

La curva tiene una Tangente $`\overline{PT}`$, que cuando Q se aproxima a P en
la trayectoria por la curva, la inclinación $`\theta`$ de la secante se aproxima
a la inclinación $`\alpha`$ de la Tangente, es decir
$`\lim_{Q \to P} \theta = \alpha`$.

La pendiente de la secante se aproxima a la pendiente de la tangente
$`\lim_{Q \to P} \mathop{\mathrm{tg}}\nolimits \theta = \mathop{\mathrm{tg}}\nolimits \alpha`$

Como las coordenadas de P se pueden escribir $`[x_0; f(x_0)]`$ y las de
$`Q[x, f(x)]`$ en consecuencia:

Cuando $`Q \to P \Leftrightarrow x \to x_0`$

```math
\therefore \lim_{Q \to P} \mathop{\mathrm{tg}}\nolimits \theta = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}
```

el límite define la pendiente de la recta tangente a la función y=f(x) en el
punto $`P(x_0, y_0)`$ y es:

```math
m(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}
```

<!-- Página 11 -->

## Definición de derivada de una función en un punto

Si el $`\lim_{x \to x_0} \dfrac{f(x) - f(x_0)}{x - x_0}`$ Existe, se llama
derivada de la función f(x) en el punto de abcisa $`x_0`$ y se designa por

```math
f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}
```

Dada una función y=f(x), dado un incremento $`\Delta x`$ a la variable
independiente, resultará para la función un incremento
$`f(x + \Delta x) - f(x)`$, indicado como $`\Delta y`$, si formado el cociente
incremental $`\dfrac{\Delta y}{\Delta x}`$ (variación de la función $`\Delta y`$
por variación de unidad $`\Delta x`$) y si existe
$`\lim_{\Delta x \to 0} \dfrac{f(x + \Delta x) - f(x)}{\Delta x}`$, a este
límite se lo llama definición de derivada de la función f(x).

### En símbolos

```math
y = f(x)
```

```math
y + \Delta y = f(x + \Delta x)
```

```math
\Delta y = f(x + \Delta x) - f(x)
```

### Regla general de derivación

```math
f'(x) = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x}
```

![Gráfico del cociente incremental con los puntos P y Q, el incremento Δx y el incremento Δy](../../../resources/2017/derivadas-y-diferencial/cociente-incremental.png)

$`\dfrac{\Delta y}{\Delta x}`$ representa la variación de la función
$`(\Delta y)`$ por unidad de variación $`\Delta x`$

Cuando $`\lim_{\Delta x \to 0} \dfrac{\Delta y}{\Delta x}`$, representa la
variación de la función en un punto.

### Función derivada

$`f'(x)`$ es función derivada para todos los puntos a del dominio de F(x) que
son derivables y $`\exists f'(a)`$ es decir: $`f'(x)`$ es función derivada de
F(x) $`\Leftrightarrow`$

```math
f'(a) = \lim_{x \to a} \frac{F(x) - F(a)}{x - a} \quad \forall a \in Df
```

```math
\therefore Df' \subseteq Df
```

<!-- Página 12 -->

## Derivabilidad y continuidad

### Continuidad de funciones derivables

Para una función la propiedad de derivabilidad asegura continuidad mientras su
recíproco no se cumple

### (1) Derivabilidad implica continuidad

#### Teorema

Si una función tiene derivada finita en un punto, entonces es continua en dicho
punto, es decir

Si $`\exists K \in \mathbb{R} \;/\; K = f'(a) \Rightarrow f(x)`$ es continua en
x=a

#### Demostración

Como f(x) es derivable en el punto y si $`x \in Df`$ otro punto de la función /
si $`x \neq a`$, podemos escribir:

$`f(x) - f(a) = \dfrac{f(x) - f(a)}{(x - a)} \cdot (x - a)`$, calculando el
límite en el punto a.

```math
\lim_{x \to a} [f(x) - f(a)] = \left[ \lim_{x \to a} \frac{f(x) - f(a)}{(x - a)} \cdot (x - a) \right] = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} \cdot \lim_{x \to a} f(x) - f(a) = f'(a) \cdot 0 = 0
```

Debajo del segundo signo igual: «Por límite de Producto».

Luego:
$`\lim_{x \to a} [f(x) - f(a)] = 0 \Leftrightarrow \lim_{x \to a} f(x) = f(a) \Rightarrow f(x)`$
es continua

### (2) Continuidad no implica derivabilidad

#### Derivadas laterales

Derivadas Laterales: se obtienen considerando los límites laterales del cociente
incremental

a) Derivada por derecha: Sea F(x), función continua en $`x = x_0`$, la derivada
por derecha:

```math
f'_+(x_0) = \lim_{x \to x_0^+} \frac{F(x) - F(x_0)}{x - x_0}
```

b) Derivada por izquierda: análogamente para la derivada por izquierda:

```math
f'_-(x_0) = \lim_{x \to x_0^-} \frac{F(x) - F(x_0)}{x - x_0}
```

En consecuencia de estas definiciones se puede demostrar:

#### Teorema

Si F(x) es continua en $`x = x_0`$ entonces
$`\exists f'(x_0) \Leftrightarrow f'_+(x_0) = f'_-(x_0)`$

#### Ejemplo: valor absoluto

Estudiaremos la derivabilidad con un ejemplo:

Tomamos $`F(x) = |x|`$ en $`x = x_0`$ Continua en el dominio de los Reales
$`Dm = x / x \in \mathbb{R}`$

![Gráfico de f(x) = valor absoluto de x](../../../resources/2017/derivadas-y-diferencial/funcion-valor-absoluto.png)

```math
|x| = \begin{cases} x \text{ si } x \geqslant 0 \\ -x \text{ si } x \lt 0 \end{cases}
```

```math
\exists f(0) = 0
```

```math
L_1 = \lim_{x \to 0^+} x = 0
```

```math
L_2 = \lim_{x \to 0^-} -x = 0
```

Una llave une $`L_1`$ y $`L_2`$: $`L_1 = L_2 = L \therefore \exists \lim`$

```math
f'_+(0) = \lim_{x \to x_0^+} \frac{f(x) - f(x_0)}{x - x_0} = \lim_{x \to 0^+} \frac{x - 0}{x - 0} = 1 \wedge f'_-(0) = \lim_{x \to x_0^-} \frac{f(x) - f(x_0)}{x - x_0} = \lim_{x \to 0^-} \frac{(-x) - 0}{x - 0} = -1
```

```math
f'_-(0) \neq f'_+(0) \therefore \nexists f'(0) \text{ pero es continua en } x = 0
```

<!-- Página 13 -->

## Álgebra de derivadas

### Derivada de la función seno (circular directa)

sea $`y = \mathop{\mathrm{sen}}\nolimits x`$ incrementamos x en $`\Delta x`$

```math
y + \Delta y = \mathop{\mathrm{sen}}\nolimits(x + \Delta x) \Rightarrow \Delta y = \mathop{\mathrm{sen}}\nolimits(x + \Delta x) - \mathop{\mathrm{sen}}\nolimits x;
```

Como:

```math
\mathop{\mathrm{sen}}\nolimits \alpha - \mathop{\mathrm{sen}}\nolimits \beta = 2 \mathop{\mathrm{sen}}\nolimits \left(\frac{\alpha - \beta}{2}\right) \cdot \cos\left(\frac{\alpha + \beta}{2}\right)
```

```math
\Delta y = 2 \mathop{\mathrm{sen}}\nolimits \left(\frac{x + \Delta x - x}{2}\right) \cos\left(\frac{x + \Delta x + x}{2}\right) \Rightarrow \Delta y = 2 \cdot \mathop{\mathrm{sen}}\nolimits \left(\frac{\Delta x}{2}\right) \cdot \cos\left(x + \frac{\Delta x}{2}\right) \quad \text{Formamos el cociente incremental y aplicamos límite}
```

```math
\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \underbrace{\lim_{\Delta x \to 0} \frac{\mathop{\mathrm{sen}}\nolimits \left(\frac{\Delta x}{2}\right)}{\frac{\Delta x}{2}}}_{\lim_{x \to 0} \frac{\mathop{\mathrm{sen}}\nolimits ax}{ax} = 1} \cdot \lim_{\Delta x \to 0} \cos\left(x + \frac{\Delta x}{2}\right) = \cos x
```

```math
y' = \cos x
```

Si $`y = \mathop{\mathrm{sen}}\nolimits u`$; $`u = g(x)`$ aplicando derivada de
función de función $`y' = \cos u \cdot u'`$

### Derivada de la función coseno

sea $`y = \cos x`$ incrementamos x en $`\Delta x`$

```math
y + \Delta y = \cos(x + \Delta x) \Rightarrow \Delta y = \cos(x + \Delta x) - \cos x;
```

Como:

```math
\cos \alpha - \cos \beta = -2 \mathop{\mathrm{sen}}\nolimits \left(\frac{\alpha - \beta}{2}\right) \cdot \mathop{\mathrm{sen}}\nolimits \left(\frac{\alpha + \beta}{2}\right)
```

```math
\Delta y = -2 \mathop{\mathrm{sen}}\nolimits \left(\frac{x + \Delta x - x}{2}\right) \cdot \mathop{\mathrm{sen}}\nolimits \left(\frac{x + \Delta x + x}{2}\right) \Rightarrow \Delta y = -2 \mathop{\mathrm{sen}}\nolimits \left(\frac{\Delta x}{2}\right) \cdot \mathop{\mathrm{sen}}\nolimits \left(x + \frac{\Delta x}{2}\right) \quad \text{formamos el cociente incremental y aplicamos límite}
```

```math
\lim_{\Delta x \to 0} \frac{\Delta x}{\Delta y} = \underbrace{\lim_{\Delta x \to 0} \frac{-\mathop{\mathrm{sen}}\nolimits \left(\frac{\Delta x}{2}\right)}{\frac{\Delta x}{2}}}_{\lim_{\Delta x \to 0} \frac{-\mathop{\mathrm{sen}}\nolimits ax}{ax} = -1} \cdot \lim_{\Delta x \to 0} \mathop{\mathrm{sen}}\nolimits \left(x + \frac{\Delta x}{2}\right) = -\mathop{\mathrm{sen}}\nolimits x
```

Si $`y = \cos u`$, $`u = g(x)`$ aplicando derivada de función de función
$`y' = -\mathop{\mathrm{sen}}\nolimits u \cdot u'`$

### Derivada de función de función (compuesta) o regla de la cadena

sea $`y = f(g(x))`$, tomando una variable auxiliar de y con respecto a x
$`u = g(x)`$ se tiene $`y = f(u)`$

Si x se incrementa en $`\Delta x`$, u se incrementa en $`\Delta u`$

Escribiendo la Razón incremental

```math
\frac{\Delta y}{\Delta x} = \frac{\Delta y}{\Delta u} \cdot \frac{\Delta u}{\Delta x} \quad \underset{\Delta u \to 0}{\text{Si } \Delta x \to 0} \Rightarrow \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{\Delta u \to 0} \frac{\Delta y}{\Delta u} \cdot \lim_{\Delta x \to 0} \frac{\Delta u}{\Delta x} \Rightarrow
```

$`y'(x) = y'(u) \cdot u'(x)`$ o tambien

```math
y'(x) = f'[g(x)] \cdot g'(x)
```

<!-- Página 14 -->

## Derivada de funciones inversas

Sea f(x) una función biyectiva, con derivada finita no nula en el punto a,
entonces $`f^{-1}(x)`$ tiene derivada finita en f(a), y esta derivada es
$`\dfrac{1}{f'(a)}`$

### Demostración

Por definición de función inversa: $`\forall x: f^{-1}[f(x)] = x`$, si derivamos
esta expresión, aplicando la derivada de función de función, para derivar el
primer miembro

```math
f(x) \circ g(x) = f[g(x)] \Rightarrow [f(x) \circ g(x)]' = f'[g(x)] \cdot g'(x)
```

```math
{f^{-1}}'[f(x)] \cdot f'(x) = 1 \Rightarrow {f^{-1}}'[f(x)] = \frac{1}{f'(x)}; \text{ si } f'(x) \neq 0.
```

Sobre el 1 del primer miembro, una flecha señala $`x'`$.

### Derivada de la función arcotangente (circular inversa)

Sea $`y = \mathop{\mathrm{arcotg}}\nolimits x`$ donde
$`Df = [-\infty; \infty]`$;
$`Rg = \left[-\dfrac{\pi}{2}; \dfrac{\pi}{2}\right]`$ cuya inversa es
$`\tan y = x`$ derivando se tiene

$`\dfrac{dy}{dx} = \dfrac{1}{\frac{dx}{dy}} = \dfrac{1}{\sec^2 y}`$ como
$`\tan^2 y + 1 = \sec^2 y`$, de $`\tan y = x`$ podemos escribir
$`x^2 + 1 = \sec^2 y`$

$`\therefore y' = \dfrac{dy}{dx} = \dfrac{1}{1 + x^2}`$; si
$`y = \mathop{\mathrm{arcotg}}\nolimits u`$; $`u = g(x)`$, aplicando derivada de
función de función

```math
y' = \frac{u'}{1 + u^2}
```

<!-- Página 15 -->

## Derivada de la función logarítmica

Sea $`y = \log_a x`$; donde $`a \in \mathbb{R}^+ - \{1\}`$

Al margen: $`\log_a x - \log_a y = \log_a \left(\dfrac{x}{y}\right)`$

incrementando x en $`\Delta x`$

```math
y + \Delta y = \log_a(x + \Delta x) \Rightarrow \Delta y = \log_a(x + \Delta x) - \log_a x = \log_a\left(\frac{x + \Delta x}{x}\right) = \log_a\left(1 + \frac{\Delta x}{x}\right)
```

formamos el cociente incremental

```math
\frac{\Delta y}{\Delta x} = \frac{\log_a\left(1 + \frac{\Delta x}{x}\right)}{\Delta x}
```

Transformamos el cociente incremental multiplicando y dividiendo por x

```math
\frac{\Delta y}{\Delta x} = \frac{1}{x} \frac{x}{\Delta x} \cdot \log_a\left(1 + \frac{\Delta x}{x}\right) = \frac{1}{x} \cdot \log_a\left(1 + \frac{\Delta x}{x}\right)^{x / \Delta x} \quad \to \log_a x^y = y \cdot \log_a x
```

Haciendo $`\dfrac{x}{\Delta x} = t`$; de donde
$`\dfrac{\Delta x}{x} = \dfrac{1}{t}`$ cuando $`\Delta x \to 0`$;
$`t \to \infty`$; $`\dfrac{1}{t} \to 0`$

Sustituyendo y pasando al límite

```math
\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{t \to \infty} \left[\frac{1}{x} \cdot \log_a\left(1 + \frac{1}{t}\right)^t\right] = \frac{1}{x} \cdot \lim_{t \to \infty} \log_a\left(1 + \frac{1}{t}\right)^t \Rightarrow
```

Con una flecha: «lim de una función por una constante».

Como:

```math
\lim_{x \to c} [\log_a f(x)] = \underset{(a \gt 0)}{\log_a} \left[\lim_{x \to c} f(x)\right]
```

```math
\Rightarrow \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \frac{1}{x} \log_a\left[\lim_{t \to \infty} \left(1 + \frac{1}{t}\right)^t\right] \Rightarrow y' = \frac{1}{x} \cdot \log_a e
```

Como: $`\log_a e = \dfrac{1}{\ln a}`$ :

```math
y' = \frac{1}{x \cdot \ln a}
```

Recuadro al margen:

```math
\log_a e = \frac{1}{\ln a}
```

```math
\frac{\log e}{\log a} = \frac{1}{\log_e a}
```

```math
\frac{\log e}{\log a} = \frac{1}{\frac{\log a}{\log e}}
```

## Derivada de logaritmo natural

Sea $`y = \ln x`$ incrementando x en $`\Delta x`$

```math
y + \Delta y = \ln(x + \Delta x) \Rightarrow \Delta y = \ln(x + \Delta x) - \ln x \Rightarrow \Delta y = \ln\left(\frac{x + \Delta x}{x}\right) \Rightarrow \Delta y = \ln\left(1 + \frac{\Delta x}{x}\right)
```

Formamos el cociente incremental

```math
\frac{\Delta y}{\Delta x} = \frac{\ln\left(1 + \frac{\Delta x}{x}\right)}{\Delta x}
```

Transformamos el cociente incremental multiplicando y dividiendo por x

```math
\frac{\Delta y}{\Delta x} = \frac{1}{x} \cdot \frac{x}{\Delta x} \ln\left(1 + \frac{\Delta x}{x}\right) = \frac{1}{x} \cdot \ln\left(1 + \frac{\Delta x}{x}\right)^{x / \Delta x} \quad \to \ln x^y = y \cdot \ln x
```

Haciendo $`\dfrac{x}{\Delta x} = t`$; de donde
$`\dfrac{\Delta x}{x} = \dfrac{1}{t}`$ Cuando $`\Delta x \to 0`$;
$`t \to \infty`$; $`\dfrac{1}{t} \to 0`$ sustituyendo y pasando al límite

```math
\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \Big[ \lim_{t \to \infty} \frac{1}{x} \cdot \ln\left(1 + \frac{1}{t}\right)^t = \frac{1}{x} \cdot \lim_{t \to \infty} \ln\left(1 + \frac{1}{t}\right)^t
```

Como:

```math
\lim_{x \to a} \ln[f(x)] = \ln\left[\lim_{x \to a} f(x)\right]
```

```math
\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \ln\left(\lim_{t \to \infty} \left(1 + \frac{1}{t}\right)^t\right) \Rightarrow y' = \frac{1}{x} \cdot \underbrace{\ln e}_{1} \Rightarrow y' = \frac{1}{x}
```

<!-- Página 16 -->

## Diferencial de una función

Sea y=f(x) derivable en un intervalo [a;b]

Recordemos la relación fundamental del límite

```math
\text{si } \underbrace{\lim_{x \to a} F(x) = L}_{(1)} \Leftrightarrow \underbrace{F(x) - L = \varepsilon}_{(2)} \Leftrightarrow \underbrace{F(x) = L + \varepsilon}_{(3)} \quad \begin{cases} \varepsilon \to 0 \text{ si} \\ x \to a \end{cases} \quad \lim_{x \to a} \varepsilon = 0
```

Sabemos que

```math
\underbrace{\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = F'(x)}_{\text{por }(1)} \Rightarrow \underbrace{\frac{\Delta y}{\Delta x} = f'(x) + \varepsilon}_{\text{por }(3)} \quad \begin{cases} \varepsilon \to 0 \\ \Delta x \to 0 \end{cases} \quad \lim_{\Delta x \to 0} \varepsilon = 0
```

Junto a la llave: «Por propiedad de los infinitésimos».

```math
\Rightarrow \Delta y = F'(x) \cdot \Delta x + \varepsilon \cdot \Delta x
```

### Comparación de infinitésimos

$`\Delta y`$ es un infinitésimo para $`\Delta x \to 0`$ y
$`F'(x) \cdot \Delta x`$ es infinitesimo equivalente para $`\Delta y`$ o sea
que:

```math
\lim_{\Delta x \to 0} \frac{\overbrace{F'(x) \cdot \Delta x}^{dy}}{\Delta y} = 1 \qquad \text{si } \frac{f(x)}{g(x)} \underset{x \to a}{\longrightarrow} 1 \text{ son infinitésimos equivalentes}
```

Así mismo sabemos que $`\varepsilon \cdot \Delta x`$ es infinitésimo de orden
superior a $`\Delta y`$

```math
\lim_{\Delta x \to 0} \frac{\varepsilon \cdot \Delta x}{\Delta y} = 0 \therefore \Delta y = F'(x) \cdot \Delta x + \varepsilon \cdot \Delta x \qquad \text{si } \frac{F(x)}{g(x)} \underset{x \to a}{\longrightarrow} 0 \quad F(x) \text{ infinitesimo superior respecto de } g(x)
```

E(x) es un infinitésimo para $`\Delta x \to 0`$; $`\Delta x`$ es un
infinitésimo; $`f'(x)`$ = constante. $`\varepsilon \cdot \Delta x`$ es un
infinitésimo de orden superior a $`\varepsilon`$ y $`\Delta x`$, tiende más
rápidamente a cero por lo que no influye prácticamente en los valores del
incremento $`\Delta y`$ cuando $`\Delta x`$ es muy pequeño

```math
\lim_{\Delta x \to 0} \frac{\Delta y}{dy} = \lim_{\Delta x \to 0} \frac{F'(x) \cdot \Delta x + \varepsilon \cdot \Delta x}{f'(x) \cdot \Delta x} = \lim_{\Delta x \to 0} \frac{F'(x) \cdot \Delta x}{F'(x) \cdot \Delta x} + \frac{\varepsilon \cdot \Delta x}{F'(x) \cdot \Delta x} = \lim_{\Delta x \to 0} \left(1 + \frac{\varepsilon}{F'(x)}\right) = 1 + 0 = 1; \quad \Delta y \equiv dy \quad (\ast)
```

En el original se tachan los factores que se simplifican; el asterisco encerrado
en un círculo remite a la relación entre $`\Delta y`$ y $`dy`$ de más abajo.

```math
\therefore \Delta y = \underbrace{f'(x) \cdot \Delta x}_{\text{Parte principal del incremento}} + \underbrace{\varepsilon \cdot \Delta x}_{\text{Término complementario}}
```

Si $`f'(x) \neq 0`$, la parte principal del incremento recibe el nombre de
diferencial de la función y=f(x) y se designa

```math
dy = df(x) = f'(x) \cdot \Delta x
```

### Definición de diferencial

El Diferencial de una función y=f(x) derivable se define como el producto de su
derivada por el incremento de la variable independiente.

### Expresión analítica de la diferencial

Sea y=f(x)=x, aplicando fórmula para calcular la diferencial
$`dy = f'(x) \cdot \Delta x`$; resulta $`dy = dx`$, sabemos que la derivada de
$`f'(x) = 1 \Rightarrow dx = 1 \cdot \Delta x`$, queda probado que el incremento
de la variable independiente es igual al diferencial de esa variable

### Relación entre el incremento y el diferencial

Relación entre el incremento $`\Delta y`$ y el diferencial $`dy`$ $`(\ast)`$

si $`\Delta x \to 0`$ y es $`y' \neq 0`$, los infinitesimos $`\Delta y`$ y
$`dy`$ son equivalentes.

```math
\lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = y' \Rightarrow \lim_{\Delta x \to 0} \frac{\Delta y}{y' \cdot \Delta x} = 1 \Rightarrow \frac{y'}{y'} = 1
```

<!-- Página 17 -->

## Significado e interpretación geométrica de la diferencial

```math
dy = f'(x) \cdot dx \qquad y' = \mathop{\mathrm{tg}}\nolimits \varphi = \frac{\overline{P'R}}{\overline{PR}}; \; dx = \Delta x = \overline{PR} \Rightarrow dy = y' dx = \frac{\overline{P'R}}{\overline{PR}} \cdot \overline{PR} = \overline{P'R}
```

$`dy \lt \Delta y`$

![Gráfico con la curva por encima de la tangente: dy menor que Δy](../../../resources/2017/derivadas-y-diferencial/diferencial-menor-que-incremento.png)

$`dy \gt \Delta y`$

![Gráfico con la curva por debajo de la tangente: dy mayor que Δy](../../../resources/2017/derivadas-y-diferencial/diferencial-mayor-que-incremento.png)

```math
y' = \mathop{\mathrm{tg}}\nolimits \alpha = \frac{\overline{AB}}{\overline{PB}}; \; dx = \Delta x = \overline{PB}
```

```math
dy = y' \cdot dx = \frac{\overline{AB}}{\overline{PB}} \cdot \overline{PB} = \overline{AB}
```

Geométricamente la diferencial de una función y=f(x) es el incremento que sufre
la recta tangente a la curva en el punto x cuando se pasa de x a
$`x + \Delta x`$. La longitud $`\overline{AB}`$ corresponde al diferencial de
f(x) en x, respecto del incremento $`\Delta x`$. Por otra parte, la longitud
$`\overline{BC}`$ comprende al incremento $`\Delta y = f(x + \Delta x) - f(x)`$

En un entorno de x, cuando $`\Delta x`$ tiende más rápido a cero, más se
aproximan las longitudes $`\overline{AB}`$ y $`\overline{BC}`$, o sea la
diferencia $`\overline{AB} - \overline{BC} \underset{\Delta x \to 0}{\to} 0`$.
Por lo tanto, si reemplazamos $`\overline{BC}`$ por $`\overline{AB}`$, estamos
reemplazando en el gráfico de f(x), entre x y $`\Delta x`$ por la recta tangente
a la curva en el punto $`P(x_0, y_0)`$, por lo que podemos aproximar el valor de
$`f(x + \Delta x)`$. Conociendo el valor de f(x) y el diferencial de la función
respecto de $`\Delta x`$:

$`f(x + \Delta x) \equiv f(x) + f'(x) \cdot \Delta x`$ ó
$`f(x + \Delta x) \equiv f(x) + df(x)`$.

El error que se comete al reemplazar $`f(x + \Delta x)`$ por $`f(x) + df(x)`$,
puede hacerse menor que cualquier $`E \gt 0`$, si se toma $`\Delta x`$
convenientemente pequeño.

Luego:

```math
f(x + \Delta x) - f(x) \equiv f'(x) \cdot \Delta x \therefore \Delta y \equiv dy
```

![Gráfico sobre la recta y = mx + b, donde A coincide con C y Δy es igual a dy](../../../resources/2017/derivadas-y-diferencial/diferencial-en-una-recta.png)

## Observaciones sobre el original

Se conservan sin corregir.

- Página 11: el original usa «abcisa». En el gráfico del cociente incremental,
  la ordenada superior está rotulada $`f(f + \Delta x)`$.
- Página 12: en la demostración, el segundo factor figura como
  $`\lim_{x \to a} f(x) - f(a)`$, aunque el factor que se separa es $`(x - a)`$.
- Página 13: bajo la llave de los límites del seno y del coseno se escribe el
  argumento como $`ax`$. En la derivada del coseno el cociente figura invertido,
  $`\Delta x / \Delta y`$, y el signo negativo queda en el primer factor.
- Página 14: el dominio de la arcotangente figura como $`[-\infty; \infty]`$,
  con corchetes, igual que su recorrido.
- Página 15: en el límite del logaritmo natural se abre un corchete que no se
  cierra, y en la línea final el factor $`1/x`$ falta en el miembro izquierdo de
  la implicación.
- Página 16: se alternan $`F'(x)`$ y $`f'(x)`$, y «E(x)» designa al infinitésimo
  $`\varepsilon`$.
- Página 17: el texto sobre $`\overline{AB}`$ y $`\overline{BC}`$ remite al
  segundo gráfico.
