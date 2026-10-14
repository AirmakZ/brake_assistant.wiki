[English](Reference-Laps) | **Español**

# Vueltas de referencia

La vuelta de referencia es la vuelta con la que se compara el piloto. Cada
zona de frenada, y todo lo que dicen los avisos sobre ella (punto de
frenada, presión, trail y marchas), sale de esta vuelta. El análisis también
mide la frenada frente a ella.

## Elegir una buena vuelta de referencia

La calidad de los avisos depende directamente de la vuelta de referencia.
Conviene una vuelta:

- **Del mismo coche y circuito** que se va a conducir, con la misma
  configuración del circuito.
- **Limpia**: sin incidentes ni salidas de pista.
- **Hecha en condiciones parecidas**: reglaje, temperatura de la pista y
  goma parecidos.
- **No demasiado lejos del ritmo propio.** Con una vuelta mucho más rápida
  se frena tarde, y el análisis compara con algo que aún está fuera de
  alcance. Lo más útil suele ser una vuelta un poco más rápida que las
  propias.

## Descargar una vuelta de Garage 61

1. Entrar en [garage61.net](https://garage61.net) (la cuenta es gratuita).
2. Buscar una vuelta con el mismo coche y circuito.
3. Abrir el menú desplegable a la derecha de la fila de la vuelta y elegir
   **Export to CSV**.

**No cambiar el nombre del archivo.** El programa lee del nombre el piloto,
el coche, el circuito y el tiempo de vuelta.

## Cargar una vuelta

Pulsar **Cargar…** en la tarjeta **Vuelta de referencia** de la ventana
principal.

<img src="images/es/load-reference.png" width="860" alt="Ventana Cargar vuelta de referencia">

- **Arrastra aquí un CSV nuevo de Garage 61**: el CSV se arrastra a este
  recuadro, o se elige con **Buscar en el PC…**. El programa comprueba el
  archivo antes de usarlo y guarda una copia en su carpeta
  `reference_laps`, así que después se puede borrar el archivo descargado.
- **Vueltas guardadas**: todas las vueltas cargadas antes. La lista se
  filtra por coche y por circuito con los dos desplegables (escribiendo en
  la caja de arriba de cada lista se busca un coche o un circuito). El punto
  verde marca la vuelta en uso. Si iRacing está conectado, la lista empieza
  filtrada por el coche y la configuración del circuito de la sesión. Si ese
  coche no tiene ninguna vuelta allí, salen todas las del circuito, para
  elegir una a mano.
- Para cargar una vuelta: elegirla y pulsar **Usar esta referencia**.
- Con iRacing conectado, la comprobación del archivo también compara la
  vuelta con la sesión: **Circuito de la sesión** y **Coche de la sesión**.
  Si no coinciden salen en ámbar, pero la vuelta se puede usar igualmente:
  el programa la recuerda para ese coche y circuito en las próximas
  sesiones (ver
  [Cuando los nombres no coinciden](#cuando-los-nombres-no-coinciden)).
- La papelera borra del disco una vuelta guardada. La vuelta en uso no se
  puede borrar.
- **Abrir carpeta** abre la carpeta `reference_laps` en el Explorador de
  Windows.

## La tarjeta Vuelta de referencia

<img src="images/es/reference-card.png" width="360" alt="Tarjeta Vuelta de referencia">

La tarjeta muestra el circuito, el coche, el piloto y el tiempo de la vuelta
cargada, y cuántas zonas de frenada se han encontrado en ella.

- **Lap ID**: copia al portapapeles el identificador de la vuelta en
  Garage 61.
- Las dos etiquetas de abajo, **Coche** y **Circuito**, comparan la vuelta
  con la sesión de iRacing, cada una por su lado:

| Color | Qué significa |
|---|---|
| Verde | El mismo coche (o circuito) que la sesión de iRacing |
| Rojo | Otro coche (o circuito): hay que cargar la vuelta buena |
| Gris | Sin comprobar: iRacing todavía no está conectado |

## Cargar la vuelta buena automáticamente

Con **Ajustes > Básico > Cargar automáticamente la vuelta de referencia**
activado (lo está por defecto), el programa comprueba la vuelta cargada al
conectarse a iRacing o al simular un archivo `.ibt`. Si la vuelta no es de
ese coche y circuito, el programa carga:

1. la última vuelta usada con ese coche y circuito, o
2. si no hay ninguna, la vuelta guardada más rápida de ese coche y circuito.

Si hay vueltas de varias configuraciones del mismo circuito, el programa
pregunta cuál se está conduciendo:

<img src="images/es/choose-layout.png" width="560" alt="Ventana ¿Qué configuración?">

El programa sabe la configuración exacta de cada sesión de iRacing (Spa
Endurance o Grand Prix Pits, Le Mans 24 Heures o Historic) y solo usa una
vuelta de esa configuración, nunca la de otra de longitud parecida.

Si no hay ninguna vuelta de ese coche y circuito, el asistente se para y
muestra «Carga una vuelta de referencia de este coche y circuito». Sigue
atento a iRacing: al cambiar de coche o de circuito, vuelve a elegir la
vuelta por sí solo.

### Cuando los nombres no coinciden

iRacing y Garage 61 a veces llaman de forma distinta a un coche o a un
circuito (por ejemplo, **Mazda MX-5 Cup** en iRacing y **Global Mazda MX-5
Cup** en Garage 61). Entonces el programa no encuentra la vuelta por sí
solo, aunque esté guardada. Hay que cargarla una vez a mano con **Cargar…**
con la sesión de iRacing abierta: el programa la recuerda y, desde
entonces, la carga sola para ese coche y circuito.

Lo mismo sirve para usar a propósito la vuelta de otro coche o de otra
configuración: cargarla a mano en la sesión. Para cambiarla, cargar otra a
mano.

**Abrir la última vuelta de referencia al arrancar** (también en Ajustes >
Básico) carga la última vuelta usada cada vez que arranca el programa.

## Aviso de una vuelta mucho más rápida que las propias

Al cargar una vuelta desde la ventana **Cargar vuelta de referencia**, el
programa la compara con la mejor vuelta propia grabada en el programa con
el mismo coche y circuito. Si la referencia es más de un 3 % más rápida,
muestra un aviso con la diferencia y el mejor tiempo.

<img src="images/es/fast-reference-warning.png" width="480" alt="Aviso de una vuelta de referencia mucho más rápida">

El aviso es solo un consejo: la vuelta se queda cargada. Sin vueltas
propias grabadas con ese coche y circuito, no hay aviso.

La mejor vuelta se saca solo de vueltas limpias: cronometradas por iRacing,
sin incidentes, sin salir de la pista y sin pasar por el pit lane.

## Nombres de las curvas

La primera vez que se carga una vuelta de un circuito que aún no tiene
nombres, el programa puede ofrecer los nombres de las curvas de una guía que
trae incluida:

<img src="images/es/turn-names.png" width="460" alt="Ventana de los nombres de las curvas">

**Usar estos nombres** los aplica; **No** deja los nombres por defecto
(Zona 1, Zona 2…). La guía puede tener errores; después se puede cambiar el
nombre de cualquier zona en [Zonas de frenada](Zonas-de-frenada). Los
nombres se guardan por circuito y valen para cualquier coche.

Con la respuesta **No**, el programa no vuelve a preguntar en ese circuito.
Para que vuelva a preguntar: **Ajustes > Avanzado > Restablecer las
respuestas a los nombres**. Para que no pregunte nunca: desactivar
**Preguntar por los nombres de curva**.

## Curvas que la referencia no frena

Cuando otras vueltas de referencia del mismo circuito frenan en una curva y
la cargada no (por ejemplo, una curva que un coche más rápido hace a fondo),
esa curva sale en gris en las zonas de frenada como **A fondo con este
coche**. No tiene aviso, ni grabación, ni análisis.
