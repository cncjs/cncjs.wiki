[Back to Custom Widget](User-Guide#custom-widget)

The Custom Widget embeds a web page in the CNCjs workspace. Use a widget page you trust. To build your own, start with the [CNCjs widget boilerplate](https://github.com/cncjs/cncjs-widget-boilerplate).

#### Set up a custom widget

1. In the workspace, open **Manage Widgets**, select **Custom Widget**, and click **OK**.
2. In the widget header, click the gear icon (**Edit**).
3. Enter a **Title** and **URL**, then click **Save Changes**. Use a browser-accessible URL or a CNCjs mount path such as `/widget/` if you have [configured that mount](https://github.com/cncjs/cncjs#usage).
4. If the widget is disabled, click **Enable** in its header to load the page.

The page must allow embedding in an iframe. If it does not load, open its URL in a separate tab to check that it is reachable, then check the browser console for framing or mixed-content errors.

Choose **More → Enter Full Screen** to expand the widget within the CNCjs workspace. Choose **More → Exit Full Screen** to return to the workspace layout.

#### Adapt the embedded page

##### Follow the CNCjs color scheme

On CNCjs versions with a light/dark setting, use [`prefers-color-scheme`](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme#embedded_elements) in the embedded page’s stylesheet. It follows the embedding element’s CSS color scheme, including across origins. The iframe does not need to read CNCjs’s `data-color-mode` attribute or receive a theme message.

```css
:root {
  color-scheme: light dark;
}

@media (prefers-color-scheme: dark) {
  body {
    background-color: #181818;
    color: #eee;
  }
}
```

##### Receive widget fullscreen notifications

This example listens for the initial `change` reply and later `widget:fullscreenchange` messages. The messages describe the widget layout, not browser fullscreen. Register the listener before your widget sends its existing `connect` message. Set `cncjsOrigin` to the exact origin of your CNCjs instance.

```js
const cncjsOrigin = 'http://localhost:8000';

window.addEventListener('message', (event) => {
  if (event.source !== window.parent || event.origin !== cncjsOrigin) {
    return;
  }

  const { type, payload } = event.data?.action ?? {};
  if (type !== 'change' && type !== 'widget:fullscreenchange') {
    return;
  }

  // Serial port changes do not include fullscreen.
  if (typeof payload?.fullscreen === 'boolean') {
    document.documentElement.classList.toggle('widget-fullscreen', payload.fullscreen);
  }
});
```

Use `.widget-fullscreen` in the embedded page’s stylesheet to show more detail when the widget has more room.
