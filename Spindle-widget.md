[Back to widgets](User-Guide#widgets)

Use Spindle to send manual spindle and coolant commands to a compatible controller. **Spindle Speed** is the requested RPM used with the start buttons, not a measured speed. Editing the field does not send a command. The selected button can reflect the controller's modal state; it does not verify rotation or coolant flow.

| Button | What it requests |
| --- | --- |
| **M3** / **M4** | Start clockwise / counterclockwise rotation. If the speed field is positive, CNCjs includes that value. If it is zero, CNCjs sends the start command without a speed value; zero in this field is not a stop. |
| **M5** | Stop spindle rotation. |
| **M7** / **M8** | Turn on mist / flood coolant. |
| **M9** | Turn off coolant. |

![Disconnected Spindle widget with M3 through M5 spindle buttons, M7 through M9 coolant buttons, and an RPM field](images/widgets/spindle.png)

*The disconnected panel shows the command buttons and requested speed. The RPM value is not a recommendation or a feedback reading.*

The controller, spindle, and wiring determine which directions and outputs actually work. Confirm the work area is clear before requesting rotation. Use the [Console](Console-widget) to check for rejected commands.

If the buttons are disabled, check the connection and CNCjs workflow. The widget disables the buttons while the workflow is running. With the workflow not running, it accepts Grbl and Smoothie **Idle** or **Hold**, and TinyG **Ready**, **Program Stop**, **Program End**, or **Hold**. Marlin has no additional controller-state check here. These conditions only enable the controls; they do not prove the spindle is safe to handle.
