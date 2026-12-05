# Smart Energy Management for a Wind/Solar Desalination System

**School Innovation Award, École Centrale Casablanca**

A reinforcement-learning agent (tabular Q-learning) that decides, at each time step, how many solar panels and wind turbines to use and how much grid power to draw in order to power a desalination unit. It aims to meet demand at low cost and with low CO₂ emissions. The project also includes a live web dashboard that uses weather forecasts and a Raspberry Pi prototype that switches between real energy sources.

![RL agent vs rule-based strategy](results/summary_comparison.png)

## Results

The trained agent was compared with two baselines on the same 20 randomly sampled weather/demand states (`Notebooks/RL_model.ipynb`):

| Strategy | Demand met | Renewable share | Avg. CO₂ per step | Avg. cost per step |
|---|---|---|---|---|
| **Q-learning agent** | **20/20 (100%)** | **76.4%** | **89.8 kg** | $27.02 |
| Rule-based heuristic | 16/20 (80%) | 55.4% | 152.8 kg | $26.65 |

Compared with the rule-based heuristic, the agent:
- meets demand in every state (the heuristic fails in 4 out of 20),
- cuts CO₂ emissions by **41%** and grid energy by 60%,
- costs about the same (+1.4%).

In a separate run against a grid-only strategy, the agent cut CO₂ emissions by 39%, at a cost 9.4% higher.

**Limitations:** the evaluation uses only 20 sampled states from a simulated environment. The reward weights (0.6 cost / 0.4 CO₂) and emission factors are modelling assumptions (see below). A model predictive control (MPC) version is explored in `Notebooks/MPC.ipynb` but has not yet been compared with the agent under the same protocol.

## How it works

- **State:** solar power available, wind power available, energy demand, grid price.
- **Action:** number of PV panels (0–300), wind turbines (0–50) and grid power (0–200 kW), discretised for the Q-table.
- **Reward:** a weighted penalty on cost (0.6) and CO₂ emissions (0.4), with a penalty when demand is not met.
- **Power models:** wind power P = ½ ρ A v³ η, and solar power P = G A η.

Key assumptions (from `Utils/Env.py`):

| Parameter | Value |
|---|---|
| Power per PV panel | 0.4 kW |
| Power per wind turbine | 20 kW |
| Emission factor, PV | 50 g CO₂/kWh |
| Emission factor, wind | 10 g CO₂/kWh |
| Emission factor, grid | 800 g CO₂/kWh |
| Reward weights (cost / CO₂) | 0.6 / 0.4 |

## Repository structure

```
Notebooks/   data preprocessing, weather API requests, RL model, MPC, simulation
Utils/       environment (Env.py), Q-learning agent, rule-based baseline, save/load, tests
Interface/   web dashboard (Flask APIs + HTML/JS), see Interface/README.md
Montage/     Raspberry Pi scripts (sensors, relays, calibration) and wiring guides
Data/        weather and production datasets
models/      trained agent (q_agent_model.pbz2)
results/     figures (results/v1/ holds the first iteration)
```

## Run the dashboard

```bash
pip install -r requirements.txt
python app.py
```

`app.py` starts the weather API (port 5000) and the simulation API (port 5001), then opens the dashboard on port 3000. Weather forecasts come from the [Open-Meteo API](https://open-meteo.com/).

## Author

**Youssef Kourai**, engineering student at École Centrale de Lyon. [GitHub](https://github.com/YOUSSEF-prg) · [LinkedIn](https://www.linkedin.com/in/youssef-kourai-780814332)

## License

MIT. See [LICENSE](LICENSE).
