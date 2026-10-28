[English](Troubleshooting) | **Español**

# Solución de problemas

## Instalación

**Windows muestra «Windows protegió su PC».**
El instalador no está firmado digitalmente. Pulsar **Más información** y
después **Ejecutar de todas formas**. Ver [Instalación](Instalación#instalar).

## Conexión con iRacing

**La tarjeta de la sesión se queda en «Buscando iRacing…».**
iRacing tiene que estar abierto y con una sesión en curso (no basta con los
menús de iRacing). El programa se conecta solo en unos segundos.

**El asistente se para con «Carga una vuelta de referencia de este coche y circuito».**
No hay ninguna vuelta de referencia guardada del coche y el circuito de la
sesión. Hay que descargar una de Garage 61 y cargarla, o cambiar a un coche
y circuito que la tengan: el programa la elige solo. Ver
[Vueltas de referencia](Vueltas-de-referencia).

**El programa no encuentra una vuelta guardada del mismo coche y circuito.**
iRacing y Garage 61 pueden llamar de forma distinta al coche o al circuito.
Hay que cargar la vuelta a mano con **Cargar…** con la sesión de iRacing
abierta: el programa la recuerda para las próximas sesiones. Ver
[Vueltas de referencia](Vueltas-de-referencia#cuando-los-nombres-no-coinciden).

**«La referencia es de otro circuito».**
La vuelta de referencia cargada es de otro circuito o de otra
configuración. Hay que cargar la buena, o activar **Ajustes > Aplicación >
Cargar automáticamente la vuelta de referencia**.

## Garage 61

**Tras pulsar Authorize, el navegador no llega a la página y el programa
se queda esperando.**
El navegador vuelve al programa por `127.0.0.1`, en el puerto 53682. Un
cortafuegos o un antivirus puede bloquearlo: hay que permitir Brake
Assistant, o pulsar **Cancelar** y probar otra vez. Mientras tanto, la vuelta
se puede exportar en CSV desde garage61.net y cargar en la pestaña
**Local**.

**«Garage 61 no ha dado permiso para leer tus datos de conducción».**
Se desactivó **Read driving data visible to you** al autorizar. Hay que
desconectar en **Ajustes > Aplicación > Cuenta de Garage 61** y volver a
conectar dejándolo activado.

**La búsqueda no encuentra vueltas, o solo las propias.**
Por el momento, el programa solo puede ver las vueltas propias y las de los
equipos en Garage 61. Conviene revisar también los filtros: season, setup,
tipo de sesión y **Condiciones de pista** (sin sesión de iRacing, solo
vueltas en seco).

**«Límite de búsquedas: espera N s».**
Las búsquedas son limitadas y se recuperan con el tiempo. Hay que esperar a
que termine la cuenta atrás; la lupa vuelve a activarse sola.

## Avisos

**No se oye nada.**
- El volumen de la cabecera puede estar al 0 % o en **Silenciado**.
- En **Ajustes > Audio y voz > Salida de audio**, **Probar** tiene que hacer
  sonar «prueba de radio».
- La zona tiene que estar activada en [Zonas de frenada](Zonas-de-frenada).
- La vuelta de salida nunca tiene avisos. Ver
  [Avisos por voz](Avisos-por-voz#vuelta-de-salida).

**El aviso de frenada llega demasiado tarde o demasiado pronto.**
Hay que calibrar el tiempo de reacción. Ver
[Calibración del tiempo de reacción](Calibración-del-tiempo-de-reacción).
Con auriculares o altavoces Bluetooth el retraso es demasiado alto y
variable: mejor un dispositivo con cable.

**Un aviso solo dice «tres, dos, uno, ya», o solo «ya».**
La curva está demasiado cerca de la anterior para el aviso completo. Ver
[Curvas muy juntas](Avisos-por-voz#curvas-muy-juntas).

**Un aviso no sonó y en su lugar sonó «velocidad anormal».**
El coche llegó a la zona a una velocidad muy distinta de la de la
referencia. Ver [Velocidad anormal](Avisos-por-voz#velocidad-anormal).

**Una voz añadida no sale en la lista.**
Le falta una frase o un archivo no es válido. El registro dice cuál. Ver
[Voces](Voces#añadir-una-voz-propia).

**Una voz añadida no muestra su idioma.**
Su carpeta no tiene el archivo `voice.toml`, o el código que pone no es
válido (el registro dice por qué). Ver [Idioma de la voz](Voces#idioma-de-la-voz).

## Análisis

**Análisis de datos está vacío.**
Todavía no se ha grabado ninguna frenada con la vuelta de referencia
cargada. Las frenadas aparecen al conducir (o al simular un `.ibt` en modo
debug).

**Progreso no tiene datos.**
Tiene que haber una vuelta de referencia cargada y sesiones guardadas con
el mismo coche y circuito. **Ajustes > Aplicación > Guardar las frenadas al
terminar** tiene que estar activado.

**Progreso muestra sesiones, pero ninguna vuelta en la gráfica.**
Una vuelta solo aparece cuando se grabaron todas sus zonas de frenada. Las
vueltas con una salida de pista o un reset en alguna zona se dejan fuera.

## La ventana

**La ventana no cabe en la pantalla.**
Poner **Ajustes > Aplicación > Tamaño de la interfaz** en un valor menor, o usar
el [modo compacto](Modo-compacto).

## Cualquier otra cosa

**Un aviso o una zona de frenada se comporta raro en un circuito o con un coche.**
Conviene informarlo como problema de conducción: el paquete permite
reproducir la sesión exactamente. Para que el paquete pueda incluir la
telemetría de iRacing, tiene que grabarse mientras se conduce: con el modo
debug activado, el programa la graba solo; sin él, hay que pulsar **Alt+L**
en el coche. Ver
[Problema de conducción](Acerca-de-e-informar-de-un-problema#problema-de-conducción).

**Cualquier otro problema.**
Conviene informarlo como problema de la aplicación, con el diagnóstico. Ver
[Problema de la aplicación](Acerca-de-e-informar-de-un-problema#problema-de-la-aplicación).
