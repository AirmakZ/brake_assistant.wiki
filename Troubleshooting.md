# Troubleshooting

## Installation

**Windows shows "Windows protected your PC".**
The installer is not digitally signed. Click **More info** and then **Run
anyway**. See [Installation](Installation#installing).

## Connection with iRacing

**The session card stays on "Looking for iRacing…".**
iRacing must be running and you must be in a session (not just in the iRacing
menus). The program connects automatically within a few seconds.

**The assistant stops with "Load a reference lap for this car and track".**
There is no saved reference lap for the session's car and track. Download one
from Garage 61 and load it. See [Reference laps](Reference-Laps).

**"The reference is from another track".**
The loaded reference lap is for a different track or layout. Load the right
one, or turn on **Settings > Basic > Load the reference lap automatically**.

## Alerts

**I hear nothing.**
- Check the volume in the header: it may be at 0 % or **Muted**.
- Check **Settings > Basic > Audio output** and click **Test**: you should
  hear "radio check".
- Check that the zone is turned on in [Braking zones](Braking-Zones).
- The out lap never has alerts. See
  [Voice alerts](Voice-Alerts#out-lap).

**The brake signal arrives too late or too early.**
Calibrate your reaction time. See
[Reaction time calibration](Reaction-Time-Calibration). With Bluetooth
headphones or speakers the delay is too high and varies: use a wired device.

**An alert says only "three, two, one, brake", or only "brake".**
The corner is too close to the previous one for the full alert. See
[Corners close together](Voice-Alerts#corners-close-together).

**An alert did not play and I heard "abnormal speed".**
You arrived at the zone at a speed very different from the reference. See
[Abnormal speed](Voice-Alerts#abnormal-speed).

**A voice I added is not in the list.**
It is missing a phrase or a file is not valid. The log says which one. See
[Voices](Voices#adding-your-own-voice).

## Analysis

**Data analysis is empty.**
No braking has been recorded yet with the loaded reference lap. Drive (or
simulate an `.ibt` in debug mode) and the brakings appear.

**Progress has no data.**
A reference lap must be loaded, and there must be saved sessions with the
same car and track. Check that **Settings > Advanced > Save brakings when
finished** is on.

**Progress shows sessions but no lap in the chart.**
A lap appears only when every braking zone of that lap was recorded. Laps
with an off-track or a reset in one zone are left out.

## The window

**The window does not fit on my screen.**
Set **Settings > Basic > Interface size** to a smaller value, or use
[compact mode](Compact-Mode).

## Anything else

**An alert or a braking zone behaves strangely on a track or with a car.**
Report it as a driving problem: the package lets the session be reproduced
exactly. Record the iRacing telemetry with **Alt+L** in the car so that the
package can include it. See
[Driving problem](About-and-Diagnostics#driving-problem).

**Any other problem.**
Report it as an application problem, with the diagnostic. See
[Application problem](About-and-Diagnostics#application-problem).
