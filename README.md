# Clickjacking Multistage PoC

A single-page HTML test harness for examining iframe embedding, overlay placement and browser clickjacking-related restrictions during authorised security assessments.

> **Use only on applications you own or are explicitly authorised to test.** The demonstration input fields are local overlays, not a login form; do not enter real credentials.
> 

## Interface preview

Static interface preview showing the application preview area and overlay controls

!Static interface preview showing the application preview area and overlay controls

Static interface preview showing the application preview area and overlay controls

*Static HTML rendering of the interface before loading a target. This is **not** a live browser screenshot: dynamic controls, the iframe contents and JavaScript-created overlays are not shown. Actual browser appearance may differ.*

## Features

- **Iframe target preview:** Enter a URL and attempt to display it in an embedded iframe. The interface includes desktop, tablet and mobile preview sizing.
- **Iframe opacity slider:** Set iframe visibility from **0% (transparent)** to **100% (opaque)** without changing overlay opacity.
- **Draggable overlays:** Add and reposition Username and Password input fields, a Sign in button or a custom action button over the preview. The Password field masks typed characters.
- **Per-element CSS editor:** Select an overlay to independently change its width, height, border radius, font size, background colour, text colour and border colour. Slider and colour-picker changes are applied live.
- **Overlay appearance:** Adjust overlay opacity and a general button colour.
- **Email drag-and-drop demonstration:** Create a draggable text chip from the configured email value and attempt to drop it onto a compatible input. Browser restrictions may affect this interaction.
- **Overlay cleanup:** Remove selected overlays or clear them as needed.

## Getting started

1. Save `clickjacking_multistage_poc_iframe_opacity.html` locally.
2. Open the HTML file in a modern browser.
3. Enter the URL of an authorised test application and choose **Load URL**.
4. If embedding succeeds, use the overlay controls to add demonstration elements.
5. Select an overlay, then use **Selected element CSS** to change its styling.
6. Use **Iframe opacity** to vary the embedded page’s visibility separately from the overlays.
7. Record observations and confirm security-relevant results using browser developer tools and response headers.

## Important limitations

- A page can refuse to load inside an iframe because of `Content-Security-Policy: frame-ancestors` or `X-Frame-Options` restrictions. An iframe `load` event does **not** prove that the target rendered successfully.
- Cross-origin browser restrictions prevent this page from directly reading or controlling a target application’s DOM.
- The Username and Password overlays are demonstration inputs; they do not submit or persist credentials.
- This is a manual visual test harness, not an automated exploit or proof that clickjacking is possible.
- The supplied image is a **static rendering**, not a captured interactive browser session.

## Files

- `clickjacking_multistage_poc_iframe_opacity.html` — the application.
- `interface_static_preview.png` — static interface preview referenced by this README.
- `README.md` — this documentation.

Keep these files together so the image renders correctly in Markdown viewers such as GitHub or VS Code.# Clickjacking-PoC-Multistage-
This is a clickjacking PoC script with draggable elements and buttons to load the site on different devices
