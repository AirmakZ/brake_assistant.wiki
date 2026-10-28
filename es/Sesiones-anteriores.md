[English](Previous-Sessions) | **Español**

# Sesiones anteriores

Cuando acaba una sesión, el programa guarda la telemetría de cada frenada.
Cualquier sesión guardada se puede cargar más tarde para revisarla en
[Análisis de datos](Análisis-de-datos).

## Abrir una sesión anterior

Pulsar **Cargar sesión anterior** en la tarjeta **Análisis de datos**.

<img src="images/es/load-previous-session.png" width="960" alt="Ventana Cargar sesión anterior">

La lista muestra todas las sesiones guardadas con su fecha, circuito,
coche, número de vueltas y de frenadas, y la vuelta de referencia con la que
se grabaron. Se filtra por coche y por circuito con los dos desplegables
(escribiendo en la caja de arriba de cada lista se busca un coche o un
circuito). Al pulsar una sesión, se abre.

- La papelera borra del disco una sesión guardada.
- **Abrir carpeta** abre la carpeta donde se guardan las sesiones.

### Sesiones grabadas con otra vuelta de referencia

Si la sesión se grabó con otra vuelta de referencia del mismo coche y
circuito, el programa pregunta cómo verla:

- **Cargar su vuelta de referencia**: carga la vuelta con la que se grabó la
  sesión. Se queda cargada después.
- **Usar la actual**: mantiene la vuelta de referencia actual; las frenadas
  de la sesión se asignan a sus zonas por su posición en la pista.

Si la vuelta de referencia de la sesión ya no está guardada y la actual es
de otro coche o circuito, antes hay que cargar una vuelta de referencia de
ese coche y circuito.

## Mientras se ve una sesión anterior

El asistente está **en espera**: ni avisos ni grabación, aunque el coche se
mueva en iRacing. La tarjeta [Sesión de iRacing](Sesión-de-iRacing) muestra
la fecha de la sesión que se está viendo.

Para volver, pulsar el título de la tarjeta **Sesión de iRacing**. El
asistente vuelve a Live y se pone a grabar otra vez.

## Cuándo se guardan las sesiones

Una sesión se guarda cuando el asistente deja de grabar: al cerrar el
programa, cargar otra vuelta de referencia, abrir una sesión anterior o
empezar una simulación. Salir del coche o cerrar iRacing no termina la
sesión: al volver a pista, las frenadas se añaden a la misma sesión. Solo
se guardan las sesiones con al menos una zona de frenada completa.

El guardado se puede desactivar con **Ajustes > Aplicación > Guardar las
frenadas al terminar**. Sin sesiones guardadas, las sesiones anteriores y
[Progreso](Progreso) no tienen datos.
