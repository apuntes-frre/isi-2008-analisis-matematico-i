# Integrales definidas, integrales impropias y sólidos de revolución

Transcripción de las páginas 24 a 33 de
`Teoria Análisis Matemáticos 1 V2.0.pdf`, un apunte manuscrito escaneado que no
indica autor ni fecha. Se leyó visualmente (no por OCR) y no tiene una segunda
revisión humana. Los diagramas son recortes del escaneo. Procedencia,
convenciones y observaciones en
[fuentes](../../../resources/2017/fuentes.md#transcripci%C3%B3n-del-apunte-manuscrito).

<!-- Página 24 -->

## Integrales definidas

### Integral definida según Cauchy

Sea y=f(x) una función continua y positiva en un intervalo [a;b] y las rectas
x=a y x=b con el eje x, cuya forma designan un trapezoide y su área lo que
designaremos integral definida de la función entre los extremos del intervalo

```math
A = \int_a^b f(x)\,dx
```

![Área A bajo la curva y = f(x) entre a y b](../../../resources/2017/integrales/area-bajo-la-curva.png)

Para calcular dicha área procedemos a la partición del intervalo [a;b] en un
número finitos de subintervalos cuya amplitud pueden ser todas iguales o
distintas.

Al margen, una llave abarca los tres párrafos siguientes, junto a una marca
manuscrita [ilegible].

Diámetro: la máxima distancia entre dos puntos cualquiera del intervalo

Norma: el mayor de todos los diámetros de los subintervalos componentes de la
partición

Se dice que una partición es más refinada que otra si para un mismo intervalo,
una norma es menor a la otra.

Si la función es continua en el intervalo cerrado, entonces los subintervalos
generados por una partición cualquiera serán continuos y por propiedad de
funciones continuas, alcanzarán un Máximo(M) y un mínimo en dicho intervalo,
entonces en cada subintervalo existirá un máximo y un mínimo.

Por lo tanto si hacemos una partición del intervalo en n partes, iguales o
distintas, nos quedarían Los subintervalos:

```math
[x_0; x_1]; \ldots [x_1; x_2]; \ldots [x_{i-1}; x_i]; \ldots [x_{n-1}; x_n].
```

donde resulta que

```math
a = x_0 \leqslant x_1 \leqslant x_2 \ldots \leqslant x_{i-1} \leqslant x_i \leqslant \ldots \leqslant x_n = b
```

suponiendo que dicha partición tiene una norma $`\delta`$

Debemos considerar que en cada subintervalo existirá un M y m

```math
M_1 \wedge m_1 \quad \text{los de } [x_0; x_1]
```

```math
M_2 \wedge m_2 \quad \text{los de } [x_1, x_2]
```

$`\vdots`$

```math
M_i \wedge m_i \quad \text{Los de } [x_{i-1}, x_i]
```

$`\vdots`$

```math
M_n \wedge m_n \quad \text{Los de } [x_{n-1}; x_n]
```

Teniendo en cuenta lo expresado anteriormente podemos calcular un área inferior
y otra superior en cada subintervalo de la partición, A manera de ejemplo lo
haremos en un intervalo genérico a ella

<!-- Página 25 -->

![Partición del intervalo de a = x0 hasta xn = b bajo f(x), con m, m1, Mi y M](../../../resources/2017/integrales/particion-del-intervalo.png)

Graficaremos el intervalo genérico

Para mayor claridad y entendiendo que ocurre esto para n subintervalos de la
partición

![Intervalo genérico de x(i−1) a xi con ci, y los rectángulos de área inferior AI y superior AS](../../../resources/2017/integrales/intervalo-generico-y-areas.png)

Podemos apreciar un área superior (altura M) y otra inferior (altura m) de la
misma base (amplitud del intervalo)

```math
A_{S_i} = M_i (x_i - x_{i-1}) \wedge A_{I_i}\, m_i (x_i - x_{i-1})
```

Se puede expresar el área de un triángulo intermedio teniendo en cuenta que
entre el máximo y el mínimo del subintervalo van estar comprendidos todos los
valores de la función de ese subintervalo

```math
x_{i-1} \leqslant c_i \leqslant x_i \Rightarrow m_i \leqslant f(c_i) \leqslant M_i
```

Planteamos el área media de tal manera que se cumpla

```math
f(c_i) \cdot (x_i - x_{i-1}); \quad A_{I_i} \leqslant A_{M_i} \leqslant A_{S_i}
```

Esto debe cumplirse para todos los subintervalos de la partición del intervalo;
entonces expresamos

```math
A_{I1} \leqslant AM_1 \leqslant AS_1
```

```math
A_{I2} \leqslant AM_2 \leqslant AS_2
```

$`\vdots`$

```math
A_{Ii} \leqslant AM_i \leqslant AS_i
```

$`\vdots`$

```math
A_{In} \leqslant AM_n \leqslant AS_n
```

si sumamos las "n" desigualdades

```math
A_{I1} + A_{I2} \ldots + A_{In} \leqslant A_{M1} + A_{IM2} \ldots + A_{Mn} \leqslant A_{S1} + A_{S2} \ldots + A_{Sn}
```

Es decir.

```math
\sum_{i=1}^{n} A_{Ii} \leqslant \sum_{i=1}^{n} A_{Mi} \leqslant \sum_{i=1}^{n} A_{Si}
```

Si tomamos particiones cada vez más refinadas las tres áreas se aproximan entre
sí tendiendo el número de subintervalos a infinito (Por lo que la norma tiende a
cero) y las áreas tienden a igualarse

```math
\lim_{n \to \infty} \sum_{i=1}^{n} AI_i = \lim_{n \to \infty} \sum_{i=1}^{n} AM_i = \lim_{n \to \infty} \sum_{i=1}^{n} AS_i
```

a dichos límites los denominaremos la integral definida de la función y=f(x) en
el intervalo cerrado [a;b], y ello posibilita calcular el área entre la curva
f(x), el eje x y las coordenadas del intervalo

```math
A_R = \lim_{n \to \infty} \sum_{i=1}^{n} AM_i = \lim_{n \to \infty} \sum_{i=1}^{n} f(c_i) \cdot (x_i - x_{i-1}) = \int_a^b f(x) \cdot dx \quad \text{integral definida según Cauchy}
```

<!-- Página 26 -->

## Integral definida según Riemann

Enfoque: integral definida como sucesiones y acotamiento de la función

Sea y=f(x) una función acotada en [a,b] y en ella se pueden efectuar particiones

```math
P_1, P_2, P_3 \ldots, P_n \ldots
```

Con la condición que sean cada vez más refinadas entre sí, es decir, si llamamos
$`\delta_1`$ a la norma de $`P_1`$, $`\delta_2`$ a la de $`P_2`$ y así se puede
verificar:

```math
\delta_1 \geqslant \delta_2 \geqslant \delta_3 \geqslant \ldots \geqslant \delta_n \geqslant \ldots
```

Podemos obtener la suma inferior Ipi y la superior Spi de cada partición Pi y si
consideramos particiones cada vez más refinadas se debe verificar

- suma superior: $`\displaystyle Sp_1 \gt Sp_2 \gt Sp_3 \ldots \gt Sp_n \ldots`$

lo que constituye una sucesión decreciente de sumas superiores, que debe ser
acotada inferiormente y por lo tanto extremo inferior tendrán

extremo inferior [Sp]

- Suma inferior: $`\displaystyle Ip_1 \lt Ip_2 \lt Ip_3 \ldots \lt Ip_n`$

las sumas inferiores constituirán una sucesión creciente, que debe ser acotada
superiormente y por lo tanto su extremo superior.

Extremo superior [Ip]

además a dichos extremos que siempre existen los llamaremos

```math
\text{extremo inferior } [Sp] = \int_a^{\overline{b}} f(x) \cdot dx \quad \text{integral superior de Riemann}
```

```math
\text{extremo superior } [Ip] = \int_{\underline{a}}^{b} f(x) \cdot dx \quad \text{integral inferior de Riemann}
```

Además siempre se va a verificar que

```math
\int_{\underline{a}}^{b} f(x) \cdot dx \leqslant \int_a^{\overline{b}} f(x) \cdot dx
```

y la condición de existencia de la integral definida según Riemann es que ambas
sean iguales

```math
\int_{\underline{a}}^{b} f(x) \cdot dx = \int_a^{\overline{b}} f(x) \cdot dx = \int_a^b f(x) \cdot dx \quad \text{Integral según Riemann}
```

<!-- Página 27 -->

## Teorema del valor medio del cálculo integral

Sea y=f(x) función definida y acotada en [a;b]
$`\Rightarrow \int_a^b f(x)\,dx = \mu \cdot (b - a)`$

### Demostración

Como f(x) esta acotada en [a;b], admitirá en el intervalo un valor Máximo M y
otro mínimo m;

```math
m \leqslant f(x) \leqslant M \quad \forall x \in [a; b]
```

Si consideramos una partición del intervalo, resultará un conjunto de
subintervalos acotados que tendrán su máximo Mi y su mínimo mi

```math
m \leqslant m_i \wedge M_i \leqslant M
```

Por lo tanto se puede verificar

```math
M_i (x_i - x_{i-1}) \leqslant M (x_i - x_{i-1})
```

```math
\sum_{i=1}^{n} M_i (x_i - x_{i-1}) \leqslant \sum_{i=1}^{n} M (x_i - x_{i-1}) \Rightarrow \sum_{i=1}^{n} M_i (x_i - x_{i-1}) \leqslant M \sum_{i=1}^{n} (x_i - x_{i-1}) \Rightarrow \sum_{i=1}^{n} M_i (x_i - x_{i-1}) \leqslant M (b - a)
```

extraemos M de la sumatoria por no depender de los subintervalos y de i y además
la sumatoria de todos los subintervalos de la partición, nos da la partición
completa. de manera similar analizaremos el mínimo

```math
m_i (x_i - x_{i-1}) \geqslant m (x_i - x_{i-1})
```

```math
\sum_{i=1}^{n} m_i (x_i - x_{i-1}) \geqslant \sum_{i=1}^{n} m (x_i - x_{i-1}) \Rightarrow \sum_{i=1}^{n} m_i (x_i - x_{i-1}) \geqslant m \sum_{i=1}^{n} (x_i - x_{i-1}) \Rightarrow \sum_{i=1} m_i (x_i - x_{i-1}) \leqslant m (b - a)
```

y según lo definido en la integral de Cauchy

```math
\sum_{i=1}^{n} m_i (x_i - x_{i-1}) \leqslant \sum_{i=1}^{n} f(c_i) \cdot (x_i - x_{i-1}) \leqslant \sum_{i=1}^{n} M_i (x_i - x_{i-1})
```

```math
\therefore m (b - a) \leqslant \sum_{i=1}^{n} f(c_i) \cdot (x_i - x_{i-1}) \leqslant M (b - a)
```

si aplicamos límite del número de subintervalos tendiendo a infinito (o la norma
de la partición a cero)

```math
\lim_{n \to \infty} m (b - a) \leqslant \lim_{n \to \infty} \sum_{i=1}^{n} f(c_i) \cdot (x_i - x_{i-1}) \leqslant \lim_{n \to \infty} M (b - a)
```

El máximo y el mínimo son constantes y por definición de Integral definida según
Cauchy

```math
m (b - a) \leqslant \int_a^b f(x) \cdot dx \leqslant M (b - a)
```

dividimos toda la expresión por (b-a)

```math
m \leqslant \frac{1}{(b - a)} \int_a^b f(x) \cdot dx \leqslant M
```

llamaremos a:

```math
\frac{1}{(b - a)} \int_a^b f(x) \cdot dx = \mu \quad \therefore m \leqslant \mu \leqslant M;
```

$`\mu`$ es un valor comprendido entre el mínimo y el máximo entonces

```math
\int_a^b f(x) \cdot dx = \mu \cdot (b - a)
```

Como la función es continua y acotada va existir un c interior al intervalo tal
que $`f(c) = \mu`$

$`\mu = f(c) \wedge c \in (a; b)`$ entonces

```math
\int_a^b f(x) \cdot dx = f(c) \cdot (b - a)
```

donde el área es igual a la amplitud del intervalo tomado por un valor de la
función dentro del intervalo

![Rectángulo de base de a hasta b y altura f(c) = μ, entre m y M](../../../resources/2017/integrales/valor-medio-del-calculo-integral.png)

<!-- Página 28 -->

## Teorema de la función área

(o de la primitiva o de la derivada de la función integral)

Este teorema es tambien llamado Teorema fundamental de la integral, ya que nos
permite relacionar la integral indefinida (operación), con la definida (cálculo
de área) y por lo tanto posibilita resolver facilmente esta última.

Para demostrar este teorema vamos a considerar una función y=f(x) continua en el
intervalo cerrado [a;b] y teniendo en cuenta que:

```math
\int_a^b f(x)\,dx = N^{\circ}
```

Corresponde a un área, podemos sustituir el extremo superior por x con la
condición que la variable pertenezca al intervalo considerado, obtendremos una
función de ese extremo que se denomina función integral (o área) y nos dará un
área variable, es decir

```math
\int_a^x f(x)\,dx = F(x)
```

Si a continuación incrementamos el extremo superior obtendremos una función
incrementada

```math
\int_a^{x + \Delta x} f(x) \cdot dx = F(x + \Delta x)
```

y haciendo la diferencia obtendremos el incremento de la función integral

```math
\Delta F(x) = F(x + \Delta x) - F(x) = \int_a^{x + \Delta x} f(x)\,dx - \int_a^x f(x)\,dx
```

en el siguiente gráfico podemos observar el incremento que es la área sombreada

![Área sombreada ΔF(x) entre x y x + Δx, con el punto x + θΔx](../../../resources/2017/integrales/incremento-de-la-funcion-integral.png)

teniendo en cuenta la propiedad de la integral definida
$`\int_a^x f(x)\,dx = -\int_x^a f(x)\,dx`$

Podemos hacer:

```math
\Delta F(x) = F(x + \Delta x) - F(x) = \int_a^{x + \Delta x} f(x)\,dx + \int_x^a f(x)\,dx = \int_x^{x + \Delta x} f(x) \cdot dx
```

Hemos aplicado la propiedad aditiva del intervalo en la integral definida y por
el teorema del valor medio de cálculo integral, considerando que la amplitud del
intervalo es $`\Delta x`$ y que $`\theta`$ es un valor comprendido entre 0 y 1,
$`0 \lt \theta \lt 1`$, entonces $`(x + \theta \Delta x)`$ es valor interior del
intervalo, resulta:

```math
\Delta F(x) = F(x + \Delta x) - F(x) = \int_x^{x + \Delta x} f(x) \cdot dx = \Delta x \cdot f(x + \theta \Delta x)
```

y si en esta expresión dividimos por $`\Delta x`$ obtendremos

```math
\frac{F(x + \Delta x) - F(x)}{\Delta x} = f(x + \theta \Delta x)
```

aplicando límite para $`\Delta x \to 0`$

```math
\lim_{\Delta x \to 0} \frac{F(x + \Delta x) - F(x)}{\Delta x} = \lim_{\Delta x \to 0} f(x + \theta \Delta x); \text{ entonces: } F'(x) = f(x)
```

lo que permite afirmar que la función integral es una primitiva de la función
integrando, por consiguiente se podría calcular la función integral mediante la
utilización de la integral indefinida

<!-- Página 29 -->

## Regla de Barrow

si G(x) es una primitiva de f(x), función continua en [a;b]
$`\Rightarrow \int_a^b f(x)\,dx = G(b) - G(a)`$

### Demostración

Esta regla nos permite calcular una integral definida por aplicación de la
primitiva y se basa en si dos funciones tienen igual derivada, difieren en una
constante (Teorema fundamental del Cálculo Integral)

G(x) es una primitiva de f(x) $`\Rightarrow G'(x) = f(x)`$

F(x) es una primitiva de f(x) $`\Rightarrow F'(x) = f(x)`$

Una llave une las dos líneas anteriores:

```math
\Rightarrow F'(x) = G'(x) = f(x) \Rightarrow F(x) = G(x) + k
```

Siendo:

```math
F(x) = \int_a^x f(x)\,dx
```

si hacemos x=a resulta

```math
F(a) = \int_a^a f(x)\,dx = 0
```

por ser los extremos de integración iguales, pero además

```math
F(a) = G(a) + k = 0 \Rightarrow k = -G(a)
```

si hacemos x=b

```math
F(b) = \int_a^b f(x)\,dx
```

y tambien:

```math
F(b) = G(b) + k = G(b) - G(a)
```

y si igualamos las dos expresiones anteriores resulta

```math
\int_a^b f(x)\,dx = G(b) - G(a)
```

que es la regla de Barrow, que tambien puede escribirse

```math
\int_a^b f(x)\,dx = \Big[ G(x) \Big]_a^b = G(x) \Big|_a^b = G(b) - G(a)
```

<!-- Página 30 -->

## Integrales impropias

### Integrales impropias de primera especie

En este caso, el intervalo de integración es infinito y en general se resuelve
reemplazando el extremo infinito por una variable (t) y luego se aplica límite
para t tendiendo a infinito

El resultado de este límite puede ser un valor finito entonces la integral
impropia es convergente, si el límite es infinito la integral impropia es
convergente y si el límite no existe la integral imp. es oscilante.

Casos que se presentan:

#### a) El extremo superior de la integral es infinito

En este caso la integral a resolver es $`\int_a^{\infty} f(x)\,dx`$, para poder
resolverla es necesario sustituir el extremo superior por una variable t y
aplicar límite de t tendiendo a infinito, es decir:

```math
\int_a^{\infty} f(x)\,dx = \lim_{t \to \infty} \int_a^t f(x)\,dx
```

Gráfico:

![Área rayada bajo f(x) desde a hacia la derecha, con t](../../../resources/2017/integrales/impropia-primera-especie-extremo-superior.png)

#### b) El extremo inferior de la integral es infinito

En este caso la integral a resolver es $`\int_{-\infty}^{a} f(x)\,dx`$, para
poder resolverla es necesario sustituir el extremo inferior por una variable t y
aplicar límite de t tendiendo a menos infinito, es decir:

```math
\int_{-\infty}^{a} f(x)\,dx = \lim_{t \to -\infty} \int_t^a f(x)\,dx
```

![Área rayada bajo f(x) desde t hasta a](../../../resources/2017/integrales/impropia-primera-especie-extremo-inferior.png)

#### c) Ambos extremos son infinitos

En este caso la integral a resolver es $`\int_{-\infty}^{\infty} f(x)\,dx`$,
para resolverla descomponemos el intervalo de integración en la suma de otros
dos, adoptando para ella un valor intermedio "a" de ese intervalo. Aplicamos
propiedad aditiva del intervalo de integración, es decir:

```math
\int_{-\infty}^{\infty} f(x)\,dx = \int_{-\infty}^{a} f(x)\,dx + \int_a^{\infty} f(x)\,dx
```

Ahora podemos resolver esta suma aplicando la definición de los casos a y b
reemplazando los extremos por $`t_1`$ y $`t_2`$ respectivamente y aplicando
límite

```math
\int_{-\infty}^{\infty} f(x)\,dx = \lim_{t_1 \to -\infty} \int_{t_1}^{a} f(x)\,dx + \lim_{t_2 \to \infty} \int_a^{t_2} f(x)\,dx
```

![Curva en forma de campana con t1, a y t2 sobre el eje x](../../../resources/2017/integrales/impropia-primera-especie-ambos-extremos.png)

<!-- Página 31 -->

### Integrales impropias de segunda especie

En este caso la función presenta una discontinuidad infinita en un punto del
intervalo, es decir, no esta acotada en el mismo. Las posibilidades que se
presentan son que dicho punto singular se encuentra en uno de los extremos, o en
el interior del intervalo, lo que nos dará los distintos casos que en general se
resuelven de la misma forma.

Para resolver es necesario desplazarnos del punto donde se encuentra la
discontinuidad y luego pasar al límite del nuevo extremo tendiendo a dicho
punto.

El límite en general es lateral, dado que debemos tender a la discontinuidad por
un solo lado y al igual que en las de primera especie, puede ser finito o
infinito, los que nos dará una integral impropia convergente o divergente según
el resultado.

Casos:

#### a) El punto de discontinuidad infinita se encuentra ubicado en el extremo superior del intervalo de integración

la integral a resolver será $`\int_a^b f(x)\,dx \wedge`$ no existe f(b)

![Función que crece sin límite al acercarse a b, con t](../../../resources/2017/integrales/impropia-segunda-especie-extremo-superior.png)

Formas de resolver

1º) Suponer un extremo superior de la integral de variable t próximo a b dentro
del intervalo y luego hacer tender el extremo superior por izquierda

