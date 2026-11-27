[Back to widgets](User-Guide#widgets)

Use Console to read controller replies and errors, or send a command to a connected controller. A line prefixed with `>` indicates outgoing data; replies such as `ok`, `error:` and alarm messages come from the controller. The exact replies vary by firmware. If you see **No serial connection**, open a port in the [Connection widget](Connection-widget) first.

![Earlier Console widget showing Grbl help replies and a separate command input](https://raw.githubusercontent.com/cncjs/cncjs/f3c956b675f60d59c0c21c5bb8c4519d66e8230b/media/widgets/console.png)

*Earlier interface: controller replies appear in the terminal below the separate command field.*

## Send a command or read the log

- **Terminal:** type a command and press Enter. Check before pasting: the terminal sends each nonempty pasted line immediately. Some controller control keys are also sent without Enter.
- **Separate command field:** select **Show command input** in the widget header. The terminal becomes read-only. Enter one command in the field and select **Send**. This is useful on a touch screen.

> **Caution:** A command can move the machine, turn on a tool, or change controller settings. Read the full command and check the controller and work area before sending it. To inspect a G-code file, use the [Visualizer](User-Guide#visualizer) instead of pasting it into the terminal.

## Adjust the display

Open **Console Settings** with the gear button to change the font size, terminal colors, **Rows** or **Columns**. A typed command must fit on one terminal line. If the terminal rejects a line that does not fit, clear the current input and increase **Columns**, or use the separate command field. If replies stop or contain unexpected errors, check the connection and the [serial troubleshooting guide](Troubleshooting#experienced-unexpected-errors-during-data-transmission).
