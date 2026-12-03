# ELROI-Link-Budget

Link budget of the ELROI optical beacon of the Ko Au CubeSat, observed from the Ardmore observatory. The model estimates the number of photons detected from the satellite and the time needed to read its ID during a pass.

## Files

- `link_budget_ELROI.ipynb`: main notebook (source, atmosphere, link budget, detection and satellite pass simulation)
- `Atmosphere_sim.ipynb`: first version of the atmosphere study, kept for reference
- `Regular_Journal__Armand_.pdf`: weekly journal of the internship, with a summary of the model at the beginning
- `diffuser_profiles.csv`: angular profiles of the laser diodes and diffusers, digitized from the datasheets
- `psg_cfg.txt`: base configuration file for NASA PSG
- `psg_results/`: saved PSG results (atmospheric transmission), one folder per date
- `Merra2/`: MERRA-2 aerosol data at Ardmore (October 2025 - November 2026)
- `GHCNh_database/`: hourly weather data of Auckland Airport (visibility)
- `R5-S4.tle`: orbital elements of the R5-S4 satellite, downloaded again at each run
- `de421.bsp`: ephemeris used by Skyfield for the Sun and the Moon
- `graph/`: figures used in the journal

## How to run

```bash
pip install -r requirements.txt
jupyter notebook link_budget_ELROI.ipynb
```
