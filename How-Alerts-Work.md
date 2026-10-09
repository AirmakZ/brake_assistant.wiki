# How the alerts work

Before each braking zone, the assistant tells you by voice how the
[reference lap](Reference-Laps) brakes in that corner, and then tells you
when to brake. This page explains what you hear and how to use it while
driving.

The drawings show a straight and a right-hand corner. The green rectangle is
your car. They are not to scale, but the timing is: each stretch of track
takes as long to drive as the part of the alert that plays there.

## The three parts of an alert

Every alert has three parts, always in this order:

1. **Message**: how the reference brakes in this corner, a few seconds in
   advance.
2. **Countdown**: "three, two, one".
3. **Brake signal**: "brake", the moment to start braking.

<img src="images/alert-sequence.png" width="1031" alt="The message, the countdown and the braking point on the track">

## Message

<img src="images/alert-message.png" width="1031" alt="The message plays on the orange stretch of track: «Brake 70, long trail, down 2»">

A few seconds before the braking point, a short message tells you three
things about the reference in this corner, for example "Brake 70, long
trail, down 2":

| Part | Example | What it tells you |
|---|---|---|
| [Braking intensity](#braking-intensity) | "Brake 70" | How hard to press the brake |
| [Trail braking](#trail-braking) | "long trail" | How to release the brake into the corner |
| [Gears](#gears) | "Down 2" | How many gears to shift down |

The message ends 1.5 seconds before the countdown starts, so that you have
time to take it in.

### Braking intensity

<img src="images/alert-intensity.png" width="1031" alt="Reference braking: the pedal rises to 70 %">

How hard the reference presses the brake, from "Brake 10" to "Brake 100" in
steps of 10 %. "Brake 70" means pressing the pedal at 70 %.

The value is the highest pressure the reference reaches after the first
rise of the pedal.

### Trail braking

<img src="images/alert-trail.png" width="1031" alt="Reference braking: the pedal is released gradually up to the apex">

How the reference releases the brake into the corner, from the pressure
peak to the apex:

| You hear | The reference releases the brake |
|---|---|
| "long trail" | Slowly: at least half of the braking happens after the peak |
| "short trail" | Quickly: at least a fifth of the braking happens after the peak |
| "no trail" | All at once |

### Gears

<img src="images/alert-gears.png" width="1031" alt="Reference gears: from 5th to 3rd is «down 2»">

How many gears the reference shifts down, **not the gear you have to
select**. If the reference goes from 5th to 3rd, you hear "Down 2". It goes
from "Down 1" to "Down 6", or "Stay in gear" when no shift is needed.

The count assumes that you arrive at the corner in the same gear as the
reference.

## Countdown

<img src="images/alert-countdown.png" width="1031" alt="The countdown plays on the blue stretch of track, one step at each line">

After the message comes the countdown to the braking point: "three, two,
one", half a second apart. It can be spoken or played as beeps (see
[Voice or beeps](Voice-Alerts#voice-or-beeps)).

## Brake signal

<img src="images/alert-brake.png" width="1031" alt="The car reaches the braking point and hears «brake!»">

"Brake" means brake now. The white line is the point where the reference
starts braking, and the red area is its braking, which goes on into the
corner.

The signal plays a little before the braking point, as much as you take to
react, so that you press the pedal where the reference pressed it. For it to
arrive at the right moment, [calibrate your reaction
time](Reaction-Time-Calibration). While the countdown runs, the program also
follows your speed: see
[How the timing is calculated](Voice-Alerts#how-the-timing-is-calculated).

## Choosing what plays in each corner

The sequence repeats at every corner of the lap. In
[Braking zones](Braking-Zones) you choose, for each corner, which parts
play:

| Chip | Part |
|---|---|
| **Br** | Braking intensity |
| **Tr** | Trail braking |
| **Ge** | Gears |
| **Cnt** | Countdown |

The brake signal always plays. When a straight is too short for the whole
message, the program shortens it automatically (see
[Voice alerts](Voice-Alerts)).
