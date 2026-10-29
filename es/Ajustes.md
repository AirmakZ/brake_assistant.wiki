[English](Settings) | **Español**

# Ajustes

Los ajustes se abren con el botón **Ajustes** de la cabecera. Los cambios
se aplican al momento y se guardan solos; no hay botón de Guardar.

La ventana tiene tres pestañas, una por tema: **Aplicación**, **Audio y voz**
y **Avisos**. Dentro de cada grupo, primero lo que se usa a diario.

## Controles comunes

| Control | Descripción |
|---|---|
| **Buscar un ajuste…** | Al escribir una palabra salen los ajustes de todas las pestañas que la contienen. |
| **?** junto a un ajuste | Muestra su explicación. |
| ↺ al final de una fila | Devuelve ese ajuste a su valor por defecto. |
| **Restablecer aplicación** / **Restablecer audio y voz** / **Restablecer avisos** | Devuelve todos los ajustes de la pestaña a su valor por defecto, salvo la salida de audio, los idiomas, el tema y el inicio con Windows. |

## Pestaña Aplicación

<img src="images/es/settings-application.png" width="1240" alt="Ajustes, pestaña Aplicación">

### Interfaz

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Idioma de la interfaz** | Idioma de los textos de la ventana y de los mensajes del registro: inglés o español. | — |
| **Tema** | **Sistema** (sigue el modo claro u oscuro de Windows), **Claro** u **Oscuro**. | Sistema |
| **Tamaño de la interfaz** | Escala toda la ventana, como el zoom de un navegador: del 80 % al 125 %. **Automático** es el 100 %, o menos si la ventana no cabe en la pantalla. Se aplica la próxima vez que arranca el programa. | Automático |
| **Pausar la ventana mientras conduces** | En Live, durante la conducción, el mapa, la gráfica, la velocidad y el freno no se actualizan, para ahorrar recursos. La ventana se pone al día al parar. | Desactivado |
| **Tutorial** | **Ver tutorial** vuelve a mostrar el tutorial de la ventana principal y, la próxima vez que se abran, los de Progreso y Umbrales de color. | — |

### Sistema

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Iniciar con Windows** | Abre el programa al iniciar sesión en Windows. Solo en el programa instalado. También se puede desactivar en el Administrador de tareas (**Aplicaciones de arranque**). | — |
| **Cerrar a la bandeja del sistema** | La X de la ventana la esconde en la bandeja del sistema, junto al reloj, y el asistente sigue funcionando y dando los avisos. Al pulsar el icono se vuelve a abrir la ventana. Para salir, botón derecho sobre el icono y **Salir**. La primera vez lo avisa una notificación de Windows. | Desactivado |
| **Arrancar en la bandeja del sistema** | Solo con **Cerrar a la bandeja del sistema** activado. El programa arranca siempre escondido en la bandeja, sin la ventana. Si hay una versión nueva, la ofrece una notificación junto al icono. | Desactivado |
| **Buscar versiones nuevas al arrancar** | Al arrancar, mira si hay una versión nueva y ofrece instalarla. Ver [Actualizaciones](Actualizaciones). | Activado |

El icono de la bandeja dice cómo está el asistente con un punto en el centro
del disco: **gris** sin iRacing, **ámbar** conectado, **verde** conduciendo y
**rojo** si algo te deja sin avisos (sin vuelta de referencia para el coche y
el circuito, una vuelta de otro circuito, sin salida de audio o un error
inesperado). Silenciado, una cruz roja tacha todo el icono. Al pasar el ratón
sale el estado en pocas palabras.

Solo funciona una copia del programa a la vez: al abrirlo otra vez se
enseña la ventana de la que ya está abierta.

