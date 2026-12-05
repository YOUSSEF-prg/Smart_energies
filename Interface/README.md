# Dashboard: Smart Renewable Energy Management

Web dashboard for the reinforcement-learning energy manager. It shows solar, wind and grid power in real time, fetches weather forecasts, and displays the agent's energy-allocation decisions.

## Features

- **Real-time dashboard:** solar and wind production and grid consumption
- **RL decisions:** the trained Q-learning agent picks the energy mix for the current conditions
- **Weather forecasts:** [Open-Meteo API](https://open-meteo.com/), converted into expected solar and wind production
- **Analysis charts:** historical production and consumption
- **Simulation page:** runs the agent on simulated scenarios

## Run

From the repository root:

```bash
pip install -r requirements.txt
python app.py
```

This starts `scripts/weather_api.py` (port 5000), `scripts/simulation_api.py` (port 5001) and a static server for the pages (port 3000).

## Structure

```
assets/icons/            SVG/PNG icons (solar, wind, grid)
scripts/
  api.js                 calls to the backend APIs
  app.js                 main entry point
  forecast.js            weather forecasts page
  energy_graph.js        analysis charts
  simulation.js          simulation page
  ui.js                  UI helpers
  weather_api.py         Flask API: weather data and production estimates
  simulation_api.py      Flask API: runs the trained agent
style/                   CSS
index.html               main dashboard
forecast.html            forecasts
energy-graph.html        analysis charts
simulation.html          simulation
```

## Production models

Wind power: `P = ½ · ρ · A · v³ · η`, where ρ is air density, A is the swept area, v is wind speed and η is turbine efficiency.

Solar power: `P = G · A · η`, where G is irradiance, A is panel area and η is panel efficiency.

You can change the constants in `scripts/weather_api.py`:

```python
TURBINE_RADIUS = 5       # m
EFFICIENCY_WIND = 0.4
EFFICIENCY_SOLAR = 0.2
```

The default location is Casablanca. You can change it on the forecasts page.

## API endpoints

- `GET /api/sensor/solar`: current solar production
- `GET /api/sensor/wind`: current wind production
- `GET /api/sensor/grid`: current grid consumption
- `GET /api/forecast/{lat}/{lon}`: weather and energy forecasts

## Troubleshooting

- **No data shown:** check that both Python APIs are running, and check the browser console.
- **No forecasts:** check your internet connection and that Open-Meteo is reachable.
