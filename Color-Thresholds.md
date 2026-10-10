**English** | [Español](Umbrales-de-color)

# Color thresholds

The color thresholds decide when a metric is shown green, amber or red in
[Data analysis](Data-Analysis), both in the zone metrics and in the session
analysis table: how far each metric can be from the reference.

Open the window with the thresholds button (the slider icon) above the
[session analysis table](Data-Analysis#session-analysis).

<img src="images/color-thresholds.png" width="620" alt="Color thresholds window">

## Profiles

A profile is a complete set of thresholds. The **Default** profile always
exists and cannot be renamed or deleted.

| Button | Action |
|---|---|
| **Duplicate…** | Creates a copy of the current profile, with its three strictness levels and their settings. It asks for a name, for example the type of car it will be used with. |
| **Rename…** | Changes the profile's name. |
| **Delete** | Deletes the profile. |

Choose the profile to use in the profile selector above the session
analysis table. The choice is remembered for each car, so it is possible to
keep, for example, a stricter profile for one car than for another.

## Strictness levels

Each profile has three levels: **Lenient**, **Normal** and **Strict**. Use
them to raise the target with improvement. Each level keeps its own
thresholds: changing one level does not affect the others.

**Restore** returns every threshold of the selected level to its default
value.

## Adjusting a threshold

Each metric has a bar:

- The centre (dashed line) is the reference value.
- The green band is the range shown in green; the amber bands, the range
  shown in amber. Everything outside is red.
- The dots are the brakings of the current session, showing how a change
  would colour them. The counts on the right ("10 green, 14 amber, 5
  red") update while the limits move.

Drag the green or amber markers to change the limits. The values above the
bar show the current limits.

| Metric | Measured as |
|---|---|
| **Reaction** | Difference from the configured reaction time, in seconds. |
| **Braking point** | Metres before or after the reference braking point. |
| **Attack** | How fast the brake is pressed compared with the reference: 25 % means from ×0.75 to ×1.25. |
| **Peak** | Percentage points of maximum brake pressure above or below the reference. |
| **Trail** | Seconds releasing the brake, more or less than the reference. |
| **Minimum speed** | Minimum speed in the corner, faster or slower than the reference. |
| **Time** | Seconds lost against the reference. Gaining time is always green. |

Click **Save** to keep the changes or **Cancel** to discard them.
