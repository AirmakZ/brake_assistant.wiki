**English** | [Español](Avisos-por-voz)

# Voice alerts

Before each braking zone, the assistant gives an alert by voice. The alert
ends with the brake signal, timed so that braking starts at the same point
as on the reference lap.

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
| Throttle signal | "power", where the reference gets back on the throttle (optional, see [below](#throttle-signal)) | **Th** |

Trail braking is "long" when at least half of the braking happens after the
pressure peak, and "short" when at least a fifth does.

## Voice or beeps

**Settings > Alerts > Brake signals** chooses, separately, whether the
countdown, the brake signal and the throttle signal are spoken or played as
beeps:

- **Countdown**: **Voice** ("three, two, one") or **Beep**.
- **Brake signal**: **Voice** ("brake") or **Beep**.
- **Throttle signal**: **Voice** ("power") or **Beep**.

With **Settings > Audio and voice > Voice** turned off, the countdown and the brake
and throttle signals always play as beeps and there is no braking information. The level
of the beeps compared with the voice is set in **Settings > Audio and voice > Beeps
level vs voice**.

## How the timing is calculated

The brake signal does not play at a fixed distance from the corner. While
the countdown runs, the program follows the car's position and speed, and
plays each step so that **brake** arrives exactly when braking has to start.
It takes into account:

- **the car's speed**, compared with the reference;
- **the reaction time**: the time from hearing the signal to pressing the
  brake. It is measured with the
  [reaction time calibration](Reaction-Time-Calibration);
- **the delay of the audio device**, when **Compensate audio delay** is
  on (Settings > Audio and voice).

If the brakings are consistently late compared with the reference, increase
the reaction time; if they are early, reduce it. Calibrating is the most
reliable way to set it.

## Throttle signal

The throttle signal ("power", or a beep) plays after the braking, where the
reference gets back on the throttle, early by the reaction time like the
brake signal. It plays once per pass and only if the zone gave its alert,
and it is skipped when the next braking is less than 2 seconds away, so it
does not step on its countdown.

It is off by default: turn on **THROTTLE** in **Settings > Alerts > What
each alert says**. Each zone has its own **Th** chip in
[Braking zones](Braking-Zones).

## Soft braking

Where the reference only touches the brake lightly (below 20 %) but still
loses at least 3 km/h, the zone is a **soft braking**: on a gray background
in [Braking zones](Braking-Zones) and on the map. The alert says "soft
brake" instead of the brake intensity, with no trail or gears, then the
countdown and "brake" as in any other zone. It is recorded and analyzed like
any other braking.

They are turned on or off with **Soft Braking Alerts** in **Settings >
Alerts**.

## Lift alerts

Where the reference lifts off the throttle without braking, the zone is a
**lift**: blue in [Braking zones](Braking-Zones) and on the map, with the
reference's lowest throttle in the **PEAK** column ("3% Th") and **Lft**
instead of **Br** in its chips. The alert says
"Small lift" or "Full lift" instead of the brake intensity, with no trail or
gears, then the countdown and "lift" at the point where the reference lifts
off. "Full lift" is when the reference goes down to 10 % throttle or less.

A lift that ends in a braking less than 60 m later is part of that braking,
and a small lift only counts if the reference loses speed. Lifts are not
analyzed yet.

In **Settings > Alerts > Lifting off**: **Lift Alerts** turns them on or off,
**Countdown on lifts** off says "Small lift" or "Full lift" right at the
point, without the countdown, and **Full lift below** sets the throttle that
counts as a full lift (0 to 30 %).

## Corners close together

When two braking zones are very close, there may not be time for the full
alert. The program then shortens it automatically: first it drops the trail
braking, then the gears, and finally all the braking information, leaving
only the countdown and the signal. The **Br**, **Tr**, **Ge** and **Cnt**
chips in [Braking zones](Braking-Zones#chips-that-cannot-be-turned-on) show
what fits in each zone.

When an alert has no braking information, by default the countdown still
plays. With **Settings > Alerts > Countdown on linked corners** turned
off, only the brake signal plays in that case. This setting does not apply
when the braking information was removed from a zone with its chips: the
countdown then always plays (if **Cnt** is on).

## It never talks during a braking

If an alert is due while still braking for the previous corner, its braking
information waits until the brake is released, plus the time set in
**Settings > Alerts > Delay after releasing the brake** (0.3 s by
default). The countdown and the brake signal are never delayed.

## Abnormal speed

If the car arrives at a zone at a speed very different from the reference
(after a spin or an off-track, for example), the alert is skipped and it
plays "abnormal speed". The speed is checked again just before the
countdown; if it is abnormal at that point, the countdown is cancelled.

The allowed difference is set in **Settings > Alerts > Maximum speed
difference** (35 % by default). The check can be turned off with **Skip
braking guidance at abnormal speed**. In the analysis, these brakings are
marked "skipped for speed".

## Out lap

The out lap never has alerts. On the out lap it plays:

- "Remember, we need to warm up the tyres.", on a straight after the first
  quarter of the lap;
- "Ready? Let's start.", on the last straight before the line.

The first corner after the start/finish line has its alert on time, even if
the alert starts before the line.

On tracks where the pit lane ends just before the line (Summit Point, for
example), crossing the line a few seconds after leaving the pits does not
end the out lap: the next full lap is the out lap.

A pit stop where you drive in from the track and leave on the same tyres
(driving through, a repair or fuel only) is not an out lap: the tyres are
still warm, so the alerts continue after the pit lane. Only the corner right
after the pit exit stays silent if its alert would start in the pit lane.

For more laps without alerts after leaving the pits, increase
**Settings > Alerts > Laps without alerts after the pits**. On the last of
those laps it plays "Last warm-up lap." when crossing the line.

## Race engineer announcements

Besides the braking alerts, the race engineer announces:

| Announcement | When |
|---|---|
| "radio check" | When the program connects to iRacing. Also when clicking **Test** next to the audio output. |
| "clear to go" | With the driver in the car, stopped in the pit box, with no pit service in progress and the pit exit open, after the delay set in **Delay before «clear to go»** (2 s by default). If the car leaves earlier, it does not play. |
| "abnormal speed" | When an alert is skipped for abnormal speed. |
| "run ended" | When the connection with iRacing is lost (for example, when iRacing is closed). |
| Out lap messages | See [Out lap](#out-lap). |
| Calibration messages | During a [reaction time calibration](Reaction-Time-Calibration). |

Turn these announcements off with **Settings > Audio and voice > Race engineer
announcements**. The braking alerts are not affected.

## Radio effect

By default the voice sounds as if it came over the team radio. Adjust it in
**Settings > Audio and voice > Radio effect**: **Intensity** sets how much the voice
is distorted and **Background static** the level of the radio noise.

Best kept on: without it, the race engineer sounds like they are sitting in
the passenger seat, and that takes all the fun out of it.
