# Sky Fit — weather that tells you what to wear

Live weather is easy to find. Knowing whether you need a jacket is the actual question. Sky Fit reads the real forecast and turns it into a short list of things to put on.

Live demo: https://sky-fit.pages.dev

## What it does

- Current conditions, feels-like temperature, humidity, wind, UV and rain for any city, from the Open-Meteo forecast API (no key, no account).
- City search backed by Open-Meteo geocoding, with the last city remembered in `localStorage`.
- An outfit list built from the numbers: layers by feels-like temperature, umbrella when rain is likely in the next few hours or later today, windproof layer above 25 km/h, sunglasses and hat at high UV, breathable fabric when it is hot and humid.
- A 12-hour strip and a four-day forecast with temperature range bars.
- The page background follows day/night and the weather, so the page itself tells you the sky.

## Data

- Forecast: `https://api.open-meteo.com/v1/forecast`
- Geocoding: `https://geocoding-api.open-meteo.com/v1/search`

Both are free and keyless. If a request fails the page says so instead of showing stale numbers.

## Run it locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Structure

```
index.html   markup, styles, weather rendering and the outfit rules
```

Single file, no dependencies, no build step.

Built by [BOYKA](https://boyka-dev.pages.dev).
