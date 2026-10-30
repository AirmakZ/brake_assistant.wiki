[English](Voice-Alerts) | **Español**

# Avisos por voz

Antes de cada zona de frenada, el asistente avisa por voz. El aviso termina
con el aviso de frenada, calculado para empezar a frenar en el mismo punto
que la vuelta de referencia.

## La secuencia del aviso

Un aviso completo tiene dos partes:

1. **Información de frenada**, dicha con antelación:
   «Freno 70 · trail largo · Baja 3».
2. **Cuenta atrás y aviso de frenada**, ajustados al punto de frenada:
   «tres · dos · uno · ya».

Los pasos de la cuenta atrás van separados medio segundo. **Ya** es el
momento de empezar a frenar.

| Parte | Qué dice | Botón en [Zonas de frenada](Zonas-de-frenada) |
|---|---|---|
| Intensidad de frenada | «Freno 10» a «Freno 100»: la presión máxima de la referencia, en pasos de 10 % | **Br** |
| Trail | «trail largo», «trail corto» o «sin trail» | **Tr** |
| Marchas | «Baja 1» a «Baja 6», o «No bajes» | **Ge** |
| Cuenta atrás | «tres, dos, uno» | **Cnt** |
| Aviso de frenada | «ya» | Suena siempre |
| Aviso de gas | «gas», donde la referencia vuelve a acelerar (opcional, ver [más abajo](#aviso-de-gas)) | **Th** |

El trail es «largo» cuando al menos la mitad de la frenada va después del
pico de presión, y «corto» cuando va al menos una quinta parte.

## Voz o pitidos

En **Ajustes > Avisos > Avisos de frenada** se elige, por separado, si la
cuenta atrás, el aviso de frenada y el aviso de gas se dicen con voz o
suenan como pitidos:

- **Cuenta atrás**: **Voz** («tres, dos, uno») o **Pitido**.
- **Aviso de frenada**: **Voz** («ya») o **Pitido**.
- **Aviso de gas**: **Voz** («gas») o **Pitido**.

Con **Ajustes > Audio y voz > Voz** desactivado, la cuenta atrás y los avisos de
frenada y de gas suenan siempre como pitidos y no hay información de frenada. El
nivel de los pitidos frente a la voz se ajusta en **Ajustes > Audio y voz >
Nivel de los pitidos frente a la voz**.

## Cómo se calcula el momento

El aviso de frenada no suena a una distancia fija de la curva. Mientras
corre la cuenta atrás, el programa sigue la posición y la velocidad del
coche, y hace sonar cada paso para que el **ya** llegue justo cuando hay que
empezar a frenar. Tiene en cuenta:

- **la velocidad del coche**, comparada con la de la referencia;
- **el tiempo de reacción**: lo que se tarda desde que se oye el aviso hasta
  que se pisa el freno. Se mide con la
  [calibración del tiempo de reacción](Calibración-del-tiempo-de-reacción);
- **el retraso del dispositivo de audio**, cuando **Compensar el retraso del
  audio** está activado (Ajustes > Audio y voz).

Si las frenadas llegan siempre tarde comparadas con la referencia, hay que
subir el tiempo de reacción; si llegan pronto, bajarlo. Calibrar es la forma
más fiable de ajustarlo.

## Aviso de gas

El aviso de gas («gas», o un pitido) suena después de la frenada, donde la
referencia vuelve a acelerar, adelantado el tiempo de reacción igual que el
aviso de frenada. Suena una vez por pasada y solo si la zona dio su aviso,
y se calla si la frenada siguiente está a menos de 2 segundos, para no
pisar su cuenta atrás.

Viene apagado: se enciende con **THROTTLE** en **Ajustes > Avisos > Qué dice
cada aviso**. Cada zona tiene su botón **Th** en
[Zonas de frenada](Zonas-de-frenada).

## Frenadas suaves

Donde la referencia solo toca un poco el freno (menos del 20 %) pero pierde
al menos 3 km/h, la zona es una **frenada suave**: con fondo gris en
[Zonas de frenada](Zonas-de-frenada) y en el mapa. El aviso dice «freno
suave» en vez de la intensidad de frenada, sin trail ni marchas, y después
la cuenta atrás y «ya» como en cualquier otra zona. Se graba y se analiza
como cualquier otra frenada.

Se activan o desactivan con **Avisos de frenadas suaves** en **Ajustes >
Avisos**.

## Levantar gas

Donde la referencia levanta el pie del gas sin frenar, la zona es una
**levantada**: en azul en [Zonas de frenada](Zonas-de-frenada) y en el mapa,
con el gas mínimo de la referencia en la columna **PICO** («3% Th») y **Lft**
en vez de **Br** en sus botones. El aviso
dice «Levanta un poco» o «Levanta todo» en vez de la intensidad de frenada,
sin trail ni marchas, y después la cuenta atrás y «levanta» en el punto donde
la referencia levanta. Es «Levanta todo» cuando la referencia baja el gas
hasta el 10 % o menos.

Una levantada que acaba en una frenada a menos de 60 m es parte de esa
frenada, y una de «un poco» solo cuenta si la referencia pierde velocidad.
Las levantadas todavía no se analizan.

En **Ajustes > Avisos > Levantar gas**: **Avisos de levantar gas** las
activa o desactiva, **Cuenta atrás al levantar** desactivado dice «Levanta un
poco» o «Levanta todo» justo en el punto, sin cuenta atrás, y **Levanta todo
por debajo de** elige el gas que cuenta como levantar todo (0 a 30 %).

## Curvas muy juntas

Cuando dos zonas de frenada están muy juntas, puede que no dé tiempo al
aviso completo. Entonces el programa lo acorta solo: primero quita el trail,
después las marchas y por último toda la información de frenada, y deja
solo la cuenta atrás y el aviso. Los botones **Br**, **Tr**, **Ge** y
**Cnt** de [Zonas de frenada](Zonas-de-frenada#botones-que-no-se-pueden-activar)
muestran lo que cabe en cada zona.

Cuando un aviso no tiene información de frenada, por defecto la cuenta
atrás sigue sonando. Con **Ajustes > Avisos > Cuenta atrás en
enlazadas** desactivado, en ese caso solo suena el aviso de frenada. Este
ajuste no se aplica cuando la información de frenada se ha quitado de una
zona con sus botones: entonces la cuenta atrás suena siempre (si **Cnt**
está activado).

## Nunca habla durante una frenada

Si toca un aviso mientras aún se frena para la curva anterior, su
información de frenada espera a que se suelte el freno, más el tiempo de
**Ajustes > Avisos > Espera tras soltar el freno** (0,3 s por defecto). La
cuenta atrás y el aviso de frenada nunca se retrasan.

## Velocidad anormal

Si se llega a una zona a una velocidad muy distinta de la de la referencia
(tras un trompo o una salida de pista, por ejemplo), el aviso se omite y
suena «velocidad anormal». La velocidad se vuelve a comprobar justo antes de
la cuenta atrás; si en ese momento es anormal, la cuenta atrás se cancela.

La diferencia admitida se ajusta en **Ajustes > Avisos > Diferencia de
velocidad máxima** (35 % por defecto). La comprobación se puede desactivar
con **Omitir instrucciones de frenada con velocidad anormal**. En el
análisis, esas frenadas salen como «omitida por velocidad».

## Vuelta de salida

La vuelta de salida nunca tiene avisos. En ella suenan:

- «Recuerda, tenemos que calentar gomas.», en una recta pasado el primer
  cuarto de la vuelta;
- «¿Preparado? Empezamos.», en la última recta antes de la línea de meta.

La primera curva después de la línea de meta tiene su aviso a su hora,
aunque el aviso empiece antes de la línea.

En los circuitos donde el pit lane termina justo antes de la línea de meta
(por ejemplo, Summit Point), cruzarla unos segundos después de salir de
boxes no termina la vuelta de salida: la vuelta de salida es la siguiente
vuelta completa.

Una parada en la que se entra a boxes desde la pista y se sale con los
mismos neumáticos (pasando sin parar, una reparación o solo gasolina) no es
vuelta de salida: los neumáticos siguen calientes y los avisos siguen al salir
del pit lane. Solo se calla la curva justo después de la salida si su aviso
empezaría dentro del pit lane.

Para tener más vueltas sin avisos al salir de boxes: **Ajustes > Avisos >
Vueltas sin avisos tras boxes**. En la última de esas vueltas suena «Última
vuelta de calentamiento.» al cruzar la línea.

## Anuncios del ingeniero de pista

Además de los avisos de frenada, el ingeniero de pista anuncia:

| Anuncio | Cuándo |
|---|---|
| «prueba de radio» | Cuando el programa se conecta a iRacing. También al pulsar **Probar** junto a la salida de audio. |
| «El pit está abierto. Puedes salir.» | Con el piloto en el coche, parado en su box, sin servicio de pit en marcha y con la salida del pit abierta, tras la espera de **Espera antes de «clear to go»** (2 s por defecto). Si el coche sale antes, no suena. |
| «velocidad anormal» | Cuando se omite un aviso por velocidad anormal. |
| «fin de la tanda» | Cuando se pierde la conexión con iRacing (por ejemplo, al cerrar iRacing). |
| Mensajes de la vuelta de salida | Ver [Vuelta de salida](#vuelta-de-salida). |
| Mensajes de la calibración | Durante una [calibración del tiempo de reacción](Calibración-del-tiempo-de-reacción). |

Estos anuncios se desactivan con **Ajustes > Audio y voz > Anuncios del
ingeniero de pista**. Los avisos de frenada no cambian.

## Efecto de radio

Por defecto la voz suena como si llegara por la radio del equipo. Se ajusta
en **Ajustes > Audio y voz > Efecto de radio**: **Intensidad** decide cuánto se
distorsiona la voz y **Estática de fondo** el nivel del ruido de la radio.

Mejor dejarlo puesto: sin él, el ingeniero de pista suena como si fuera
sentado en el asiento del copiloto, y eso le quita toda la gracia.
