**English** | [Español](Ajustes)

# Settings

Open the settings with the **Settings** button in the header. Changes apply
straight away and are saved automatically; there is no Save button.

The window has three tabs, one per topic: **Application**, **Audio and voice**
and **Alerts**. Within each group, what is used every day comes first.

## Common controls

| Control | Description |
|---|---|
| **Search settings…** | Type a word to list the matching settings from all tabs. |
| **?** next to a setting | Shows its explanation. |
| ↺ at the end of a row | Returns that setting to its default value. |
| **Reset application** / **Reset audio and voice** / **Reset alerts** | Returns every setting of the tab to its default value, except the audio output, the languages, the theme and starting with Windows. |

## Application tab

<img src="images/settings-application.png" width="1240" alt="Settings, Application tab">

### Interface

| Setting | Description | Default |
|---|---|---|
| **Interface language** | Language of the window texts and the log messages: English or Spanish. | — |
| **Theme** | **System** (follows the Windows light or dark setting), **Light** or **Dark**. | System |
| **Interface size** | Scales the whole window, like the zoom of a web browser: 80 % to 125 %. **Automatic** is 100 %, or less if the window does not fit on the screen. Takes effect the next time the program starts. | Automatic |
| **Pause the window while driving** | In Live, while driving, the map, the chart, the speed and the brake are not updated, to save resources. The window catches up when the car stops. | Off |
| **Tutorial** | **Show tutorial** shows the main window tutorial again and, the next time they are opened, the Progress and Color thresholds tutorials. | — |

### System

| Setting | Description | Default |
|---|---|---|
| **Start with Windows** | Opens the program when you sign in to Windows. Only in the installed program. It can also be turned off in the Task Manager (**Startup apps**). | — |
| **Close to the system tray** | The window's X hides it in the system tray, next to the clock, and the assistant keeps running and playing the alerts. Click the icon to open the window again. To quit, right-click the icon and choose **Quit**. The first time, a Windows notification says so. | Off |
| **Start in the system tray** | Only with **Close to the system tray** on. The program always starts hidden in the system tray, without the window. If there is a new version, a notification next to the icon offers it. | Off |
| **Check for new versions on startup** | On startup, checks whether a new version exists and offers to install it. See [Updates](Updates). | On |

The tray icon shows the assistant's state with a dot in the center of the
disc: **gray** without iRacing, **amber** connected, **green** driving and
**red** when something leaves you without alerts (no reference lap for the car
and track, a lap from another track, no audio output or an unexpected error).
Muted, a red cross covers the whole icon. Hovering over it shows the state in a few
words.

Only one copy of the program runs at a time: opening it again shows the
window of the one already running.

### Reference lap

