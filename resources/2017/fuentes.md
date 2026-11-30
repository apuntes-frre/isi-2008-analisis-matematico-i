# Fuentes y revisión documental — Análisis Matemático I, 2017

El inventario completo de la carpeta de origen está en
[las fuentes de 2016](../2016/fuentes.md#origen-e-inventario).

## Transcripción del apunte manuscrito

- Original: `Teoria Análisis Matemáticos 1 V2.0.pdf`, 33 páginas, 29483868
  bytes. `… V2.0-1.pdf` es un duplicado exacto.
- SHA-256:

```text
dd5818d5d400e95c60650111990f64a6dd3959d9baff02e34db4669e6d63101a
```

- Autoría y año: no constan en las páginas ni en los metadatos. La carpeta
  `2017` corresponde a la fecha del archivo en OneDrive (2017-07-06); no es una
  fecha impresa en el documento.
- Pertenencia: el cuaderno no imprime el nombre de la materia. Sus temas
  (sucesiones, límites, derivadas e integrales de una variable) y el nombre del
  archivo corresponden a Análisis Matemático I.
- Formato: una imagen JPEG por página (300 a 320 ppi), sin capa de texto.

| Páginas | Transcripción | Figuras |
| -- | -- | -- |
| 1–9 | [Sucesiones y límites](../../notes/2017/teoria/sucesiones-y-limites-apunte.md) | 12 |
| 10–17 | [Derivadas y diferencial](../../notes/2017/teoria/derivadas-y-diferencial-apunte.md) | 6 |
| 18–23 | [Extremos y teoremas del valor medio](../../notes/2017/teoria/extremos-y-teoremas-del-valor-medio-apunte.md) | 7 |
| 24–33 | [Integrales](../../notes/2017/teoria/integrales-definidas-e-impropias-apunte.md) | 13 |

### Método y límites de la revisión

- Se probó OCRmyPDF (`-l spa`) con PyMuPDF4LLM en las páginas 1 a 3. El
  resultado no sirve: deforma las palabras («Sucesiones Numerraas») y destruye
  las fórmulas. No se usó.
- El texto y las fórmulas se escribieron leyendo los renders de `pdftoppm`: cada
  página en tres franjas superpuestas a 200 dpi, con ampliaciones a 300 dpi en
  lugares dudosos. `pdftotext -layout` no aporta texto.
- La lectura la hizo un modelo con visión. Las 33 páginas se volvieron a
  comparar con las notas ya escritas; esa pasada corrigió una letra en la página
  2\. **No tiene una segunda revisión humana**: ante una duda, prevalece el
  escaneo.
- En esta letra, $`f`$ y $`F`$ se parecen mucho. Se siguió la forma que se ve en
  cada caso; puede haber errores entre ambas.
- Se conserva la ortografía del original («tambien», «facilmente»). En letra
  manuscrita, la lectura de tildes y signos de puntuación puede tener errores.
- Los títulos en mayúsculas pasan a mayúscula inicial. Algunos encabezados se
  agregaron para navegar el apunte.
- En la página 27, la letra transcrita como $`\mu`$ está escrita con trazos que
  varían de una línea a otra.

### Figuras

Las 38 figuras son recortes en escala de grises del render a 300 dpi, reducidos
a 200 dpi. La escritura tenue que se ve detrás es del reverso de la hoja. En
varios recortes se cubrió con blanco texto vecino, ajeno al dibujo o ya
transcrito en la nota (por ejemplo, los rótulos `dy < Δy`). Se dejan dentro de
las figuras sus rótulos.

### Pendientes

- Página 3: **[ilegible]** el signo entre las dos sumas de la penúltima línea de
  la demostración, que está sobrescrito.
- Página 24: **[ilegible]** la marca manuscrita junto a la llave del margen.
- Lecturas con reserva, descritas en las observaciones de cada nota: el punto
  tapado delante de $`\infty`$ en la página 1, la barra cortada por el borde en
  la página 4, la marca corregida de la página 18 y el signo menos escrito sobre
  la flecha en la página 30.
- Las erratas matemáticas se conservan y se enumeran al final de cada nota, en
  «Observaciones sobre el original». Esa lista no es una revisión matemática
  completa.
