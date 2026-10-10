[English](Color-Thresholds) | **Español**

# Umbrales de color

Los umbrales de color deciden cuándo una métrica sale en verde, ámbar o
rojo en [Análisis de datos](Análisis-de-datos), tanto en las métricas de la
zona como en la tabla del análisis de la sesión: cuánto se puede alejar
cada métrica de la referencia.

La ventana se abre con el botón de umbrales (el icono de los deslizadores)
encima de la [tabla del análisis de la sesión](Análisis-de-datos#análisis-de-la-sesión).

<img src="images/es/color-thresholds.png" width="620" alt="Ventana Umbrales de color">

## Perfiles

Un perfil es un juego completo de umbrales. El perfil **Default** existe
siempre y no se puede renombrar ni borrar.

| Botón | Acción |
|---|---|
| **Duplicar…** | Crea una copia del perfil actual, con sus tres niveles de exigencia y sus ajustes. Pide un nombre, por ejemplo el tipo de coche con el que se va a usar. |
| **Renombrar…** | Cambia el nombre del perfil. |
| **Borrar** | Borra el perfil. |

El perfil que se usa se elige en el selector de perfil de encima de la
tabla del análisis de la sesión. La elección se recuerda para cada coche,
así que se puede tener, por ejemplo, un perfil más exigente para un coche
que para otro.

## Niveles de exigencia

Cada perfil tiene tres niveles: **Permisivo**, **Normal** y **Estricto**.
Sirven para subir el listón a medida que se mejora. Cada nivel guarda sus
propios umbrales: cambiar uno no afecta a los otros.

**Restaurar** devuelve todos los umbrales del nivel elegido a su valor por
defecto.

## Ajustar un umbral

Cada métrica tiene una barra:

- El centro (línea discontinua) es el valor de la referencia.
- La banda verde es el rango que sale en verde; las bandas ámbar, el rango
  que sale en ámbar. Todo lo de fuera, en rojo.
- Los puntos son las frenadas de la sesión actual, para ver cómo las
  colorearía un cambio. Las cuentas de la derecha («10 en verde, 14 en
  ámbar, 5 en rojo») se actualizan al mover los límites.

Los límites se cambian arrastrando los marcadores verdes o ámbar. Los
valores de encima de la barra muestran los límites actuales.

| Métrica | Se mide como |
|---|---|
| **Reacción** | Diferencia con el tiempo de reacción configurado, en segundos. |
| **Punto de frenada** | Metros antes o después del punto de frenada de la referencia. |
| **Ataque** | Lo rápido que se pisa el freno comparado con la referencia: 25 % quiere decir de ×0,75 a ×1,25. |
| **Pico** | Puntos porcentuales de presión máxima de freno por encima o por debajo de la referencia. |
| **Trail** | Segundos soltando el freno, más o menos que la referencia. |
| **Velocidad mínima** | Velocidad mínima en la curva, más rápida o más lenta que la de la referencia. |
| **Tiempo** | Segundos perdidos frente a la referencia. Ganar tiempo siempre sale en verde. |

**Guardar** se queda con los cambios y **Cancelar** los descarta.
