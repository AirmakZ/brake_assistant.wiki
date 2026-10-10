[English](iRacing-Session) | **Español**

# Sesión de iRacing

La tarjeta **Sesión de iRacing** muestra la conexión con iRacing, el estado
del asistente y los datos en vivo.

<img src="images/es/session-card.png" width="360" alt="Tarjeta Sesión de iRacing">

## Pasos de la conexión

Las tres etiquetas de arriba muestran hasta dónde ha avanzado la sesión:

| Etiqueta | Se enciende cuando |
|---|---|
| **CONEXIÓN** | El programa está conectado a iRacing (en rojo mientras no lo está). |
| **EN VEHÍCULO** | El piloto está en el coche. |
| **CONDUCIENDO** | El coche está rodando en pista. |

La línea de debajo dice el estado actual. Los más habituales son:

| Estado | Qué significa |
|---|---|
| Buscando iRacing… ábrelo y entra en una sesión | iRacing no está abierto, o no hay una sesión en curso. |
| Esperando a que subas al coche | Conectado, en el garaje o en los menús. |
| En el coche, parado | En el coche, todavía sin moverse. |
| Avisos activos · vuelta *n* | En marcha: cada frenada tiene su aviso. |
| Vuelta *n* (salida) | Vuelta de salida al dejar boxes: sin avisos. |
| Fuera de pista: avisos en pausa | El piloto ha salido del coche o vuelto al garaje. Los avisos vuelven al volver a pista. |
| Se perdió la conexión: esperando a iRacing | iRacing se cerró o se perdió la conexión. El programa se vuelve a conectar solo. |
| La referencia es de otro circuito: carga una de este | La vuelta de referencia cargada no corresponde a la sesión. |
| Carga una vuelta de referencia de este coche y circuito | No hay vuelta de referencia para esta combinación. Ver [Vueltas de referencia](Vueltas-de-referencia). |
| Calibración · … | Hay una [calibración del tiempo de reacción](Calibración-del-tiempo-de-reacción) en marcha. |

## Circuito, coche y datos en vivo

Debajo del estado, la tarjeta muestra el circuito y el coche que dice
iRacing y, en marcha:

- la velocidad;
- las barras de freno y gas;
- la marcha puesta.

## Live y Simular

En modo **Live** (el normal), el programa lee la telemetría de iRacing en
tiempo real.

En [modo debug](Modo-debug), arriba de la tarjeta aparece un selector
**Live / Simular**. **Simular** reproduce un archivo de telemetría grabado
por iRacing (`.ibt`) como si se estuviera conduciendo: suenan los avisos y
se graban las frenadas.

<img src="images/es/session-card-debug.png" width="360" alt="Tarjeta Sesión de iRacing en modo debug">

Durante la simulación, la tarjeta muestra el archivo que se reproduce, una
barra de progreso y estos controles:

| Control | Acción |
|---|---|
| **Pausa** / **Reanudar** | Detiene la simulación en el punto actual, o sigue desde ahí. |
| **Vuelta −** | Va al principio de la vuelta anterior (en la primera vuelta, al principio de la actual). |
| **Vuelta +** | Va al principio de la vuelta siguiente. |

Ver [Modo debug y Simular](Modo-debug).

## Ver una sesión anterior

Mientras se ve una [sesión anterior](Sesiones-anteriores), el asistente
está en espera: no avisa ni graba nada, aunque el coche se mueva. La tarjeta
muestra la fecha de la sesión que se está viendo. Al pulsar el título de la
tarjeta, **Sesión de iRacing**, vuelve a Live y a grabar.
