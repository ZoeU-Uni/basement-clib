# BASEMENT Calibration Pipeline

Automated calibration pipeline for **BASEMENT v4.2** (1D morphodynamic model), developed as part of a Master's thesis project. The pipeline runs a grid search over Manning's roughness coefficient $n$ and the Meyer-Peter & Müller bedload factor $\alpha$, computes RMSE against laboratory measurements, and visualises results as colour gradient heatmaps.

---

## Repository Structure

```
basement-calibration/
│
├── Obtention_elevations.ipynb     # [Step 1] BASEMENT grid search + Excel export
├── RMSE_BasementvsExp.ipynb       # [Step 2] RMSE computation vs lab measurements
├── color_gradient_maps.ipynb      # [Step 3] Heatmap visualisation of RMSE
│
├── Hydrograph.txt                 # Upstream flow boundary condition (sediment runs)
├── Sedigraph.txt                  # Upstream sediment discharge boundary condition
├── Bed_elevation_exp.xlsx         # Laboratory measurements (bed + water elevation)
│
├── requirements.txt               # Python dependencies
└── README.md
```

---

## Workflow

```
Obtention_elevations.ipynb
        │
        ├── [A] Generate canal geometries (.bmg)
        ├── [B] Clearwater run → restart file
        └── [C] Grid search (n × α) → BASEMENT runs
                    │
                    ├── run_n0.0175_a1.500/   EXPAE8_out.dat
                    ├── run_n0.0175_a1.550/   EXPAE8_out.dat
                    └── ...
                          │
                          └── resultats_calibration.xlsx
                                    │
                          RMSE_BasementvsExp.ipynb
                                    │
                                    ├── lab_preview.xlsx       (intermediate check)
                                    └── rmse_calibration.xlsx  (RMSE per run)
                                                  │
                                      color_gradient_maps.ipynb
                                                  │
                                                  ├── heatmap_rmse_total.png
                                                  ├── heatmap_rmse_bed.png
                                                  └── heatmap_rmse_water.png
```

---

## Notebook Descriptions

### `Obtention_elevations.ipynb` — BASEMENT Pipeline

Runs all $(n, \alpha)$ combinations via BASEMENT v4.2 and exports results to Excel.

Key steps:
- Generates canal cross-section geometry files (`.bmg`) for clearwater and sediment runs
- Runs a clearwater simulation to obtain the initial hydraulic state (restart file)
- Performs a grid search over $n$ and $\alpha$: for each combination, writes the BASEMENT input files, launches the simulation, and saves the output
- Exports bed and water surface elevations to `resultats_calibration.xlsx` (one sheet per run)

Key parameters in `CFG`:

| Parameter | Description | Unit |
|---|---|---|
| `basement_install` | Path to BASEMENT 4.2 installation | — |
| `workdir` | Working directory | — |
| `dx` | Spatial step between cross-sections | km |
| `L` | Canal length | km |
| `S0` | Bed slope | ‰ |
| `H0` | Upstream bed elevation | m |
| `b` | Canal width | m |
| `Q_cw` | Clearwater discharge | m³/s |
| `n_range` | Manning $n$ grid: (min, max, step) | s/m^(1/3) |
| `alpha_range` | Bedload factor $\alpha$ grid: (min, max, step) | — |
| `total_run_time` | Simulation duration | s |
| `output_time_step` | Output interval | s |

---

### `RMSE_BasementvsExp.ipynb` — RMSE Computation

Compares BASEMENT results against laboratory measurements and computes the Root Mean Square Error for each $(n, \alpha)$ combination.

**Key points:**
- Laboratory values are in **cm**, BASEMENT values in **m** — conversion is handled automatically
- The lab image covers x = 139.25 cm to 517.75 cm of the canal; only this spatial window is compared
- There is a time offset between BASEMENT (starts at $t=0$) and the lab (starts at $t=17$ s) — configurable via `t_offset_s`
- Lab data has $\Delta t = 1$ s; only columns matching BASEMENT output times (multiples of `dt_basement_s`) are retained
- For each BASEMENT section, the nearest available lab measurement is used (lab $x$ values are not exact)
- Generates `lab_preview.xlsx` as an intermediate check of which sections and timesteps were selected
- Outputs `rmse_calibration.xlsx` with one sheet per run + a `SUMMARY` sheet

**Key parameters in `CFG`:**

| Parameter | Description | Example |
|---|---|---|
| `t_offset_s` | Time offset lab → BASEMENT | `17` |
| `dt_basement_s` | BASEMENT output timestep | `10` |
| `compare_sections` | Sections to compare (`"all"` or list like `["s30", "s50"]`) | `"all"` |
| `compare_timesteps` | Timesteps to compare (`"all"` or list of indices) | `"all"` |

