# Parche de traducción al castellano de *Aleste Gaiden* (MSX2)
Traducción no oficial completa al castellano del juego *Aleste Gaiden* (Compile, 1989) de MSX2. Este título se incluyó en la edición especial de otoño de *Disc Station*, una publicación mensual en formato de disco editada por Compile. Se trata de una historia derivada de la serie principal (*Aleste* y *Aleste II*), ambientada en una continuidad alternativa. El jugador controla a Raymond Waizen —protagonista del primer juego, quien aquí viste un traje de ninja cibernético— y debe derrocar al superordenador Idia 51 enfrentándose a oleadas de enemigos y jefes, todo ello mientras evita chocar contra sus proyectiles y otros obstáculos.

El repositorio **no incluye el juego**: solo el parche IPS que convierte el juego al idioma castellano, con instrucciones para aplicarlo.

## Portada original
| |
|---|
| ![Portada original](images/cover1.jpg) | 
| Portada original de *Disc Station Special 4* | 

## Capturas
| | 
|---|
![Pantalla de título](images/captura1.png) |
Pantalla de título| 

| | |
|---|---|
| ![Intro](images/captura2.png) | ![Juego](images/captura3.png) |
| Intro | Juego |

## Qué necesitas

El juego correspondiente en formato DSK, exactamente este:

| | Valor |
| --- | --- |
| Nombre habitual | `Aleste Gaiden (1989)(Compile)(ja).dsk` |
| Tamaño | 737 280 bytes |
| CRC32 | `32307564` |
| MD5 | `ca312782335d99849ca3529ffd5832fe` |
| SHA-1 | `d8150e889b32275e7dd2b0e42d2a2769c6e57053` |

El parche es [`releases/Aleste_Gaiden_ES_1.0.ips`](releases/Aleste_Gaiden_ES_1.0.ips), también disponible en la página de la release v1.0.


## Cómo aplicar el parche

**Con Floating IPS o Lunar IPS** (Windows): «Apply Patch», elige el `.ips` y después el DSK en japonés. Trabaja sobre una copia, porque Lunar IPS modifica el fichero elegido.


El resultado debe ser este:

| | Valor |
| --- | --- |
| Tamaño | 737 280 bytes |
| CRC32 | `82cde3f1` |
| MD5 | `52250307dc80f45ef535d27927669128` |
| SHA-1 | `3be7958a4e8cd15e5b9b4b8a7441a857aa56a55e` |

## Qué hay en el repositorio

- `releases/Aleste_Gaiden_ES_1.0.ips`: el parche.
- `docs/`: notas técnicas y otros datos.

**No se incluyen ni el disquete original ni el traducido.**

## Pruebas

Partida completa terminada por randamhajile en el ordenador MSX2 japonés Sony HB-F500 con fmpac (emulador openMSX).

## Créditos

* **Juego original:** アレスタ外伝, Compile, 1989.
* **Traducción e ingeniería inversa:** Claude (IA).
* **Dirección de la traducción, revisión y edición:** randamhajile.
* **Licencia:** Este es un proyecto de traducción realizado por fans sin ánimo de lucro. No se distribuye ningún archivo original del juego; para aplicar el parche es necesario disponer de una copia legítima del mismo.
