**English** | [Español](Instalación)

# Installation

## Requirements

- Windows 10 or 11, 64-bit.
- iRacing.
- A [Garage 61](https://garage61.net) account (free) to download reference
  laps. The program does not include any reference lap.
- Wired headphones or speakers. Bluetooth and other wireless devices add
  too much delay for the brake signal to arrive on time.

## Installing

1. Download `BrakeAssistant-Setup-<version>.exe` from the
   [releases page](https://github.com/AirmakZ/brake_assistant/releases).
2. Run the installer. The installer is not digitally signed, so Windows may
   show **"Windows protected your PC"** with **"Unknown publisher"**. Click
   **More info** and then **Run anyway**.
3. Accept the licence and follow the steps.

The program is installed for the current Windows user only and does not
need administrator rights. It is placed in
`%LOCALAPPDATA%\Programs\Brake Assistant`.

When the installation finishes, the program opens the
[welcome window](First-Launch).

## Where the data is kept

The settings, reference laps, recorded sessions and logs are stored
separately from the program, in:

```
%APPDATA%\Brake Assistant
```

Updates replace the program folder but never touch this folder. See
[Data folder](Data-Folder) for its contents.

## Updating

When a new version is available, the program offers it on startup and can
download and install it. See [Updates](Updates).

## Uninstalling

Uninstall Brake Assistant from **Windows Settings > Apps > Installed apps**.
The uninstaller asks whether to delete the data folder as well. Answer
**No** if the program will be installed again: the settings, reference laps
and sessions will still be there.
