**English** | [Español](Voces)

# Voices

The alerts and the race engineer announcements are spoken by a voice. The
program includes voices in English and in Spanish, and custom voices can be
added.

## Choosing a voice

<img src="images/settings-voice.png" width="558" alt="Voice settings">

Choose the voice in either of these places:

- **Settings > Basic > Voice > Race engineer**. The speaker button next to it
  plays a sample.
- The **Voice** menu in the header of the main window.

Without a choice, the program uses the default voice for the interface
language.

To turn the voice off, use **Settings > Basic > Voice**. The countdown and the
brake signal then play as beeps.

## Adding a custom voice

A voice is a folder with one `.wav` file for each phrase the program says.

1. Open the folder for custom voices with the **Folder** button next to
   **Race engineer** in Settings. It is
   `%APPDATA%\Brake Assistant\voices`.
2. Create a folder named `voices_<name>`, for example `voices_john`.
3. Put inside it one `.wav` file per phrase, named `<name>_<phrase>.wav`, for
   example `john_brake_50.wav`.
4. Restart the program. The voice appears in the list as "John".

The voice is offered only if it has every required phrase and every file is
valid. If something is missing or wrong, the voice is not offered and the
log says which file and why.

If a custom voice has the same name as one included with the program, the
custom one is used.

### Phrases

| File suffix | Phrase |
|---|---|
| `brake_10` … `brake_100` (in steps of 10) | "Brake 10" … "Brake 100" |
| `trail_long`, `trail_short`, `trail_none` | "long trail", "short trail", "no trail" |
| `gear_0` | "Stay in gear" |
| `gear_1` … `gear_6` | "Down 1" … "Down 6" |
| `count_3`, `count_2`, `count_1` | "three", "two", "one" |
| `count_go` | "brake" (the brake signal) |
| `radio_check` | "radio check" |
| `abnormal_speed` | "abnormal speed" |
| `run_ended` | "run ended" |
| `clear_to_go` | "Pit exit is green. You're clear to go." |
| `calibration_start` | "calibration session" |
| `calibration_go` | "we are ready, we are starting calibration" |
| `calibration_box` | "calibration done, box box" |
| `warm_tyres` | "Remember, we need to warm up the tyres." (optional) |
| `last_warmup_lap` | "Last warm-up lap." (optional) |
| `alerts_start` | "Ready? Let's start." (optional) |

The phrases marked optional can be left out: the voice is still offered, and
those messages are simply not played.

Keep the phrases short. A file longer than these limits is ignored:

| Phrases | Maximum length |
|---|---|
| Countdown and brake signal | 1 second |
| Braking information (brake, trail, gears) | 2 seconds |
| Race engineer announcements | 5 seconds |

### Rights

The origin of added voices, and the rights to use them, are the
responsibility of whoever adds them. In particular, do not use the voice of a real person, or a
voice generated from it, without their consent.
