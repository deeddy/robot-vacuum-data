# Robot vacuum dataset

**Cite:** VacPicks (2026), *Robot Vacuum Dataset*. https://www.vacpicks.com/data/

An open dataset of 140 robot vacuums: navigation, suction, self-empty dock, mop type, obstacle avoidance, battery, chipset, and whether each model can run without the vendor cloud (Valetudo root status, root method, cloud-free status).

Maintained at [vacpicks.com](https://www.vacpicks.com/), where the same data powers a sortable robot vacuum comparison with daily US prices.

> **These files are a dated snapshot and may be out of date.** The current dataset lives at **[vacpicks.com/data/](https://www.vacpicks.com/data/)**. Download the latest there, or call the CORS-enabled endpoints below. Each file in `data/` carries its export date in the filename so you always know how old your copy is.

## What's inside

| File | Rows | What it is |
|------|------|------------|
| [`data/vacuums-2026-11-27.csv`](data/vacuums-2026-11-27.csv) | 140 | One flat row per robot vacuum, all specs combined. |
| [`data/vacuums-2026-11-27.json`](data/vacuums-2026-11-27.json) | 140 | The same rows as JSON (mirror of the live API). |

Prices are not included.

## Quick start

The files in `data/` are ready to use as-is. If you'd rather hit a live endpoint (CORS-enabled, cached, no key, no rate limit):

```bash
# JSON: { source, license, attribution, count, vacuums: [...] }
curl -s https://www.vacpicks.com/data/vacuums.json | jq '.vacuums[0]'

# Flat CSV
curl -s https://www.vacpicks.com/data/vacuums.csv
```

## Columns

| Column | Meaning |
|--------|---------|
| `name` | Display name (brand + model). |
| `brand` | Manufacturer (Roborock, Dreame, Ecovacs, iRobot, Eufy, Narwal...). |
| `model` | Model name. |
| `suction_pa` | Rated suction in pascals, from the manufacturer. Empty where it isn't published. |
| `navigation` | `LiDAR`, `vSLAM` (camera), or `gyro`. |
| `self_empty_dock` | `Yes` if the model ships with (or has a variant with) a self-emptying dock. |
| `mop` | Mop type: `rotating-lift`, `rotating`, `roller`, `sonic`, `vibrating`, `static`, or `none`. |
| `valetudo_rootable` | `Yes`, `Partial` (some hardware revisions or firmware versions), or `No`. |
| `cloud_free` | `Local` (runs without the vendor cloud, once rooted where needed), `Partial`, or `Cloud only`. |
| `root_method` | How the root is done: `OTA`, `ADB (no soldering)`, `Fastboot (open case)`, `UART (solder)`, `Full teardown`, or `none`. |
| `obstacle_avoidance` | Front obstacle sensing, as the manufacturer names it (`3D structured light`, camera-based, `PSD sensor`...). |
| `battery_min` | Rated runtime in minutes. |
| `chipset` | Main SoC, where known (it often decides whether a root is possible). |
| `url` | The model's page on vacpicks.com, with specs and price history. |

## Methodology

- **Specs** (suction, navigation, dock, mop, obstacle avoidance, battery) are compiled from manufacturer spec sheets and product pages. Where a maker doesn't publish a figure, the field is left empty rather than guessed.
- **Root status and method** are compiled from Valetudo's supported robots list ([valetudo.cloud](https://valetudo.cloud/)). Firmware updates can close a root method, so always check your exact model and firmware there before buying.
- **Cloud-free status** combines the root status with whether the model offers local control out of the box.

## Licence & attribution

Licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); full text in [`LICENSE`](LICENSE).

- **You can:** copy, modify, redistribute and build on it, including commercially.
- **You must:** credit the source, e.g.
  ```
  Robot vacuum data by vacpicks.com, CC BY 4.0
  ```

Valetudo root status is compiled from Valetudo's public supported robots list; see [`NOTICE`](NOTICE). Valetudo does not endorse this project.

## Corrections

Spotted a wrong spec, a missing model, or a root method that no longer works? Open an issue, or use the contact form at [vacpicks.com](https://www.vacpicks.com/).
