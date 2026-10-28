[English](How-Alerts-Work) | **Español**

# Cómo funcionan los avisos

Antes de cada frenada, el asistente dice por voz cómo frena la
[vuelta de referencia](Vueltas-de-referencia) en esa curva y después avisa
de cuándo frenar. Esta página explica qué se oye y cómo usarlo al conducir.

Los dibujos muestran una recta y una curva a la derecha. El rectángulo verde
es el coche. No están a escala, pero los tiempos sí: cada tramo de pista
tarda en recorrerse lo mismo que dura la parte del aviso que suena en él.

## Las tres partes de un aviso

Todos los avisos tienen tres partes, siempre en este orden:

1. **Mensaje**: cómo frena la referencia en esta curva, unos segundos antes.
2. **Cuenta atrás**: «tres, dos, uno».
3. **Aviso de frenada**: «ya», el momento de empezar a frenar.

Después de la frenada, un [aviso de gas](#aviso-de-gas) opcional marca
dónde volver a acelerar.

<img src="images/es/alert-sequence.png" width="1138" alt="El mensaje, la cuenta atrás y el punto de frenada en la pista">

## Mensaje

<img src="images/es/alert-message.png" width="1138" alt="El mensaje suena en el tramo naranja de la pista: «Freno 70, trail largo, baja 2»">

Unos segundos antes del punto de frenada, un mensaje corto dice tres cosas
de la referencia en esta curva, por ejemplo «Freno 70, trail largo, baja 2»:

| Parte | Ejemplo | Qué dice |
|---|---|---|
| [Intensidad de frenada](#intensidad-de-frenada) | «Freno 70» | Cuánto pisar el freno |
| [Trail](#trail) | «trail largo» | Cómo soltar el freno al entrar en la curva |
| [Marchas](#marchas) | «Baja 2» | Cuántas marchas reducir |

El mensaje acaba 1,5 segundos antes de que empiece la cuenta atrás, para
que dé tiempo a asimilarlo.

### Intensidad de frenada

<img src="images/es/alert-intensity.png" width="1138" alt="Frenada de la referencia: el pedal sube hasta el 70 %">

Cuánto pisa el freno la referencia, de «Freno 10» a «Freno 100» en pasos de
10 %. «Freno 70» quiere decir pisar el pedal al 70 %.

Es la presión más alta a la que llega la referencia después de la primera
subida del pedal.

### Trail

<img src="images/es/alert-trail.png" width="1138" alt="Frenada de la referencia: el pedal se suelta poco a poco hasta el vértice">

Cómo suelta el freno la referencia al entrar en la curva, desde el pico de
presión hasta el vértice:

| Se oye | La referencia suelta el freno |
|---|---|
| «trail largo» | Despacio: al menos la mitad de la frenada va después del pico |
| «trail corto» | Deprisa: al menos una quinta parte de la frenada va después del pico |
| «sin trail» | De golpe |

### Marchas

<img src="images/es/alert-gears.png" width="1138" alt="Marchas de la referencia: de 5.ª a 3.ª es «baja 2»">

Cuántas marchas reduce la referencia, **no la marcha que hay que poner**.
Si la referencia pasa de 5.ª a 3.ª, suena «Baja 2». Va de «Baja 1» a
«Baja 6», o «No bajes» cuando no hace falta cambiar.

La cuenta supone que se llega a la curva en la misma marcha que la
referencia.

## Cuenta atrás

<img src="images/es/alert-countdown.png" width="1138" alt="La cuenta atrás suena en el tramo azul de la pista, un paso en cada línea">

Después del mensaje viene la cuenta atrás hasta el punto de frenada: «tres,
dos, uno», con medio segundo entre cada uno. Puede sonar hablada o con
pitidos (ver [Voz o pitidos](Avisos-por-voz#voz-o-pitidos)).

## Aviso de frenada

<img src="images/es/alert-brake.png" width="1138" alt="El coche llega al punto de frenada y suena «¡ya!»">

«Ya» quiere decir frenar ahora. La línea blanca es el punto donde la
referencia empieza a frenar, y la zona roja es su frenada, que sigue dentro
de la curva.

El aviso suena un poco antes del punto de frenada, lo que se tarda en
reaccionar, para que el pedal se pise donde lo pisó la referencia. Para que
llegue en el momento justo hay que
[calibrar el tiempo de reacción](Calibración-del-tiempo-de-reacción).
Mientras corre la cuenta atrás, el programa también sigue la velocidad del
coche: ver [Cómo se calcula el momento](Avisos-por-voz#cómo-se-calcula-el-momento).

## Aviso de gas

<img src="images/es/alert-throttle.png" width="1138" alt="El coche llega a la línea verde, donde la referencia vuelve a acelerar, y suena «¡gas!»">

Opcional y apagado de inicio. Después de la frenada, «gas» (o un pitido)
marca dónde vuelve a acelerar la referencia, casi siempre cerca del
vértice: la línea verde. Como el aviso de frenada, suena un poco antes, lo
que se tarda en reaccionar. También marca hasta dónde puede llegar el trail
como mucho: si suena y aún se está frenando, el trail es demasiado largo.

Para usarlo hay que encender **THROTTLE** en **Ajustes > Avisos > Qué dice
cada aviso** y elegir **Voz** o **Pitido** en **Aviso de gas**.

La línea a trazos es la trazada: por la izquierda en la recta, tocando el
vértice y abriendo a la salida.

## Frenadas suaves y levantadas

Donde la referencia solo toca un poco el freno, el aviso dice «freno suave»
en vez de la información de frenada (ver
[Frenadas suaves](Avisos-por-voz#frenadas-suaves)).

Donde la referencia levanta el pie del gas sin frenar, el aviso dice
«Levanta un poco» o «Levanta todo» en vez de la información de frenada, y la
cuenta atrás acaba en «levanta». Ver [Levantar gas](Avisos-por-voz#levantar-gas).

## Elegir qué suena en cada curva

La secuencia se repite en cada curva de la vuelta. En
[Zonas de frenada](Zonas-de-frenada) se elige, para cada curva, qué partes
suenan:

| Botón | Parte |
|---|---|
| **Br** | Intensidad de frenada |
| **Tr** | Trail |
| **Ge** | Marchas |
| **Cnt** | Cuenta atrás |
| **Th** | Aviso de gas |

El aviso de frenada suena siempre. Cuando una recta es demasiado corta para
el mensaje entero, el programa lo acorta solo (ver
[Avisos por voz](Avisos-por-voz)).
