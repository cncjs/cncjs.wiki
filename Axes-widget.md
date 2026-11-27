[Back to widgets](User-Guide#widgets)

Use Axes to read positions, jog the machine, home it, or set the origin for a job.

## Read positions and set zero

- **Machine Position** is relative to the controller's machine reference. **Home Machine** runs a homing cycle to establish that reference. It can move the machine.
- **Work Position** is relative to the work origin. **Zero Out Work Offsets** makes the current position read zero for the selected axes. **Set Work Offsets** lets you enter a different position. These actions change the coordinate offset, not the machine's location.
- **Go To Work Zero** moves to the existing work origin only in absolute distance mode (`G90`). The button does not change the distance mode or set a new origin. In incremental mode (`G91`), zero is a distance of zero, not a destination. **Go To Machine Zero** moves in machine coordinates where supported; it is not a homing cycle.

Check the active work coordinate system, distance mode, and units before setting zero or commanding a move. The axis menus vary by controller. For example, Grbl needs firmware support for single-axis homing. Marlin can show the same values in both position columns because this widget uses the same position report for both.

![Axes widget with machine and work position columns and jog controls](https://raw.githubusercontent.com/cncjs/cncjs/f3c956b675f60d59c0c21c5bb8c4519d66e8230b/media/widgets/axes.png)

*Earlier interface: the two position columns are above the directional buttons and jog-distance row.*

## Jog an axis

Select a jog distance, check the displayed units, and use the direction buttons. The distance is the increment for a single jog. To use direct-axis keys, first enable **Keypad jogging** in the widget header. This opt-in prevents those shortcuts from moving the machine when keypad jogging is off. See [current keyboard shortcuts](Keyboard-Shortcuts-and-ShuttleXpress#current-keyboard-shortcuts).

If a control is disabled, check the [Connection widget](Connection-widget) and the CNCjs workflow. Axes blocks motion controls while the workflow is running and turns keypad jogging off when a job starts. With the workflow not running, the widget accepts Grbl and Smoothie **Idle** or **Run**, and TinyG **Ready**, **Program Stop**, **Program End**, or **Run**. Marlin has no additional controller-state check here. A state accepted by the widget is not a clearance check.
