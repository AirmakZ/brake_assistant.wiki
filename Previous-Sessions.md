**English** | [Español](Sesiones-anteriores)

# Previous sessions

When a session ends, the program saves the telemetry of every braking. Any
saved session can be loaded later to review it in
[Data analysis](Data-Analysis).

## Opening a previous session

Click **Load previous session** on the **Data analysis** card.

<img src="images/load-previous-session.png" width="960" alt="Load previous session window">

The list shows every saved session with its date, track, car, number of laps
and brakings, and the reference lap it was recorded with. Filter it by car
and by track with the two drop-down lists (type in the box at the top of
each list to find a car or track). Click a session to open it.

- The bin icon deletes a saved session from disk.
- **Open folder** opens the folder where sessions are saved.

### Sessions recorded with another reference lap

If the session was recorded with a different reference lap of the same car
and track, the program asks how to view it:

- **Load its reference lap**: loads the lap the session was recorded with.
  It stays loaded afterwards.
- **Use the current one**: keeps the current reference lap; the session's
  brakings are matched to its zones by their position on the track.

If the session's reference lap is no longer saved and the current one is for
a different car or track, first load a reference lap for that car and track.

## While viewing a previous session

The assistant is **on hold**: no alerts and no recording, even if the car is
moving in iRacing. The [iRacing session](iRacing-Session) card shows the
date of the session being viewed.

To go back, click the title of the **iRacing session** card. The assistant
returns to Live and starts recording again.

## When sessions are saved

A session is saved when the assistant stops recording: when the program is
closed, another reference lap is loaded, a previous session is opened or a
simulation starts. Leaving the car or closing iRacing does not end the
session: if the car goes back on track, the brakings are added to the same session. Only
sessions with at least one complete braking zone are saved.

Saving can be turned off with **Settings > Application > Save brakings when
finished**. Without saved sessions, previous sessions and [Progress](Progress)
have no data.
