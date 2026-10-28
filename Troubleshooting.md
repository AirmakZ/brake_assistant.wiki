**English** | [Español](Solución-de-problemas)

# Troubleshooting

## Installation

**Windows shows "Windows protected your PC".**
The installer is not digitally signed. Click **More info** and then **Run
anyway**. See [Installation](Installation#installing).

## Connection with iRacing

**The session card stays on "Looking for iRacing…".**
iRacing must be running with a session joined (the iRacing menus are not
enough). The program connects automatically within a few seconds.

**The assistant stops with "Load a reference lap for this car and track".**
There is no saved reference lap for the session's car and track. Download one
from Garage 61 and load it, or change to a car and track that have one: the
program chooses it by itself. See [Reference laps](Reference-Laps).

**The program does not find a saved lap of the same car and track.**
iRacing and Garage 61 may name the car or the track differently. Load the
lap by hand with **Load…** while the iRacing session is open: the program
remembers it for the next sessions. See
[Reference laps](Reference-Laps#when-the-names-do-not-match).

**"The reference is from another track".**
The loaded reference lap is for a different track or layout. Load the right
one, or turn on **Settings > Application > Load the reference lap automatically**.

## Garage 61

**After clicking Authorize, the browser cannot reach the page and the
program keeps waiting.**
The browser returns to the program through `127.0.0.1` on port 53682. A
firewall or antivirus may block it: allow Brake Assistant, or click
**Cancel** and try again. Meanwhile, the lap can be exported as CSV on
garage61.net and loaded in the **Local** tab.

**"Garage 61 has not given permission to read your driving data".**
**Read driving data visible to you** was switched off when authorizing.
Disconnect in **Settings > Application > Garage 61 account** and connect again,
leaving it switched on.

**The search finds no laps, or only my own.**
For now, the program can only access the user's own laps and those of their
teams on Garage 61. Also check the filters: season, setup, session type and
**Track conditions** (without an iRacing session, only dry laps).

**"Search limit: wait N s".**
Searches are limited and recover over time. Wait for the countdown; the
magnifier turns on again by itself.

## Alerts

**I hear nothing.**
- Check the volume in the header: it may be at 0 % or **Muted**.
- Check **Settings > Audio and voice > Audio output** and click **Test**: it should
  play "radio check".
- Check that the zone is turned on in [Braking zones](Braking-Zones).
- The out lap never has alerts. See
  [Voice alerts](Voice-Alerts#out-lap).

**The brake signal arrives too late or too early.**
Calibrate the reaction time. See
[Reaction time calibration](Reaction-Time-Calibration). With Bluetooth
headphones or speakers the delay is too high and varies: use a wired device.

**An alert says only "three, two, one, brake", or only "brake".**
The corner is too close to the previous one for the full alert. See
[Corners close together](Voice-Alerts#corners-close-together).

**An alert did not play and I heard "abnormal speed".**
The car arrived at the zone at a speed very different from the reference. See
[Abnormal speed](Voice-Alerts#abnormal-speed).

**A voice I added is not in the list.**
It is missing a phrase or a file is not valid. The log says which one. See
[Voices](Voices#adding-a-custom-voice).

**A voice I added does not show its language.**
Its folder has no `voice.toml` file, or the code in it is not valid (the log
says why). See [Voice language](Voices#voice-language).

## Analysis

**Data analysis is empty.**
No braking has been recorded yet with the loaded reference lap. Drive (or
simulate an `.ibt` in debug mode) and the brakings appear.

**Progress has no data.**
A reference lap must be loaded, and there must be saved sessions with the
same car and track. Check that **Settings > Application > Save brakings when
finished** is on.

**Progress shows sessions but no lap in the chart.**
A lap appears only when every braking zone of that lap was recorded. Laps
with an off-track or a reset in one zone are left out.

## The window

**The window does not fit on my screen.**
Set **Settings > Application > Interface size** to a smaller value, or use
[compact mode](Compact-Mode).

## Anything else

**An alert or a braking zone behaves strangely on a track or with a car.**
Report it as a driving problem: the package lets the session be reproduced
exactly. For the package to include the iRacing telemetry, it has to be
recorded while driving: with debug mode on, the program records it
automatically; without it, press **Alt+L** in the car. See
[Driving problem](About-and-Diagnostics#driving-problem).

**Any other problem.**
Report it as an application problem, with the diagnostic. See
[Application problem](About-and-Diagnostics#application-problem).
