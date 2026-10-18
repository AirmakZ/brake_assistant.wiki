**English** | [Español](Carpeta-de-datos)

# Data folder

Everything the program writes is kept in one folder, separate from the
program itself:

```
%APPDATA%\Brake Assistant
```

To open it, click **Open folder** in [About](About-and-Diagnostics).

## Contents

| Item | Contents |
|---|---|
| `user_settings.toml` | The [settings](Settings). |
| `reference_laps\` | Copies of the reference laps loaded. |
| `zone_recordings\` | Saved sessions: the telemetry of every braking. Used by [Previous sessions](Previous-Sessions) and [Progress](Progress). |
| `session_info\` | Session information sent by iRacing, when **Save iRacing session data** is on. |
| `logs\` | Daily log of the program. |
| `debug_logs\` | Full logs saved with **Save to disk** in the [session log](Debug-Mode#session-log). |
| `voices\` | [Custom voices](Voices#adding-a-custom-voice). |
| `zone_settings.json` | The choices made in each braking zone, per car and track. |
| `zone_names.json`, `track_turns.json` | Names of the zones and turns of each track. |
| `turn_guide_declined.json` | Tracks where the turn guide's names were declined. |
| `last_references.json` | The last reference lap used with each car and track. |
| `analysis_thresholds.json` | The [color thresholds](Color-Thresholds) profiles. |

The Garage 61 session is not kept in this folder but in the Windows
Credential Manager (as `BrakeAssistant/Garage61`). After moving to another
computer, connect the account again.

## Backing up

To make a backup, copy the whole folder. To restore it, close the program
and copy the folder back to the same place.

## Moving to another computer

Install the program on the new computer, start it once and close it. Then
replace its data folder with a copy of the old one.

## Uninstalling

When the program is uninstalled, the uninstaller asks whether to delete this
folder too. Answer **No** if the program will be installed again.
