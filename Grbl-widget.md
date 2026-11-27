[Back to widgets](User-Guide#widgets)

Use Grbl to inspect a controller connected as **Grbl**. The information button shows **Controller State** and **Controller Settings**. Use the [Connection widget](Connection-widget) to check the selected controller type if the panel is empty or its command menu is disabled.

## Read status, modes, and buffers

- **Status Reports** shows the controller state, feed rate, spindle value and tool number. Some values come from the parser state when the status report does not include them.
- **Modal Groups** shows the active G-code modes, such as units, distance mode and work coordinate system. These modes affect the interpretation of subsequent commands.
- **Queue Reports** shows **Planner Buffer** and **Receive Buffer** when the firmware reports them. These represent space in the motion planner and serial receive buffer, not job progress or confirmation of completed motion.

> **Historical controller note:** The values below refer only to the listed firmware versions. Check the status-mask documentation for your firmware before changing a controller setting. If the controller is connected but **Queue Reports** is absent, first check which fields its firmware sends.

Set `$10=2` for Grbl v1.1d (or `$10=15` for Grbl v0.9) to see planner buffer and receive buffer in queue reports.

![Earlier Grbl widget with Planner Buffer and Receive Buffer readouts](https://cloud.githubusercontent.com/assets/447801/20649442/5912660e-b4fb-11e6-8ff8-60b2602f5d79.png)

*Earlier Grbl interface: Queue Reports shows separate planner and receive buffer values.*

## Use the command menu

**Status Report (?)**, **Settings ($$)**, and **View G-code Parser State ($G)** request information. Read their replies in the [Console](Console-widget). In contrast, **Check G-code Mode ($C)** toggles a controller mode, **Homing ($H)** can move the machine, and **Kill Alarm Lock ($X)** clears the lock without fixing the cause of an alarm. **Sleep ($SLP)** also changes controller state. A visible or enabled menu item is not a check that it is safe to use.
