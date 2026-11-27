[Back to Visualizer](User-Guide#visualizer)

Use the Visualizer to load a G-code file and review its path before you run it. Open a port in the [Connection widget](Connection-widget) first. Check any [Events](User-Guide#events) configured to run when you open a port or load a file.

## Load a file and check the preview

- **Upload G-code** opens a file on the computer running your browser.
- **Browse...** in the upload menu opens the server's **Watch Directory**, when configured. Select an existing file and choose **Load G-code**. The watch directory belongs to the CNCjs server, not the browser's workspace settings.

![Visualizer showing a circular toolpath around a silhouette on a coordinate grid](https://raw.githubusercontent.com/cncjs/cncjs/f3c956b675f60d59c0c21c5bb8c4519d66e8230b/media/widgets/visualizer.png)

*Earlier Visualizer interface: the grid shows a loaded program's path before execution.*

In 3D mode, select **Top View**, **Front View**, **Left Side View**, **Right Side View**, or **3D View** to inspect the program from different angles. CNCjs saves the selected view. Select a machine profile to display its configured limits when those limits are shown. The profile does not change or verify firmware limits. Check the path, work origin, and [G-code bounds](G-code-widget) against your setup. The preview is not collision detection and does not know the actual location of clamps, fixtures, or stock.

## Keep the preview separate from motion

You do not need **Run** to preview a loaded file. **Run**, **Pause**, and **Resume** act on the real job, not the drawing. **Stop** becomes available after you pause. Do not assume **Pause** is an immediate physical stop; check the machine and controller state. The coloring of the displayed path follows [Sent](G-code-widget#read-streaming-progress), not actual tool position.

If the file controls are disabled, check the serial connection and workflow. Close the current file when the workflow is idle before uploading another with the toolbar. If the path is not visible, check whether **3D View** and WebGL are enabled and whether the file has finished loading.
