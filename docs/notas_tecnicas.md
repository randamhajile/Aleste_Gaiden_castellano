# Aleste Gaiden (MSX2, Compile 1989): notas técnicas de la traducción al castellano

Estas notas describen cómo está hecho el juego por dentro y qué se ha cambiado para traducirlo. Todas las direcciones están en hexadecimal.

- **«disco»:** desplazamiento dentro de la imagen `.dsk` de 720 KB.
- **«RAM»:** dirección Z80 una vez cargado el módulo.

## 1. Estructura del disco

El disco no tiene sistema de archivos. El cargador de Compile lee sectores absolutos a través de la BIOS de disco (rutinas en `C103`/`C109`).

El juego carga en `4000–7FFF` dos módulos de 16 KB que contienen todo el texto traducible:

| Módulo | Disco | RAM | Contenido |
|---|---|---|---|
| 1 | `04000–07FFF` | `4000–7FFF` | Intro (ficha técnica del traje) |
| 2 | `58000–5BFFF` | `4000–7FFF` | Intro + final (diálogo con DIA51, epílogo y créditos) |

En el módulo 2, la dirección de disco se obtiene sumando `54000` a la dirección de RAM.

Cada módulo es un intérprete de guion de unos 46 comandos con la forma `comando, argumento` (algunos llevan más bytes). Los que importan aquí son:

| Cmd | Función |
|---|---|
| `03 n` | Esperar n frames |
| `04 n` | Esperar n segundos |
| `0E d` | Salto relativo mientras se está escribiendo texto |
| `12 n` | Escribir la frase n |
| `26 n` | Cargar gráficos (lista de carga n) |
| `2D pp yy xx YY dd` | Parámetros del texto: página y fila base de la tira de glifos, X e Y de escritura y retardo por letra |

## 2. Gráficos comprimidos

Los gráficos se leen del disco en trozos de 32 sectores (16 KB) que se cargan en `8000`. Desde ahí se descomprimen a VRAM con un RLE muy simple:

- **`00`:** fin del bloque.
- **`1nnnnnnn` + byte:** repite el byte n veces.
- **`0nnnnnnn` + n bytes:** copia n bytes literales.

Las listas de carga (tablas en `7AFF` en el módulo 1 y `54FA` en el módulo 2) son secuencias de estas operaciones:

- **`00 ss ss`:** carga el trozo de 16 KB que empieza en el sector `ssss`.
- **`01 pp aa aa`:** descomprime el siguiente bloque a VRAM. La dirección es (pp | aaaa>>14)<<14 | (aaaa & 3FFF).
- **`02 oo oo`:** salta al desplazamiento `oooo` dentro del trozo.
- **`FF`:** fin de la lista.

El descompresor no sabe el tamaño de cada bloque, se para en el `00`. Por eso, si se recomprime un bloque, los siguientes del mismo trozo se desplazan y hay que volver a colocarlos.

## 3. Texto

### Codificación original

- **Glifos:** el texto no está en Shift-JIS ni en JIS. Cada byte es un índice a una «tira» de glifos de 16×16 dibujada en la página 3 de la VRAM.
- **Códigos de control:** `FD` = espacio, `FE` = salto de línea, `FF` = fin de frase.
- **Tiras por escena:** cada escena trae su propia tira, con solo los caracteres que usa (en el orden en que aparecen).
- **Dibujo:** la rutina de escritura (`6EF6` en el módulo 1 y `4461` en el módulo 2) calcula SX = (c & 0F)·16 y SY = (c & F0) + base. Luego copia el glifo con HMMM, una letra cada `dd` frames.

| | Tabla de punteros | Frases | Tira en VRAM | Tira en disco |
|---|---|---|---|---|
| Intro | `7A61` (mód. 1) y `5359` (mód. 2) | 0–5 | `1D800` (pág. 3, y=176) | `34F89` |
| Final | `5359` (mód. 2) | 6–13 | `1C800` (pág. 3, y=144) | `4E020` |

### Cambio a letras de 8×16

Se ha parcheado la rutina de escritura en los dos módulos (módulo 1 en `6F21`, módulo 2 en `448C`, disco `5848C`):

