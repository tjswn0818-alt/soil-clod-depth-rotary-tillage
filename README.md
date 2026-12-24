# Data tables

Data tables behind the reported numbers for clod-size distribution by depth (0–4, 4–8 and 8–12 cm) after rotary
tillage, measured by layered sieving, and for the surface-image index C40 at the same locations.

The tables cover the 12 rotary tillage settings reported in the paper: three gears (G1–G3) × four engine speeds
(1,400, 1,800, 2,200 and 2,300 rpm) in one loam paddy field. Each setting was applied in a single pass and sampled
at three locations along that pass, so the three locations are subsamples, not independent replicates of a setting.

## Folder structure

```
data/                     CSV files (CC BY 4.0)
  settings.csv            12 operating settings with engine speed and engine load
  soil_conditions.csv     water content and cone index before tillage, 36 locations
  layer_sieving.csv       108 layer samples (36 locations × 3 depths)
  bulk_sieving.csv        18 bulk samples of the 0–12 cm layer (1,800 and 2,200 rpm)
  surface_clods.csv       338 clod outlines drawn on the 36 surface images
  location_indices.csv    C40 and sieve indices of the 36 locations
```

`setting_id` is the gear and the engine speed (`G2_1800`). `location_id` adds the location number (`G2_1800_3`).
The files are joined by these two columns. An empty cell means that there is no measurement.

## Columns

Columns in more than one file: `setting_id`, `location_id`, `gear`, `engine_speed_set_rpm` (set engine speed) and
`location` (1–3 within a setting).

### `settings.csv`

| Column | Unit | Meaning |
|---|---|---|
| `travel_speed_at_2200rpm_kmh` | km/h | Travel speed of the gear at the rated engine speed of 2,200 rpm. At other engine speeds the actual speed differs |
| `engine_speed_mean_rpm` | rpm | Measured engine speed, mean over the steady working segment |
| `engine_load_factor_mean_pct`, `engine_load_factor_sd_pct` | % | Actual engine percent torque from the CAN bus (SAE J1939, −125% offset applied), relative to the reference engine torque. Mean and temporal SD over the steady working segment |

Steady working segment: the longest stretch with the rear-wheel speed at or above 93% of its median during travel,
without its first 1 s and last 0.5 s. The log was averaged to 0.05 s steps.

### `soil_conditions.csv`

| Column | Unit | Meaning |
|---|---|---|
| `vwc_pct` | % | Volumetric water content (TDR) |
| `ci_0cm_kpa` … `ci_20cm_kpa` | kPa | Cone index at 0, 2.5, 5, … 20 cm depth (1/2-inch cone). One value at 17.5 cm and two at 20 cm are missing |

### `layer_sieving.csv` and `bulk_sieving.csv`

| Column | Unit | Meaning |
|---|---|---|
| `sample_id` | | `location_id` with `L1` (0–4 cm), `L2` (4–8 cm), `L3` (8–12 cm) or `B` (bulk) |
| `depth_top_cm`, `depth_bottom_cm` | cm | Upper and lower limit of the sampled layer |
| `mass_total_kg` | kg | Mass of the whole sample, moist soil, without the container |
| `mass_gt60mm_kg`, `mass_40_60mm_kg`, `mass_20_40mm_kg`, `mass_10_20mm_kg` | kg | Mass retained on the 60, 40, 20 and 10 mm sieves |
| `mass_lt10mm_kg` | kg | Mass finer than 10 mm, equal to the total minus the four retained classes |
| `mwd_cm` | cm | Mean weight diameter |
| `f40_pct` | % | Mass fraction retained on the 40 and 60 mm sieves |

### `surface_clods.csv`

| Column | Unit | Meaning |
|---|---|---|
| `clod_no` | | Number of the outline within the image, longest first |
| `lmax_mm` | mm | Largest distance between two points on the outline |
| `area_mm2` | mm² | Area inside the outline |
| `in_c40` | | 1 if `lmax_mm` ≥ 40, else 0 |

### `location_indices.csv`

| Column | Unit | Meaning |
|---|---|---|
| `c40_pct` | % | Share of the 25 × 25 cm image area covered by clods with `lmax_mm` ≥ 40 |
| `f40_0_4cm_pct` | % | F40 of the 0–4 cm layer |
| `mwd_0_4cm_cm`, `mwd_4_8cm_cm`, `mwd_8_12cm_cm` | cm | MWD of each layer |
| `mwd_4_12cm_cm`, `mwd_0_12cm_cm` | cm | Mean of the layer MWDs weighted by sample mass |

## Calculation

- MWD = Σ dᵢwᵢ, where wᵢ is the mass fraction of class i and dᵢ is 0.5, 1.5, 3, 5 and 7 cm for the classes < 1, 1–2,
  2–4, 4–6 and > 6 cm. The value of 7 cm for the open class is an assumption.
- F40 = (mass > 60 mm + mass 40–60 mm) / total mass × 100.
- C40 = Σ area of outlines with Lmax ≥ 40 mm / 62,500 mm² × 100.

## Notes

- Each bulk sample was taken right next to the layered samples with the same `location_id`. The two are not the
  same soil.
- Outlines were drawn to find clods of 40 mm or more, so clods below 40 mm are not complete in `surface_clods.csv`.
  Only the visible part of a clod inside the 25 × 25 cm area was outlined.
- F40 is a mass fraction by sieve aperture and C40 is an area fraction by maximum length. Compare their trends, not
  their values.
- The surface photographs and the engine log are not included.

## License

`data/` is licensed under CC BY 4.0 (see `LICENSE`).
