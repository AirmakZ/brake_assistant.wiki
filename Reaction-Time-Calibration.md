# Reaction time calibration

The brake signal has to play slightly before the braking point: you need
some time to react after hearing it, and the sound itself takes some time to
reach your ears through your audio device. The **reaction time** setting
covers both.

The calibration measures it with your own audio device and brake signal, by
having you brake on the signal for a few laps.

Use wired headphones or speakers. Bluetooth and other wireless devices add a
long delay that also changes from one moment to the next, so no calibration
can make the brake signal arrive on time. It is highly recommended:
it is done once, and repeated only when you change headphones, speakers or
the brake signal.

## Starting a calibration

1. Load a reference lap for the car and track you are going to drive.
2. Open **Settings > Basic > Brake signals > Reaction time** and click
   **Calibrate**.

<img src="images/calibration.png" width="500" alt="Calibration window">

The window shows the track of the reference lap, the audio output, the brake
signal and the number of laps. Click **Start calibration**.

If iRacing is not connected yet, the calibration starts when you get in the
car.

## During the calibration

1. Get in the car. You hear "calibration session".
2. Go out on track. The lap in progress (the out lap) is a warm-up and does
   not count. After its last braking with an alert, you hear "we are ready,
   we are starting calibration".
3. Drive the indicated number of laps **braking exactly on the brake
   signal** in every zone, without trying to match the reference braking
   point.
4. After the last braking of the last lap, you hear "calibration done, box
   box". Return to the pits; the result appears when you leave the car.

The [iRacing session](iRacing-Session) card shows the progress: lap number
and brakings measured.

Leaving the car or resetting the car cancels the calibration. To cancel it
yourself, click **Cancel** next to the reaction time in Settings.

## Result

<img src="images/calibration-result.png" width="500" alt="Calibration result">

- **Your reaction time**: the median of the valid brakings.
- **Now**: the value currently configured.
- **By lap and zone**: every braking measured. Values crossed out were left
  out as outliers (for example, a braking where you were distracted).

Click **Apply** to use the measured value, or **Discard** to keep the
current one. With few valid brakings, the window warns that the result is
not very reliable.

## Calibration status

Under **Reaction time** in Settings, a label shows the status:

| Status | Meaning |
|---|---|
| **Not calibrated** | The value has never been measured. |
| **Calibrated with this setup** | Measured with the current audio output and brake signal. |
| **Calibrated with another setup** | Measured with a different audio output or brake signal: calibrate again. |

## Adjusting it by hand

You can also move the **Reaction time** slider. Raise it if you consistently
brake late compared with the reference; lower it if you brake early. The
**Reaction** metric in [Data analysis](Data-Analysis#metrics) helps to see
the difference.