```math
\int_a^b f(x)\,dx = \lim_{t \to b^-} \int_a^t f(x)\,dx
```

2º) considerar un valor $`\varepsilon`$, positivo y variable y reemplazar el
extremo superior por la diferencia $`b - \varepsilon`$ y pasar al límite para
$`\varepsilon`$ tendiendo a cero.

```math
\int_a^b f(x)\,dx = \lim_{\varepsilon \to 0} \int_a^{b - \varepsilon} f(x)\,dx
```

<!-- Página 32 -->

#### b) El punto de discontinuidad infinita se encuentra ubicado en el extremo inferior del intervalo de integración

la integral a resolver será $`\int_a^b f(x)\,dx \wedge`$ no existe f(a)

![Función que crece sin límite al acercarse a a, con t](../../../resources/2017/integrales/impropia-segunda-especie-extremo-inferior.png)

Formas de resolver (similar a (a))

1º)

```math
\int_a^b f(x)\,dx = \lim_{t \to a^+} \int_t^b f(x)\,dx
```

2º)

```math
\int_a^b f(x)\,dx = \lim_{\varepsilon \to 0} \int_{a + \varepsilon}^{b} f(x)\,dx
```

#### c) El punto de discontinuidad infinita se encuentra ubicado en un punto interior del intervalo de integración

