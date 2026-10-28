[English](Debug-Mode) | **Español**

# Modo debug y Simular

El modo debug añade herramientas para adaptar los avisos a un circuito y un
coche sin conducir, y para ver en detalle qué hace el asistente. Se activa
en **Ajustes > Aplicación > DEBUG MODE**.

Con el modo debug activado:

- aparece el botón **Logs** en la cabecera;
- aparece el selector **Live / Simular** en la tarjeta
  [Sesión de iRacing](Sesión-de-iRacing);
- el registro apunta el detalle de cada zona, con la precisión de cada
  aviso;
- se guardan los datos de sesión de iRacing (ver
  [Carpeta de datos](Carpeta-de-datos));
- si **Grabar la telemetría de iRacing** está activado, se graba la
  telemetría de iRacing (ver más abajo).

<img src="images/es/header-debug.png" width="1534" alt="Cabecera en modo debug">

## Simular una sesión grabada

**Simular** reproduce en tiempo real un archivo de telemetría grabado por
iRacing (`.ibt`), como si se estuviera conduciendo: suenan los avisos y se
graban las frenadas, así que se pueden oír los avisos de un circuito o
probar ajustes sin salir a pista.

1. En la tarjeta [Sesión de iRacing](Sesión-de-iRacing), pulsar **Simular**.
2. Arrastrar un archivo `.ibt` a la ventana, pulsar **Buscar en el PC…** o
   pulsar uno de los archivos recientes.
3. Pulsar **Simular**.

<img src="images/es/simulate.png" width="580" alt="Ventana Simular una sesión grabada">

Con **Ajustes > Aplicación > Cargar automáticamente la vuelta de referencia**
activado (lo está por defecto), se puede simular cualquier archivo siempre
que haya una vuelta de referencia de su coche y circuito: el programa la
carga al empezar la simulación. Un archivo sin vuelta de referencia de su
coche y circuito sale marcado como «✕ otro circuito» y no se puede simular.

Con ese ajuste desactivado, solo se pueden simular archivos del circuito de
la vuelta de referencia cargada.

Durante la simulación, **Pausa** / **Reanudar** y **Vuelta −** /
**Vuelta +** están en la tarjeta de la sesión. **Live** para la simulación y
vuelve al modo Live.

Al desactivar el modo debug, una simulación en marcha se para y el programa
vuelve a Live.

## Grabar la telemetría en iRacing

iRacing guarda su telemetría en archivos `.ibt`, en
`Documentos\iRacing\telemetry`. El nombre de cada archivo lleva el coche, el
circuito y la fecha, por ejemplo `porsche9922cup_monza full 2026-09-21
17-53-17.ibt`.

Hay tres formas de grabarla:

- pulsar **Alt+L** nada más subir al coche (en la pantalla de iRacing
  aparecen una luz roja y la palabra «telemetry»);
- activar la grabación automática en las opciones de iRacing;
- en modo debug, dejar activado **Ajustes > Aplicación > Grabar la telemetría
  de iRacing**: el programa activa la grabación de iRacing al subir al coche
  y la desactiva al salir. Si la telemetría ya se graba a mano, el programa
  no la toca.

Cada archivo ocupa de 20 a 65 MB por sesión.

## Registro de la sesión

El botón **Logs** abre el registro de la sesión, con todos los mensajes del
programa desde que arrancó.

<img src="images/es/log.png" width="1120" alt="Registro de la sesión">

El título muestra el número de mensajes y, si los hay, el de avisos.

| Control | Acción |
|---|---|
| **Guardar en disco** | Mientras está activado, guarda también todos los mensajes en la carpeta `debug_logs`. |
| **Abrir carpeta** | Abre la carpeta `debug_logs`. |

El programa siempre guarda un registro diario en la carpeta `logs`, con o
sin modo debug. Para mandarlo con un informe de un problema, ver
[Informar de un problema](Acerca-de-e-informar-de-un-problema#informar-de-un-problema).
