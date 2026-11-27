[Back to widgets](User-Guide#widgets)

Use Webcam to view the work area in CNCjs. It does not require a serial connection. The widget starts off by default; use its header switch to enable it. A feed can lag or stop. Do not use it as a substitute for checking the work area or as a safety interlock.

![Earlier Webcam widget with its header controls and a view of the work area](https://raw.githubusercontent.com/cncjs/cncjs/f3c956b675f60d59c0c21c5bb8c4519d66e8230b/media/widgets/webcam.png)

*Earlier interface: the camera view sits below the toggle, settings, and refresh controls in the header.*

## Choose a source

Open **Webcam Settings** with the gear button. In **Media Source**, choose one of the following:

- **Use a built-in camera or a connected webcam** uses a video device available to the browser, not necessarily a device attached to the CNCjs server. Choose a device or **Automatic detection**, then select **Save Changes**.
- **Connect to an IP camera** uses a stream URL the browser can reach. Enter a direct compatible stream, not a camera login page. For Motion JPEG and restreaming RTSP, see the [webcam FAQ](FAQ#webcam-streaming-with-raspberry-pi), [Restream RTSP to M-JPEG](FAQ#restream-rtsp-to-m-jpeg), or the [CNCjs site FAQ](https://cnc.js.org/docs/faq/).

## Adjust or recover the picture

Use **Flip Horizontally** or **Flip Vertically** to correct the display orientation. **Refresh** reloads an enabled network image stream. For a local camera, switch the widget off and on to request the device again. Reopen **Webcam Settings** to update the device list after plugging in a camera.

If the local camera is blank, check the browser's camera permission, whether the origin permits camera access, and whether another app uses the device. If a network feed is blank, open the direct stream URL in a separate tab on the same computer and check for reachability or mixed-content restrictions.
