**English** | [Español](Sesión-de-iRacing)

# iRacing session

The **iRacing session** card shows the connection with iRacing, the state of
the assistant and the live data.

<img src="images/session-card.png" width="360" alt="iRacing session card">

## Connection steps

The three chips at the top show how far the session has progressed:

| Chip | Lit when |
|---|---|
| **CONNECTION** | The program is connected to iRacing (red while it is not). |
| **IN THE CAR** | The driver is in the car. |
| **DRIVING** | The car is on track. |

The line below gives the current state. The most common ones are:

| State | Meaning |
|---|---|
| Looking for iRacing… open it and join a session | iRacing is not running, or no session is joined. |
| Waiting for you to get in the car | Connected, in the garage or the menus. |
| In the car, stationary | In the car, not moving yet. |
| Alerts active · lap *n* | Driving: every braking zone has its alert. |
| Lap *n* (out lap) | Out lap after leaving the pits: no alerts. |
| Off track: alerts paused | The driver left the car or went back to the garage. Alerts resume back on track. |
| Connection lost: waiting for iRacing | iRacing closed or the connection was lost. The program reconnects automatically. |
| The reference is from another track: load one for this track | The loaded reference lap does not match the session. |
| Load a reference lap for this car and track | There is no reference lap for this combination. See [Reference laps](Reference-Laps). |
| Calibration · … | A [reaction time calibration](Reaction-Time-Calibration) is in progress. |

## Track, car and live data

Below the state, the card shows the track and the car reported by iRacing,
and while driving:

- the speed;
- the brake and throttle bars;
- the current gear.

## Live and Simulate

In **Live** mode (the normal mode), the program reads the telemetry from
iRacing in real time.

In [debug mode](Debug-Mode), a **Live / Simulate** selector appears at the
top of the card. **Simulate** replays a telemetry file recorded by iRacing
(`.ibt`) as if driving: the alerts play and the brakings are
recorded.

<img src="images/session-card-debug.png" width="360" alt="iRacing session card in debug mode">

While simulating, the card shows the file being replayed, a progress bar and
these controls:

| Control | Action |
|---|---|
| **Pause** / **Resume** | Holds the simulation at the current point, or carries on from there. |
| **Lap −** | Goes to the start of the previous lap (on the first lap, to the start of the current one). |
| **Lap +** | Goes to the start of the next lap. |

See [Debug mode and Simulate](Debug-Mode).

## Viewing a previous session

While viewing a [previous session](Previous-Sessions), the assistant is on
hold: it gives no alerts and records nothing, even if the car is moving. The
card shows the date of the session being viewed. Click the card's title,
**iRacing session**, to go back to Live and start recording again.
