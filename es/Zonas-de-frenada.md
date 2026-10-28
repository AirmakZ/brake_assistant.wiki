[English](Braking-Zones) | **Español**

# Zonas de frenada

La tarjeta **Zonas de frenada** enumera todas las zonas de frenada
encontradas en la vuelta de referencia, con sus datos y lo que dice su
aviso. Aquí se elige qué curvas tienen aviso y qué información da cada uno.

<img src="images/es/braking-zones.png" width="952" alt="Tarjeta Zonas de frenada">

## Columnas

| Columna | Descripción |
|---|---|
| Interruptor | Activa o desactiva el aviso de esta zona. |
| **#** | Número de la zona, el mismo que en el [mapa del circuito](Mapa-del-circuito). |
| **Zona** | Nombre de la curva. El lápiz sirve para cambiarlo. |
| **Pico** | Presión máxima de freno de la referencia. En una [levantada](#levantadas), su gas mínimo («3% Th»). |
| **Trail** | Parte de la frenada que va después del pico de presión, mientras se suelta el freno (trail braking). |
| **Marchas** | Marcha antes y después de la zona (por ejemplo, 6 → 2). |
| **Entrada** | Velocidad de la referencia cuando empieza a frenar. |
| **Mín.** | Velocidad mínima de la referencia en la curva. |
| **Frenada** | Metros que frena la referencia, desde que pisa el freno hasta que lo suelta. |
| **Decel.** | Deceleración de la referencia al empezar a frenar. |
| **Br**, **Tr**, **Ge**, **Cnt**, **Th** | Las partes del aviso (ver más abajo). Los botones más pequeños del título de la columna cambian una columna entera. |

Al pasar el ratón por encima de un valor se ve qué significa.

## Activar y desactivar zonas

- El interruptor al principio de cada fila activa o desactiva una zona.
- El interruptor **Todas**, arriba a la derecha de la tarjeta, las activa o
  desactiva todas a la vez.
- Los botones pequeños **Br**, **Tr**, **Ge**, **Cnt** y **Th** del título de la
  columna activan o desactivan una parte del aviso en todas las zonas a la
  vez (ver [Una columna entera a la vez](#una-columna-entera-a-la-vez)).

Una zona desactivada no tiene aviso, pero sus frenadas se siguen grabando y
analizando. Es útil para las curvas que ya se dominan.

## Qué dice cada aviso

Cada zona tiene cinco botones. Cada uno pone o quita esa parte del aviso en
esa zona:

| Botón | Parte del aviso | Ejemplo |
|---|---|---|
| **Br** | Intensidad de frenada: la presión de la referencia, en pasos de 10 %. En una levantada pone **Lft**, en azul: «Levanta un poco» o «Levanta todo» (ver [Levantar gas](Avisos-por-voz#levantar-gas)) | «Freno 70» |
| **Tr** | Trail: largo, corto o sin trail | «trail largo» |
| **Ge** | Marchas que reducir | «Baja 3» |
| **Cnt** | Cuenta atrás antes del aviso de frenada | «tres, dos, uno» |
| **Th** | Aviso de gas: donde la referencia vuelve a acelerar, un poco antes por el tiempo de reacción | «gas», o un pitido |

Sin **Br**, **Tr** ni **Ge**, la zona se queda sin información de frenada
pero conserva la cuenta atrás, si **Cnt** está activado.

**Th** viene apagado: se enciende con **THROTTLE** en **Ajustes > Avisos >
Qué dice cada aviso**, y en **Aviso de gas** se elige voz o pitido. No se
puede activar en una zona donde la referencia no vuelve a acelerar antes de
la frenada siguiente.

### Una columna entera a la vez

Los botones **Br**, **Tr**, **Ge**, **Cnt** y **Th** más pequeños del título
de la columna ponen o quitan esa parte en todas las zonas activadas:

- en verde: todas las zonas tienen esa parte;
- apagado: ninguna la tiene;
- con el borde verde a trazos: solo algunas la tienen.

Al pulsar uno, si todas esas zonas tenían la parte se quita de todas, y si
no, se pone en todas. Las zonas desactivadas y los botones que no se pueden
activar (ver más abajo) se quedan como están. Igual que el botón de cada
zona, cambia lo elegido para este coche y circuito.

El aviso de frenada en sí («ya», o un pitido) suena siempre. La secuencia
completa está en [Avisos por voz](Avisos-por-voz).

### Botones que no se pueden activar

Cuando dos curvas están muy juntas, puede que no dé tiempo a decirlo todo
antes del punto de frenada. Entonces el programa quita las partes que no
caben, de la menos a la más importante:

| Lo que cabe | Lo que se dice |
|---|---|
| Aviso completo | Freno, trail y marchas |
| Aviso medio | Freno y marchas, sin trail |
| Aviso corto | Solo el freno |
| Sin información de frenada | Solo la cuenta atrás |

Un botón que no cabe en una zona sale desactivado. Al pasar el ratón por
encima se ve por qué. Si una parte cabe solo porque la zona anterior está
desactivada, la explicación lo dice: entonces puede sonar mientras aún se
frena en esa zona anterior.

Una zona en la que no cabe nada (ni voz ni cuenta atrás) nunca suena, así
que la siguiente mide su hueco desde la zona de antes, como si esa estuviera
desactivada. Una zona muy pegada a la anterior no deja sin aviso a la
siguiente.

### Partes desactivadas en todas las zonas

Los botones **BRAKE**, **TRAIL**, **GEAR**, **COUNTDOWN** y **THROTTLE** de
**Ajustes > Avisos > Qué dice cada aviso** desactivan una parte en todas las
zonas a la vez. Lo elegido en cada zona se guarda y vuelve al activar otra
vez esa parte.

### Frenadas suaves

Una zona donde la referencia solo toca un poco el freno, pero pierde
velocidad, es una **frenada suave** (ver
[Frenadas suaves](Avisos-por-voz#frenadas-suaves)): su botón **Br** tiene
fondo gris y su **Pico** sale en verde; al quitar **Br** deja de sonar
«freno suave». **Tr** y **Ge** salen desactivados, porque una frenada suave
no tiene trail ni marchas.

### Levantadas

Una zona donde la referencia levanta el pie del gas sin frenar es una
**levantada** (ver [Levantar gas](Avisos-por-voz#levantar-gas)), en azul:
**Pico** muestra el gas mínimo de la referencia («3% Th») y el botón de
freno pone **Lft**; al quitarlo deja de sonar «Levanta un poco» o «Levanta
todo». **Tr** y **Ge** salen desactivados, porque una levantada no tiene
trail ni marchas, y también **Cnt** si **Cuenta atrás al levantar** está
desactivado en **Ajustes > Avisos**.

## Cambiar el nombre de una zona

Pulsar el lápiz junto al nombre, escribir el nuevo y pulsar Enter (o pulsar
en cualquier sitio fuera de la caja). Los nombres se guardan por circuito y
valen para cualquier coche.

Para usar los nombres de la guía de curvas incluida, ver
[Nombres de las curvas](Vueltas-de-referencia#nombres-de-las-curvas).

## Cómo se guarda lo elegido

Lo elegido en cada zona (activada o no, y Br, Tr, Ge, Cnt y Th) se guarda para
el coche y el circuito. Vuelve con cualquier vuelta de referencia del mismo
coche y circuito: cada zona se reconoce por su posición en la pista.

## Filas en gris: a fondo con este coche

Las filas en gris son curvas que otras vueltas de referencia de este
circuito frenan y la cargada no. Están marcadas como **A fondo con este
coche**: sin aviso, ni grabación, ni análisis, y sin interruptor ni botones.
Aun así se pueden seleccionar y cambiarles el nombre.
