# GroundElapsedTime addon

This addon reads NASSP's Project Apollo mission-time logic and publishes the
current Ground Elapsed Time (GET), acceleration and pause state through local
Windows named pipes and a read-only HTTP endpoint while a simulation runs.
The browser extension uses HTTP independently of the speech application.

## Apollo in Real Time browser sync

1. Build and install the plugin as described below, then enable it in Orbiter.
2. In Chrome or Edge, open `chrome://extensions` or `edge://extensions`,
   enable Developer mode, choose **Load unpacked**, and select this repository's
   `browser_extension` folder.
3. Open an Apollo 11, 13 or 17 page at `https://apolloinrealtime.org/`.
   Choose an entry option on the mission's opening screen; synchronization
   waits until the mission controls are available. A badge reports the sync
   state. The browser and Orbiter may start in either order. While Orbiter is
   paused, the page is paused; at other than 1x it
   continues playing without sync and seeks to Orbiter when 1x resumes.
   When the plugin or a valid snapshot is unavailable, the page is held.

After updating the unpacked extension, reload it on the extensions page and
reload any open mission tabs.

Click the extension's toolbar icon to set the **site offset in seconds**.
It is saved in that browser's extension storage and added to the published GET
only for the website. It does not change either pipe or speech timing. The
GET Delay MFD offset, if applied, is already included in the published GET;
the site offset is additional.

To migrate an old NASSP GET Speech site offset, open
`%APPDATA%\ApolloGetSpeaker\config.json` and copy the numeric
`site_offset_seconds` value into the extension's offset field. An absent value
means zero. Migration is manual; the extension never reads or changes the
speech application's files.

The old speech bridge and this plugin cannot both own port 8765. If another
program occupies it, the plugin reports the socket error through Windows debug
output and, on the next simulation step or pause callback, Orbiter's log. It
retries once per second until the port is free or the simulation ends. Stop
the old bridge before relying on the extension.

### HTTP snapshot

`GET http://127.0.0.1:8765/` returns JSON with `get` (GET seconds or null),
`accel` (time acceleration), `running` (available, unpaused and approximately
1x), `paused` (boolean or null), `seq` (resync generation) and `offset` (zero;
the extension adds its separately stored site offset). The GET includes any
GET Delay MFD offset. A fresh fractional simulation sample is interpolated at
1x using monotonic wall time; at other accelerations the last actual sample is
returned. A running sample older than 1.5 seconds, an unsupported source, or a
resume awaiting a fresh sample is unavailable (`get` and `paused` are null).
An observed pause freezes the last valid value until resume. Jumps, offset or
focus changes, recovery, pause/resume, and returning to 1x cause resyncs.
The server stops when the simulation ends, never consumes the single-client
pipes, accepts only the root GET and the `127.0.0.1:8765` Host, and binds only
to loopback. Socket work is bounded and occurs off the simulation thread.

## Pipe interface

- **Pipe name:** `\\.\pipe\GroundElapsedTime` (local machine only; remote
  clients are rejected). The plugin is the server; your program is the client.
- **Payload:** each update is one complete pipe message (a single write on a
  message-mode pipe) containing exactly two ASCII lines, each ended by `\n`:

```text
3:15:24
10
```

  1. GET as `H:MM:SS` (hours are not capped at 24; a countdown such as five
     seconds before liftoff is `-0:00:05`).
  2. Current Orbiter time acceleration (`oapiGetTimeAcceleration`), in plain
     decimal with `.` as separator and no trailing zeros: `1`, `10`, `0.5`.

- **Source of GET:** the focused vessel, using NASSP's logic: S-IVB time is
  preferred when focused; otherwise MCC time is used, with Saturn, Crawler and
  LEM as pre-liftoff fallbacks. When focus changes to an unsupported vessel
  (such as an astronaut on EVA), GET safely falls back to an active supported
  NASSP source in the scenario: positive MCC time first, then available
  Saturn/Crawler/LEM spacecraft, and finally an uncrewed S-IVB if it is the only
  supported fallback. Only if no appropriate supported spacecraft or MCC source
  exists does it give `0:00:00` (unsupported vessel).
- **Cadence (event-driven):** a message is sent when the *displayed* GET
  (whole seconds, truncated toward zero) changes, not at a fixed rate. If one
  simulation step crosses several displayed seconds (e.g. a 60x frame), one
  message is sent for **each** second, in order, ascending when time moved
  forward and descending when it moved backward; this works across zero
  (`-0:00:01`, `0:00:00`, `0:00:01`). Steps larger than 120 s, applying or
  clearing a GET Delay offset, switching focus vessel, or a supported/unsupported
  change are treated as jumps and publish only the current value. A change in
  time acceleration publishes the current value immediately. When nothing else
  was published, a **heartbeat** repeats the current value once per second of
  real (wall-clock) time. A client that connects receives the latest value
  immediately. Messages are driven by Orbiter's simulation-step callback, so
  they are only produced while Orbiter steps (heartbeats stop if Orbiter is
  not stepping, e.g. paused). Expect messages in bursts at high time
  acceleration, and duplicates only from heartbeats.
