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

## Conseguir una vuelta de Garage 61

Hay dos formas: buscarla y descargarla desde el programa, en la pestaña
**Comunidad Garage 61**, o exportarla en CSV desde la web de Garage 61.

Mejor desde el programa: la búsqueda ya viene filtrada por el coche y el
circuito de la sesión, así que no se puede elegir por error una vuelta de
otro coche o de otra variante del circuito.

### Desde el programa: la pestaña Comunidad Garage 61

Pulsar **Cargar…** en la tarjeta **Vuelta de referencia** y abrir la
pestaña **Comunidad Garage 61**.

**Conectar la cuenta (solo la primera vez).**

<img src="images/es/garage61-connect.png" width="860" alt="Conecta tu cuenta de Garage 61">

1. Pulsar **Conectar con Garage 61**. Se abre el navegador en garage61.net.
2. Entrar en Garage 61 (la cuenta es gratuita) y pulsar **Authorize**.
   Dejar activado **Read driving data visible to you**: sin él no se pueden
   buscar vueltas.
3. De vuelta en el programa, la pestaña muestra la búsqueda.

El programa nunca ve la contraseña de Garage 61. La sesión se guarda en el
Administrador de credenciales de Windows, así que el programa sigue
conectado al cerrarlo. Para desconectar: **Ajustes > Aplicación > Cuenta de
Garage 61**.

