# Submission — Laser Compression of a DT Sphere

One MULTI-IFE input file (`fort.12` namelist) per wavelength, for MULTI-IFE m150304 (unmodified).

## How to run
Put the input in a run directory next to a `tables/` folder (the distribution tables plus our `tables/Tungsten2015.*`). Then run MULTI-IFE there.

## Our measurements
Our own scoring of each input, `measured`: one run at scoring zoning (400 DT cells, ablator cells ≤ 0.15 µm).
- **ρR\*:** max over t and R of 3·M(R)/(4πR²), with M(R) ≥ 50 % of the DT mass.
- **Energies:** MULTI's own reported values.

| λ | Input | ρR* g/cm² | Laser incident / budget MJ | Absorbed MJ | P_max TW | t(ρR*) ns | Evidence run |
|---|---|---|---|---|---|---|---|
| 351nm | `351nm/fort.12` | **0.995** | 0.9965 / 1.0 | 0.601 | 260.002 | 16.63 | `experiments/runs/20261201-145015-x_351_220` |
| 527nm | `527nm/fort.12` | **0.926** | 1.4927 / 1.5 | 0.702 | 319.997 | 16.15 | `experiments/runs/20261201-142637-t_527_017` |
| 1053nm | `1053nm/fort.12` | **0.623** | 1.9914 / 2.0 | 0.499 | 320.003 | 16.82 | `experiments/runs/20261201-143842-t_1053_021` |

Each input:
- passed our rule checker (`experiments/make_input.py`) before it ran;
- uses ≤ 0.995 × budget in its pulse table;
- has P ≤ 330 TW, a pulse inside 0–15 ns with knot spacing ≥ 0.1 ns, and only allowed materials;
- terminated normally, with MULTI's reported laser energy within budget.

SHA-256 of every file is in `manifest.json`.

## Own tables
`tables/Tungsten2015.*` is the W table referenced by the inputs, from Zenodo MULTI-3D.2026.2 (doi:10.5281/zenodo.21514501), mat_W-1.0, MIT licence. It is the library's Tungsten2015, included for convenience. The DT/Be tables are the standard MULTI-IFE distribution tables.

## Design provenance
- **Search:** each design comes from our five-method search at 351 nm (`experiments/COMPARISON.md`), followed by a post-benchmark refinement and transfer study (`experiments/search/results/T_*`, `X_351*`).
- **Run logs:** every run has a hypothesis ledger.

The wavelength-efficiency answer is in `WAVELENGTH_EFFICIENCY.md`.
