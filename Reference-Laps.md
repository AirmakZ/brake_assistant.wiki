**English** | [Español](Vueltas-de-referencia)

# Reference laps

The reference lap is the lap the driving is compared with. Every braking
zone, and everything the alerts say about it (braking point, pressure, trail
braking and gears), comes from this lap. The analysis also measures the
braking against it.

## Choosing a good reference lap

The quality of the alerts depends directly on the reference lap. Choose a
lap that is:

- **From the same car and track** that will be driven, including the same
  track layout.
- **Clean**: no incidents and no off-tracks.
- **Driven in similar conditions**: similar setup, track temperature and
  rubber.
- **Not too far from the driver's own pace.** With a much faster lap the
  braking will be too late, and the analysis will compare with something
  still out of reach. A lap a little faster than one's own is usually the
  most useful.

## Getting a lap from Garage 61

There are two ways: search and download it from the program, in the
**Garage 61 Community** tab, or export it as CSV on the Garage 61 website.

Better from the program: the search is already filtered by the car and
track of the session, so a lap of another car or layout cannot be picked
by mistake.

### From the program: the Garage 61 Community tab

Click **Load…** on the **Reference lap** card and open the **Garage 61
Community** tab.

**Connecting the account (only the first time).**

<img src="images/garage61-connect.png" width="860" alt="Connect your Garage 61 account">

1. Click **Connect to Garage 61**. The browser opens on garage61.net.
2. Sign in to Garage 61 (the account is free) and click **Authorize**.
   Leave **Read driving data visible to you** switched on: without it no
   laps can be found.
3. Back in the program, the tab shows the search.

The program never sees the Garage 61 password. The session is kept in the
Windows Credential Manager, so the program stays connected after closing
it. To disconnect, use **Settings > Application > Garage 61 account**.