La integral a resolver es: $`\int_a^b f(x)\,dx \wedge`$ no existe f(c)
$`\wedge\ c \in (a, b)`$

![Función con discontinuidad infinita en c, entre a y b, con t1 y t2](../../../resources/2017/integrales/impropia-segunda-especie-punto-interior.png)

En este caso, es necesario descomponer el intervalo de integración en la suma de
otros dos. Para ello hay que adoptar un valor intermedio "c" y aplicamos
propiedad aditiva del intervalo de integración

```math
\int_a^b f(x)\,dx = \int_a^c f(x)\,dx + \int_c^b f(x)\,dx
```

Es preciso resolver dos integrales impropias similares a las vistas
anteriormente. Por lo tanto vamos a reemplazar los extremos "c" por las
variables $`t_1`$ y $`t_2`$ y luego aplicamos límites laterales de ellos.
tendiendo al extremo

```math
\int_a^b f(x)\,dx = \lim_{t_1 \to c^-} \int_a^{t_1} f(x)\,dx + \lim_{t_1 \to c^+} \int_{t_2}^{b} f(x)\,dx
```

<!-- Página 33 -->

## Volumen de un sólido de revolución

Dada una función y=f(x) continua en un intervalo [a;b]; llamaremos sólido o
cuerpo de revolución al engendrado por esta función al girar alrededor de un eje