| Setting | Description | Default |
|---|---|---|
| **Garage 61 account** | The connected account and **Disconnect**. Without an account, **Connect** opens the **Garage 61 Community** tab of **Load reference lap**, which explains the connection. See [Reference laps](Reference-Laps#from-the-program-the-garage-61-community-tab). | — |
| **Open the last reference lap on startup** | Loads the last reference lap used when the program starts. | On |
| **Load the reference lap automatically** | When the session's car and track do not match the loaded reference lap, loads the right one. See [Reference laps](Reference-Laps#loading-the-right-lap-automatically). | On |
| **Compatible cars** | Cars whose reference laps are used when you have none of your car on that track. **Manage…** opens their window (see [Compatible cars](Reference-Laps#compatible-cars)). | — |
| **Ask for track turn names** | Offers the names of the included turn guide when loading a lap for a track that has no names yet. | On |
| **Reset turn names import decisions** | If the guide's names were declined on some tracks, asks again on all of them the next time they are loaded. Tracks with edited names keep them. | — |

### Data and debugging

| Setting | Description | Default |
|---|---|---|
| **Save brakings when finished** | Saves the telemetry of every braking when the session ends. [Previous sessions](Previous-Sessions) and [Progress](Progress) use these files. | On |
| **Save iRacing session data** | Saves the session information sent by iRacing (track, car, weather…) to the `session_info` folder. | On |
| **DEBUG MODE** | Logs the detail of every zone, shows the **Logs** button and the **Simulate** mode, and turns on saving the iRacing session data. See [Debug mode](Debug-Mode). | Off |
| **Record iRacing telemetry** | In debug mode, turns on iRacing's telemetry recording (`.ibt`) when the driver gets in the car and turns it off when they leave. Only when it is not already being recorded by hand. | On |

## Audio and voice tab

<img src="images/settings-audio-voice.png" width="1240" alt="Settings, Audio and voice tab">

### Audio

| Setting | Description | Default |
|---|---|---|
| **Audio output** | The device the alerts play on. **Test** plays "radio check" on it. **Windows default** follows the Windows default output. Use a wired device: Bluetooth and other wireless devices add too much delay. | Windows default |
| **Volume** | Volume of the voice and the beeps. | 100 % |
| **Beeps level vs voice** | Volume of the countdown and brake signal beeps, compared with the voice. The general **Volume** applies to both. | 60 % |
| **Compensate audio delay** | Plays each countdown sound early by the time it takes to reach the ears. | On |
| **Audio driver mode** | **Automatic** uses WASAPI (about 25 ms of delay) and, if it does not work, MME (about 93 ms). WASAPI, MME or DirectSound can also be forced. | Automatic |

### Volume shortcuts

**Volume up**, **Volume down**, **Mute** and **Volume step**. See
[Volume shortcuts](Volume-Shortcuts).

### Voice

| Setting | Description | Default |
|---|---|---|
| **Voice** | Turns the voice on or off. Without voice, the countdown and the brake and throttle signals play as beeps and there is no braking information. | On |
| **Race engineer** | The voice that speaks, with its language next to the name. The speaker button plays a sample. **Folder** opens the folder for custom voices. See [Voices](Voices). | — |
| **Race engineer announcements** | "radio check", "abnormal speed", "run ended", "clear to go" and the out lap messages. See [Voice alerts](Voice-Alerts#race-engineer-announcements). | On |
| **Delay before «clear to go»** | Seconds the car must be ready in the pit box before the announcement. | 2.0 s |

### Radio effect

| Setting | Description | Default |
|---|---|---|
| **Radio effect** | The voice sounds as if it came over the team radio. Best kept on: without it, the race engineer sounds like they are sitting in the passenger seat, and that takes all the fun out of it. | On |
| **Intensity** | How much the voice is distorted. | 0.35 |
| **Background static** | Level of the radio noise. 1.0 is normal. | 1.0 |

## Alerts tab

<img src="images/settings-alerts.png" width="1240" alt="Settings, Alerts tab">

### Brake signals

| Setting | Description | Default |
|---|---|---|
| **Reaction time** | Time from hearing the brake signal to pressing the brake, including the audio delay of the setup. **Calibrate** measures it. See [Reaction time calibration](Reaction-Time-Calibration). | 0.25 s |
| **What each alert says** | **BRAKE**, **TRAIL**, **GEAR**, **COUNTDOWN** and **THROTTLE** turn each part of the alert on or off in all zones. The choice made in each zone is kept. See [Braking zones](Braking-Zones#what-each-alert-says). | — |
| **Countdown** | **Voice** ("three, two, one") or **Beep**. | Voice |
| **Brake signal** | **Voice** ("brake") or **Beep**. | Voice |
| **Throttle signal** | **Voice** ("power") or **Beep**: the signal where the reference gets back on the throttle, with **THROTTLE** on. See [Voice alerts](Voice-Alerts#throttle-signal). | Voice |
| **Soft Braking Alerts** | Corners where the reference only touches the brake lightly but still loses speed. On, they are one more zone, with "soft brake" and the countdown, without trail or gears (on a gray background in the zones list and on the map); off, they are not zones: no alert and no analysis. See [Voice alerts](Voice-Alerts#soft-braking). | On |
| **Countdown on linked corners** | When an alert has no braking information (corners very close together, still braking…): on, the countdown plays; off, only the brake signal plays. A zone whose braking information was removed with its chips always keeps its countdown. | On |

### Lifting off

| Setting | Description | Default |
|---|---|---|
| **Lift Alerts** | Where the reference lifts off the throttle without braking. On, it is one more zone, with "Small lift" or "Full lift" (in blue in the zones list and on the map); off, it is not a zone: no alert. See [Voice alerts](Voice-Alerts#lift-alerts). | On |
| **Countdown on lifts** | On, "Small lift" or "Full lift" ahead, the countdown and "lift" at the point where the reference lifts off; off, "Small lift" or "Full lift" right at that point. | On |
| **Full lift below** | If the reference goes down to this throttle or less, it says "Full lift"; above, "Small lift". From 0 to 30 %. | 10 % |

### Delays and skips

| Setting | Description | Default |
|---|---|---|
| **Delay after releasing the brake** | The voice never talks during a braking. If an alert is due mid-braking, its braking information waits until the brake is released and this time passes. The countdown and the brake signal are never delayed. | 0.3 s |
| **Skip braking guidance at abnormal speed** | No alert when arriving at a zone at a speed very different from the reference (spin, off-track…). | On |
| **Maximum speed difference** | How much difference from the reference speed skips the alert. | 35 % |
| **Laps without alerts after the pits** | Complete laps without alerts after the out lap (the out lap never has alerts). | 0 |

## Where settings are stored

Settings are saved in `user_settings.toml`, in the
[data folder](Data-Folder).
