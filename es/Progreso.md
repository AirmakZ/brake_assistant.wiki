[English](Progress) | **Español**

# Progreso

La ventana **Progreso** muestra la evolución sesión a sesión con el coche y
el circuito de la vuelta de referencia cargada. Todas las sesiones se
comparan con esa vuelta de referencia, también las grabadas con otra vuelta
del mismo coche y circuito.

Se abre con el botón **Progreso** de la tarjeta **Análisis de datos**. Tiene
que haber una vuelta de referencia cargada. La primera vez puede tardar
unos segundos en leer todas las sesiones guardadas.

<img src="images/es/progress.png" width="1340" alt="Ventana Progreso">

## Fechas

Arriba a la derecha, **Desde** y **Hasta** eligen el rango de sesiones que
comparar. En el calendario se marcan los días con sesiones guardadas. Junto
a las fechas se ve cuántas sesiones hay en el rango.

## Diferencia con la referencia

La gráfica de arriba a la izquierda muestra, para cada sesión, la diferencia
con el tiempo de la vuelta de referencia:

| Línea | Qué significa |
|---|---|
| **Mejor vuelta** (continua) | La mejor vuelta completa de la sesión. |
| **Vuelta típica** (discontinua) | La mediana de las vueltas completas. |
| **Constancia** (banda) | El espacio entre las dos. Cuanto más estrecha la banda, más constancia. |

Una vuelta cuenta como completa cuando se grabaron todas sus zonas de
frenada. Debajo de cada fecha se ve cuántas vueltas tuvo la sesión.

Las líneas verticales discontinuas y los tiempos de vueltas de referencia
anteriores marcan dónde se cambió de vuelta de referencia: ver
[Cambiar de vuelta de referencia](#cambiar-de-vuelta-de-referencia).

## Resumen

| Dato | Descripción |
|---|---|
| **Mejor vuelta** | La mejor vuelta del rango elegido, con su fecha, su diferencia con la referencia y la mejora desde la primera sesión. |
| **Vuelta típica** | La vuelta típica de la última sesión, y el valor de antes. |
| **Constancia (frenada)** | Cuánto varía el punto de frenada de una vuelta a otra, en metros (mediana de las curvas). |
| **Reacción a la voz** | La mediana del tiempo de reacción al aviso de frenada. |
| **Siguiente objetivo** | La curva donde más tiempo se pierde por vuelta y el motivo principal, por ejemplo «Sueltas el freno 2.0 s más tarde.» |

## Por curva

La tabla muestra el tiempo perdido por vuelta en cada curva (mediana),
sesión a sesión, coloreado con los [umbrales de color](Umbrales-de-color).
La columna **Tendencia** compara las últimas sesiones con las anteriores: ▼
quiere decir que se pierde menos tiempo que antes.

Las dos filas de abajo muestran, por sesión, la **Constancia** (± m) y la
**Reacción a la voz** (s).

Al pulsar una curva, su evolución sale debajo. El icono de la gráfica al
final de cada fila abre todas las frenadas de esa curva en las sesiones
elegidas, una encima de otra, con sus métricas medias.

## Evolución de la zona

Para la curva elegida, cuatro gráficas pequeñas muestran la evolución del
**Punto de frenada**, el **Pico**, el **Trail** y la **Velocidad mínima**,
como la media de cada sesión frente a la referencia (la línea discontinua).
La banda muestra la dispersión entre vueltas.

Debajo de cada gráfica, una palabra resume la tendencia:

| Palabra | Qué significa |
|---|---|
| **en el sitio** | Ya está cerca de la referencia. |
| **mejorando** | Se acerca a la referencia. |
| **estancada** | No se acerca. |

## Cambiar de vuelta de referencia

A medida que se gana ritmo, lo normal es pasar a una vuelta de referencia
más rápida. Progreso sigue midiendo cada sesión frente a la vuelta de
referencia cargada ahora, para que la evolución siga siendo comparable, y
marca dónde se cambió:

| Marca | Dónde | Qué significa |
|---|---|---|
| Línea vertical discontinua | **Diferencia con la referencia**, **Por curva** y **Evolución de la zona** | Desde esta sesión se condujo con otra vuelta de referencia. En la primera gráfica, su tiempo sale arriba: «nueva ref. 1:48.142». |
| Línea horizontal discontinua | **Diferencia con la referencia** | El tiempo de una referencia anterior comparado con la cargada, durante las sesiones conducidas con ella, por ejemplo «+1.98 s · ref. Erik Brandt». Muestra el objetivo de entonces. |

Al pasar el ratón por encima de una sesión en **Diferencia con la
referencia** o de una fecha en **Por curva** se ve con qué vuelta de
referencia se grabó.
