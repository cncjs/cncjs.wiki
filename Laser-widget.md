[Back to widgets](User-Guide#widgets)

Use Laser to read or adjust the controller's output override on a compatible laser system. **Laser Intensity Control** shows the spindle or laser override as a percentage of the programmed output. It does not measure optical power. The percentage buttons request relative changes; the reset button restores the normal override. Neither the display nor the reset button confirms the laser is off.

## Recognize the test controls

**Laser Test** is a separate action that can turn on the physical laser. **Power (%)**, **Test duration**, and **Maximum value** are test inputs, not readings. **Laser Off** requests that the controller stop the output; it is not a hardware interlock or proof that the source is safe to approach.

![Disconnected Laser widget showing Laser Intensity Control and disabled Laser Test and Laser Off buttons](images/widgets/laser.png)

*With no controller connected, the override has no reading and the test buttons are disabled. The displayed inputs are not suggested settings.*

Use these controls only with a compatible machine and its required enclosure and safeguards. Availability depends on a [serial connection](Connection-widget) and the controller, and the override reading depends on controller data. An enabled button does not check the work area, verify the firmware configuration, or make the machine safe to test.
