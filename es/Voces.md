[English](Voices) | **Español**

# Voces

Los avisos y los anuncios del ingeniero de pista los dice una voz. El
programa trae voces en inglés, español y catalán, y se pueden añadir otras.

## Elegir una voz

<img src="images/es/settings-voice.png" width="604" alt="Ajustes de la voz">

La voz se elige en cualquiera de estos dos sitios:

- **Ajustes > Audio y voz > Voz > Ingeniero de pista**. El botón del altavoz de
  al lado hace sonar una muestra.
- El menú **Voz** de la cabecera de la ventana principal.

Cada voz muestra junto a su nombre el idioma en que habla, por ejemplo
**Paco (Español)** o **Enric (Català)**.

Si no se elige ninguna, el programa usa la voz por defecto del idioma de la
interfaz. Si esa voz no está, usa otra que hable el idioma de la interfaz
(ver [Idioma de la voz](#idioma-de-la-voz)).

La voz se desactiva con **Ajustes > Audio y voz > Voz**. Entonces la cuenta atrás
y el aviso de frenada suenan como pitidos.

## Añadir una voz propia

Una voz es una carpeta con un archivo `.wav` por cada frase que dice el
programa.

1. Abrir la carpeta de las voces propias con el botón **Carpeta** junto a
   **Ingeniero de pista** en Ajustes. Es
   `%APPDATA%\Brake Assistant\voices`.
2. Crear una carpeta llamada `voices_<nombre>`, por ejemplo `voices_juan`.
3. Meter dentro un archivo `.wav` por frase, llamado `<nombre>_<frase>.wav`,
   por ejemplo `juan_brake_50.wav`.
4. Si se quiere, añadir un archivo `voice.toml` con su idioma (ver
   [Idioma de la voz](#idioma-de-la-voz)).
5. Volver a arrancar el programa. La voz sale en la lista como «Juan», o
   como «Juan (Español)» con su idioma.

La voz solo se ofrece si tiene todas las frases obligatorias y todos los
archivos son válidos. Si falta algo o algo está mal, la voz no se ofrece y
el registro dice qué archivo y por qué.

Si una voz propia se llama igual que una de las que trae el programa, se
usa la propia.

### Idioma de la voz

Para que se vea el idioma junto al nombre, se pone en la carpeta de la voz
un archivo `voice.toml` con esta línea:

```toml
language = "es"
```

- Se usa el código ISO 639 del idioma: `es`, `en`, `ca`, `fr`, `de`…
- Para indicar una variante regional, se añade la región: `en-GB` se
  muestra como «British English».
- El idioma se muestra en ese mismo idioma: «English», «Español», «Català».
- Las líneas que empiezan por `#` son comentarios. Las voces que trae el
  programa tienen su propio `voice.toml`, que se puede copiar como ejemplo.

Sin el archivo la voz se sigue ofreciendo, solo con su nombre. Lo mismo pasa
si el código no es válido, y entonces el registro dice por qué.

El idioma también sirve para elegir la voz cuando no se ha elegido ninguna:
si falta la voz por defecto del idioma de la interfaz, se usa una que hable
ese idioma.

### Frases

Los nombres de los archivos son siempre los mismos, en cualquier idioma.
Estas son las frases de una voz en español:

| Final del archivo | Frase |
|---|---|
| `brake_10` … `brake_100` (de 10 en 10) | «Freno 10» … «Freno 100» |
| `trail_long`, `trail_short`, `trail_none` | «trail largo», «trail corto», «sin trail» |
| `gear_0` | «No bajes» |
| `gear_1` … `gear_6` | «Baja 1» … «Baja 6» |
| `count_3`, `count_2`, `count_1` | «tres», «dos», «uno» |
| `count_go` | «ya» (el aviso de frenada) |
| `brake_soft` | «Freno suave» (opcional) |
| `lift_small`, `lift_full` | «Levanta un poco», «Levanta todo» (opcional) |
| `lift_go` | «levanta» (el aviso de una levantada; opcional) |
| `power` | «gas» (el aviso de gas; opcional) |
| `radio_check` | «prueba de radio» |
| `abnormal_speed` | «velocidad anormal» |
| `run_ended` | «fin de la tanda» |
| `clear_to_go` | «El pit está abierto. Puedes salir.» |
| `calibration_start` | «sesión de calibración» |
| `calibration_go` | «atentos, empezamos a calibrar» |
| `calibration_box` | «calibración terminada, a boxes» |
| `calibration_pit_ready` | «Acelera a fondo y frena como te diga al oír el ya.» (opcional) |
| `calibration_pit_done` | «Calibración terminada.» (opcional) |
| `calibration_pit_throttle` | «Puedes volver a acelerar directamente.» (opcional) |
| `warm_tyres` | «Recuerda, tenemos que calentar gomas.» (opcional) |
| `last_warmup_lap` | «Última vuelta de calentamiento.» (opcional) |
| `alerts_start` | «¿Preparado? Empezamos.» (opcional) |

Las frases marcadas como opcionales se pueden dejar fuera: la voz se sigue
ofreciendo, y esos mensajes simplemente no suenan.

Las frases tienen que ser cortas. Un archivo más largo que estos límites se
ignora:

| Frases | Duración máxima |
|---|---|
| Cuenta atrás, aviso de frenada y `lift_go` | 1 segundo |
| Información de frenada (freno, trail, marchas, levantadas) | 2 segundos |
| Anuncios del ingeniero de pista | 5 segundos |

### Derechos

El origen de las voces añadidas, y los derechos para usarlas, son
responsabilidad de quien las añade. En particular, no se debe usar la voz de
una persona real, ni una voz generada a partir de ella, sin su
consentimiento.
