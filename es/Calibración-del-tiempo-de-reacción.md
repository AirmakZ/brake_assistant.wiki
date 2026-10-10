[English](Reaction-Time-Calibration) | **Español**

# Calibración del tiempo de reacción

El aviso de frenada tiene que sonar un poco antes del punto de frenada: hace
falta un tiempo para reaccionar después de oírlo, y el propio sonido tarda
en llegar a los oídos a través del dispositivo de audio. El ajuste **Tiempo
de reacción** cubre las dos cosas.

La calibración lo mide con el dispositivo de audio y el aviso de frenada
que se usan de verdad: unas vueltas frenando con el aviso.

Mejor auriculares o altavoces con cable. Los Bluetooth y otros inalámbricos
añaden un retraso largo que además cambia de un momento a otro, así que
ninguna calibración puede hacer que el aviso de frenada llegue a tiempo. Es
muy recomendable: se hace una vez, y solo se repite al cambiar de
auriculares, de altavoces o de aviso de frenada.

## Empezar una calibración

1. Cargar una vuelta de referencia del coche y el circuito que se va a
   conducir.
2. Abrir **Ajustes > Básico > Avisos de frenada > Tiempo de reacción** y
   pulsar **Calibrar**.

<img src="images/es/calibration.png" width="500" alt="Ventana de la calibración">

La ventana muestra el circuito de la vuelta de referencia, la salida de
audio, el aviso de frenada y el número de vueltas. Para empezar, pulsar
**Empezar la calibración**.

Si iRacing todavía no está conectado, la calibración empieza al subir al
coche.

## Durante la calibración

1. Subir al coche. Suena «sesión de calibración».
2. Salir a pista. La vuelta en curso (la de salida) es de calentamiento y no
   cuenta. Tras su última frenada con aviso, suena «atentos, empezamos a
   calibrar».
3. Dar el número de vueltas indicado **frenando justo con el aviso de
   frenada** en cada zona, sin intentar clavar el punto de frenada de la
   referencia.
4. Tras la última frenada de la última vuelta, suena «calibración
   terminada, a boxes». Volver a boxes; el resultado aparece al salir del
   coche.

La tarjeta [Sesión de iRacing](Sesión-de-iRacing) muestra el progreso: el
número de vuelta y las frenadas medidas.

Salir del coche o hacer un reset cancela la calibración. Para cancelarla a
mano, **Cancelar** junto al tiempo de reacción en Ajustes.

## Resultado

<img src="images/es/calibration-result.png" width="500" alt="Resultado de la calibración">

- **Tu tiempo de reacción**: la mediana de las frenadas válidas.
- **Ahora**: el valor configurado ahora.
- **Por vuelta y zona**: cada frenada medida. Los valores tachados se dejaron
  fuera por anómalos (por ejemplo, una frenada con un despiste).

**Aplicar** usa el valor medido y **Descartar** se queda con el actual. Con
pocas frenadas válidas, la ventana avisa de que el resultado no es muy
fiable.

## Estado de la calibración

Debajo de **Tiempo de reacción** en Ajustes, una etiqueta muestra el estado:

| Estado | Qué significa |
|---|---|
| **Sin calibrar** | El valor no se ha medido nunca. |
| **Calibrado con esta configuración** | Medido con la salida de audio y el aviso de frenada actuales. |
| **Calibrado con otra configuración** | Medido con otra salida de audio u otro aviso de frenada: hay que volver a calibrar. |

## Ajustarlo a mano

También se puede mover el deslizador **Tiempo de reacción**: subirlo si las
frenadas llegan siempre tarde comparadas con la referencia, y bajarlo si
llegan pronto. La métrica **Reacción** de
[Análisis de datos](Análisis-de-datos#métricas) ayuda a ver la diferencia.