### Vuelta de referencia

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Cuenta de Garage 61** | La cuenta conectada y **Desconectar**. Sin cuenta, **Conectar** abre la pestaña **Comunidad Garage 61** de **Cargar vuelta de referencia**, que explica la conexión. Ver [Vueltas de referencia](Vueltas-de-referencia#desde-el-programa-la-pestaña-comunidad-garage-61). | — |
| **Abrir la última vuelta de referencia al arrancar** | Carga la última vuelta de referencia usada cuando arranca el programa. | Activado |
| **Cargar automáticamente la vuelta de referencia** | Cuando el coche y el circuito de la sesión no corresponden a la vuelta de referencia cargada, carga la buena. Ver [Vueltas de referencia](Vueltas-de-referencia#cargar-la-vuelta-buena-automáticamente). | Activado |
| **Coches compatibles** | Coches cuyas vueltas de referencia se usan cuando no tienes ninguna de tu coche en ese circuito. **Gestionar…** abre su ventana (ver [Coches compatibles](Vueltas-de-referencia#coches-compatibles)). | — |
| **Preguntar por los nombres de curva** | Ofrece los nombres de la guía de curvas incluida al cargar una vuelta de un circuito que aún no tiene nombres. | Activado |
| **Restablecer las respuestas a los nombres** | Si se rechazaron los nombres de la guía en algunos circuitos, vuelve a preguntar en todos la próxima vez que se carguen. Los circuitos con nombres editados conservan esos nombres. | — |

### Datos y depuración

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Guardar las frenadas al terminar** | Guarda la telemetría de cada frenada cuando acaba la sesión. [Sesiones anteriores](Sesiones-anteriores) y [Progreso](Progreso) usan estos archivos. | Activado |
| **Guardar datos de sesión de iRacing** | Guarda la información de la sesión que manda iRacing (circuito, coche, meteorología…) en la carpeta `session_info`. | Activado |
| **DEBUG MODE** | Apunta en el registro el detalle de cada zona, muestra el botón **Logs** y el modo **Simular**, y activa el guardado de los datos de sesión de iRacing. Ver [Modo debug](Modo-debug). | Desactivado |
| **Grabar la telemetría de iRacing** | En modo debug, activa la grabación de telemetría de iRacing (`.ibt`) al subir al coche y la desactiva al salir. Solo si no se está grabando ya a mano. | Activado |

## Pestaña Audio y voz

<img src="images/es/settings-audio-voice.png" width="1240" alt="Ajustes, pestaña Audio y voz">

### Audio

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Salida de audio** | El dispositivo por el que suenan los avisos. **Probar** hace sonar por él «prueba de radio». **Predeterminado de Windows** sigue la salida predeterminada de Windows. Mejor un dispositivo con cable: los Bluetooth y otros inalámbricos añaden demasiado retraso. | Predeterminado de Windows |
| **Volumen** | Volumen de la voz y de los pitidos. | 100 % |
| **Nivel de los pitidos frente a la voz** | Volumen de los pitidos de la cuenta atrás y del aviso de frenada, comparado con la voz. El **Volumen** general se aplica a los dos. | 60 % |
| **Compensar el retraso del audio** | Adelanta cada sonido de la cuenta atrás lo que tarda en llegar a los oídos. | Activado |
| **Modo del driver de audio** | **Automático** usa WASAPI (unos 25 ms de retraso) y, si no funciona, MME (unos 93 ms). También se puede forzar WASAPI, MME o DirectSound. | Automático |

### Atajos de volumen

**Subir volumen**, **Bajar volumen**, **Silenciar** y **Paso de volumen**.
Ver [Atajos de volumen](Atajos-de-volumen).

### Voz

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Voz** | Activa o desactiva la voz. Sin voz, la cuenta atrás y los avisos de frenada y de gas suenan como pitidos y no hay información de frenada. | Activado |
| **Ingeniero de pista** | La voz que habla, con su idioma junto al nombre. El botón del altavoz hace sonar una muestra. **Carpeta** abre la carpeta de las voces propias. Ver [Voces](Voces). | — |
| **Anuncios del ingeniero de pista** | «prueba de radio», «velocidad anormal», «fin de la tanda», «El pit está abierto. Puedes salir» y los mensajes de la vuelta de salida. Ver [Avisos por voz](Avisos-por-voz#anuncios-del-ingeniero-de-pista). | Activado |
| **Espera antes de «clear to go»** | Segundos que el coche tiene que estar listo en el box antes del anuncio «El pit está abierto. Puedes salir». | 2,0 s |

### Efecto de radio

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Efecto de radio** | La voz suena como si llegara por la radio del equipo. Mejor dejarlo puesto: sin él, el ingeniero de pista suena como si fuera sentado en el asiento del copiloto, y eso le quita toda la gracia. | Activado |
| **Intensidad** | Cuánto se distorsiona la voz. | 0,35 |
| **Estática de fondo** | Nivel del ruido de la radio. 1,0 es lo normal. | 1,0 |

## Pestaña Avisos

<img src="images/es/settings-alerts.png" width="1240" alt="Ajustes, pestaña Avisos">

### Avisos de frenada

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Tiempo de reacción** | Tiempo desde que se oye el aviso de frenada hasta que se pisa el freno, incluido el retraso del audio del equipo. **Calibrar** lo mide. Ver [Calibración del tiempo de reacción](Calibración-del-tiempo-de-reacción). | 0,25 s |
| **Qué dice cada aviso** | **BRAKE**, **TRAIL**, **GEAR**, **COUNTDOWN** y **THROTTLE** activan o desactivan cada parte del aviso en todas las zonas. Lo elegido en cada zona se guarda. Ver [Zonas de frenada](Zonas-de-frenada#qué-dice-cada-aviso). | — |
| **Cuenta atrás** | **Voz** («tres, dos, uno») o **Pitido**. | Voz |
| **Aviso de frenada** | **Voz** («ya») o **Pitido**. | Voz |
| **Aviso de gas** | **Voz** («gas») o **Pitido**: el aviso donde la referencia vuelve a acelerar, con **THROTTLE** encendido. Ver [Avisos por voz](Avisos-por-voz#aviso-de-gas). | Voz |
| **Avisos de frenadas suaves** | Curvas en las que la referencia solo toca un poco el freno, pero pierde velocidad. Activado, son una zona más, con «freno suave» y la cuenta atrás, sin trail ni marchas (con fondo gris en la lista de zonas y en el mapa); desactivado, no son zonas: ni aviso ni análisis. Ver [Avisos por voz](Avisos-por-voz#frenadas-suaves). | Activado |
| **Cuenta atrás en enlazadas** | Cuando un aviso no tiene información de frenada (curvas muy juntas, aún frenando…): activado, suena la cuenta atrás; desactivado, solo el aviso de frenada. Una zona a la que se le ha quitado la información de frenada con sus botones conserva siempre la cuenta atrás. | Activado |

### Levantar gas

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Avisos de levantar gas** | Donde la referencia levanta el pie del gas sin frenar. Activado, es una zona más, con «Levanta un poco» o «Levanta todo» (en azul en la lista de zonas y en el mapa); desactivado, no es zona: ni aviso. Ver [Avisos por voz](Avisos-por-voz#levantar-gas). | Activado |
| **Cuenta atrás al levantar** | Activado, «Levanta un poco» o «Levanta todo» con antelación, la cuenta atrás y «levanta» en el punto donde la referencia levanta; desactivado, «Levanta un poco» o «Levanta todo» justo en ese punto. | Activado |
| **Levanta todo por debajo de** | Si la referencia baja el gas hasta este valor o menos, dice «Levanta todo»; por encima, «Levanta un poco». De 0 a 30 %. | 10 % |

### Esperas y omisiones

| Ajuste | Descripción | Por defecto |
|---|---|---|
| **Espera tras soltar el freno** | La voz nunca habla durante una frenada. Si toca un aviso en plena frenada, su información de frenada espera a que se suelte el freno y pase este tiempo. La cuenta atrás y el aviso de frenada nunca se retrasan. | 0,3 s |
| **Omitir instrucciones de frenada con velocidad anormal** | Sin aviso si se llega a una zona a una velocidad muy distinta de la de la referencia (trompo, salida de pista…). | Activado |
| **Diferencia de velocidad máxima** | Cuánta diferencia con la velocidad de la referencia hace que se omita el aviso. | 35 % |
| **Vueltas sin avisos tras boxes** | Vueltas completas sin avisos después de la de salida (la vuelta de salida nunca tiene avisos). | 0 |

## Dónde se guardan los ajustes

Los ajustes se guardan en `user_settings.toml`, en la
[carpeta de datos](Carpeta-de-datos).
