# Apex Holiday Tour of Lights route planner

A single-page planner for the Town of Apex's 2026 Holiday Tour of Lights (Dec 5–31, nightly 6–9 pm). Not affiliated with the Town of Apex. A sibling of the [Tour of Frights planner](https://wjacobward.github.io/tour-of-frights/).

The town's flyer has a map and QR codes, but no way to plan your own route. This tool lets you build custom routes starting from your location, remembering which houses you've already visited.

**Live:** https://wjacobward.github.io/tour-of-lights/

## Features

- All 36 houses from the town's Red and Green routes, with a filter for flashing lights
- One-tap buttons to follow a whole town route
- Opens your route in Google Maps, split into legs past 26 stops because the Maps app crashes on longer ones
- Everything is saved in your browser only; nothing is sent anywhere

## Development

Everything is in `index.html`: no build step and no dependencies to install. Open the file in a browser, or serve the folder:

```sh
python3 -m http.server
```

Leaflet is loaded from cdnjs, map tiles come from Esri, and fonts from Google Fonts. Pushing to `main` deploys to GitHub Pages.

### Updating the house list

House data is in the `HOUSES` array in `index.html`, taken from the town's [flyer](https://www.apexnc.org/DocumentCenter/View/57436/2026-Holiday-Tour-of-Lights). Each entry gives the route, stop number, name, address, coordinates, a flash level (`0` none, `1` slow or low, `2` fast or intense) and, optionally, an address to display when it differs from the one sent to Google Maps. Coordinates are from the US Census geocoder. Bump `STORE_KEY` for a new year so old visited marks don't carry over.

`og-image.png` is the 1200×630 link-preview image.