- **Never blocks Orbiter:** the simulation thread only appends to a bounded
  in-memory queue (256 messages); a background thread does all pipe I/O
  asynchronously. If a client stalls and the queue fills, the oldest queued
  messages are dropped (the newest are kept), so a very slow reader may see
  gaps but always ends on the current value. Read continuously.
### Lifecycle and reconnect

- The pipes appear when a simulation session starts and close when it ends,
  even if Orbiter remains at the launchpad. If a pipe does not exist yet,
  keep retrying the connection.
- One client at a time. If you disconnect (or stop reading for more than
  about 1 second so the write stalls), the plugin drops that connection and
  waits for the next client. If Orbiter exits, your read ends/fails; reconnect
  in a loop. Read continuously: a message is one `Read` in message mode.
- If another program already owns the pipe name, the plugin retries every
  second and does not disturb it.

### Pause state pipe (version 1)

The separate local pipe `\\.\pipe\GroundElapsedTimePauseV1` reports Orbiter's
actual pause state without relying on simulation steps. The existing GET pipe
and its two-line messages are unchanged. This pipe supports one local client;
the server rejects remote clients and retries creation if the name is busy.

Each message-mode write is an ASCII line `1 <sequence> <paused>\n`, for example
`1 42 1\n`. The first field is the protocol version, the second is an unsigned
64-bit decimal transition counter, and the third is `1` for paused or `0` for
running. The counter starts at zero when a simulation starts and increments once
per actual change; repeated values are heartbeats, not new transitions.
There is no timestamp or sub-second GET in this protocol. Delivery is
asynchronous, so receipt time is not the exact transition time and messages
on the two independent pipes have no shared ordering.

On every connection the first message is a snapshot of the latest state and
counter, sampled under the same lock as transitions; earlier queued transitions
are discarded. Initial state is read from `oapiGetPause` when the simulation
starts; subsequent updates come from Orbiter's `clbkPause` callback, including while
paused and no simulation steps occur. Changes after the connection snapshot
are delivered in order, and the last sent state is repeated approximately
every 250 ms when idle to detect a departed client. A stalled write is dropped
after approximately one second. A bounded 256-transition queue prevents the
simulation thread from waiting on pipe I/O. If it overflows, the server
disconnects the client rather than silently dropping transitions; any unread
pipe data is discarded, and the next connection starts with the latest snapshot.
Already received transitions cannot be retracted. There is no replay across
connections. Delivery latency is not guaranteed and may include a pending
write or operating-system buffering.

Connect as a read-only named-pipe client and retry when the pipe is absent,
busy, or a read fails. Set pause state to **unknown** on disconnect, malformed
data, or a sequence gap; reconnect and trust the new initial snapshot rather
than treating unavailable as paused or running. The counter may restart at
zero after a new simulation session; treat each connection's first message as a new
baseline. Consume continuously, process each complete line (byte-mode reads
may split or combine messages), ignore duplicate sequence numbers, and expect
the next distinct sequence to be exactly one greater. Shutdown closes the pipe;
it does not publish a final paused or running value.

### Try it (PowerShell)

