**English** | [Español](Calibración-del-tiempo-de-reacción)

# Reaction time calibration

The brake signal has to play slightly before the braking point: it takes
some time to react after hearing it, and the sound itself takes some time to
reach the ears through the audio device. The **reaction time** setting
covers both.

The calibration measures it with the audio device and brake signal actually
in use: a few laps braking on the signal.

Use wired headphones or speakers. Bluetooth and other wireless devices add a
long delay that also changes from one moment to the next, so no calibration
can make the brake signal arrive on time. It is highly recommended:
it is done once, and repeated only after changing headphones, speakers or
the brake signal.

## Starting a calibration

1. Load a reference lap for the car and track that will be driven.
2. Open **Settings > Basic > Brake signals > Reaction time** and click
   **Calibrate**.

<img src="images/calibration.png" width="500" alt="Calibration window">

The window shows the track of the reference lap, the audio output, the brake
signal and the number of laps. Click **Start calibration**.

If iRacing is not connected yet, the calibration starts when the driver gets
in the car.

## During the calibration

1. Get in the car. It plays "calibration session".
2. Go out on track. The lap in progress (the out lap) is a warm-up and does
   not count. After its last braking with an alert, it plays "we are ready,
   we are starting calibration".
3. Drive the indicated number of laps **braking exactly on the brake
   signal** in every zone, without trying to match the reference braking
   point.
4. After the last braking of the last lap, it plays "calibration done, box
   box". Return to the pits; the result appears on leaving the car.

The [iRacing session](iRacing-Session) card shows the progress: lap number
and brakings measured.

Leaving the car or resetting the car cancels the calibration. To cancel it
by hand, click **Cancel** next to the reaction time in Settings.

## Result

<img src="images/calibration-result.png" width="500" alt="Calibration result">

- **Your reaction time**: the median of the valid brakings.
- **Now**: the value currently configured.
- **By lap and zone**: every braking measured. Values crossed out were left
  out as outliers (for example, a braking with a moment of distraction).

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

The **Reaction time** slider can also be moved by hand: raise it if the
brakings are consistently late compared with the reference, and lower it if
they are early. The **Reaction** metric in
[Data analysis](Data-Analysis#metrics) helps to see the difference.
