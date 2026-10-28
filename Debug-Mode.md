**English** | [Español](Modo-debug)

# Debug mode and Simulate

Debug mode adds tools to adapt the alerts to a track and a car without
driving, and to see in detail what the assistant does. Turn it on in
**Settings > Application > DEBUG MODE**.

With debug mode on:

- the **Logs** button appears in the header;
- the **Live / Simulate** selector appears on the
  [iRacing session](iRacing-Session) card;
- the log records the detail of every zone, including the precision of every
  alert;
- the iRacing session data is saved (see
  [Data folder](Data-Folder));
- if **Record iRacing telemetry** is on, the iRacing telemetry is recorded
  (see below).

<img src="images/header-debug.png" width="1482" alt="Header in debug mode">

## Simulating a recorded session

**Simulate** replays a telemetry file recorded by iRacing (`.ibt`) in real
time, as if driving: the alerts play and the brakings are recorded, so the
alerts of a track can be heard or settings tested without going on track.

1. On the [iRacing session](iRacing-Session) card, click **Simulate**.
2. Drop an `.ibt` file onto the window, click **Browse…**, or click one of
   the recent files.
3. Click **Simulate**.

<img src="images/simulate.png" width="580" alt="Simulate a recorded session window">

With **Settings > Application > Load the reference lap automatically** on (the
default), any file can be simulated as long as there is a reference lap for
its car and track: the program loads it when the simulation starts. A file
without a reference lap for its car and track is marked "✕ other track" and
cannot be simulated.

With that setting off, only files from the track of the loaded reference lap
can be simulated.

During the simulation, use **Pause** / **Resume** and **Lap −** / **Lap +**
on the session card. Click **Live** to stop the simulation and go back to
Live mode.

When debug mode is turned off, a simulation in progress stops and the program
returns to Live.

## Recording telemetry in iRacing

iRacing saves its telemetry in `.ibt` files, in
`Documents\iRacing\telemetry`. Each file name contains the car, the track
and the date, for example `porsche9922cup_monza full 2026-09-21
17-53-17.ibt`.

There are three ways to record:

- press **Alt+L** once in the car (a red light and the word
  "telemetry" appear on the iRacing screen);
- turn on automatic recording in the iRacing options;
- in debug mode, leave **Settings > Application > Record iRacing telemetry** on:
  the program turns iRacing's recording on when the driver gets in the car
  and off when they leave. If telemetry is already being recorded by hand,
  the program does not touch it.

Each file takes 20 to 65 MB per session.

## Session log

The **Logs** button opens the session log, with every message of the
program since it started.

<img src="images/log.png" width="1120" alt="Session log">

The title shows the number of messages and, if any, the number of warnings.

| Control | Action |
|---|---|
| **Save to disk** | Also saves every message to the `debug_logs` folder while it is on. |
| **Open folder** | Opens the `debug_logs` folder. |

The program always keeps a daily log in the `logs` folder, with or without
debug mode. See [Reporting a problem](About-and-Diagnostics#reporting-a-problem) to send it
with a problem report.
