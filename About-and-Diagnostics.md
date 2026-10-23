**English** | [Español](Acerca-de-e-informar-de-un-problema)

# About and reporting a problem

Click **About** in the header of the main window.

<img src="images/about.png" width="600" alt="About window">

The window shows:

- the version installed;
- the programs it works with: iRacing (live telemetry and `.ibt` files) and
  Garage 61 (reference laps exported as CSV);
- where the **Settings**, **Data folder** and **Logs** are;
- the link to the **Downloads** page;
- the **Contact** email, brakeassistant.app@gmail.com, for anyone who prefers
  not to use GitHub or wants to write privately;
- the **Licence and third-party components** link, which opens the welcome
  window with the full licence.

Brake Assistant is free and unlocks nothing in exchange for money. To support
it, **Support this project** opens its page on
[Ko-fi](https://ko-fi.com/L5Q328FPL9), where a donation can be made without
an account. The same button appears when a new version is offered.

| Button | Action |
|---|---|
| **Open data folder** | Opens the [data folder](Data-Folder) in Windows Explorer. |
| **Report a problem…** | Prepares what is needed to report a problem (see below). |
| **Check for updates** | Checks whether a new version exists. See [Updates](Updates). |

## Reporting a problem

Click **Report a problem…** and choose the kind of problem. Both end in an
[issue on GitHub](https://github.com/AirmakZ/brake_assistant/issues), with a
form for each kind.

If Brake Assistant is no longer maintained, the button says so instead and
problems can't be reported.

### Application problem

Something in the program does not work as it should: an error, a window,
the audio, the settings…

<img src="images/report-app.png" width="640" alt="Report a problem: application problem">

1. Click **Copy diagnostic**. It copies the version of the program and of
   Windows, the audio output, the screens, the changed settings and the end
   of the program log. Paths are copied without the Windows user name.
2. Click **Open GitHub**, describe what happened and paste the diagnostic.

### Driving problem

An alert, a braking zone or the analysis does not behave as expected on a
specific track or with a specific car: an alert that comes too late, a
wrong gear, an "abnormal speed" at normal speed, a zone in the wrong place…
To find the cause, the session has to be reproduced exactly as it was
driven, so this option prepares a package with everything from that session.

<img src="images/report-driving.png" width="640" alt="Report a problem: driving problem">

1. In **Session**, choose the session where it happened (the most recent
   one is selected).
2. In **Lap**, choose the lap where it happened, if known (only in a
   practice session). The `.ibt` then keeps just that lap and the two
   before and after it, so the package stays small however long the
   session was. With **All laps**, the whole session goes. If the lap is
   not in the iRacing telemetry, the window says so in amber and the whole
   session is sent.
3. Check the files to include:

| File | Contents |
|---|---|
| **Session recording** | The brakings and the time of each lap. |
| **Reference lap** | The Garage 61 CSV the session was recorded with. |
| **iRacing telemetry (.ibt)** | The session as iRacing recorded it, with the channels needed to replay it exactly as it was driven. |
| **iRacing session data** | Track, layout, car and conditions. |
| **Program log** | What the program did on those days, without the user folder. |

4. Click **Create package**. The package, a `.zip`, is saved in the
   **Downloads** folder and the folder opens. The diagnostic is copied to
   the clipboard at the same time.
5. Click **Open GitHub**, fill in the form, attach the package and paste the
   diagnostic. Do not modify the contents of the package: it is checked
   when it arrives, and with a modified one the issue cannot be looked
   into.

> **The package includes the iRacing telemetry (.ibt) of the session**, so
> that the problem can be reproduced exactly as it happened. Only the
> channels needed to analyse it are kept (see **Size** below). Before adding
> them, the program removes from the `.ibt` and the iRacing session data the
> identity and iRacing profile of every driver in the session, the user
> included: name, iRacing ID, iRating, licence, club, team, car number and
> car and helmet designs. The drivers appear as "Driver 0", "Driver 1"…
> The car setup is removed too. The session IDs stay, because they are
> needed to analyse the problem. The original files are not changed.

The package also carries a signed list of its files, and the diagnostic
pasted in the issue includes the package's fingerprint (SHA-256). With them
we can check that the package arrived exactly as the program created it.

If a file cannot be cleaned, it is left out of the package and the window
says so under **Create package**. Any file can also be unticked to leave it
out; without the `.ibt`, the session cannot be replayed.

**The `.ibt` only exists if iRacing recorded telemetry.** If the row says
**Not found**, it has to be recorded next time: with debug mode on while
driving, the program records it automatically; without it, press **Alt+L**
once in the car (or turn on automatic recording in the iRacing options).
See
[Recording telemetry in iRacing](Debug-Mode#recording-telemetry-in-iracing).

**Size.** A session's `.ibt` is usually 20 to 65 MB, because iRacing
records almost 300 channels: suspension, tyre pressures, fuel, the other
cars… Only the channels needed to analyse the problem go in the package
(position, speed, pedals, gear, lap times, pit lane, steering, accelerations,
brakes and tyre temperatures), with their values intact. A 65 MB `.ibt`
becomes about 3 MB in the package, about 200 KB per minute of session;
choosing the lap (step 2) keeps it to a few laps. Once the package is
created, the window shows its size. GitHub accepts attachments up to
25 MB: if the package is larger, the window says so; upload it to a
file-sharing service and paste the link in the issue.

## Unexpected errors

If something goes wrong inside the program, it shows an **Unexpected error**
window. The error is saved to the log and the program tries to carry on,
but it may not work properly until it is restarted. The window has a button
to copy the diagnostic: please report it as an application problem.
