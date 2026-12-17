# VYNZA / Midnight Violet

Web reference lives in WebApp/src/studio.css. The default canvas uses #09090b, controls use #171420 and interactive text uses #a78bfa. The main glow starts from #7c3aed. Use Plus Jakarta Sans for headings and Inter for controls. Album covers keep a square crop with a 16 px radius.

## Themes

- Midnight Violet uses a dark canvas and violet glow.
- AMOLED uses black surfaces.
- Light uses #f5f3ff and white panels with #261743 foreground.
- Adaptive derives the glow from the active cover and keeps the violet fallback.

## Interaction

Keep playback accessible during navigation. Use 16 px rail gaps, clear focus outlines and reduced motion preferences. At widths up to 1000 px the navigation moves above search and playback controls wrap. At widths up to 640 px song actions move below metadata.

Check long artist names, empty states, missing covers, keyboard navigation, light-theme contrast and 360 px layouts before release. The Zen overlay keeps a dark background for cover art and lyrics.

## Web components

Use Lucide icons at 14-20 px with accessible names. Keep the footer visible under the scrollable main column. Use square covers in horizontal rails, a compact title and a secondary artist line. In a collection, keep the cover next to the title and allow long titles to wrap. Modal content scrolls independently at 92dvh. Provide tap controls for reordering when dragging is unavailable. Theme and language preferences persist per browser origin.
