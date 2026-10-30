# AutoMX-CIM: calibrated mixed-signal attention

Copyright 2026 EDABK Laboratory.

**Code-a-Chip · ISSCC 2027** — Hanoi University of Science and Technology.
Lead/contact: **Minh D. Nguyen**, <minh.nguyenduc1@hust.edu.vn>.
Team: Minh D. Nguyen, Tien Thinh Nguyen, Dang Vinh Pham and Anh Tu Phung.

Open **[AutoMX_CIM_Code_a_Chip.ipynb](AutoMX_CIM_Code_a_Chip.ipynb)**.
Its saved outputs include all 205 executed code cells, measured tables,
simulator/tool logs and 49 embedded images. Reading the completed notebook
does not require an EDA installation or a new execution.

![Selected five-block mixed-signal top, detailed view](exports/AutoMX_CIM_five_block_top_detail.png)

## Design and measured results

A register-programmed eight-NMOS ternary projection leaf feeds analog
acquisition, a real SAR controller, calibration/readout and a synthesizable
two-head multi-head attention IP. The notebook builds the design from MOS
branches to the five-block layout and a wearable activity application.

| Experiment | Recorded result |
|---|---|
| Wearable application | 2,947 official test windows, nine unseen subjects; 81.405% accuracy and 80.706% macro-F1 |
| RTL application equivalence | Four paths, 2,947 frames and 23,576 values per path; zero mismatches |
| Transistor/SAR/MHA partition | Six fixed class-selected frames, 384 conversions; zero partial/output mismatches under the declared ideal-50-ps stimulus |
| Calibration-storage clock gating | 60.943426% additional reduction in matched child-digital energy, with output/clock/ICG timing checks |
| Complete laboratory execution | 509 cells, 205 code cells with output, zero execution errors; 154.68 minutes on the recorded host |
| Physical result | Five-block GDS, routed timing/rails/connectivity reports and stable KLayout overview/detail renders |

The native conversion result uses a timing-aligned ideal-50-ps activation
unit. Routed pulse delivery and the separately rejected physical candidate
are measured as distinct experiments. The digital baseline remains faster
and lower-energy at this small size. Energy tables retain their measured
ownership windows; a complete-chip energy advantage is not claimed.

## Reproduction

[Reproduction instructions](docs/REPRODUCIBILITY.md) cover Python, native
dependencies, the pinned runtime-input archive and fresh Run All. The local
delivery has those inputs restored already. After cloning the Git submission,
download the runtime release asset and restore it before Run All:

```bash
conda env create -f environment.yml
conda activate automx-review
export AUTOMX_PYTHON="$CONDA_PREFIX/bin/python"
python scripts/restore_runtime.py --archive /path/to/AutoMX_CIM_runtime_inputs_20261030.tar.gz
./run_notebook.sh
# Restart Kernel & Run All; or execute headlessly:
./run_all.sh
```

A smaller check re-evaluates the frozen 2,947-window fixture, runs six frames
through four actual RTL paths and reads the selected GDS using KLayout:

```bash
python scripts/restore_runtime.py --layouts-only
python scripts/quick_review.py --root . --work /tmp/automx_submission_review
```

The short check does not rerun model training, transistor acquisition or
physical routing. Each full run creates a new `runs/fresh_*` directory.

## Files and evidence

- `rtl/`, `ip/automx_mha/`, `automx_cim/`, `scripts/`, `third_party/`: design, references and executable flow.
- `exports/`: compressed selected/candidate GDS, stable renders and reusable MHA source-IP archive. The candidate remains separately named and unadopted.
- `results/final_run/`: selected numerical reports, CSV tables and native-tool transcripts from the final completed run.
- `results/execution/`: original execution receipt, complete execution log and three artifact-auditor logs. Absolute paths in these files identify the original acquisition host.
- [Release assets](RELEASE_ASSETS.md) and `runtime_assets.json`: archive names, contents and publication state. Large runtime dependencies and detailed measurement records are GitHub Release assets.
- `data/checkpoints/`: source/reference fixtures for the circuit experiments. `data/source_notebook_cell_ids.json` retains cell identifiers for the preservation audit.

[Measured outcomes](docs/PRIORITY_CLOSURE_RESULTS_20261029.md),
[operating contract](docs/CIM_SAR_MHA_OPERATING_CONTRACT.md) and
[measurement tools](docs/MEASUREMENT_TOOLCHAIN.md) describe the experiment
scopes. References are in the notebook and `data/notebook_references.md`.
Source reuse is documented in [NOTICE.md](NOTICE.md) and `licenses/`.
Original notebook/package content is Apache-2.0; upstream components retain
their own licenses. Author metadata is in `TEAM.json` and `CITATION.cff`.
