[Back to widgets](User-Guide#widgets)

Use TinyG to inspect a controller connected as **TinyG**. In **Status Reports**, **State** is the reported machine state, **Feed Rate** is the reported feed setting, **Velocity** is the reported current speed, and **Line** is the controller's line field. **Queue Reports** shows the **Planner Buffer** value; neither it nor **Line** is the CNCjs job progress counter. **Modal Groups** shows active G-code modes.

![Disconnected TinyG widget with Planner Buffer, State, Feed Rate, Velocity, and Line fields](images/widgets/tinyg.png)

*The disconnected view shows where the queue and status fields appear. Zeros here are not controller measurements.*

## Read data without changing machine state

**Status Report (?)**, **Show System Settings**, and **Show All Settings** request data. Read their replies in the [Console](Console-widget). **Queue Flush (%)** and **Kill Job (^d)** affect the job, and **Clear Alarm ($clear)** or **Restore Defaults** changes controller state or configuration. Do not use these actions to refresh a display.

**Power Management** shows motor power when the controller reports it. Reading the bars does not change motor power. **Enable Motors** and **Disable Motors** send motor-power commands. Disabling the motors can remove holding torque, so an axis can move under load or gravity.

If readings or motor controls are missing, check the open port and controller type in [Connection](Connection-widget), then check the firmware reports. The Power Management controls and bars need motor power data; an empty panel does not mean the motors are off.
