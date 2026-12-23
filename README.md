# Tropical carbon losses in strong El Niño years and limits of carbon credit buffers

Code and data for the study by Haidi Yang, Masoud Rostami, Bijan Fallah and Li-Yun Fu.

The repository holds the scripts that produce the reported numbers and figures, the archived result files those scripts read, and an inventory of the external inputs with their checksums.

## Reproduction

Set up a Python 3.12 environment and install the pinned dependencies.

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
```

Check the reported values and redraw the figures from the archived results.

```sh
python manuscript/scripts/ms_values.py
python manuscript/scripts/ms_redraw_main.py --figures 1 3 4 5 6 7 8 9 --output reproduced/figures
python manuscript/scripts/ms_redraw_si.py --output reproduced/supplementary_figures
```

Figure 2 needs the derived land-sea mask described under Inputs. Set `ENSO_LAND_MASK` to its path and rerun the main figure command with `--figures 2`. To rebuild the source-data workbook, run `python -c "import sys; sys.path.insert(0,'manuscript/scripts'); from ms_source_figures import write; write('reproduced/Source_Data_Figures.xlsx')"`.

Two analyses are recomputed from the distributed data.

```sh
python code/r3_buffer_risk.py
python code/r3_posthoc_13.py
```

## Inputs

Most analyses read external datasets that are not redistributed here. `INPUTS.tsv` lists each input with its SHA-256 checksum, provider and retrieval location. `data/manifest.csv` records the raw files the loaders check before use. Place the provider files under `data/raw/` following the paths in `INPUTS.tsv`.

Some analyses read GEOS-Chem run directories and project-specific model utilities. Set `GCB2D_ROOT` to the model root and `NETCDF_LIBRARY` to a local libnetcdf shared library when needed. ObsPack, OCO-2 MIP, TCCON and the other upstream products come from their providers under their own terms.

Figure 2 uses a derived land-sea mask that is not redistributed. Obtain `land_sea_mask_0.5deg.nc` from the authors and set `ENSO_LAND_MASK` to its path. Its SHA-256 is `24c24bd5a398ff668fad264897d2abeb129a07ebaeab69c201a365913956413d`.

`SHA256SUMS` verifies the release. Run `shasum -a 256 -c SHA256SUMS` from the repository root.

The software licence is in LICENSE and the data attribution is in LICENSE-DATA.md.
