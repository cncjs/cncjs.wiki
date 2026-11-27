[Back to widgets](User-Guide#widgets)

Use G-code to check the bounds of a loaded file and track how far CNCjs has streamed it. This widget does not load or run a file. Use the [Visualizer](User-Guide#visualizer) for those controls.

## Read the program bounds

The table shows **Min**, **Max**, and **Dimension** for X, Y, and Z. **Dimension** is the span from minimum to maximum, not a coordinate. Check the displayed units (`mm` or `in`) against your setup; they follow the controller's reported units. Before a file is loaded, the bounds can be zero and progress can be absent.

![G-code widget showing the Axis, Min, Max, and Dimension columns](https://raw.githubusercontent.com/cncjs/cncjs/f3c956b675f60d59c0c21c5bb8c4519d66e8230b/media/widgets/gcode.png)

*Earlier interface: the XYZ bounds table is shown before a program is loaded. The progress fields in current versions differ.*

## Read streaming progress

| Readout | What it counts |
| --- | --- |
| **Sent** | Lines the CNCjs sender has processed and advanced past. This includes lines the sender processes locally and does not write to the serial port. |
| **Received** | Lines the sender marks as acknowledged. It includes locally skipped lines and, on Grbl, lines that receive an `error:` reply while streaming. |

The progress bar follows **Received**. The Visualizer colors the toolpath by **Sent**. Neither shows the actual tool position. A full bar does not prove that every line succeeded or that the machine has stopped. Check the controller state and read the [Console](Console-widget) for errors.

**Start Time**, **Elapsed Time**, **Finish Time**, and **Remaining Time** appear when the sender has enough information. Remaining time is an estimate based on the rate of acknowledgments, not a calculation of the remaining machine motion.