Al conectar también se trae la lista de coches y circuitos de Garage 61 con
su número de iRacing: con ella se elige la vuelta correcta en cada sesión
aunque Garage 61 llame al coche o al circuito de otra forma (ver
[Cuando los nombres no coinciden](#cuando-los-nombres-no-coinciden)).

Por el momento, Brake Assistant solo puede ver **las vueltas propias y las
de los equipos** en Garage 61. Sin equipo, solo salen las propias.

**Buscar.**

<img src="images/es/garage61-tab.png" width="860" alt="Pestaña Comunidad Garage 61">

| Filtro | Qué hace |
|---|---|
| **Tipo de sesión** | Todas las sesiones, o solo práctica, clasificación o carrera. |
| **Vueltas de** | **Yo**, **Pilotos que sigo** y los pilotos de cada equipo del usuario, sumados. |
| **Circuito**, **coche** y **season** | La configuración del circuito, el coche y cuántas seasons hacia atrás (de la actual a las 4 últimas). |
| **Setup** | Cualquiera, fijo o abierto. |
| **Condiciones de pista** | Humedad, goma y temperatura del asfalto, como rangos (ver abajo). |
| **Filtrar según la sesión de iRacing** | Con una sesión de iRacing abierta, pone su coche y su circuito, y su humedad, su goma y la temperatura del asfalto (±5 °C). |

Cambiar un filtro no busca: la lupa se pone naranja y la búsqueda empieza
al pulsarla. La lista muestra la mejor vuelta de cada piloto, de la más
rápida a la más lenta; un clic en la cabecera de una columna ordena por
ella. Un casco marca las vueltas propias (azul), las de los compañeros de
equipo (amarillo) y las de los pilotos que se siguen (verde). Una ✓ marca
las vueltas ya descargadas.

**Condiciones de pista** abre una ventana con un deslizador de dos
tiradores por condición:

<img src="images/es/garage61-conditions.png" width="600" alt="Ventana Condiciones de pista">

Cada deslizador marca un rango: de seca a mojada, de limpia a goma máxima, y
la temperatura del asfalto. Con el rango entero no filtra. **Cualquiera**
quita los tres filtros. Sin sesión de iRacing, la búsqueda empieza solo con
vueltas en seco.

**Descargar una vuelta.** Un clic en una fila muestra sus datos:

<img src="images/es/garage61-lap.png" width="540" alt="Datos de una vuelta de Garage 61">

**Descargar y usar** descarga la vuelta, la comprueba y la carga como
referencia. Si ya estaba descargada, el botón es **Usar esta vuelta**. Las
vueltas se descargan de una en una, a propósito.

Las búsquedas son limitadas y se recuperan con el tiempo. Cuando quedan
pocas, el pie de la pestaña dice **Quedan pocas búsquedas**; al llegar al
límite, la lupa se desactiva y una cuenta atrás indica cuánto esperar.

### Desde la web: exportar en CSV

1. Entrar en [garage61.net](https://garage61.net) (la cuenta es gratuita).
2. Buscar una vuelta con el mismo coche y circuito.
3. Abrir el menú desplegable a la derecha de la fila de la vuelta y elegir
   **Export to CSV**.

**No cambiar el nombre del archivo.** El programa lee del nombre el piloto,
el coche, el circuito y el tiempo de vuelta. Después, cargarla en la pestaña
**Local** (ver abajo).

## Cargar una vuelta

Pulsar **Cargar…** en la tarjeta **Vuelta de referencia** de la ventana
principal. La pestaña **Local** muestra las vueltas ya guardadas en el
programa.

<img src="images/es/load-reference.png" width="860" alt="Ventana Cargar vuelta de referencia, pestaña Local">

- **Arrastra aquí un CSV nuevo de Garage 61**: el CSV se arrastra a este
  recuadro, o se elige con **Buscar en el PC…**. El programa comprueba el
  archivo antes de usarlo y guarda una copia en su carpeta
  `reference_laps`, así que después se puede borrar el archivo descargado.
- **Coincidencias**: las vueltas guardadas, filtradas por circuito y por
  coche con los dos desplegables (escribiendo en la caja de arriba de cada
  lista se busca un circuito o un coche). El punto verde marca la vuelta en
  uso. Si iRacing está conectado, la lista empieza filtrada por la
  configuración del circuito y el coche de la sesión; si no, por los de la
  vuelta en uso. Si no hay ninguna vuelta guardada de ellos, la lista lo
  dice: se puede buscar en la pestaña **Comunidad Garage 61**.
- Para cargar una vuelta: elegirla y pulsar **Usar esta referencia**.
- Con iRacing conectado, la comprobación del archivo también compara la
  vuelta con la sesión: **Circuito de la sesión** y **Coche de la sesión**.
  Si no coinciden salen en ámbar, pero la vuelta se puede usar igualmente:
  el programa recuerda el circuito para las próximas sesiones, y una vuelta
  de otro coche añade ese coche como compatible del tuyo (ver
  [Coches compatibles](#coches-compatibles)).
- La papelera borra del disco una vuelta guardada. La vuelta en uso no se
  puede borrar.
- **Abrir carpeta** abre la carpeta `reference_laps` en el Explorador de
  Windows.
- **Coches compatibles** abre la ventana del mismo nombre (ver
  [Coches compatibles](#coches-compatibles)).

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
| Verde | El mismo coche (o circuito) que la sesión de iRacing, o un coche compatible (lo dice al pasar por encima) |
| Rojo | Otro coche (o circuito): hay que cargar la vuelta buena |
| Gris | Sin comprobar: iRacing todavía no está conectado |

## Cargar la vuelta buena automáticamente

Con **Ajustes > Aplicación > Cargar automáticamente la vuelta de referencia**
activado (lo está por defecto), el programa comprueba la vuelta cargada al
conectarse a iRacing o al simular un archivo `.ibt`. Si la vuelta no es de
ese coche y circuito, el programa carga:

1. la última vuelta usada con ese coche y circuito, o
2. si no hay ninguna, la vuelta guardada más rápida de ese coche y circuito, o
3. si no hay ninguna vuelta de ese coche en ese circuito, la del primer coche
   compatible que tenga una allí (ver [Coches compatibles](#coches-compatibles)).

Si hay vueltas de varias configuraciones del mismo circuito, el programa
pregunta cuál se está conduciendo:

<img src="images/es/choose-layout.png" width="560" alt="Ventana ¿Qué configuración?">

El programa sabe la configuración exacta de cada sesión de iRacing (Spa
Endurance o Grand Prix Pits, Le Mans 24 Heures o Historic) y solo usa una
vuelta de esa configuración, nunca la de otra de longitud parecida.

Si no hay ninguna vuelta de ese coche y circuito (ni de un coche compatible), el asistente se para y
muestra «Carga una vuelta de referencia de este coche y circuito». Sigue
atento a iRacing: al cambiar de coche o de circuito, vuelve a elegir la
vuelta por sí solo.

### Cuando los nombres no coinciden

iRacing y Garage 61 a veces llaman de forma distinta a un coche o a un
circuito (por ejemplo, **Mazda MX-5 Cup** en iRacing y **Global Mazda MX-5
Cup** en Garage 61). Con la cuenta de Garage 61 conectada (**Ajustes >
Aplicación**), el programa los reconoce por su número de iRacing. Sin ella,
puede que no encuentre la vuelta por sí solo aunque esté guardada: hay que
cargarla una vez a mano con **Cargar…** con la sesión de iRacing abierta.
El programa recuerda el circuito y el coche queda como coche compatible,
así que desde entonces la vuelta se carga sola.

**Abrir la última vuelta de referencia al arrancar** (también en Ajustes >
Aplicación) carga la última vuelta usada cada vez que arranca el programa.

## Coches compatibles

<img src="images/es/compatible-cars.png" width="517" alt="Ventana Coches compatibles">

Un coche compatible es otro coche cuyas vueltas de referencia se usan
cuando no hay vuelta de tu coche en un circuito: por ejemplo, otro GT3 para
el tuyo. Donde tienes una vuelta de tu coche, la tuya va siempre primero.

Cada coche en carrera (el que conduces en iRacing) tiene su propia lista,
en orden de preferencia: en cada circuito se usa la vuelta del primer coche
compatible que tenga una allí.

- **Añadir**: cargar a mano una vuelta de otro coche con la sesión de
  iRacing abierta añade ese coche al final de la lista del tuyo. En la
  ventana, **Añadir compatible** añade uno a un coche, y **Añadir coche en
  carrera** empieza la lista de otro coche. No se ofrece un coche que ya
  está en la lista, ni el mismo vínculo al revés si ya existe.
- **Orden**: se arrastra un coche por sus tres rayitas para cambiarlo de
  sitio. Los números cambian mientras se arrastra, y el orden se guarda al
  soltarlo.
- **Quitar**: la papelera quita el vínculo. Las vueltas no se borran.
- Debajo de cada coche, en cuántos circuitos hay vueltas guardadas suyas
  (cuáles, al pasar por encima).
- Con muchos coches, arriba sale un buscador: deja los coches en carrera
  cuyo nombre, o el de alguno de sus compatibles, contiene lo escrito.

La ventana se abre desde **Coches compatibles** en **Cargar vuelta de
referencia** y desde **Ajustes > Aplicación > Vuelta de referencia > Coches
compatibles**.

Los puntos de frenada de otro coche de la misma clase suelen parecerse,
pero la presión de freno, el ABS, las marchas y el trail pueden cambiar: en
el análisis, parte de las diferencias puede venir del coche.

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
Para que vuelva a preguntar: **Ajustes > Aplicación > Restablecer las
respuestas a los nombres**. Para que no pregunte nunca: desactivar
**Preguntar por los nombres de curva**.

## Curvas que la referencia no frena

Cuando otras vueltas de referencia del mismo circuito frenan en una curva y
la cargada no (por ejemplo, una curva que un coche más rápido hace a fondo),
esa curva sale en gris en las zonas de frenada como **A fondo con este
coche**. No tiene aviso, ni grabación, ni análisis.
