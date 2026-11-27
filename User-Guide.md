<a name="index"></a>

- [Set up your workspace](#workspace)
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

## Widgets

### Connect and review a job

#### Connection Widget

Use this widget to open or close the serial connection to your controller.

#### Visualizer Widget

Use the Visualizer to inspect a G-code file and simulate its toolpath. In 3D mode, choose **Top View**, **Front View**, **Left Side View**, **Right Side View**, or **3D View**. CNCjs saves your selected view and restores it when you return to the workspace.

#### G-code Widget

Use this widget to check the program bounds and the status of G-code commands. The progress bar counts lines the controller has acknowledged, not lines sent. A full bar is not proof that the tool has stopped moving.

#### Console Widget

Use the Console to read controller messages and send commands to the connected controller. Open **Console Settings** to change the font size, terminal colors, rows, or columns. In the terminal, each command must fit on one line.

On a touch screen, select **Show command input** to open a separate command field. The terminal becomes read-only. Enter a command in the field, then select **Send**.

### Move and control tools

#### Axes Widget

Use this widget to see axis positions, jog, home, or set work zero. Menus show the command for the connected controller and offer different actions by controller. For example, **Home Machine** uses `$H` on Grbl, `G28` on Marlin and Smoothie, and `G28.2` with axis arguments on TinyG. Grbl needs firmware support for single-axis homing. Homing is not the same as setting work zero.

#### Probe Widget

Use a touch plate to set the work Z zero offset at a point. For a surface-height map, use Autolevel instead.

#### Autolevel Widget

Use Autolevel to measure surface height across a grid and adjust the Z coordinates in a G-code file.

- <a name="tutorial-probe-a-new-surface"></a>[Probe a new surface](Autolevel#tutorial-probe-a-new-surface)
- <a name="tutorial-apply-compensation-or-reuse-a-probe-file"></a>[Apply compensation or reuse a probe file](Autolevel#tutorial-apply-compensation-or-reuse-a-probe-file)

#### Tool Widget

Use this widget to manage tool changes during a job. See the [Tool Widget](Tool-Widget) and [Tool Change](Tool-Change) guides.

#### Spindle Widget

Use this widget to control the spindle.

#### Laser Widget

Use this widget to control laser intensity and turn the laser on or off.

### Check a controller

#### Grbl Widget

Use this widget to see Grbl state and access Grbl-specific actions.

> **Historical controller note:** The values below refer to the listed firmware versions. Check the status-mask documentation for your firmware before you change a controller setting.

Set `$10=2` for Grbl v1.1d (or `$10=15` for Grbl v0.9) to see planner buffer and receive buffer in queue reports.

![](https://cloud.githubusercontent.com/assets/447801/20649442/5912660e-b4fb-11e6-8ff8-60b2602f5d79.png)

#### Marlin Widget

Use this widget to see Marlin state and access Marlin-specific actions.

#### Smoothie Widget

Use this widget to see Smoothie state and access Smoothie-specific actions.

#### TinyG Widget

Use this widget to see TinyG state and access TinyG-specific actions.

### Add a workflow or view

#### Macro Widget

<a name="creating-variables"></a>
<a name="replacements"></a>
<a name="system-variables"></a>
<a name="bounding-box"></a>
<a name="machine-position"></a>
<a name="work-position"></a>
<a name="modal-group"></a>
<a name="examples"></a>

Use macros to automate repeated G-code tasks. See [Macros](Macros) for syntax, system variables, and examples.

#### Webcam Widget

Use this widget to monitor a camera. In **Webcam Settings**, choose **Use a built-in camera or a connected webcam** and select a video device, or choose **Connect to an IP camera** and enter its stream URL. For streaming on a Raspberry Pi, see the [webcam FAQ](FAQ#webcam-streaming-with-raspberry-pi) or the [CNCjs site FAQ](https://cnc.js.org/docs/faq/).

#### Custom Widget

<a name="set-up-a-custom-widget"></a>
<a name="adapt-the-embedded-page"></a>
<a name="follow-the-cncjs-color-scheme"></a>
<a name="receive-widget-fullscreen-notifications"></a>

Use this widget to embed a web page you trust in your workspace. See [Custom Widgets](Custom-Widgets) to set up the iframe, follow the color scheme, or receive fullscreen notifications.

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

### Machine Profiles

Use **Machine Profiles** to create or edit named profiles with machine limits. Select the profile for the current workspace in the Visualizer. The profile shows machine limits in the view; it does not set the controller's firmware limits.

<a name="my-account"></a>
<a name="account"></a>

### User Accounts

Use **User Accounts** to add or manage sign-in accounts for this CNCjs server. These accounts are separate from the local workspace settings.

![Earlier CNCjs account interface](https://cloud.githubusercontent.com/assets/447801/20375707/d036adbe-acbb-11e6-8b3f-514c06e7c9e4.png)

*Earlier interface: My Account. The current settings section is User Accounts.*

### Commands

Use **Commands** to define named system commands that run on the computer that hosts the CNCjs server. To send reusable G-code to the machine instead, use the [Macro Widget](#macro-widget).

### Events

Use **Events** to run an action automatically when a selected event occurs, for example when CNCjs loads a G-code file. The **Trigger** determines whether CNCjs runs a host command (**System**) or sends **G-code** to the controller. Some events allow only **System**.

### About

Use **About** to see your CNCjs version and control whether this client automatically checks for updates.

## Longer guides

- [Autolevel](Autolevel)
- [Macros](Macros)
- [Custom Widgets](Custom-Widgets)

<a name="keyboard-shortcuts"></a>
<a name="contour-shuttlexpress"></a>
<a name="shuttlexpress-settings"></a>
<a name="buttons"></a>
<a name="jog-wheel"></a>
<a name="shuttle-wheel"></a>
<a name="reduce-humming-sound-when-accelerating-and-decelerating"></a>

- [Keyboard Shortcuts and ShuttleXpress](Keyboard-Shortcuts-and-ShuttleXpress)
  - [Current keyboard shortcuts](Keyboard-Shortcuts-and-ShuttleXpress#current-keyboard-shortcuts)
  - [Configure ShuttleXpress](Keyboard-Shortcuts-and-ShuttleXpress#configure-shuttlexpress)