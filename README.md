# Weather in Terminal

Fetch weather from a free API and display current temperature, conditions, and forecast in the terminal.

## Goal

Build a CLI tool that shows weather info without leaving the terminal.

## Usage

```bash
python weather.py --city Amsterdam
python weather.py --city "New York"
python weather.py --city London --forecast
```

## Expected Output

```
Weather for Amsterdam, Netherlands
-----------------------------------
Temperature: 18.5°C
Condition:   Partly cloudy
Humidity:    62%
Wind:        12 km/h

3-Day Forecast:
  Mon: 20°C / 14°C  Sunny
  Tue: 17°C / 12°C  Rain
  Wed: 19°C / 13°C  Cloudy
```

## API

Use [Open-Meteo](https://open-meteo.com/) - free, no API key required.

- Geocoding: `https://geocoding-api.open-meteo.com/v1/search?name=Amsterdam`
- Weather: `https://api.open-meteo.com/v1/forecast?latitude=52.37&longitude=4.89&current_weather=true`

## Skills Practiced

- `requests` library (HTTP GET, JSON response parsing)
- Dictionaries (nested API response navigation)
- String formatting (aligned terminal output)
- Exception handling (network errors, city not found)
- `argparse` (CLI arguments)
- Conditionals (weather code to description mapping)

## Implementation Steps

1. Accept city name via `argparse`
2. Geocode city name to latitude/longitude using Open-Meteo geocoding API
3. Fetch current weather using coordinates
4. Map weather codes to human descriptions (0=Clear, 1-3=Cloudy, etc.)
5. Format and print output
6. Add `--forecast` flag for 3-day forecast
7. Handle errors: invalid city, network failure, missing data

## Weather Code Reference

```
0: Clear sky
1-3: Partly cloudy / Overcast
45,48: Fog
51-55: Drizzle
61-65: Rain
71-75: Snow
80-82: Rain showers
95: Thunderstorm
```

## Stretch Goals

- Add `--units imperial` for Fahrenheit/mph
- Cache last result to show offline
- Add color to output (ANSI codes)
- Support `--lat`/`--lon` for direct coordinates