| Original | Parche | Efecto |
|---|---|---|
| `07 07 07 07 E6 F0` … `79 E6 F0` | `07 07 07 E6 F8` … `79 E6 E0 0F` | SX = (c & 1F)·8, SY = (c & E0)/2 + base: 32 glifos por fila |
| `C6 10` (avance de letra y de espacio) | `C6 08` | Avance de 8 px |
| `FD 36 08 10` (NX de la copia) | `FD 36 08 08` | Copia de 8 px de ancho |

- **Líneas:** caben 27 caracteres en la ficha técnica (X=32) y 30 en el diálogo del final (X=8).
- **Fuente:** es de 8×16 y se ha completado con á é í ó ú ñ ¿ ¡ « ».
- **Tiras:** se regeneran con solo las letras que se usan. En la del final se conservan los glifos «DIA51» en su posición original.
- **Frases:** van en el espacio libre de cada módulo y se actualizan las tablas de punteros.

### Tiempos del guion

El guion no espera a que termine de escribirse una frase. Espera un tiempo fijo y, si la frase sigue escribiéndose, se mezcla con la siguiente. Como el castellano tiene más letras, se han recalculado los argumentos de los `03`/`04` posteriores a cada frase así:

> espera nueva = letras × retardo + el tiempo de lectura que dejaba el original

Solo cambia el valor del argumento, así que ninguna dirección del guion se mueve. El retardo por letra sigue en 8 frames, como en el original.

## 4. Epílogo

«エピローグ» es un gráfico de 80×16 en la página 1 (y=192), dentro del trozo de disco `48000`. Se ha redibujado como «Epílogo» y se han recomprimido los tres bloques del trozo. Va muy justo: ocupa `3FB9` de `4000` bytes.

## 5. Créditos

El rodillo de créditos (`4A53` en el módulo 2) avanza de 8 en 8 líneas. Va leyendo una lista de pares (dx, sprite), donde `FE` es una fila vacía y `FF` el final. Cada «sprite» es un rectángulo de la página 3 descrito por 4 bytes (SX, SY, NX, NY).

Antes de pintar cada fila, el rodillo borra con HMMV una franja de 240 px de ancho. Por eso ningún elemento puede pasar de 224 px; si se pasa, quedan restos al dar la vuelta el búfer.

Cambios:

- **Cargos:** traducidos al castellano. Se usa la negrita 8×8 de los rótulos originales, a la que se han añadido las letras F, J, V, Y, la coma y las vocales acentuadas y la Ñ (con el cuerpo de 5 filas).
- **Nombres:** romanizados en orden nombre-apellido con la fuente 8×16.
- **Créditos de la traducción:** añadidos antes del logo.
- **Tabla de sprites:** ampliada de 52 a 60 entradas y reubicada en `5375`. El puntero se ha cambiado en `4AEF`.
- **Lista del rodillo:** reescrita en `557A`, con el puntero en `4A5A`.
- **Más espacio:** la página de créditos comprimida ya no cabía en su trozo (`54000`):
  - Se divide en tres bloques: y 0–143 y el logo (y 144–191), que siguen en `54000`, e y 192–255, que va detrás de la tira del final en el trozo `4C000`.
  - La lista de carga 3 se ha reescrito en `6389` (su puntero está en `5500`) para que lea los dos trozos.
  - El logo pasa de y=192 a y=144; se han ajustado sus sprites 43–48.

## 6. Logo «ALESTE 外伝» → «ALESTE GAIDEN»

El logo existe en dos sitios:

| Dónde | Disco | Color de la sombra |
|---|---|---|
| Pantalla de título | trozo `34000`, desplazamiento `28DF` | 8 |
| Final de los créditos | trozo `54000` | 6 |

En los dos, «外伝» se sustituye por «GAIDEN»:

- Las letras se toman de la negrita de los rótulos, a doble altura (14 px).
- Se les añade sombra roja (+1,+1) y borde gris, como en el original.
- Al final se inclinan 5 px.

El desplazamiento `28DF` está fijado en la lista de carga 1, así que el logo del título no puede moverse de sitio dentro de su trozo.

## 7. Espacio libre que queda

- **Texto en el módulo 1:** unos 50 bytes.
- **Texto en el módulo 2:** unos 100 bytes.
- **Trozo `48000` (epílogo):** 0x47 bytes.

## 8. Créditos de la traducción

- Traducción e ingeniería inversa: Claude (IA)
- Dirección, revisión y edición de la traducción: randamhajile
