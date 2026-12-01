# Dig Deep Tours – shared tour widget files

Styles and script used by every multi-day tour widget:

- `tour.css` – layout, typography, tabs, itinerary, pricing, dates. Each tour sets its own accent color with `--ddt-rgb` in its `index.html`.
- `tour.js` – tabs (keyboard accessible, deep links like `#pricing`), one-day-at-a-time itinerary, iframe auto-height, Book Now → Valet popup on digdeeptours.com, Trailforks maps loaded only when the Itinerary tab opens, and inline icons (Font Awesome Free, CC BY 4.0).

Served from GitHub Pages:
`https://ddtbikes.github.io/ddt-widget-shared/tour.css` and `.../tour.js`

A change here updates every tour page at once (allow a few minutes for GitHub Pages to refresh).

Widgets that use these files: ddt-kettle-crest-widget, ddt-rain-shadow-widget, ddt-ponderosa-pedal-widget, -ddt-tour-widget (Bellingham Basecamp).
