[English](About-and-Diagnostics) | **Español**

# Acerca de e informar de un problema

Pulsar **Acerca de** en la cabecera de la ventana principal.

<img src="images/es/about.png" width="600" alt="Ventana Acerca de">

La ventana muestra:

- la versión instalada;
- los programas con los que funciona: iRacing (telemetría en vivo y
  archivos `.ibt`) y Garage 61 (vueltas de referencia exportadas como CSV);
- dónde están los **Ajustes**, la **Carpeta de datos** y los **Logs**;
- el enlace a la página de **Descargas**;
- el correo de **Contacto**, brakeassistant.app@gmail.com, para quien
  prefiera no usar GitHub o quiera escribir en privado;
- el enlace **Licencia y componentes de terceros**, que abre la ventana de
  bienvenida con la licencia completa.

Brake Assistant es gratuito y no desbloquea nada a cambio de dinero. Para
apoyarlo, **Apoya este proyecto gratuito** abre su página en
[Ko-fi](https://ko-fi.com/L5Q328FPL9), donde se puede donar sin crear una
cuenta. Las versiones beta no muestran este botón.

| Botón | Acción |
|---|---|
| **Abrir carpeta de datos** | Abre la [carpeta de datos](Carpeta-de-datos) en el Explorador de Windows. |
| **Informar de un problema…** | Prepara lo necesario para informar de un problema (ver más abajo). |
| **Buscar actualizaciones** | Mira si hay una versión nueva. Ver [Actualizaciones](Actualizaciones). |

## Informar de un problema

Pulsar **Informar de un problema…** y elegir el tipo de problema. Los dos
acaban en una [incidencia en GitHub](https://github.com/AirmakZ/brake_assistant/issues),
con un formulario para cada tipo.

Si Brake Assistant ya no tiene mantenimiento, el botón lo dice en su lugar y
no se pueden informar problemas.

### Problema de la aplicación

Algo del programa no funciona como debería: un error, una ventana, el
audio, los ajustes…

<img src="images/es/report-app.png" width="640" alt="Informar de un problema: problema de la aplicación">

1. Pulsar **Copiar diagnóstico**. Copia la versión del programa y de
   Windows, la salida de audio, las pantallas, los ajustes cambiados y el
   final del registro del programa. Las rutas se copian sin el nombre de
   usuario de Windows.
2. Pulsar **Abrir GitHub**, describir qué ha pasado y pegar el diagnóstico.

### Problema de conducción

Un aviso, una zona de frenada o el análisis no se comportan como se
esperaba en un circuito o con un coche concretos: un aviso que llega tarde,
una marcha equivocada, una «velocidad anormal» a velocidad normal, una zona
en el sitio equivocado… Para encontrar la causa hay que reproducir la
sesión exactamente como se condujo, así que esta opción prepara un paquete
con todo lo de esa sesión.

<img src="images/es/report-driving.png" width="640" alt="Informar de un problema: problema de conducción">

1. En **Sesión**, elegir la sesión en la que pasó (viene elegida la más
   reciente).
2. En **Vuelta**, elegir la vuelta en la que pasó, si se sabe (solo en una
   sesión de práctica). Entonces el `.ibt` lleva solo esa vuelta y las dos
   de antes y de después, así el paquete ocupa poco por larga que fuera la
   sesión. Con **Todas las vueltas** va la sesión entera. Si la vuelta no
   está en la telemetría de iRacing, la ventana lo dice en ámbar y se envía
   la sesión entera.
3. Marcar los archivos que se quieren incluir:

| Archivo | Contenido |
|---|---|
| **Grabación de la sesión** | Las frenadas y el tiempo de cada vuelta. |
| **Vuelta de referencia** | El CSV de Garage 61 con el que se grabó la sesión. |
| **Telemetría de iRacing (.ibt)** | La sesión tal como la grabó iRacing, con los canales que hacen falta para reproducirla exactamente como se condujo. |
| **Datos de la sesión de iRacing** | Circuito, configuración, coche y condiciones. |
| **Registro del programa** | Lo que hizo el programa esos días, sin la carpeta del usuario. |

4. Pulsar **Crear paquete**. El paquete, un `.zip`, se guarda en la carpeta
   **Descargas** y se abre la carpeta. A la vez, el diagnóstico se copia al
   portapapeles.
5. Pulsar **Abrir GitHub**, rellenar el formulario, adjuntar el paquete y
   pegar el diagnóstico. El contenido del paquete no se debe modificar: se
   comprueba al llegar, y con uno modificado no se puede investigar la
   incidencia.

> **El paquete incluye la telemetría de iRacing (.ibt) de la sesión**, para
> poder reproducir el problema exactamente como pasó. Solo se dejan los
> canales que hacen falta para analizarlo (ver **Tamaño** más abajo). Antes
> de añadirlos, el programa quita del `.ibt` y de los datos de la sesión de
> iRacing la identidad y el perfil de iRacing de todos los pilotos de la
> sesión, también los del propio usuario: nombre, ID de iRacing, iRating,
> licencia, club, equipo, número del coche y diseños del coche y del casco.
> Los pilotos salen como «Driver 0», «Driver 1»… También se quita el
> reglaje. Los ID de la sesión se quedan, porque hacen falta para analizar
> el problema. Los archivos originales no se tocan.

El paquete lleva además una lista firmada de sus archivos, y el diagnóstico
que se pega en la incidencia incluye la huella del paquete (SHA-256). Con
ellas se puede comprobar que el paquete llegó exactamente como lo creó el
programa.

Si de un archivo no se pueden quitar los datos personales, se queda fuera
del paquete y la ventana lo dice debajo de **Crear paquete**. También se
puede desmarcar cualquier archivo que no se quiera enviar; sin el `.ibt`, la
sesión no se puede reproducir.

**El `.ibt` solo existe si iRacing grabó la telemetría.** Si la fila dice
**No encontrado**, la próxima vez tiene que grabarse: con el modo debug
activado mientras se conduce, el programa la graba solo; sin él, hay que
pulsar **Alt+L** nada más subir al coche (o activar la grabación automática
en las opciones de iRacing). Ver
[Grabar la telemetría en iRacing](Modo-debug#grabar-la-telemetría-en-iracing).

**Tamaño.** El `.ibt` de una sesión suele ocupar de 20 a 65 MB, porque
iRacing graba casi 300 canales: suspensión, presiones de los neumáticos,
combustible, los demás coches… Al paquete solo van los canales que hacen
falta para analizar el problema (posición, velocidad, pedales, marcha,
tiempos de vuelta, pit lane, volante, aceleraciones, frenos y temperaturas
de los neumáticos), con sus valores intactos. Un `.ibt` de 65 MB se queda en
unos 3 MB en el paquete, unos 200 KB por minuto de sesión; eligiendo la
vuelta (paso 2) se queda en unas pocas vueltas. Una vez creado el paquete,
la ventana muestra su tamaño. GitHub admite adjuntos de hasta 25 MB: si el
paquete es mayor, la ventana lo dice, y hay que subirlo a un servicio para
compartir archivos y pegar el enlace en la incidencia.

## Errores inesperados

Si algo falla dentro del programa, muestra una ventana de **Error
inesperado**. El error se guarda en el registro y el programa intenta
seguir, pero puede que no funcione bien hasta volver a arrancarlo. La
ventana tiene un botón para copiar el diagnóstico: conviene informarlo como
un problema de la aplicación.