---

### `color_gradient_maps.ipynb` — Heatmap Visualisation

Reads the `SUMMARY` sheet from `rmse_calibration.xlsx` and generates three heatmaps:
- **RMSE Total** — average of bed and water RMSE
- **RMSE Bed** — bed elevation only
- **RMSE Water** — water surface elevation only

The optimal $(n, \alpha)$ combination (minimum RMSE) is highlighted with a yellow border. Maps are saved as `.png` at 300 dpi.

---

## Laboratory Data Format (`Bed_elevation_exp.xlsx`)

Two sheets: `bed elevation` and `water elevation`, with identical structure:

| Row/Column | Content |
|---|---|
| Row 1 | Empty |
| Row 2, col D+ | BASEMENT-equivalent times (lab time + `t_offset_s`) |
| Row 3, col A | BASEMENT section number |
| Row 3, col B | $x$ in BASEMENT frame [cm] |
| Row 3, col C | $x$ in lab frame [cm] |
| Row 3, col D+ | Lab times [s] |
| Row 4+ | Elevation values in **cm** |

---

## Requirements

- **BASEMENT v4.2** — [basement.ethz.ch](https://basement.ethz.ch/download/software-download/download-v4.html) *(Step 1 only)*
- **Python 3.11** via Miniconda — [anaconda.com](https://www.anaconda.com/docs/getting-started/miniconda/install/overview)
- **Jupyter Notebook**

### Python Libraries

```
numpy
pandas
openpyxl
matplotlib
jupyter
```

Install with:
```powershell
pip install numpy pandas openpyxl matplotlib jupyter
```

---

## Setup

```powershell
# 1. Create environment
conda create -n basement_env python=3.11

# 2. Activate
conda activate basement_env

# 3. Install dependencies
pip install numpy pandas openpyxl matplotlib jupyter

# 4. Launch Jupyter
jupyter notebook
```

Then open the notebooks in order: `Obtention_elevations.ipynb` → `RMSE_BasementvsExp.ipynb` → `color_gradient_maps.ipynb`.

---

## References

### Software & Documentation
- [BASEMENT v4.2](https://basement.ethz.ch)
- [BASEMENT Python tools](https://basement.ethz.ch/download/tools/python-scripts.html)
- [BASEMENT example cases](https://github.com/zlbigchief/BASEMENTcases)

### Scientific References
- Meyer-Peter, E. & Müller, R. (1948). *Formulas for bed-load transport.* IAHSR 2nd Meeting, Stockholm.
- Manning, R. (1891). *On the flow of water in open channels and pipes.*

### Python Libraries
- [NumPy](https://numpy.org)
- [pandas](https://pandas.pydata.org)
- [openpyxl](https://openpyxl.readthedocs.io)
- [matplotlib](https://matplotlib.org)

### Sources used for RMSE_BasementvsExp.ipynb

- **RMSE formula** — standard statistical definition:  
  $\text{RMSE} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}(z_{\text{BM},i} - z_{\text{lab},i})^2}$  
  See e.g. [Wikipedia — Root mean square deviation](https://en.wikipedia.org/wiki/Root_mean_square_deviation)

- **pandas** — used for memory-efficient Excel reading: [pandas.pydata.org](https://pandas.pydata.org)
- **NumPy** — array operations and nearest-index search: [numpy.org](https://numpy.org)
- **openpyxl** — Excel file writing and formatting: [openpyxl.readthedocs.io](https://openpyxl.readthedocs.io)

## Sources used for Obtention_elevations.ipynb

- [BASEMENT v4.2 — Documentation officielle](https://basement.ethz.ch/download/documentation.html)
- [BASEMENT — Forum ETH Zurich](https://forum.basement.ethz.ch/)
- [BASEMENT Python Tools](https://basement.ethz.ch/download/tools/python-scripts.html)
- Meyer-Peter, E. & Müller, R. (1948). *Formulas for bed-load transport*. 
  IAHSR 2nd meeting, Stockholm, appendix 2.
  → formule MPM utilisée dans le modèle (`bedload_formula: mpm`)
- van Rijn, L.C. (1984). *Sediment transport — Part I: Bed load transport*. 
  Journal of Hydraulic Engineering, 110(10).
  → approche `theta_critical_vanrijn` utilisée dans le modèle
---

## Author
Zoé Ury
Master's thesis — Academic year 2025–2026

