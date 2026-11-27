[Back to widgets](User-Guide#widgets)

Use Probe to locate a single contact point, for example to establish Z zero with a touch plate. Use [Autolevel](Autolevel) instead if you need to measure a grid of surface heights and compensate a G-code file.

## Configure the probe

| Control | What it changes |
| --- | --- |
| **Probe Axis** | The axis that moves: X, Y, or Z. |
| **Probe Command** | The direction and trigger behavior: `G38.2` and `G38.3` move toward contact; `G38.4` and `G38.5` move away to detect release. `G38.2` and `G38.4` signal failure if the expected transition does not occur. Check what your firmware supports. |
| **Probe Depth** | The maximum probe travel in the displayed units. |
| **Probe Feedrate** | The feed rate for the probe move. |
| **Touch Plate Thickness** | The correction for the plate between the tool and the reference surface. |
| **Retraction Distance** | The separate relative move after probing. Check its direction and clearance in the command preview. |

![Disconnected Probe widget with its axis, command, depth, feed rate, touch plate, and retraction fields](images/widgets/probe.png)

*The disconnected panel shows the probe controls. The values are example inputs, not recommendations.*

## Review the move and offset before you run it

1. Check the actual probe input and verify that the expected contact or release is detected. Confirm travel clearance in both directions, the correct axis and units, and a clear path for retraction.
2. Select **Probe** to open the command preview. By default, CNCjs generates commands to set the work offset for the selected axis. **Apply tool length offset** generates a separate tool length offset instead. Use that option only if your firmware supports the generated commands and you intend to replace the current tool length offset.
3. Verify the active work coordinate system and the generated commands. **Run Probe** sends them to the controller and can move the machine and change offsets. Check the [Console](Console-widget) for a probe error and the [Axes](Axes-widget) readout for the resulting position. Do not continue after a failed or unexpected result until you verify the reference.

If **Probe** is disabled, check the serial connection and make sure the CNCjs workflow is idle, not paused. Grbl and Smoothie must report **Idle**. TinyG must report **Ready**, **Program Stop**, or **Program End**. Marlin has no extra controller-state gate here; firmware support and machine clearances still matter.
