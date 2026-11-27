# cncjs Controller API

The CNCjs server exposes an event-based API over **Socket.IO**, relaying commands to a CNC controller and publishing connection, program, and machine state. It is not a plain WebSocket protocol. Clients can use [cncjs-controller](https://github.com/cncjs/cncjs-controller) or a compatible Socket.IO client.

This reference describes master at [7558bfb28aaabf76fc179e03659a4d4b87ab64de](https://github.com/cncjs/cncjs/commit/7558bfb28aaabf76fc179e03659a4d4b87ab64de) (package version 1.13.0). Firmware and older CNCjs releases can differ.

## Description

### Connect and authenticate

The server uses Socket.IO **2.2.x**, the default namespace, and the `/socket.io` transport path. Use a compatible client (for example `socket.io-client@2.2.0`); the current Socket.IO 4 client is not a drop-in replacement. Supply a valid CNCjs JWT in the handshake query parameter `token`. The server also checks the client's IP address and validates the token's user. Obtain a token through the CNCjs sign-in/access-token workflow; see the [Server API](Server-API) for HTTP APIs.

`startup` means the socket has been accepted; it does not mean a serial connection exists. Its `ports` and `baudrates` are user-configured entries, not a discovery result. Request `list` to discover ports.

### Raw Socket.IO example

This Node.js example lists ports and attaches to the explicitly chosen port. Set `CNCJS_URL`, `CNCJS_TOKEN`, and `CNCJS_PORT` for your server and machine. Opening a serial connection can reset some boards. The example loads a program and leaves starting it to a separate action.

```js
const io = require('socket.io-client'); // 2.2.0
const socket = io(process.env.CNCJS_URL || 'http://localhost:8000', {
  path: '/socket.io',
  query: { token: process.env.CNCJS_TOKEN }
});
const port = process.env.CNCJS_PORT; // e.g. /dev/ttyACM0 or COM3

socket.on('connect_error', err => console.error('Connection error:', err));
socket.on('serialport:list', ports => console.log('Available ports:', ports));
socket.on('controller:state', (type, state) => console.log(type, state));
socket.on('workflow:state', state => console.log('Workflow:', state));
socket.on('startup', () => {
  socket.emit('list'); // result arrives through serialport:list
  if (!port) return;
  socket.emit('open', port, { controllerType: 'Grbl', baudrate: 115200 }, err => {
    if (err) return console.error('Open failed:', err);
    socket.emit('command', port, 'gcode:load', 'example.nc', 'G21\nG90\n', {},
      (loadErr, senderStatus) => {
        if (loadErr) return console.error('Load failed:', loadErr);
        console.log('Loaded, awaiting an explicit start:', senderStatus);
      });
  });
});

// Separate actions, after checking the machine and the loaded program:
// socket.emit('command', port, 'gcode:start');
// socket.emit('command', port, 'gcode:pause');
// socket.emit('command', port, 'gcode:resume');
// socket.emit('close', port, err => console.log('Close result:', err));
```

### Client helpers versus wire arguments

The in-tree browser controller (`src/app/lib/controller/Controller.js`) and `cncjs-controller` manage a selected `port`. **Do not include the port in their `command`, `write`, or `writeln` calls.** The raw socket requires it as the first argument after the event name.

```js
// With a controller helper that has connected and opened a port:
controller.command('gcode:load', 'example.nc', 'G21\nG90\n', {}, (err, status) => {
  if (err) return console.error(err);
  console.log(status);
});
controller.command('feedOverride', 10);
controller.write('?');       // Grbl real-time status query
controller.writeln('$G');   // Grbl parser-state query
```

`connect(host, options, callback)` forwards options to Socket.IO; its success callback runs on the first `startup`, not on serial open. `addListener(event, fn)` and `removeListener(event, fn)` handle the helper's supported event names. `connected` describes the socket connection; `port`, `type`, `state`, `settings`, and `workflow.state` describe its current controller. `command`, `write`, and `writeln` do nothing until `port` is set by `serialport:open`. `serialport:close` clears that selection and cached state.

The published `cncjs-controller@1.3.0` dependency has an older event allowlist: it does not forward `watchdir:change` or `autolevel:*` through `addListener`. Use `controller.socket.on(...)` for those events, or the updated in-tree helper. Its generic `command` method can still send new command names.

## Controller events emitted

Arguments below are those received by `socket.on(event, (...args) => ...)`. Use the helper's `addListener` for supported events. Controller events go to sockets attached to that port and generally **do not carry a port identifier**. Use separate sockets for unambiguous multi-port event streams. Global events are marked explicitly.

| Event | Arguments | Notes |
| --- | --- | --- |
| `startup` | `{ loadedControllers, baudrates, ports }` | To each accepted socket; `ports` are configured serial-port entries. |
| `config:change` | `config` | Global configuration-change notification. |
| `task:start` | `taskId` | Global server task-runner notification. |
| `task:finish` | `taskId, code` | Global task exit notification; `code` is the process exit code. |
| `task:error` | `taskId, err` | Global task failure. Task events do not indicate G-code program completion. |
| `watchdir:change` | `{ file }` | Global notification of a created, changed, or removed watch-directory entry; no operation kind is included. |
| `serialport:list` | `ports` | Requested discovery result: array of `{ port, manufacturer, inuse }`. Configured entries supplement detected ones, overriding duplicate metadata by path. |
| `serialport:change` | `{ port, inuse }` | Global serial open/close notification; true on open, false on close. |
| `serialport:open` | `{ port, baudrate, controllerType, inuse: true }` | Serial opened or subscriber attached to an open controller. |
| `serialport:close` | `{ port, inuse: false }` | Controller close notification. |
| `serialport:error` | `{ err, port }` | Serial open failure; not a generic response to commands or firmware errors. |
| `serialport:read` | `data` | Console text, sometimes annotated by the server. Automatic query replies can be suppressed; this is not an unfiltered serial-byte stream. |
| `serialport:write` | `data, context` | Console write notification. `context.source` identifies `client`, `server`, `feeder`, or `sender` where emitted. Not delivery/execution confirmation; not every streaming write is echoed. |
| `gcode:load` | `name, gcode, context` | Loaded Sender program, including the appended planner-drain `%wait` line. Replayed to late subscribers. |
| `gcode:unload` | none | Sender program unloaded. |
| `feeder:status` | `{ hold, holdReason, queue, pending, changed }` | `queue` is a **count**, not an array. |
| `sender:status` | `{ sp, hold, holdReason, name, context, size, total, sent, received, startTime, finishTime, elapsedTime, remainingTime }` | Spelling is `remainingTime`. `size` is G-code string length; `sp` is 0 (send-response) or 1 (character-counting). Times are milliseconds; start/finish are epoch timestamps. Acknowledgements/estimates do not directly measure physical motion. |
| `workflow:state` | `state` | String: `idle`, `running`, or `paused`; not an object or firmware machine state. |
| `controller:settings` | `controllerType, settings` | Settings snapshot; controller-dependent shape. |
| `controller:state` | `controllerType, state` | Machine snapshot; controller-dependent shape below. |
| `autolevel:update` | `{ current, total, probedPos, minZ, maxZ, maxDeviation }` | `current` is the **1-based count** collected; `probedPos` is the newest `{ x, y, z }` in mm, not the entire result array. |
| `autolevel:complete` | none | All expected probe reports collected. Fetch full results with `autolevel:getProbeState`; final retract can still be pending. |
| `message` | no defined application payload | Retained in the helper allowlist; these controllers do not emit a standalone application `message` event. `%msg` text supplies hold reasons instead. |

Legacy `<Type>:settings` and `<Type>:state` events (`Grbl`, `Marlin`, `Smoothie`, `TinyG`) are still emitted with the snapshot as their only argument. Prefer the generic controller events.

### Controller settings and state

Snapshots change as reports arrive; change detection and a 250 ms controller timer govern broadcasts. Commands do not guarantee immediate snapshots. Fields may initially be empty or appear only when reported. Positions frequently contain numeric strings; do not assume every value is numeric or every axis exists.

| Type | Settings shape | State shape and useful fields |
| --- | --- | --- |
| `Grbl` | `{ version, parameters, settings }`; settings include `$13` | `{ status, parserstate }`. `status` includes `activeState`, `mpos`, `wpos`, `ov`, and report-dependent `wco`, `subState`, `buf`, `pinState`, `accessoryState`, feed/spindle values. `parserstate` contains `modal`, `tool`, `feedrate`, `spindle`. |
| `Marlin` | Firmware fields such as `firmwareName`, `protocolVersion`, `machineType`, `extruderCount`, `uuid` | `{ pos, modal, ovF, ovS, extruder, heatedBed, hotend, rapidFeedrate, feedrate, spindle }`. `pos` includes x/y/z/e; temperatures include `deg`, `degTarget`, `power` when reported. No Grbl-style `status.activeState`. |
| `Smoothie` | `{ build: { version, date }, hardware: { mcu, sysclk }, parameters }` | `{ status, parserstate }`; position/active state under `status`, modal state under `parserstate.modal`; overrides can appear as `status.ovF`/`status.ovS`. |
| `TinyG` | Identification keys `fb`, `fbs`, `fbc`, `fv`, `hp`, `hv`, `id`, and multipliers `mfo`, `mto`, `sso` | `{ mt, pwr, qr, sr }`; `sr` includes `machineState`, `mpos`, `wpos`, `modal`, `velocity`, `line`, `feedrate`, `tool`, `tlo`, and spindle fields when available. |

There is no universal API conversion to mm. Grbl `$13` controls position-report units independently of modal units; Smoothie follows modal units. TinyG machine positions are treated as mm while work positions follow modal units. Marlin position handling depends on firmware/report behavior. Read settings and modal state before converting. Auto-level **stored results** and compensation input points use mm.

## Controller events handled

Arguments below follow `socket.emit(event, ...)`. `callback` is a Socket.IO acknowledgement, not an event listener; bracketed arguments are optional.

| Event | Raw arguments | Helper call | Behavior |
| --- | --- | --- | --- |
| `list` | none | `listPorts()` | Emits `serialport:list` to requester. **No acknowledgement**, even if the helper accepts a callback. Discovery errors are logged without a response. |
| `open` | `port, options, [callback]` | `openPort(port, options, callback)` | Opens or attaches to an existing controller. Callback receives `null` on success or an error on failure. |
| `close` | `port, [callback]` | `closePort(port, callback)` | Closes/destroys the shared controller. Missing controller is an error; the engine currently acknowledges `null` after controller close even if that close reported an error. |
| `command` | `port, cmd, ...args` | `command(cmd, ...args)` | Dispatches commands below. Only commands explicitly listing callbacks acknowledge them. |
| `write` | `port, data, [context]` | `write(data, context)` | Direct write, bypassing Feeder/Sender queues; no acknowledgement or newline. |
| `writeln` | `port, data, [context]` | `writeln(data, context)` | Direct write with newline, subject to Grbl real-time exception below; no acknowledgement. |

`port` is a server-side serial path, such as `/dev/ttyACM0` or `COM3`. `options` supports:

| Option | Meaning |
| --- | --- |
| `controllerType` | Defaults to `Grbl`; use an exact key from `startup.loadedControllers`: `Grbl`, `Marlin`, `Smoothie`, or `TinyG`. Deprecated `TinyG2` maps to `TinyG`. g2core uses the `TinyG` API key, not `g2core`. Server controller restrictions may expose fewer types. |
| `baudrate` | Numeric baud rate. Supply explicitly, e.g. `115200`: omitted socket values are forwarded as `undefined`, overriding the serial layer's nominal default. This key is lowercase `baudrate`, not `baudRate`. |
| `rtscts` | Boolean RTS/CTS flow control; defaults to false at the engine boundary. |
| `pin` | Optional `{ dtr: boolean, rts: boolean }` control-line flags applied after opening; failures to set flags are logged. |

Controllers are shared by **port path**, not socket. Opening an already-open port reuses existing type/options, subscribes the socket, and sends available snapshots: serial open, settings, state, Feeder, Sender, loaded program, and workflow. Connecting a socket alone does not subscribe it. On reconnect, open/attach again. Socket disconnect removes its subscription; it does not close the controller or automatically stop a running job. Closing affects every subscriber.

The engine drops commands/writes for missing or closed ports and logs the failure without acknowledgement. Unknown command names are also logged without acknowledgement. There is no generic request timeout/completion callback. Serialized `Error` objects may lose JavaScript properties; do not depend on `err.message` for every failure.

Grbl `writeln` omits the newline for recognized ASCII real-time commands and strings containing `\x80`–`\xff`. Prefer named real-time commands to avoid encoding/framing mistakes. Other controllers append `\n`.

## Commands

Use `socket.emit('command', port, cmd, ...args)` or `controller.command(cmd, ...args)`. Names are case-sensitive. Unless a row lists a callback, no acknowledgement is implemented.

### Program, Feeder, macro, and file commands

These commands have handlers in all four controller implementations.

| Command | Arguments after command name | Behavior |
| --- | --- | --- |
| `gcode:load` | `name, gcode, [context], [callback]` | Loads a **string** into Sender, appends `%wait` to drain the planner, emits `gcode:load`, and stops workflow. Does not start streaming. Callback `(err, senderStatus)`; context can be omitted by passing the callback in its place. |
| `gcode:unload` | none | Stops workflow, unloads Sender, emits `gcode:unload`. |
| `gcode:start` | none | Starts workflow (rewinding Sender on transition to running), resets Feeder (discarding its queue), advances Sender. |
| `gcode:pause` | none | Pauses workflow; Grbl sends `!`, Smoothie `suspend`, TinyG `!` plus queue query. Marlin pauses host streaming only. Buffered motion may continue. |
| `gcode:resume` | none | Resumes workflow, clears Feeder, and unholds/advances Sender; Grbl sends `~`, Smoothie `resume`, TinyG `~` plus queue query. Marlin resumes host streaming only. |
| `gcode:stop` | `[options]` | Stops workflow (rewinding Sender on transition to idle); see controller-specific behavior below. Does not unload the program. |
| `gcode` | `commands, [context]` | Enqueues a string or string array in Feeder; splits newline-separated text and removes blank lines. Manual feeding is separate from loading a Sender program. |
| `feeder:feed` | `commands, [context]` | Alias for `gcode`; requires commands to feed. |
| `feeder:start` | none | If workflow is not running, unholds/advances Feeder; also sends Grbl `~`, Smoothie `resume`, or TinyG cycle start/queue query. |
| `feeder:stop` | none | Resets Feeder (clears queue and hold/pending state). Does not retract already-sent motion. |
| `macro:load` | `id, [context], [callback]` | Looks up a configured macro by ID; loads its name/content into Sender. Callback as for `gcode:load`. |
| `macro:run` | `id, [context], [callback]` | Enqueues configured macro content through `gcode`. Callback `(null)` means enqueued, not executed. |
| `watchdir:load` | `file, [callback]` | Reads UTF-8 text using a path joined to the server watch-directory root, then loads Sender with empty context. Use a relative path such as `jobs/example.nc`. Callback reports read failure or load result. |
| `tool:change` | none | Enqueues configured manual tool-change/probe sequence, including movement, prompts, and pauses. Uses server tool configuration, not command arguments. |

`start`, `stop`, `pause`, and `resume` are deprecated aliases for the corresponding `gcode:*` commands. **`feeder:clear` is not implemented**, despite older helper comments/wiki content; use `feeder:stop` to reset Feeder.

Missing macro IDs are logged and **do not call the callback**. Paths and macro IDs refer to server resources, not client files. Loading replaces shared Sender state; it is not per-client staging.

`gcode:stop` details:

| Type | Behavior |
| --- | --- |
| `Grbl` | Default stops host workflow only. With `{ force: true }`, sends hold if state is `Run`, waits 500 ms, then soft-resets only if reported state is `Hold`. Conditional, not a guaranteed emergency stop. |
| `Marlin` | Stops host workflow only; ignores `force`. |
| `Smoothie` | Stops host workflow and sends `resume` if reported state is `Hold`; ignores `force`. |
| `TinyG` | Always requests queue report. With `{ force: true }`, firmware build `fb >= 101` gets Ctrl-D; `100 <= fb < 101` gets Ctrl-D and `M30`; older/unknown builds get `!`, `%`, `M30`. |

Feeder/Sender filters support `%wait [seconds]` (default 0.5 s), `%msg text`, assignments such as `%_x=posx`, and bracket expressions such as `G0 X[posx]`. `%wait` becomes a dwell and holds Sender until acknowledged; `%msg` supplies a subsequent hold prompt. `M0`/`M1` pause, and `M6` follows server tool-change policy. `context` supplies expression variables/metadata, not a port selector; use serializable values over Socket.IO. Direct `write`/`writeln` bypass this processing.

Grbl alarms gate Feeder execution. A streamed Grbl `error:` pauses workflow unless `state.controller.exception.ignoreErrors` is configured; inspect hold reasons and console output rather than assuming `sent` means a command succeeded. `holdReason`, when set, can contain `{ data, msg }` describing the pause/wait. On normal Sender completion the workflow transitions to `idle`; there is no separate Socket.IO `gcode:complete` event in these controllers.

### Machine control and support differences

Commands in this table take **no arguments**.

| Command | Grbl | Marlin | Smoothie | TinyG / g2core |
| --- | --- | --- | --- | --- |
| `feedhold` | `!` | Server trigger only; no firmware hold | `suspend` | `!`, queue query |
| `cyclestart` | `~` | Server trigger only; no firmware resume | `resume` | `~`, queue query |
| `statusreport` | `?` | Unknown command | `?` | `{"sr":null}` |
| `homing` | `$H` | `G28` | `$H` | `G28.2 X0 Y0 Z0` |
| `sleep` | `$SLP` | Unsupported (trigger only) | Unsupported (trigger only) | Unsupported (trigger only) |
| `unlock` | `$X` | Unsupported/no-op | `$X` | `{clear:null}` |
| `reset` | Stops workflow, resets Feeder, Ctrl-X | Stops workflow, resets Feeder, `M112` emergency stop | Stops workflow, resets Feeder, Ctrl-X | Stops workflow, resets Feeder, Ctrl-X |
| `jogCancel` | Real-time `0x85` | Unknown command | Unknown command | `!` then `%` queue flush |
| `motor:enable` | Unknown command | Feeder `M17` | Unknown command | Unknown command |
| `motor:disable` | Unknown command | Feeder `M18` | Unknown command | Unknown command |
| `energizeMotors:on` | Unknown command | Unknown command | Unknown command | Feeds `{me:0}`/`{pwr:n}` periodically using reported `mt`; no-op for zero timeout or active timer; limited to about 30 minutes. |
| `energizeMotors:off` | Unknown command | Unknown command | Unknown command | Clears energize timer and feeds `{md:0}`/`{pwr:n}`. |

Firmware hold/cycle-start and CNCjs workflow pause/resume are separate. For program control use `gcode:pause`/`gcode:resume`; `feedhold` alone does not set workflow to `paused`.

### Overrides

Pass one **numeric** `value`; strings are not interchangeable. Feed/spindle values are **percentage-point changes**, with `0` resetting to 100%, not absolute requested percentages. Rapid override uses an absolute percentage.

| Command | Grbl | Marlin | Smoothie | TinyG / g2core |
| --- | --- | --- | --- | --- |
| `feedOverride(value)` | Only `0`, `10`, `-10`, `1`, `-1`; real-time bytes `90`, `91`, `92`, `93`, `94` (hex) | Adds value to `ovF`, clamps 10–500%, feeds `M220S...` | Adds to `status.ovF`, clamps 10–200%, feeds `M220S...` | Adds to `mfo * 100`, clamps 5–200%, feeds `{mfo:...}` |
| `spindleOverride(value)` | Only `0`, `10`, `-10`, `1`, `-1`; bytes `99`, `9a`, `9b`, `9c`, `9d` (hex) | Adds to `ovS`, clamps 10–500%, feeds **`M221S...` (extrusion factor)** | Adds to `status.ovS`, clamps 10–200%, feeds `M221S...` | Adds to `sso * 100`, clamps 5–200%, feeds `{sso:...}` |
| `rapidOverride(value)` | `0`/`100`, `50`, `25` map to bytes `95`, `96`, `97` (hex) | Unsupported/no-op | Unsupported/no-op | `0`/`100`, `50`, `25` feed `{mto:1}`, `{mto:0.5}`, `{mto:0.25}` |

Other Grbl override values and unsupported rapid values are silently ignored. TinyG calculations depend on last reported settings; closely spaced changes can use stale values. `controller.command('feedOverride', 10)` increases by ten points; it does not request 10% feed.

The hexadecimal values above identify intended Grbl real-time character codes. At this revision the handlers pass JavaScript strings to `SerialConnection`, which forwards them to SerialPort without an explicit binary encoding. Observing the string in a mock or `serialport:write` does not establish that an extended character was transmitted as one byte; that transport boundary was not verified here.

### Laser commands

These handlers can energize a laser/spindle. `power` is a percentage; conversion makes it nonnegative but does not clamp to 100. `duration` is in **milliseconds**. Positive duration adds dwell/off commands; zero leaves output on until turned off separately. Queued off commands are not proof that output switched off.

| Command | Arguments | Behavior |
| --- | --- | --- |
| `lasertest:on` | `[power=0], [duration=0], [maxS]` | Grbl defaults `maxS=1000`, feeds `G1F1`, `M3S(maxS*power/100)`, then (if timed) `G4P(duration/1000)`, `M5S0`. TinyG uses the same sequence without `G1F1`. Marlin defaults `maxS=255`, feeds `M3S...`, then timed `G4 P(duration)`, `M5`. |
| `lasertest:on` (Smoothie) | `[power=0], [duration=0]` | Direct `M3`, `fire power`; if timed, `G4P(duration/1000)`, `fire off`, `M5`. Ignores `maxS`. P dwell interpretation depends on Smoothieware `grbl_mode`: implementation uses seconds, so timing differs if firmware interprets P as milliseconds. |
| `lasertest:off` | none | Grbl/TinyG enqueue `M5S0`; Marlin directly writes `M5`; Smoothie directly writes `fire off`, `M5`. |
| `laser:on` | `[power=0], [maxS=255]` | **Marlin only**: enqueues `M3S(maxS*power/100)` without timed off. Unknown on other types. |

### Auto-level commands

All four controllers have these handlers, but firmware support/report parsing determine whether probing works. Configure travel, units, and probing before starting. Handler availability is not proof of firmware capability.

| Command | Arguments | Behavior / callback |
| --- | --- | --- |
| `autolevel:start` | `params` | Enqueues probing through Feeder; no acknowledgement. Parameters below. |
| `autolevel:stop` | none | Calls controller `reset` and clears probe state; Marlin reset sends `M112`. |
| `autolevel:getProbeState` | **`null, callback`** | `(null, { state })`. Placeholder required: implementation reads callback from the second argument. |
| `autolevel:loadFromFile` | `filepath, [callback]` | Reads server UTF-8 whitespace-separated probe data; first three fields per nonempty line are x/y/z. Success `(null, { success: true, state })`; failure `(errorMessage, { success: false, state: null })`. Replaces positions/min/max, not grid configuration. |
| `autolevel:saveToFile` | `filepath, [callback]` | Writes server file as `x y z 0 0 0 0 0 0`, one point per line. Success `(null, { success: true, filepath })`; failure `(errorMessage, { success: false, filepath })`. |
| `autolevel:applyProbeCompensation` | `{ gcode, probeData }, [callback]` | Returns `(null, { compensatedGcode })`; does not load/start it. `gcode` is text; `probeData` is numeric `{ x, y, z }` points in mm. Fewer than three points returns original text. Grid spacing is detected from points. |

Probe state is `{ probedPositions: [{ x, y, z }], probePoints: [{ x, y }], minZ, maxZ, config }`, initially empty arrays and null min/max/config. Stored results use mm, with XY snapped to intended grid nodes and measured Z; `probePoints`/`config` retain commanded values. Fetch full state after progress/completion events:

```js
socket.on('autolevel:update', update => {
  console.log(`${update.current}/${update.total}`, update.probedPos);
});
socket.on('autolevel:complete', () => {
  socket.emit('command', port, 'autolevel:getProbeState', null, (err, result) => {
    if (err) return console.error(err);
    console.log(result.state.probedPositions);
  });
});
```

`autolevel:start` parameters:

| Parameter | Meaning |
| --- | --- |
| `mode` | `'full'` (default): grid; `'test'`: one probe at current XY, without creating a new collected-result grid. |
| `startX`, `endX`, `stepX`, `startY`, `endY`, `stepY` | Grid bounds/positive spacing in current machine units. Supply finite values with `end >= start`. Points are `start + n * step` up to the end; the end is included only when the spacing reaches it. Defaults are 0 for bounds and 10 for steps. |
| `clearanceZ`, `startZ`, `endZ` | Absolute Z retract, probe start/end coordinates in current units; supply all three (no usable controller defaults). |
| `feedrate` | Probe feedrate in current units/minute; required. First full-grid point uses half rate. |
| `scanDirection` | `'x'` (default) or `'y'`: sweep axis. |
| `scanPattern` | `'raster'` (default), `'zigzag'`, `'spiral-in'`, `'spiral-out'`. |

Cycle emits `G90`, retracts, moves to XY (full mode), moves to start Z, sends `G38.2 Z... F...`, and retracts. It does not select `G20`/`G21` or restore positioning mode. Reports are required to collect measurements; completion counts received points. Invalid grid options can throw; no generic callback validation/error envelope exists. File loading is not strict numeric validation: validate imports before compensation.

For example, after selecting mm units and verifying the following travel/probe coordinates for the machine, this parameter object describes a 3 × 3 zigzag grid (passing it to `autolevel:start` starts motion):

```js
const params = {
  mode: 'full',
  startX: 0, endX: 10, stepX: 5,
  startY: 0, endY: 10, stepY: 5,
  clearanceZ: 5, startZ: 1, endZ: -1, feedrate: 50,
  scanDirection: 'x', scanPattern: 'zigzag'
};
// controller.command('autolevel:start', params);
```

Compensation works on absolute XYZ coordinates, tracks `G20`/`G21`, and subdivides moves to adjust Z. Relative (`G91`) coordinate lines are copied unchanged with a warning. It skips certain probe/coordinate-system/dwell commands and does not implement arc interpolation: its subdivision is between XYZ endpoints, so do not assume `G2`/`G3` arcs are correctly compensated. Review the returned program before loading it; the API does not certify the compensated toolpath.

## Socket.io events

These are transport events, separate from machine events. Names match the Socket.IO 2 client used here; see [Socket.IO 2 client API](https://socket.io/docs/v2/client-api/).

| Event | Arguments | Meaning |
| --- | --- | --- |
| `connect` | none | Connected, including reconnection. Wait for `startup` before API initialization. |
| `connect_error` | `error` | Connection/handshake error. |
| `connect_timeout` | none | Connection timeout. |
| `error` | `error` | Transport error; distinct from `serialport:error`. |
| `disconnect` | `reason` | Socket disconnected. |
| `reconnect` | `attempt` | Reconnected; reattach to serial controller. |
| `reconnect_attempt` | `attempt` | Reconnection attempt. |
| `reconnecting` | `attempt` | Attempting reconnection. |
| `reconnect_error` | `error` | Reconnection attempt failed. |
| `reconnect_failed` | none | Exhausted configured reconnection attempts. |

## Implementation references and verification

The implementation is authoritative; links are pinned to the revision used here:

- [Socket.IO authentication, events, controller selection, port lifecycle](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/services/cncengine/CNCEngine.js)
- [Browser controller helper](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/app/lib/controller/Controller.js)
- [Grbl](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/Grbl/GrblController.js), [Marlin](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/Marlin/MarlinController.js), [Smoothie](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/Smoothie/SmoothieController.js), [TinyG](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/TinyG/TinyGController.js)
- [Feeder](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/lib/Feeder.js), [Sender](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/lib/Sender.js), [auto-level calculations](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/lib/autolevel.js)
- State definitions: [GrblRunner](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/Grbl/GrblRunner.js), [MarlinRunner](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/Marlin/MarlinRunner.js), [SmoothieRunner](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/Smoothie/SmoothieRunner.js), [TinyGRunner](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/controllers/TinyG/TinyGRunner.js)
- [Serial transport](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/lib/SerialConnection.js) and [watch-directory event/file handling](https://github.com/cncjs/cncjs/blob/7558bfb28aaabf76fc179e03659a4d4b87ab64de/src/server/services/monitor/index.js)

Verification compared the four command maps, runners, write paths, event producers, and shared helpers. This check passed **12 suites / 399 tests**, including fake-connection tests and an in-process Grbl auto-level simulator:

```sh
yarn jest src/server/controllers src/server/lib/__tests__/Sender.test.js src/server/lib/__tests__/autolevel.test.js --runInBand --coverage=false
```

All four JavaScript examples also passed syntax checks and execution with stubbed sockets/helpers; GitHub's Markdown renderer accepted all 12 tables. These checks verify source behavior and in-process simulation, not physical hardware, encoded serial-byte delivery, or an end-to-end authenticated Socket.IO connection. No hardware is needed to run these tests.
