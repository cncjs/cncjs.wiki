[Back to widgets](User-Guide#widgets)

Use Marlin to inspect a controller connected as **Marlin**. **Status Reports** shows feed rate and spindle values from controller state, not independent measurements. **Modal Groups** shows active modes such as units and distance mode.

## Read a report without changing heater targets

In the command menu, **Get Extruder Temperature (M105)** requests a temperature report. **Get Current Position (M114)** and **Get Firmware Version and Capabilities (M115)** are also queries. Read the replies in the [Console](Console-widget). None of these queries sets a heater target.

## Understand heater targets and readings

**Heater Control** has separate target inputs for **Extruder** and **Heated Bed**. Typing a value does not send it. The check mark sends the target and can start heating; the X requests a zero target for that heater. It does not cool the heater immediately. Use only values appropriate for the machine and material.

![Disconnected Marlin Heater Control with extruder and bed target inputs and check and X buttons](images/widgets/marlin.png)

*Disconnected Marlin view: the fields are target inputs, not temperature readings or suggested settings. No heater telemetry is present.*

When firmware reports them, **Extruder Temperature** and **Heated Bed Temperature** show the current and target values. **Extruder Power** and **Heated Bed Power** show the reported heater drive, not temperature. If readings or queries are missing, verify the port and controller type in [Connection](Connection-widget), then check which fields the firmware reports and which heaters are installed. A visible target input does not mean the machine has that heater.
