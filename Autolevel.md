[Back to Autolevel Widget](User-Guide#autolevel-widget)

Autolevel measures surface height at multiple XY positions and uses those measurements to adjust the Z coordinates in a G-code file. Use it for jobs that need a consistent cutting depth across an uneven surface, such as PCB isolation milling. It supports Grbl, Marlin, Smoothie, and TinyG.

In the workspace, open **Manage Widgets**, select **Autolevel Widget**, and click **OK**.

> **Caution:** Both **Test Probe** and **Start Probing** can move the machine. Stay at the controls. Confirming **Stop Probing** resets the controller; check the controller state and work origin before continuing.

In the current interface, the **Test Probe** dialog starts the test only after you select **Start Test Probe**. **Start Probing** also opens a confirmation dialog. Before you confirm a full scan, check the probe area in the Visualizer and the scan order in the widget preview.

#### Tutorial: Probe a new surface

1. With the spindle stopped, secure the workpiece and verify the probe wiring and input using your controller’s documentation. Set the work coordinate origin for the job.
2. Select **Start New Probe**. In **Z-Axis Settings**, review **Clearance Z**, **Start Z**, **End Z**, and **Probe Feedrate**. Check that the clearance is above the workpiece and fixtures and that the probe travel stays within safe limits.
3. In **Probe Area**, set the XY bounds to cover the toolpath and set **Step X** and **Step Y** for the probe grid. If available, use **Scan Pattern** and **Scan Direction** to change the visit order without changing the grid. Check the path in the Visualizer before starting.
4. Run **Test Probe** to check contact at the current XY position. Do not proceed if contact is not detected or the motion is unexpected.
5. Select **Start Probing** and monitor the scan. Review **Probe Results** and the surface preview before applying compensation. If measurements are missing or unexpected, check the setup and probe again.

#### Tutorial: Apply compensation or reuse a probe file

1. Use the **Apply Compensation** view after a new scan. To reuse a saved `.probe` file, select **Load Probe Data** from the widget’s start screen. Only reuse it if the surface, fixture, and work coordinate origin still match the original scan.
2. Select **Load G-code file** in the Autolevel widget. CNCjs applies the probe data and loads the compensated program into the workspace as `AL_<filename>`.
3. Review the compensated toolpath and clearances in the Visualizer before running the job. To use the file elsewhere, select **Export Compensated G-code**. Select **Export Probe Data** to save the measurements for later use.

If you select **Stop Probing** and confirm, CNCjs resets the controller and cancels the scan. Check the controller state and work origin before continuing.

### Adjust Heightmap opacity in the 3D Visualizer

> **Preview:** This control is part of [PR #1077](https://github.com/cncjs/cncjs/pull/1077) and is not in the current release.

When the 3D Visualizer shows a heightmap from a probe scan or a loaded `.probe` file, select **Heightmap opacity** in the upper-right corner of the canvas. The default is **50%** if you have not saved a preference. Lower the opacity to see the toolpath more clearly. The Z-offset labels remain visible.

Opacity changes only the display. It does not change the probe data, the G-code, or whether compensation is applied.

![Compensated toolpath in the 3D Visualizer with Heightmap opacity at the default 50%](https://raw.githubusercontent.com/wiki/cncjs/cncjs/images/autolevel-heightmap-opacity-50.png)

![The same toolpath and view with Heightmap opacity reduced to 20%](https://raw.githubusercontent.com/wiki/cncjs/cncjs/images/autolevel-heightmap-opacity-20.png)

### Scan order

In **Probe Area**, **Scan Pattern** sets the order in which CNCjs visits the points. **Raster** visits each line in the same direction. **Zigzag** reverses direction on each new line. **Spiral In** starts outside and works inward; **Spiral Out** starts inside and works outward. **Scan Direction** offers **Along X Axis** or **Along Y Axis**. These settings change the visit order, not the grid. The setup view shows a scan preview.

![Zigzag scan along the Y axis](https://github.com/user-attachments/assets/02bbcc87-be81-4598-aeec-de8f42628d48)

*Earlier interface: Zigzag along Y. The control labeled Scan Axis here is now called Scan Direction.*

![Raster scan along the X axis](https://github.com/user-attachments/assets/57e271b4-157d-419c-83be-a2a1745a7c2c)

*Earlier interface: Raster along X.*