![Sólido de revolución generado por f(x) al girar alrededor del eje x, entre a y b](../../../resources/2017/integrales/solido-de-revolucion.png)

Para calcular el volumen encerrado por dicho cuerpo, debemos particionar el
intervalo [a;b] en "n" subintervalos Consideramos los puntos

```math
a = x_0 \leqslant x_1 \leqslant x_2 \ldots x_n = b
```

Con lo cual obtendremos los siguientes subintervalos

```math
[x_0; x_1], [x_1; x_2], \ldots [x_{n-1}; x_n]
```

![Boceto del sólido dividido en cilindros, con un cilindro aparte](../../../resources/2017/integrales/solido-aproximado-por-cilindros.png)

Y determinamos los puntos internos de cada uno

```math
\varepsilon_1 \in [x_0; x_1]; \; \varepsilon_2 \in [x_1; x_2]; \; \varepsilon_n \in [x_{n-1}; x_n]
```

Con lo cual obtendremos un volumen aproximado en el subintervalo en el que se
desea hallarlo, cuya forma será la de un cilindro recto y cuya altura será la
amplitud del intervalo y su radio la función de los puntos interiores

```math
V_i = (x_i - x_{i-1})\, \pi \left[ F(\varepsilon_i) \right]^2 = \pi\, \Delta x_i \left[ F(\varepsilon_i) \right]^2
```

