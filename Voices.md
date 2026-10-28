**English** | [Español](Voces)

# Voices

The alerts and the race engineer announcements are spoken by a voice. The
program includes voices in English, Spanish and Catalan, and custom voices can
be added.

## Choosing a voice

<img src="images/settings-voice.png" width="604" alt="Voice settings">

Choose the voice in either of these places:

- **Settings > Audio and voice > Voice > Race engineer**. The speaker button next to it
  plays a sample.
- The **Voice** menu in the header of the main window.

Each voice shows the language it speaks next to its name, for example
**George (English)** or **Enric (Català)**.

Without a choice, the program uses the default voice for the interface
language. If that voice is not available, it uses another voice that speaks
the interface language (see [Voice language](#voice-language)).

To turn the voice off, use **Settings > Audio and voice > Voice**. The countdown and the
brake signal then play as beeps.

## Adding a custom voice

A voice is a folder with one `.wav` file for each phrase the program says.

1. Open the folder for custom voices with the **Folder** button next to
   **Race engineer** in Settings. It is
   `%APPDATA%\Brake Assistant\voices`.
2. Create a folder named `voices_<name>`, for example `voices_john`.
3. Put inside it one `.wav` file per phrase, named `<name>_<phrase>.wav`, for
   example `john_brake_50.wav`.
4. Optionally, add a `voice.toml` file with its language (see
   [Voice language](#voice-language)).
5. Restart the program. The voice appears in the list as "John", or as
   "John (English)" with its language.

The voice is offered only if it has every required phrase and every file is
valid. If something is missing or wrong, the voice is not offered and the
log says which file and why.

If a custom voice has the same name as one included with the program, the
custom one is used.

### Voice language

To show the language next to the name, put a `voice.toml` file in the voice
folder with this line:

```toml
language = "en"
```

- Use the ISO 639 code of the language: `en`, `es`, `ca`, `fr`, `de`…
- To name a regional variant, add the region: `en-GB` shows
  "British English".
- The language is shown in that language: "English", "Español", "Català".
- Lines that start with `#` are comments. The voices included with the
  program have their own `voice.toml`, which can be copied as an example.

Without the file the voice is still offered, with just its name. The same
happens if the code is not valid, and then the log says why.

The language also helps to choose the voice when none is chosen: if the
default voice for the interface language is missing, a voice that speaks
that language is used.

### Phrases

The file names are always the same, in any language. These are the phrases
of a voice in English:

| File suffix | Phrase |
|---|---|
| `brake_10` … `brake_100` (in steps of 10) | "Brake 10" … "Brake 100" |
| `trail_long`, `trail_short`, `trail_none` | "long trail", "short trail", "no trail" |
| `gear_0` | "Stay in gear" |
| `gear_1` … `gear_6` | "Down 1" … "Down 6" |
| `count_3`, `count_2`, `count_1` | "three", "two", "one" |
| `count_go` | "brake" (the brake signal) |
| `brake_soft` | "Soft brake" (optional) |
| `lift_small`, `lift_full` | "Small lift", "Full lift" (optional) |
| `lift_go` | "lift" (the signal of a lift; optional) |
| `power` | "power" (the throttle signal; optional) |
| `radio_check` | "radio check" |
| `abnormal_speed` | "abnormal speed" |
| `run_ended` | "run ended" |
| `clear_to_go` | "Pit exit is green. You're clear to go." |
| `calibration_start` | "calibration session" |
| `calibration_go` | "we are ready, we are starting calibration" |
| `calibration_box` | "calibration done, box box" |
| `calibration_pit_ready` | "Full throttle, and brake as I call it." (optional) |
| `calibration_pit_done` | "Calibration done." (optional) |
| `calibration_pit_throttle` | "You can go straight back on the throttle." (optional) |
| `warm_tyres` | "Remember, we need to warm up the tyres." (optional) |
| `last_warmup_lap` | "Last warm-up lap." (optional) |
| `alerts_start` | "Ready? Let's start." (optional) |

The phrases marked optional can be left out: the voice is still offered, and
those messages are simply not played.

Keep the phrases short. A file longer than these limits is ignored:

| Phrases | Maximum length |
|---|---|
| Countdown, brake signal and `lift_go` | 1 second |
| Braking information (brake, trail, gears, lifts) | 2 seconds |
| Race engineer announcements | 5 seconds |

### Rights

The origin of added voices, and the rights to use them, are the
responsibility of whoever adds them. In particular, do not use the voice of a real person, or a
voice generated from it, without their consent.