With Orbiter running a scenario, run from this folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\Read-GroundElapsedTime.ps1
```

It prints lines such as `GET=3:15:24  acceleration=10x`. The essence in your
own code is: connect a `NamedPipeClientStream('.', 'GroundElapsedTime', 'In')`, `Read` into a buffer, split the ASCII text on `\n`, and use the **last two lines**. A byte-mode reader (the .NET default; a read-only client cannot switch to message mode) may receive several queued updates joined together, and the newest is last.

## GET Delay MFD page (offset the published GET)

The plugin also registers an Orbiter MFD mode named **GET Delay**. Select it
like any MFD mode (MFD `MNU` / mode button, then pick *GET Delay*). It lets you
shift the GET published as **line 1** of the pipe, e.g. to line a text-to-speech
script up with a delayed broadcast. Line 2 (acceleration) and the two-line
format are unchanged, and with no offset applied the output is exactly the raw
GET as before.

**Sign convention** (whole seconds, `[+|-]M:SS`): the offset is *added*
to the simulator's raw GET: output = raw GET + offset. If the simulator GET is 15 s
ahead of the transcript, the offset is `+0:15` and the output is raw GET + 15 s;
`-0:15` subtracts 15 s. Unsupported
vessels still publish `0:00:00` (no offset applied).

Buttons (side buttons; keyboard shortcut in brackets):

| Button | Action |
| --- | --- |
| SIM [S] | Mark when the simulation event occurs, using a real-time wall-clock timestamp |
| TRN [T] | Mark when the corresponding event is heard in the transcript, using a real-time wall-clock timestamp |
| SET [M] | Type a signed **absolute** offset, e.g. `+2:30`, `-0:45`, `90` (seconds) in Orbiter's input box; APL replaces the applied offset with it |
| NEG [N] | Flip the staged value's sign (not available once applied) |
| APL [A] | **Apply** the staged value: a SIM/TRN correction is **added** to the applied offset; a SET value replaces it |
| CLR [C] | Remove the applied offset, both event marks and the candidate |

Once both events are marked, the measured **correction** is the transcript event timestamp
minus the simulation event timestamp, rounded to the nearest whole second.
Thus, if the transcript event is heard after the simulation event, the
correction is positive; if it is heard before the simulation event, it is
negative. Pressing either mark button again replaces that event's timestamp and
recalculates the correction once both marks exist; this never commits it.

**SIM/TRN corrections are cumulative.** APL *adds* the correction to the
currently applied offset (e.g. applied `+2:30` plus correction `-0:20` gives
`+2:10`), then clears both event marks so the next measurement starts fresh,
and a second APL does nothing.

**SET is absolute:** APL replaces the applied offset with the typed value.
**CLR** is the only way back to zero.

The page shows each event mark, the *measured correction* (or manual absolute
value), the *resulting* (new applied) offset, and whether it is `APPLIED` or
`NOT APPLIED`. Offsets are limited to 99:59:59 (results are clamped). The
offset lives in memory only: it is not saved with scenarios and resets when
Orbiter restarts.

## Build (x64 only, self-contained)

Only the 64-bit build for OpenOrbiter 2024 + NASSP 9 is supported (CMake). The
earlier 32-bit Orbiter beta90 / Visual Studio solution path has been removed.
Everything is resolved inside this repository; nothing is read from a sibling
NASSP or Orbiter folder and nothing is written outside the repo.

### Prerequisites

- Windows with Visual Studio and the **Desktop development with C++**
  workload (includes CMake).
- Git on your `PATH`.
- An OpenOrbiter 2024 (x64) install, for its SDK headers and libraries.
### Download dependencies and build

The CMake build uses the current head of NASSP's `Orbiter2016`
branch by default. Setup prints the resolved commit and updates the repo-local
`.deps\NASSP-9` sparse checkout on each run. The Orbiter 2024 SDK is copied
from a local install.

From the repository root in a Developer PowerShell for Visual Studio, run:

```powershell
powershell -ExecutionPolicy Bypass -File .\setup-deps-x64.ps1 -OrbiterSdkSource D:\Orbiter2024
cmake -S . -B build-x64 -G "Visual Studio 18 2026" -A x64
cmake --build build-x64 --config Release
```

Use `-NasspRef <branch-or-tag-or-commit>` with the setup script to select a
specific NASSP ref for a controlled test. The built plugin is written to
`build-output-x64\Modules\Plugin\GroundElapsedTime.dll`.

**Moving-target compatibility warning:** the NASSP binaries you run must match
the headers used to build this DLL closely. The current `Orbiter2016` branch
head can change and may break compilation, ABI compatibility, or runtime
behavior. You accept that risk when testing the moving branch; a successful
compile does not guarantee runtime compatibility.

### Install into Orbiter (separate step)

Building does not touch any Orbiter installation. Copy
`build-output-x64\Modules\Plugin\GroundElapsedTime.dll` into your OpenOrbiter 2024
`Modules\Plugin\` folder and enable **GroundElapsedTime** in the launchpad's
*Modules* tab. Keep only one copy of the DLL. The pipe is served while Orbiter runs.

## Files

- `src\GroundElapsedTimeCommon.cpp/.h` - shared NASSP mission-time lookup and
  formatting
- `src\GroundElapsedTimeExport.cpp/.h` - named-pipe server (worker thread)
- `src\GroundElapsedTimeHttp.cpp/.h` - synchronized browser snapshot and HTTP worker
- `..\..\..\browser_extension` - Apollo in Real Time browser sync and site offset
- `Read-GroundElapsedTime.ps1` - sample pipe client
- `..\..\..\CMakeLists.txt`, `..\..\..\setup-deps-x64.ps1` - x64 build and
  dependency setup at the repository root
- `..\..\..\tests\pipe_harness` - pipe/offset protocol test

This repository does not include the Orbiter SDK, NASSP source, compiled
libraries, or generated build outputs.
