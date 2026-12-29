# Station 001 — City of Sydney Map School (Build v1.9.6)

Patched release ready for **GitHub Pages** hosting.

## What's New in Build v1.9.6
- **Blind Street ID Trace Line Zoom-Lock Fix:**
  - Protected Google Maps tiles, SVG, and canvas layers from Tailwind Preflight CSS (`#map img { max-width: none !important; }` and `#map svg, #map canvas { display: initial; }`).
  - Locked the map to a flat 2D Web Mercator projection (`mapTypeId: ROADMAP`, `tilt: 0`, `heading: 0`, `rotateControl: false`, `isFractionalZoomEnabled: false`).
  - Set `geodesic: false` explicitly on Street ID highlight polylines (and Turnout Routing polylines) and added zoom-responsive stroke weights (`4–10 px` line / `7–15 px` glow) so the trace stays centered on the street from zoom 13 to 19.
  - Added `zoom_changed`, `dragstart`, and `ResizeObserver` handlers to immediately clear stale `OverlayView` labels/arrows during zoom transitions and prevent the `recenterStreetId` `idle` callback from snapping back manual user zooms.

## What Changed in Build v1.9.5
- Added `railway=light_rail` alongside `railway=tram` in `processOsmData` and `OVERPASS_QUERY_TEXT`.
- Filtered purely numeric street names (`/^\d+$/`, e.g., `1`–`5`) out of the routing graph and Tier 3 drill pool.
- Explicitly flagged `oneway=alternating` ways with an amber `⇄` **Tidal / Alternating** indicator and tooltip.

## Adding Your Google Maps API Key
Paste your domain-restricted Google Maps JavaScript API key into `APP_CONFIG.GOOGLE_MAPS_API_KEY` on **line 733** of `index.html` (or paste it into the setup panel in the browser UI).
