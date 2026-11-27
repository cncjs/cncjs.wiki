[Back to widgets](User-Guide#widgets)

Use Smoothie to inspect a controller connected as **Smoothie**. In **Status Reports**, **State** comes from the controller's status report. **Feed Rate**, **Spindle**, and **Tool Number** come from parser state. Treat them as controller values, not independent measurements. **Modal Groups** shows the current modes, including the work coordinate system, distance mode, and units.

![Disconnected Smoothie widget with Status Reports and Modal Groups expanded](images/widgets/smoothie.png)

*The disconnected view shows where State, Feed Rate, Spindle, Tool Number, and the active modes appear. Dashes do not indicate an idle controller.*

## Request information or change controller state

Use the information button to inspect **Controller State** and **Controller Settings**. In the command menu, **Status Report (?)**, **View G-code Parameters ($#)** and **View G-code Parser State ($G)** request information. Check the [Console](Console-widget) for the replies.

**Homing ($H)** can move the machine. **Kill Alarm Lock ($X)** clears the lock; it does not home the machine or correct the cause of an alarm. Check the controller state and clearances before choosing either action.

If the widget shows no readings or the command menu is disabled, confirm the port is open and the selected type is **Smoothie** in the [Connection widget](Connection-widget). Then check whether the firmware sends the expected status and parser reports.