Connecting also brings the list of Garage 61 cars and tracks with their
iRacing numbers: with it the right lap is chosen for each session even when
Garage 61 names the car or the track differently (see
[When the names do not match](#when-the-names-do-not-match)).

For now, Brake Assistant can only access **the user's own laps and those of
their teams** on Garage 61. Without a team, only one's own laps are shown.

**Searching.**

<img src="images/garage61-tab.png" width="860" alt="Garage 61 Community tab">

| Filter | What it does |
|---|---|
| **Session type** | All sessions, or only practice, qualifying or race. |
| **Laps from** | **Myself**, **Drivers I follow** and the drivers of each of the user's teams, combined. |
| **Track**, **car** and **season** | The track layout, the car, and how many seasons back (current season up to the last 4). |
| **Setup** | Any setup, fixed or open. |
| **Track conditions** | Wetness, rubber and asphalt temperature, as ranges (see below). |
| **Filter by iRacing session** | With an iRacing session open, sets the session's car and track, and its wetness, rubber and asphalt temperature (±5 °C). |

Changing a filter does not search: the magnifier turns orange, and the
search starts when it is clicked. The list shows the best lap of each
driver, fastest first; click a column header to sort by it. A helmet marks
one's own laps (blue), the teammates' (yellow) and those of followed
drivers (green). A ✓ marks the laps already downloaded.

**Track conditions** opens a window with a two-handle slider for each
condition:

<img src="images/garage61-conditions.png" width="600" alt="Track conditions window">

Each slider sets a range: from dry to wet, from clean to maximum rubber, and
the asphalt temperature. A full range does not filter. **Any** removes all
three filters. Without an iRacing session, the search starts with dry
laps only.

**Downloading a lap.** Click a row to see the lap's details:

<img src="images/garage61-lap.png" width="540" alt="Garage 61 lap details">

**Download and use** downloads the lap, checks it and loads it as the
reference. For a lap already downloaded, the button is **Use this lap**.
Laps are downloaded one at a time, on purpose.

Searches are limited and recover over time. With few searches left, the
bottom of the tab shows **Few searches left**; when the limit is reached,
the magnifier is disabled and a countdown shows how long to wait.

### From the website: export to CSV

1. Sign in to [garage61.net](https://garage61.net) (the account is free).
2. Find a lap with the same car and track.
3. Open the drop-down menu on the right of the lap's row and choose
   **Export to CSV**.

**Do not rename the file.** The program reads the driver, car, track and lap
time from the file name. Then load it in the **Local** tab (see below).

## Loading a lap

Click **Load…** on the **Reference lap** card of the main window. The
**Local** tab lists the laps already saved in the program.

<img src="images/load-reference.png" width="860" alt="Load reference lap window, Local tab">

- **Drop a new Garage 61 CSV here**: drag the CSV file onto this box, or
  click **Browse…** to select it. The program checks the file before using
  it and keeps a copy in its `reference_laps` folder, so the downloaded file
  can be deleted afterwards.
- **Matches**: the saved laps, filtered by track and by car with the two
  drop-down lists (type in the box at the top of each list to find a track
  or car). The green dot marks the lap in use. If iRacing is connected, the
  list starts filtered to the session's track layout and car; if not, to
  those of the lap in use. When there is no saved lap for them, the list
  says so: find one in the **Garage 61 Community** tab.
- Select a lap and click **Use this reference** to load it.
- With iRacing connected, the file check also compares the lap with the
  session: **Session track** and **Session car**. If they do not match, they
  are shown in amber, but the lap can still be used: the program remembers
  the track for the next sessions, and a lap of another car adds that car as
  a compatible car of yours (see [Compatible cars](#compatible-cars)).
- The bin icon deletes a saved lap from disk. The lap in use cannot be
  deleted.
- **Open folder** opens the `reference_laps` folder in Windows Explorer.
- **Compatible cars** opens the window of the same name (see
  [Compatible cars](#compatible-cars)).

## The Reference lap card

<img src="images/reference-card.png" width="360" alt="Reference lap card">

The card shows the track, the car, the driver and the lap time of the loaded
lap, and the number of braking zones found in it.

- **Lap ID**: copies the Garage 61 identifier of the lap to the clipboard.
- The two labels at the bottom, **Car** and **Track**, compare the lap with
  the iRacing session, each one separately:

| Color | Meaning |
|---|---|
| Green | Same car (or track) as the session in iRacing, or a compatible car (the tooltip says so) |
| Red | Different car (or track): load the right lap |
| Grey | Not checked: iRacing is not connected yet |

## Loading the right lap automatically

With **Settings > Application > Load the reference lap automatically** turned on
(the default), the program checks the loaded lap when it connects to
iRacing, or when an `.ibt` file is simulated. If the lap is not for that car
and track, the program loads:

1. the last lap used with that car and track, or
2. if there is none, the fastest saved lap for that car and track, or
3. if there is no lap of that car on that track, the lap of the first
   compatible car that has one there (see [Compatible cars](#compatible-cars)).

When there are laps for several layouts of the same track, the program asks
which one is being driven:

<img src="images/choose-layout.png" width="560" alt="Which layout window">

The program knows the exact layout of each iRacing session (Spa Endurance
or Grand Prix Pits, Le Mans 24 Heures or Historic), and only uses a lap of
that layout, never one of another layout of similar length.

If there is no lap for that car and track (nor of a compatible car), the assistant stops and shows
"Load a reference lap for this car and track". It keeps listening to
iRacing: after changing to another car or track, it chooses the lap again
by itself.

### When the names do not match

iRacing and Garage 61 sometimes name a car or a track differently (for
example, **Mazda MX-5 Cup** in iRacing and **Global Mazda MX-5 Cup** in
Garage 61). With the Garage 61 account connected (**Settings > Application**), the
program recognizes them by their iRacing number. Without it, it may not find
the lap by itself, although it is saved: load it once by hand with
**Load…** while the iRacing session is open. The program remembers the track,
and the car is added as a compatible car, so from then on the lap is loaded
automatically.

**Open the last reference lap on startup** (also in Settings > Application) loads
the last lap used every time the program starts.

## Compatible cars

<img src="images/compatible-cars.png" width="517" alt="Compatible cars window">

A compatible car is another car whose reference laps are used when there is
no lap of your car on a track: for example, another GT3 for yours. Where you
have a lap of your car, yours always comes first.

Each car in race (the car you drive in iRacing) has its own list, in order
of preference: on each track, the lap of the first compatible car that has
one there is used.

- **Adding**: loading by hand a lap of another car while the iRacing session
  is open adds that car at the end of your car's list. In the window,
  **Add compatible** adds one to a car, and **Add car in race** starts the
  list of another car. A car is not offered if it is already in the list, or
  if the same link already exists the other way round.
- **Order**: drag a car by its three lines to change its place. The numbers
  change while dragging, and the order is saved when the car is dropped.
- **Removing**: the bin icon removes the link. The laps are not deleted.
- Under each car, on how many tracks there are saved laps of it (which ones,
  hovering over it).
- With many cars, a search box appears at the top: it shows the cars in race
  whose name, or the name of one of their compatible cars, contains what is
  typed.

The window opens from **Compatible cars** in **Load reference lap** and from
**Settings > Application > Reference lap > Compatible cars**.

The braking points of another car of the same class are usually close, but
brake pressure, ABS, gears and trail can differ: in the analysis, part of
the differences may come from the car.

## Warning for a lap much faster than the driver's own

When a lap is loaded from the **Load reference lap** window, the program
compares it with the best lap recorded in the program with the same car and
track. If the reference is more than 3 % faster, it shows a warning with the
difference and the best time.

<img src="images/fast-reference-warning.png" width="480" alt="Warning for a much faster reference lap">

The warning is only advice: the lap stays loaded. Without recorded laps for
that car and track, there is no warning.

The best lap is taken from clean laps only: laps timed by iRacing, without
incidents, without leaving the track and without going through the pit
lane.

## Turn names

The first time a lap is loaded for a track that has no names yet, the
program can offer the turn names from a guide included with it:

<img src="images/turn-names.png" width="460" alt="Turn names window">

Click **Use these names** to apply them, or **No** to keep the default names
(Zone 1, Zone 2…). The guide may contain mistakes; any zone can be renamed
afterwards in [Braking zones](Braking-Zones). Names are saved per track and
are used with any car.

After answering **No**, the program does not ask again for that track. To be
asked again, use **Settings > Application > Reset turn names import
decisions**. To stop being asked at all, turn off **Ask for track turn
names**.

## Corners the reference does not brake

When other reference laps of the same track brake in a corner and the loaded
one does not (for example, a corner a faster car takes flat out), that
corner is listed in grey in the braking zones as **Flat out with this car**.
It has no alert, recording or analysis.
