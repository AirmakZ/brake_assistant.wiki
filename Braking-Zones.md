**English** | [Español](Zonas-de-frenada)

# Braking zones

The **Braking zones** card lists every braking zone found in the reference
lap, with its data and what its alert says. This is where to choose which
corners have an alert and what information each alert gives.

<img src="images/braking-zones.png" width="892" alt="Braking zones card">

## Columns

| Column | Description |
|---|---|
| Switch | Turns the alert for this zone on or off. |
| **#** | Zone number, the same as on the [track map](Track-Map). |
| **Zone** | Name of the corner. Click the pencil to rename it. |
| **Peak** | Maximum brake pressure of the reference. In a [lift](#lifts), its lowest throttle ("3% Th"). |
| **Trail** | Share of the braking that happens after the pressure peak, while the brake is being released (trail braking). |
| **Gears** | Gear before and after the zone (for example, 6 → 2). |
| **Entry** | Speed of the reference when it starts braking. |
| **Min.** | Minimum speed of the reference in the corner. |
| **Braking** | Metres the reference brakes for, from pressing the brake until releasing it. |
| **Decel.** | Deceleration of the reference when braking starts. |
| **Br**, **Tr**, **Ge**, **Cnt**, **Th** | The parts of the alert (see below). The smaller chips in the column title change a whole column. |

Hover over a value to see its explanation.

## Turning zones on and off

- Use the switch at the start of each row to turn one zone on or off.
- Use the **All** switch at the top right of the card to turn all zones on or
  off at once.
- Use the small **Br**, **Tr**, **Ge**, **Cnt** and **Th** chips in the column title
  to turn one part of the alert on or off in all the zones at once (see
  [A whole column at once](#a-whole-column-at-once)).

A zone that is turned off has no alert, but its brakings are still recorded
and analysed. This is useful for corners already mastered.

## What each alert says

Each zone has five chips. Click a chip to include or remove that part of the
alert in that zone:

| Chip | Part of the alert | Example |
|---|---|---|
| **Br** | Brake intensity: the pressure of the reference, in steps of 10 %. In a lift it shows **Lft**, in blue: "Small lift" or "Full lift" (see [Lift alerts](Voice-Alerts#lift-alerts)) | "Brake 70" |
| **Tr** | Trail braking: long, short or none | "long trail" |
| **Ge** | Gears to shift down | "Down 3" |
| **Cnt** | Countdown before the brake signal | "three, two, one" |
| **Th** | Throttle signal: where the reference gets back on the throttle, a little early by the reaction time | "power", or a beep |

With **Br**, **Tr** and **Ge** all removed, the zone has no braking
information but keeps the countdown, if **Cnt** is on.

**Th** is off by default: turn on **THROTTLE** in **Settings > Alerts > What
each alert says**, and choose voice or beep in **Throttle signal**. It cannot
be turned on in a zone where the reference does not get back on the
throttle before the next braking.

### A whole column at once

The smaller **Br**, **Tr**, **Ge**, **Cnt** and **Th** chips in the column
title turn that part on or off in all the zones that are turned on:

- green: every zone has that part;
- off: no zone has it;
- dashed green border: only some zones have it.

Clicking a chip removes the part from all those zones if every one had it,
and otherwise adds it to all of them. Zones that are turned off, and chips
that cannot be turned on (see below), are left as they are. Like the chip in
each zone, this changes the choice saved for this car and track.

The brake signal itself ("brake", or a beep) always plays. See
[Voice alerts](Voice-Alerts) for the full sequence.

### Chips that cannot be turned on

When two corners are very close together, there may not be enough time to
say everything before the braking point. The program then removes the parts
that do not fit, from the least to the most important:

| What fits | What is said |
|---|---|
| Full alert | Brake, trail and gears |
| Medium alert | Brake and gears, no trail |
| Short alert | Brake only |
| No braking information | Countdown only |

A chip that does not fit in a zone is shown disabled. Hover over it to see
why. If a part fits only because the previous zone is turned off, the
tooltip says so: it may then be heard while still braking in that previous
zone.

A zone where nothing fits (no voice and no countdown) never makes a sound,
so the next zone measures its gap from the zone before it, as if that zone
were turned off. A zone very close to the previous one does not leave the
next one without its alert.

### Parts turned off for all zones

The chips **BRAKE**, **TRAIL**, **GEAR**, **COUNTDOWN** and **THROTTLE** in
**Settings > Alerts > What each alert says** turn a part off in all zones at
once. The choice made in each zone is kept and comes back when the part is
turned on again.

### Soft brakings

A zone where the reference only touches the brake lightly but still loses
speed is a **soft braking** (see [Soft braking](Voice-Alerts#soft-braking)):
its **Br** chip has a gray background and its **Peak** is in green; turning
**Br** off removes "soft brake". **Tr** and **Ge** are disabled, because a
soft braking has no trail or gears.

### Lifts

A zone where the reference lifts off the throttle without braking is a
**lift** (see [Lift alerts](Voice-Alerts#lift-alerts)), shown in blue:
**Peak** has the lowest throttle of the reference ("3% Th") and the brake
chip reads **Lft**; turning it off removes "Small lift" or "Full lift".
**Tr** and **Ge** are disabled, because a lift has no trail or gears, and so
is **Cnt** when **Countdown on lifts** is off in **Settings > Alerts**.

## Renaming a zone

Click the pencil next to the name, type the new name and press Enter (or
click anywhere outside the box). Names are saved per track and are used with
any car.

To use the names from the included turn guide, see
[Turn names](Reference-Laps#turn-names).

## How the choices are saved

The choice made in each zone (on or off, and Br, Tr, Ge, Cnt and Th) is saved for
the car and track. It comes back with any reference lap of the same car and
track: each zone is matched by its position on the track.

## Grey rows: flat out with this car

Rows in grey are corners that other reference laps of this track brake and
the loaded one does not. They are marked **Flat out with this car**: no
alert, recording or analysis, and no switch or chips. They can still be
selected and renamed.
