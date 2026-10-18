[English](Data-Analysis) | **Español**

# Análisis de datos

La tarjeta **Análisis de datos**, a la derecha de la ventana principal,
compara las frenadas del piloto con las de la vuelta de referencia. Tiene
dos partes:

- arriba, **una zona de frenada en detalle**: la gráfica de frenada y sus
  métricas;
- abajo, el **análisis de la sesión**: las mismas métricas para todas las
  zonas de la sesión, en una tabla.

Funciona con la sesión actual o con una
[sesión anterior](Sesiones-anteriores) cargada. Las frenadas aparecen en
cuanto se graban: una zona se puede revisar mientras la sesión sigue en
marcha.

## Una zona en detalle

<img src="images/es/braking-chart.png" width="560" alt="Gráfica de frenada y métricas de una zona">

### Barra de herramientas

| Control | Descripción |
|---|---|
| **Cargar sesión anterior** | Abre una sesión ya conducida. Ver [Sesiones anteriores](Sesiones-anteriores). |
| **Progreso** | Abre la ventana [Progreso](Progreso), con la evolución entre sesiones. |
| Selector de vuelta (izquierda) | La vuelta que se muestra. La lista muestra cada vuelta con su tiempo (**Sin tiempo** si iRacing no la cronometró). La vuelta rápida válida (cronometrada, sin incidentes, sin salirse de la pista y sin pasar por el pit) sale en magenta con un cronómetro. Con **Persistencia** activada, se eligen varias vueltas con las casillas; el selector muestra entonces **Todas** o **Selección**. |
| Selector de zona (centro) | La zona de frenada que se muestra. También se selecciona pulsando una zona en el [mapa del circuito](Mapa-del-circuito) o una fila de las tablas. |
| **Gas** | Añade a la gráfica el gas de la referencia y el de la sesión. |
| **Marchas** | Añade a la gráfica la marcha de la referencia y la de la sesión. |

### Gráfica de frenada

La gráfica muestra la presión de freno (0–100 %) frente a la distancia en
metros:

- **línea azul discontinua**: la vuelta de referencia;
- **línea naranja**: la frenada en la vuelta elegida;
- **línea magenta**: con **Persistencia**, la vuelta rápida válida, por
  encima de las demás.

El tramo que se ve empieza poco antes del punto de frenada de la referencia
y acaba poco antes de la zona siguiente, así que incluye la frenada, la
salida de la curva y la recta.

| Opción | Descripción |
|---|---|
| **Persistencia** | Superpone todas las frenadas de la zona en las vueltas elegidas, como un osciloscopio. Sirve para ver la constancia. La vuelta rápida válida, si está elegida, sale en magenta por encima. |
| **Centrar frenada** | Con **Gas** a la vista, mantiene la escala de la frenada: el gas que no cabe se corta. |

## Análisis de la sesión

La tabla de abajo de la tarjeta muestra todas las zonas de frenada de la
sesión de un vistazo, cada fila al lado de la misma zona en
[Zonas de frenada](Zonas-de-frenada).

<img src="images/es/session-analysis.png" width="560" alt="Tabla del análisis de la sesión">

## Métricas

Las mismas métricas salen debajo de la gráfica, para la zona elegida, y en
la tabla del análisis de la sesión, para todas las zonas. Debajo de la
gráfica, con varias vueltas elegidas, muestran la media; en la tabla, cada
valor es la media de las frenadas de la zona en la sesión.

| Métrica | Descripción |
|---|---|
| **Reacción** | Tiempo desde que suena el aviso de frenada hasta que empieza la frenada. Comparado con el tiempo de reacción configurado: **Pronto** o **Tarde**. |
| **Punto** | Dónde empieza la frenada comparado con la referencia, en metros: **Pronto** (negativo) o **Tarde** (positivo). |
| **Ataque** | Lo rápido que se pisa el freno, comparado con la referencia: ×1 es igual, ×2 el doble de rápido. **Rápido** o **Lento**. |
| **Pico** | Presión máxima de freno, con una palabra para la diferencia con la referencia: **Flojo**, **Fuerte**, **Muy flojo**, **Muy fuerte**. |
| **Trail** | Segundos soltando el freno, desde que baja de una parte del pico hasta que se suelta: **Corto**, **Largo**, **Muy corto**, **Muy largo**. |
| **Mín.** | Velocidad mínima en la curva comparada con la referencia: **Rápido** o **Lento**. |
| **Tiempo** | Tiempo **perdido** (+) o **ganado** (−) frente a la referencia, en el tramo que se ve en la gráfica. |

El color de cada métrica depende de lo lejos que está de la referencia,
según los [umbrales de color](Umbrales-de-color):

| Color | Qué significa |
|---|---|
| Verde | Cerca de la referencia: bien. La palabra de debajo dice **Bien**. |
| Ámbar | Se puede mejorar. |
| Rojo | Para trabajarlo. |

Al pasar el ratón por encima de una métrica se ven los valores exactos y
cómo se mide.

### Cuando falta una métrica

| Texto | Qué significa |
|---|---|
| Aún no hay frenadas grabadas en esta zona | La sesión todavía no ha pasado por esta zona. |
| En esta vuelta no se grabó esta frenada | La vuelta elegida no tiene frenada en esta zona (por ejemplo, tras un reset). |
| Aún no hay frenadas con aviso de frenada grabado en esta zona | La **Reacción** necesita un aviso con aviso de frenada; las zonas desactivadas no lo tienen. |
| omitida por velocidad | En esta vuelta se omitió el aviso por [velocidad anormal](Avisos-por-voz#velocidad-anormal). |

## Usar la tabla del análisis de la sesión

### Leer la tabla

Cada fila es una zona de frenada y cada columna una de las
[métricas](#métricas) de arriba: **Reacción**, **Punto**, **Ataque**,
**Pico**, **Trail**, **Mín.** y **Tiempo**, con los mismos colores verde,
ámbar y rojo.

Al pasar el ratón por encima de un valor se ven el número de vueltas, el
rango de valores y el valor de la referencia. Al pulsar una fila, esa zona
pasa a la gráfica.

### Decidir por dónde empezar

Lo primero, las zonas con la columna **Tiempo** en rojo: es donde más
tiempo se pierde. Después, las otras columnas de la misma fila dan la
causa, por ejemplo un punto de frenada demasiado pronto o una velocidad
mínima demasiado baja, y la zona abierta en la gráfica lo muestra.

### Perfil de umbrales

Encima de la tabla:

| Control | Descripción |
|---|---|
| Selector de perfil | El perfil de [umbrales de color](Umbrales-de-color) que se usa para los colores. El perfil elegido se recuerda para cada coche. |
| Botón de umbrales | Abre la ventana [Umbrales de color](Umbrales-de-color) para ajustar el perfil. |
| Etiqueta de la sesión | Qué sesión se muestra: **Sesión actual**, o **Sesión del** día que sea al ver una [sesión anterior](Sesiones-anteriores). |
