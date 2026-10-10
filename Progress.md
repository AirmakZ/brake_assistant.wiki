**English** | [Español](Progreso)

# Progress

The **Progress** window shows the evolution session by session with the
car and track of the loaded reference lap. All sessions are compared with
that reference lap, including those recorded with another lap of the same
car and track.

Open it with the **Progress** button on the **Data analysis** card. A
reference lap must be loaded. The first time, it may take a few seconds to
read all the saved sessions.

<img src="images/progress.png" width="1340" alt="Progress window">

## Dates

At the top right, **From** and **To** select the range of sessions to
compare. Days with saved sessions are marked in the calendar. The number of
sessions in the range is shown next to the dates.

## Difference from the reference

The chart at the top left shows, for each session, the difference from the
reference lap time:

| Line | Meaning |
|---|---|
| **Best lap** (solid) | The best complete lap of the session. |
| **Typical lap** (dashed) | The median of the complete laps. |
| **Consistency** (band) | The space between the two. The narrower the band, the more consistent the driving. |

A lap counts as complete when every braking zone of the lap was recorded.
Under each date is the number of laps the session had.

Vertical dashed lines and the times of earlier reference laps mark where the
reference lap changed: see [Changing the reference lap](#changing-the-reference-lap).

## Summary

| Item | Description |
|---|---|
| **Best lap** | The best lap in the selected range, with its date, its difference from the reference and the improvement since the first session. |
| **Typical lap** | The typical lap of the last session, and the value before. |
| **Consistency (braking point)** | How much the braking point varies from lap to lap, in metres (median of the corners). |
| **Reaction to the voice** | The median reaction time to the brake signal. |
| **Next goal** | The corner where the most time is lost per lap, and the main reason, for example "You release the brake 2.0 s later." |

## By corner

The table shows the time lost per lap in each corner (median), session by
session, coloured with the [color thresholds](Color-Thresholds). The
**Trend** column compares the latest sessions with the earlier ones: ▼ means
less time lost than before.

The two rows at the bottom show, per session, the **Consistency** (± m)
and the **Reaction to the voice** (s).

Click a corner to see its evolution below. The chart icon at the end of
each row opens all the brakings of that corner in the selected sessions, one
on top of the other, with their average metrics.

## Zone evolution

For the selected corner, four small charts show the evolution of the
**Braking point**, **Peak**, **Trail** and **Minimum speed**, as the average
of each session against the reference (the dashed line). The band shows the
spread between laps.

Under each chart, a word sums up the trend:

| Word | Meaning |
|---|---|
| **on target** | Already close to the reference. |
| **improving** | Getting closer to the reference. |
| **stuck** | Not getting closer. |

## Changing the reference lap

With more pace, it is usual to move to a faster reference lap. Progress
keeps measuring every session against the reference lap loaded now, so that
the evolution stays comparable, and marks where the reference changed:

| Mark | Where | Meaning |
|---|---|---|
| Vertical dashed line | **Difference from the reference**, **By corner** and **Zone evolution** | From this session on, the sessions were driven with another reference lap. In the first chart, its lap time is shown at the top: "new ref. 1:48.142". |
| Horizontal dashed line | **Difference from the reference** | The lap time of an earlier reference compared with the loaded one, over the sessions driven with it, for example "+1.98 s · ref. Erik Brandt". It shows the target at that time. |

Hover over a session in **Difference from the reference** or over a date
in **By corner** to see which reference lap it was recorded with.
