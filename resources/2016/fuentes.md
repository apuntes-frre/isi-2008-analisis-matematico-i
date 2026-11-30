# Fuentes y revisión documental — Análisis Matemático I, 2016

## Origen e inventario

Revisión del 2026-11-30. Fuente canónica local (el mapeo de la materia en
`sources.json` es `null`):

```text
~/Library/CloudStorage/OneDrive-FacultadRegionalResistencia/Facultad/Materias Homogeneas/Análisis Matemático I/
```

La carpeta tiene seis archivos, sin subcarpetas de año ni de unidad. Estaban
solo en la nube y se materializaron para leerlos. No se modificó ni se incorporó
ningún original a Git. Las fechas de la tabla son las del archivo en OneDrive.

| Archivo | Bytes | Fecha | Contenido | Estado |
| -- | -- | -- | -- | -- |
| `EJERCICIOS COMPLEMENTARIOS n°4.pdf` | 203705 | 2017-07-06 | 2 páginas | Transcrito, 2016 |
| `Teoria Análisis Matemáticos 1 V2.0.pdf` | 29483868 | 2017-07-06 | 33 páginas | Transcrito, [2017](../2017/fuentes.md) |
| `Teoria Análisis Matemáticos 1 V2.0-1.pdf` | 29483868 | 2017-07-06 | 33 páginas | Duplicado exacto del anterior |
| `Ranking Análisis Matematico 1-1.xlsx` | 13114 | 2018-07-12 | 1 hoja | Transcrito, 2016 |
| `Manual de Analisis Matematico (Primera Parte) Celina Repetto.rar` | 57525321 | 2016-05-13 | 1 PDF, 247 páginas | Fuera de alcance |
| `Manual de Analisis Matematico (Segunda Parte) Celina Repetto.rar` | 171786088 | 2016-05-13 | 1 PDF, páginas sin verificar | Fuera de alcance |

SHA-256, en el mismo orden:

```text
ce8652a05a3044800dd4077cf9b6adba7b1c75cdde971b9e7796dbf1bfa1de81
dd5818d5d400e95c60650111990f64a6dd3959d9baff02e34db4669e6d63101a
dd5818d5d400e95c60650111990f64a6dd3959d9baff02e34db4669e6d63101a
9f39521ae7177419ec5c79fcd5f1909155fd8f69748a1868fc38ad4c723e598b
7a72180b5cc23b18994d3367173e8dc8ceb2582f41c24bc5c47bd8dd033535ee
46b50deb1b578037cce936008f1b4461241c62ad51c6f2afa8a38176e6dcb578
```

## Ejercicios complementarios

- Original: `EJERCICIOS COMPLEMENTARIOS n°4.pdf`, 2 páginas.
- Autoría y año: el contenido no indica autor. Los metadatos dicen «Luffi»,
  Microsoft Word 2010, creado el 2016-05-01.
- Transcripción:
  [límites y continuidad](../../notes/2016/practica/limites-y-continuidad-ejercicios-complementarios.md).
- Motores: PyMuPDF4LLM y `pdftotext -layout`. Los dos pierden la estructura de
  las fórmulas (exponentes, radicales y fracciones), así que se escribieron en
  LaTeX comparando con el render de `pdftoppm` y ampliaciones a 300 dpi.
- Conteo: ejercicio 1 con 14 límites (a–n); ejercicio 2 con 3 consignas y 4
  funciones (i–iv). No tiene figuras, tablas ni anexos.
- El original dispone los ítems a–g y h–n en dos columnas; aquí van en orden
  alfabético. En el ejercicio 2, el texto «en x = …» está a la derecha de cada
  función; aquí va antes de ella. Se conservan «lím» y «lim» según cada ítem, la
  falta de `=` en el ítem k y «de que tipo». En las funciones, la palabra «si»,
  a veces pegada a la expresión, se separó.

## Ranking de temas

- Original: `Ranking Análisis Matematico 1-1.xlsx`, una hoja (`Hoja1`, rango
  B4:E34).
- Autoría y año: la hoja dice «Actualizado al 02/08/2016». Los metadatos indican
  creación el 2015-09-08 y modificación el 2018-07-12. Incluyen nombres de
  persona como autor y último editor, que no se reproducen en este repo público.
- Transcripción:
  [ranking de temas](../../notes/2016/teoria/ranking-de-temas-2016-08-02.md).
- Motores: MarkItDown, inspección del XML y render de una copia con LibreOffice.
  MarkItDown perdió el tachado de «Swift»; se restituyó desde el XML y el
  render.
- Conteo: 29 filas de datos en 4 secciones (6, 12, 5 y 6 temas). Los 29
  porcentajes recalculados con sus fórmulas coinciden con los valores guardados.
- El formato de celda es `0.00%`; el separador decimal depende de la
  configuración regional y aquí se usa el punto, como en el render.
- No hay otras hojas, comentarios, dibujos ni imágenes.

## Fuera de alcance

Los dos `.rar` corresponden, por su nombre, al *Manual de Análisis Matemático*
de Celina Repetto. No se transcriben ni se copian al repo: es un libro publicado
y este repo es público.

- Primera parte: contiene un PDF de 247 páginas, SHA-256
  `fdda569967a8bf76fec5bd4a93f2cd4e8705a8f1b8ef3d8e33079ca00efdf067`. La portada
  y la página de derechos, revisadas localmente, indican Ediciones Macchi,
  «Todos los derechos reservados» y 1997. El escaneo lleva la marca de un sitio
  de descargas.
- Segunda parte: `bsdtar` lista una entrada `Untitled.pdf`, pero la extracción
  falló con `Parsing filters is unsupported`. Su contenido no se verificó; la
  identificación surge solo del nombre del archivo.
