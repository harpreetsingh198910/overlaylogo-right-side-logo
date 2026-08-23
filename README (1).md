# OBS Overlay Website

Upload the contents of this folder to the root of a GitHub Pages repository — **including `logo.mp4`**, which must stay in the same folder as `index.html` and `overlay.html` (it's loaded via a relative path).

The site opens from index.html. Use the editor to save an overlay URL, then paste that URL into an OBS Browser Source. The generated link opens a clean overlay-only view with no editor controls.

## Logo
`logo.mp4` is the Punjab Sports logo animation, shown fixed in the top-left corner of both the editor preview and the live overlay. The source file had a green-screen background, so it's been re-encoded small (480×270, ~430KB) and the page removes the green in real time on a `<canvas>` (client-side chroma key) so it sits transparently over your stream — no server-side transparent-video support needed, which keeps it reliable in OBS's browser source.
