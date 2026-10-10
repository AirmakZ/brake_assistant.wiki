**English** | [Español](Análisis-de-datos)

# Data analysis

The **Data analysis** card, on the right of the main window, compares the
driver's braking with the reference lap's. It has two parts:

- at the top, **one braking zone in detail**: the braking chart and its
  metrics;
- at the bottom, the **session analysis**: the same metrics for every zone of
  the session, in one table.

It works with the current session, or with a
loaded [previous session](Previous-Sessions). Brakings appear as soon as
they are recorded: a zone can be reviewed while the session is still running.

## One zone in detail

<img src="images/braking-chart.png" width="477" alt="Braking chart and metrics of one zone">

### Toolbar

| Control | Description |
|---|---|
| **Load previous session** | Opens a session driven earlier. See [Previous sessions](Previous-Sessions). |
| **Progress** | Opens the [Progress](Progress) window, with the evolution across sessions. |
| Lap selector (left) | The lap shown. The list shows each lap with its lap time (**No time** if iRacing did not time it). The fastest valid lap (timed, with no incidents, no off-tracks and no pit lane) is shown in magenta with a stopwatch. With **Persistence** on, choose several laps with the tick boxes; the selector then shows **All** or **Selection**. |
| Zone selector (centre) | The braking zone shown. Clicking a zone on the [track map](Track-Map) or a row in the tables also selects it. |
| **Throttle** | Adds the throttle of the reference and of the session to the chart. |
| **Gears** | Adds the gear of the reference and of the session to the chart. |

### Braking chart

The chart shows the brake pressure (0–100 %) against the distance in metres:

- **dashed blue line**: the reference lap;
- **orange line**: the braking on the selected lap;
- **magenta line**: with **Persistence**, the fastest valid lap, drawn on top
  of the others.

The stretch shown starts shortly before the braking point of the reference
and ends shortly before the next zone, so it includes the braking, the
corner exit and the straight.

| Option | Description |
|---|---|
| **Persistence** | Overlays all the zone's brakings of the selected laps, like an oscilloscope. Useful to see the consistency. The fastest valid lap, if it is selected, is drawn in magenta on top. |
| **Focus on brake** | With **Throttle** shown, keeps the scale of the braking: the throttle that does not fit is cut off. |

## Session analysis

The table at the bottom of the card shows every braking zone of the session
at a glance, each row next to the same zone in
[Braking zones](Braking-Zones).

<img src="images/session-analysis.png" width="477" alt="Session analysis table">

## Metrics

The same metrics appear below the chart, for the selected zone, and in the
session analysis table, for every zone. Below the chart, with several laps
selected, they show the average; in the table, each value is the average of
the zone's brakings in the session.

| Metric | Description |
|---|---|
| **Reaction** | Time from hearing the brake signal to starting to brake. Compared with the configured reaction time: **Early** or **Late**. |
| **Point** | Where braking starts compared with the reference, in metres: **Early** (negative) or **Late** (positive). |
| **Attack** | How fast the brake is pressed, compared with the reference: ×1 is the same, ×2 twice as fast. **Faster** or **Slower**. |
| **Peak** | Maximum brake pressure, with a word for the difference from the reference: **Weak**, **Strong**, **Too weak**, **Too strong**. |
| **Trail** | Seconds spent releasing the brake, from dropping below a share of the peak to letting go: **Short**, **Long**, **Too short**, **Too long**. |
| **Min.** | Minimum speed in the corner compared with the reference: **Faster** or **Slower**. |
| **Time** | Time **lost** (+) or **gained** (−) against the reference, over the stretch shown in the chart. |

The colour of each metric depends on how far it is from the reference,
according to the [color thresholds](Color-Thresholds):

| Colour | Meaning |
|---|---|
| Green | Close to the reference: good. The word below says **Good**. |
| Amber | Can improve. |
| Red | To work on. |

Hover over a metric to see the exact values and how it is measured.

### When a metric is missing

| Text | Meaning |
|---|---|
| No brakings recorded in this zone yet | The session has not driven through this zone yet. |
| This braking was not recorded on this lap | The selected lap has no braking in this zone (for example, after a reset). |
| No brakings with a recorded brake signal in this zone yet | The **Reaction** needs an alert with brake signal; zones turned off have none. |
| skipped for speed | The alert was skipped on this lap because of [abnormal speed](Voice-Alerts#abnormal-speed). |

## Using the session analysis table

### Reading the table

Each row is a braking zone and each column one of the [metrics](#metrics)
above: **Reaction**, **Point**, **Attack**, **Peak**, **Trail**, **Min.** and
**Time**, with the same green, amber and red colours.

Hover over a value to see the number of laps, the range of values and the
reference value. Click a row to show that zone in the chart.

### Setting priorities

Start with the zones where the **Time** column is red: that is where the
most time is lost. Then look at the other columns in the same row to find
the cause, for example a braking point too early or a minimum speed too low,
and open the zone in the chart to see it.

### Thresholds profile

Above the table:

| Control | Description |
|---|---|
| Profile selector | The [color thresholds](Color-Thresholds) profile used for the colours. The chosen profile is remembered for each car. |
| Thresholds button | Opens the [Color thresholds](Color-Thresholds) window to adjust the profile. |
| Session label | Which session is shown: **Current session**, or **Session from** a date when viewing a [previous session](Previous-Sessions). |
