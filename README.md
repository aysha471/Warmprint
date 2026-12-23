# WarmPrint 

**A miniature of AI-based anticipated climate-change attribution for extreme heat.**

WarmPrint trains a small neural-network weather emulator on ERA5 reanalysis data, then uses it to estimate **how much human-caused warming contributed to a heatwave** — by comparing a *factual* forecast (the real, warmed world) against a *counterfactual* one (a cooler, pre-industrial-like world). It is a deliberately small, reproducible version of the kind of **AI-driven extreme-event attribution** now being developed in climate research (e.g. the ADAPT-X project; Jiménez-Esteve et al., 2024).

> **Learning / portfolio project**, not a research-grade result. The data is coarsened to a 64×32 global grid and the model is intentionally tiny so the whole thing runs in a few minutes on free Google Colab. Treat the maps as an illustration of the *method*, not a validated finding.

---

## The idea

Most "AI weather" demos stop at forecasting. WarmPrint adds the step that makes it *research-flavoured*:

1. **Train an emulator** to advance the near-surface temperature field one day forward.
2. **Check it has skill** — it must beat a persistence ("tomorrow = today") baseline.
3. **Attribute an extreme event** — run the emulator from a heatwave twice:
   - **Factual:** the real initial atmosphere.
   - **Counterfactual:** the same state with the warming signal removed (~1.2 K cooler).
   The difference is the estimated **climate-change fingerprint** on the event.

This mirrors the logic of *anticipated attribution*: because the method runs on a forecast rather than on observations, the attribution can in principle be produced *while an event is still unfolding*.

---

## Data

- **ERA5** reanalysis (ECMWF), 2 m temperature, via the open [WeatherBench2](https://weatherbench2.readthedocs.io/) 64×32 archive on Google Cloud.
- Daily fields, 2010–2021. No API key or download needed — it streams from the cloud.

---

## Method

| Step | What it does |
|---|---|
| Data pairs | input = temperature map at day *t*, target = **change** to day *t+1* (tendency learning) |
| Model | a small CNN (3 conv layers, `padding='same'`) that outputs the next-day field |
| Skill test | compared against persistence; error in °C (RMSE) |
| Attribution | factual vs counterfactual rollout (~1.2 K removed), mapped over India |

Predicting the **tendency** (tomorrow − today) rather than the absolute field is the key trick that lets the model beat persistence.

---

## Results

- **Skill:** emulator RMSE ≈ **1.52 °C** vs persistence ≈ **1.78 °C** — the model beats the baseline by ~15% on unseen (future) days.
- **Attribution:** for the heatwave studied (June 2014), the estimated climate-change contribution is ≈ **+1 °C** over India, with a non-uniform spatial pattern (strongest over the north-east and south).

![Attribution map](attribution_map.png)

*The warming fingerprint on the heatwave — how much hotter the event was in the factual vs. counterfactual world.*

---

## How to run

Open `WarmPrint.ipynb` in **Google Colab** and run top to bottom. The data streams from the cloud (install `zarr<3` and restart the runtime if you hit a zarr-engine error). A GPU runtime speeds up training but isn't required.

```bash
pip install -r requirements.txt   # if running locally
```

---

## Limitations (honest)

- Very coarse resolution (64×32) — local extremes are not resolved.
- Single variable (2 m temperature), single level, tiny model.
- The counterfactual removes a **uniform** 1.2 K, not a spatially-varying CMIP6 warming pattern (as real attribution studies do).
- Sea-surface temperatures and slow boundary conditions are not adjusted, so the attribution is partial.

## Future work

- Add variables (humidity, winds, geopotential) and a UNet architecture.
- Use a CMIP6-derived warming pattern for the counterfactual.
- Compare against a physics-based model for selected events.

---

## Credits

- Data: ERA5 (ECMWF), via WeatherBench2 (Rasp et al.).
- Method inspired by AI-based extreme-event attribution (Jiménez-Esteve, Barriopedro, Johnson & García-Herrera, 2024, *arXiv:2408.16433*).
- Built by **Aysha Riham TK** as a learning project in AI for weather & climate.

## License

MIT
