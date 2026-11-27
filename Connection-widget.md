[Back to widgets](User-Guide#widgets)

Use Connection to open or close the serial link between the CNCjs server and the controller.

## Choose a port and open it

1. Select the controller type if more than one is offered. Match the firmware on your controller.
2. Select **Port** and set **Baud rate** to the rate required by that controller. If the device is absent, use **Refresh ports** while disconnected. Refresh updates the list; it does not open the port.
3. Select **Open**. When the port opens, the button changes to **Close**. Check the [Console widget](Console-widget) for a connection message and the controller's replies.

![Disconnected Connection widget with port, baud rate, serial options, and a disabled Open button](images/widgets/connection.png)

*This disconnected example shows the port and baud rate fields. The server offers only one controller type in this view.*

## Serial options and automatic connection

**Set DTR line status upon opening**, **Set RTS line status upon opening**, and **Use RTS/CTS flow control** change how the port opens. Leave them unchanged unless your controller or adapter requires them. A locked port is already in use in CNCjs; its baud rate cannot be changed from this widget while it is in use.

With **Connect automatically** enabled, CNCjs attempts to open the saved port when the initial port list includes it. If the port is absent initially, a later refresh can trigger the first attempt when it finds the port. This is not a continuous reconnect loop. If the attempt fails, check the device and select **Open** manually.

If **Open** is disabled, check that you selected both a port and a baud rate and that an open is not already in progress. If CNCjs cannot open the port or the controller does not respond, check the USB connection, the server's serial-port access, and whether another program owns the device. See [Troubleshooting](Troubleshooting#experienced-unexpected-errors-during-data-transmission).
