# Voice alerts

Before each braking zone, the assistant gives an alert by voice. The alert
ends with the brake signal, timed so that you start braking at the same
point as the reference lap.

## The alert sequence

A complete alert has two parts:

1. **Braking information**, said in advance:
   "Brake 70 · long trail · Down 3".
2. **Countdown and brake signal**, timed to the braking point:
   "three · two · one · brake".

The steps of the countdown are half a second apart. **Brake** is the moment to
start braking.

| Part | What it says | Chip in [Braking zones](Braking-Zones) |
|---|---|---|
| Brake intensity | "Brake 10" to "Brake 100": the maximum pressure of the reference, in steps of 10 % | **Br** |
| Trail braking | "long trail", "short trail" or "no trail" | **Tr** |
| Gears | "Down 1" to "Down 6", or "Stay in gear" | **Ge** |
| Countdown | "three, two, one" | **Cnt** |
| Brake signal | "brake" | Always plays |

Trail braking is "long" when at least half of the braking happens after the
pressure peak, and "short" when at least a fifth does.

## Voice or beeps

In **Settings > Basic > Brake signals** you can choose, separately, whether
the countdown and the brake signal are spoken or played as beeps:

- **Countdown**: **Voice** ("three, two, one") or **Beep**.
- **Brake signal**: **Voice** ("brake") or **Beep**.

With **Settings > Basic > Voice** turned off, the countdown and the brake
signal always play as beeps and there is no braking information. The level
of the beeps compared with the voice is set in **Settings > Advanced > Beeps
level vs voice**.

## How the timing is calculated

The brake signal does not play at a fixed distance from the corner. While
the countdown runs, the program follows the car's position and speed, and
plays each step so that **brake** arrives exactly when you need to start
braking. It takes into account:

- **your speed**, compared with the reference;
- **your reaction time**: the time from hearing the signal to pressing the
  brake. Measure it with the
  [reaction time calibration](Reaction-Time-Calibration);
- **the delay of your audio device**, when **Compensate audio delay** is
  on (Settings > Advanced).

If you consistently brake late compared with the reference, increase the
reaction time; if you brake early, reduce it. Calibrating is the most
reliable way to set it.

## Corners close together

When two braking zones are very close, there may not be time for the full
alert. The program then shortens it automatically: first it drops the trail
braking, then the gears, and finally all the braking information, leaving
only the countdown and the signal. The **What it says** column in
[Braking zones](Braking-Zones#chips-that-cannot-be-turned-on) shows what
fits in each zone.

When an alert has no braking information, by default the countdown still
plays. Turn off **Settings > Advanced > Countdown on linked corners** to
hear only the brake signal in that case.

## It never talks while you brake

If an alert is due while you are still braking for the previous corner, its
braking information waits until you release the brake, plus the time set in
**Settings > Advanced > Delay after releasing the brake** (0.3 s by
default). The countdown and the brake signal are never delayed.

## Abnormal speed

If you arrive at a zone at a speed very different from the reference (after
a spin or an off-track, for example), the alert is skipped and you hear
"abnormal speed". The speed is checked again just before the countdown; if
it is abnormal at that point, the countdown is cancelled.

The allowed difference is set in **Settings > Advanced > Maximum speed
difference** (35 % by default). The check can be turned off with **Skip
braking guidance at abnormal speed**. In the analysis, these brakings are
marked "skipped for speed".

## Out lap

The out lap never has alerts. On the out lap you hear:

- "Remember, we need to warm up the tyres.", on a straight after the first
  quarter of the lap;
- "Ready? Let's start.", on the last straight before the line.

The first corner after the start/finish line has its alert on time, even if
the alert starts before the line.

To have more laps without alerts after leaving the pits, increase
**Settings > Advanced > Laps without alerts after the pits**. On the last of
those laps you hear "Last warm-up lap." when you cross the line.

## Race engineer announcements

Besides the braking alerts, the race engineer announces:

| Announcement | When |
|---|---|
| "radio check" | When the program connects to iRacing. Also when you click **Test** next to the audio output. |
| "clear to go" | When you are in the car, stopped in the pit box, with no pit service in progress and the pit exit open, after the delay set in **Delay before «clear to go»** (2 s by default). If you leave earlier, it does not play. |
| "abnormal speed" | When an alert is skipped for abnormal speed. |
| "run ended" | When the connection with iRacing is lost (for example, when you close iRacing). |
| Out lap messages | See [Out lap](#out-lap). |
| Calibration messages | During a [reaction time calibration](Reaction-Time-Calibration). |

Turn these announcements off with **Settings > Advanced > Race engineer
announcements**. The braking alerts are not affected.

## Radio effect

By default the voice sounds as if it came over the team radio. Adjust it in
**Settings > Advanced > Radio effect**: **Intensity** sets how much the voice
is distorted and **Background static** the level of the radio noise.

Please keep it on: without it, your race engineer sounds like they are
sitting in the passenger seat, and that takes all the fun out of it.
