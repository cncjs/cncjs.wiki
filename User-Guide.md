<a name="index"></a>

- [Set up your workspace](#workspace)
- [Preview a file in the Visualizer](#visualizer)
- [Find a widget](#widgets)
- [Change settings](#settings)

## Workspace

### Connect and review a G-code file

> **Caution:** CNCjs can run actions when you open a port or load a file. If you configured [Events](#events), check those actions before you connect or load a file. Do not select **Run** to preview a job.

1. In the **Connection** widget, select your controller type if the choices appear.
2. Select the serial device in **Port**.
3. Set **Baud rate** to the rate your controller requires.
4. Select **Open**.
5. In the Visualizer, select **Upload G-code**.
6. Select the file to load.
7. Review the toolpath in the Visualizer.
8. Check the units and XYZ bounds in the **G-code** widget.

### Arrange your widgets

1. Open **Manage Widgets** in a side panel.
2. Select the widgets to show.
3. Select **OK**.
4. Drag a widget by its header to move it within or between the side panels. The center area is fixed.

Use **Collapse** or **Expand** in a widget header, or **Collapse All** or **Expand All** in the panel. Depending on the widget, its header or **More** menu offers **Edit**, **Enter Full Screen**, **Exit Full Screen**, **Fork Widget**, or **Remove Widget**. **Fork Widget** makes a separate copy of the widget and its settings.

These actions change your current layout. To make a backup, use [Workspace settings](#workspace-settings).

![CNCjs workspace with the Visualizer and side panels](https://raw.githubusercontent.com/cncjs/cncjs/master/media/widgets.png)

*Earlier workspace layout. The controls in your version can look different.*

<a name="visualizer-widget"></a>

## Visualizer

Use the Visualizer in the center of the workspace to load a G-code file and review its path before you run it. Open a port in the [Connection widget](Connection-widget) first. Check any [Events](#events) configured to run when you open a port or load a file.

### Load a file and check the preview

- **Upload G-code** opens a file on the computer running your browser.
- **Browse...** in the upload menu opens the server's **Watch Directory**, when configured. Select an existing file and choose **Load G-code**. The watch directory belongs to the CNCjs server, not the browser's workspace settings.

![Visualizer showing a circular toolpath around a silhouette on a coordinate grid](https://raw.githubusercontent.com/cncjs/cncjs/f3c956b675f60d59c0c21c5bb8c4519d66e8230b/media/widgets/visualizer.png)

*Earlier Visualizer interface: the grid shows a loaded program's path before execution.*

In 3D mode, select **Top View**, **Front View**, **Left Side View**, **Right Side View**, or **3D View** to inspect the program from different angles. CNCjs saves the selected view. Select a machine profile to display its configured limits when those limits are shown. The profile does not change or verify firmware limits. Check the path, work origin, and [G-code bounds](G-code-widget) against your setup. The preview is not collision detection and does not know the actual location of clamps, fixtures, or stock.

### Keep the preview separate from motion

You do not need **Run** to preview a loaded file. **Run**, **Pause**, and **Resume** act on the real job, not the drawing. **Stop** becomes available after you pause. Do not assume **Pause** is an immediate physical stop; check the machine and controller state. The coloring of the displayed path follows [Sent](G-code-widget#read-streaming-progress), not actual tool position.

If the file controls are disabled, check the serial connection and workflow. Close the current file when the workflow is idle before uploading another with the toolbar. If the path is not visible, check whether **3D View** and WebGL are enabled and whether the file has finished loading.

## Widgets

Widgets are listed in alphabetical order. Use [Manage Widgets](#arrange-your-widgets) to show widgets that are not in your workspace.

- <a name="move-and-control-tools"></a><a name="autolevel-widget"></a>[Autolevel widget](Autolevel) — Measure surface heights on a grid and compensate a G-code file for an uneven surface.
  - <a name="tutorial-probe-a-new-surface"></a>[Probe a new surface](Autolevel#tutorial-probe-a-new-surface)
  - <a name="tutorial-apply-compensation-or-reuse-a-probe-file"></a>[Apply compensation or reuse a probe file](Autolevel#tutorial-apply-compensation-or-reuse-a-probe-file)
- <a name="axes-widget"></a>[Axes widget](Axes-widget) — Read machine and work positions, jog, home, or set work zero.
- <a name="connect-and-review-a-job"></a><a name="connection-widget"></a>[Connection widget](Connection-widget) — Choose a controller and serial settings, then open or close the port.
- <a name="console-widget"></a>[Console widget](Console-widget) — Read controller replies and errors or send a command.
- <a name="add-a-workflow-or-view"></a><a name="custom-widget"></a><a name="set-up-a-custom-widget"></a><a name="adapt-the-embedded-page"></a><a name="follow-the-cncjs-color-scheme"></a><a name="receive-widget-fullscreen-notifications"></a>[Custom widget](Custom-Widgets) — Embed a web page in the workspace.
- <a name="g-code-widget"></a>[G-code widget](G-code-widget) — Check program bounds, elapsed time, and streaming progress.
- <a name="check-a-controller"></a><a name="grbl-widget"></a>[Grbl widget](Grbl-widget) — Read Grbl status, active modes, and buffer reports.
- <a name="laser-widget"></a>[Laser widget](Laser-widget) — Read or adjust the output override and find the separate laser test controls.
- <a name="macro-widget"></a><a name="creating-variables"></a><a name="replacements"></a><a name="system-variables"></a><a name="bounding-box"></a><a name="machine-position"></a><a name="work-position"></a><a name="modal-group"></a><a name="examples"></a>[Macro widget](Macros) — Save reusable G-code with variables and expressions.
- <a name="marlin-widget"></a>[Marlin widget](Marlin-widget) — Read Marlin reports and set heater targets on supported hardware.
- <a name="probe-widget"></a>[Probe widget](Probe-widget) — Find a single contact point and set a work offset or supported tool length offset.
- <a name="smoothie-widget"></a>[Smoothie widget](Smoothie-widget) — Read Smoothie status and active modes, or open the controller command menu.
- <a name="spindle-widget"></a>[Spindle widget](Spindle-widget) — Command spindle speed, direction, and supported coolant outputs.
- <a name="tinyg-widget"></a>[TinyG widget](TinyG-widget) — Read TinyG status, queue, and motor reports.
- <a name="tool-widget"></a>[Tool widget](Tool-Widget) — Choose how CNCjs handles `M6`, or see [Tool change](Tool-Change) for the separate macro workflow.
- <a name="webcam-widget"></a>[Webcam widget](Webcam-widget) — View a local camera or network stream in the workspace.

## Settings

### General

Use **General** to change the interface language or appearance. In **Color mode**, select **Light** or **Dark**, then select **Save Changes**. This changes the CNCjs interface, not the controller.

<a name="workspace-1"></a>

### Workspace settings

Use **Settings → Workspace** to back up, replace, or reset the current client's workspace configuration. These actions do not back up or reset the controller firmware or CNCjs server records.

- **Export** downloads a copy of your current workspace settings.
- **Import** replaces your current workspace settings with those from a file. Export a backup before you confirm the import.
- **Restore Defaults** replaces your current workspace settings with the defaults. Export a backup before you confirm the reset.

### Controller

Use **Controller** to choose how the CNCjs server responds to an error in a running G-code program. **Continue execution when an error is detected in the G-code program** lets the program continue instead of pausing on the error. Leave this option off unless you understand the effect on your machine.

### Machine profiles

Use **Machine Profiles** to create or edit named profiles with machine limits. Select the profile for the current workspace in the Visualizer. The profile shows machine limits in the view; it does not set the controller's firmware limits.

<a name="my-account"></a>
<a name="account"></a>

### User accounts

Use **User Accounts** to add or manage sign-in accounts for this CNCjs server. These accounts are separate from the local workspace settings.

![Earlier CNCjs account interface](https://cloud.githubusercontent.com/assets/447801/20375707/d036adbe-acbb-11e6-8b3f-514c06e7c9e4.png)

*Earlier interface: My Account. The current settings section is User Accounts.*

### Commands

Use **Commands** to define named system commands that run on the computer that hosts the CNCjs server. To send reusable G-code to the machine instead, see the [Macro widget](Macros).

### Events

Use **Events** to run an action automatically when a selected event occurs, for example when CNCjs loads a G-code file. The **Trigger** determines whether CNCjs runs a host command (**System**) or sends **G-code** to the controller. Some events allow only **System**.

### About

Use **About** to see your CNCjs version and control whether this client automatically checks for updates.

<a name="longer-guides"></a>

## Related workflows

- [Tool change](Tool-Change) — Follow the original manual tool change macro workflow. To configure how CNCjs handles `M6` instead, use the [Tool widget](Tool-Widget).

<a name="keyboard-shortcuts"></a>
<a name="contour-shuttlexpress"></a>
<a name="shuttlexpress-settings"></a>
<a name="buttons"></a>
<a name="jog-wheel"></a>
<a name="shuttle-wheel"></a>
<a name="reduce-humming-sound-when-accelerating-and-decelerating"></a>

- [Keyboard shortcuts and ShuttleXpress](Keyboard-Shortcuts-and-ShuttleXpress)
  - [Current keyboard shortcuts](Keyboard-Shortcuts-and-ShuttleXpress#current-keyboard-shortcuts)
  - [Configure ShuttleXpress](Keyboard-Shortcuts-and-ShuttleXpress#configure-shuttlexpress)
- [Using pendants](Using-Pendants)

If something does not work, see [Troubleshooting](Troubleshooting) or the [FAQ](FAQ).