Teniendo en cuenta que el volumen de un cilindro recto es $`V = \pi h r^2`$, el
volumen total será igual a la sumatoria de los volumenes de los subintervalos

```math
V_{aprox} = \sum_{i=1}^{n} V_i = \sum_{i=1}^{n} \pi \cdot \Delta x_i \left[ F(\varepsilon_i) \right]^2
```

si aumentamos la cantidad de subintervalos, el volumen aprox será más cercano al
real, por lo que para obtener el real, hay que aplicar límite con los
subintervalos tendiendo a infinito

```math
V = \lim_{n \to \infty} \sum_{i=1}^{n} \pi \cdot \Delta x_i \left[ f(\varepsilon_i) \right]^2.
```

y si consideramos la definición de integral definida, resulta:

```math
V = \lim_{n \to \infty} \pi \cdot \Delta x_i \left[ f(\varepsilon_i) \right]^2 = \int_a^b \pi \left[ f(x) \right]^2 dx
```

```math
V = \pi \int_a^b \left[ F(x) \right]^2 dx
```

que es la fórmula para calcular el volumen de un sólido de revolución

## Observaciones sobre el original

Se conservan sin corregir.

- Página 24: «un número finitos» y «cuya amplitud pueden».
- Página 25: en la primera expresión del área inferior no hay signo igual
  después de $`A_{I_i}`$; en la suma de desigualdades el segundo término central
  dice $`A_{IM2}`$. El texto habla del «área de un triángulo intermedio», aunque
  las figuras son rectángulos. Se alterna $`A_{Ii}`$ con $`AM_i`$ y $`AS_i`$.
- Página 26: las sumas superiores se anotan con $`\gt`$ y las inferiores con
  $`\lt`$.
- Página 27: la cadena del mínimo usa $`\geqslant`$ y termina con
  $`\leqslant m(b - a)`$; en el último término la sumatoria no tiene límite
  superior.
- Página 28: «la área sombreada».
- Página 30: el apunte dice que la integral es convergente tanto cuando el
  límite es finito como cuando es infinito. En el límite de $`t_1`$ el signo
  menos está escrito por encima de la flecha.
- Página 31: «los que nos dará».
- Página 32: en el último límite, ambos subíndices dicen $`t_1`$, aunque la
  segunda integral empieza en $`t_2`$.
- Página 33: se alternan $`F`$ y $`f`$, y en la penúltima igualdad falta la
  sumatoria.
