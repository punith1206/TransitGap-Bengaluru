# Reproduce TransitGap Bengaluru

## What is included in GitHub and what is not

The GitHub repository contains the processing source under `project/`, published outputs under `results/`, QGIS project/layout files under `qgis/`, the browser demonstration under `demo/`, and documentation under `docs/`.

A Git clone by itself is **not** a complete reproduction package. The large raw inputs, processed GeoPackages, population raster, graph arrays and some supporting workflow files are supplied separately in the complete project handover ZIP. Do not assume that every path mentioned below exists in the Git repository alone.

Extract the complete handover ZIP and preserve its original directory structure. Keep the `qgis/` project folder together with the corresponding data folders from that handover. Do not move individual GeoPackages or rename source folders: QGIS projects use saved layer paths, and moving data can break those links.

## View the browser demonstration

Open `demo/TransitGap.html` in a current desktop browser. It is a self-contained HTML file with its data and Leaflet assets embedded; it does not require a tile server or a running Python server.

## Open the QGIS project

1. Install QGIS Desktop 3.40 or later.
2. Extract the complete handover ZIP, preserving its folder structure.
3. Open `qgis/TransitGap_Bengaluru.qgz`.
4. If QGIS reports missing layers, check that the matching data folders from the handover ZIP were extracted in their original locations. Do not assume the QGIS project can be fully opened from the Git clone alone.

Use projected EPSG:32643 layers for distance analysis. The population raster deliberately remains in its native CRS. The stage QGIS projects preserve earlier layouts and are included as historical/intermediate project files.

## Repository layout

| Repository path | Contents |
|---|---|
| `project/config/` | Reference thresholds, weights, route limits and input configuration |
| `project/scripts/` | Acquisition, stage runners and processing scripts |
| `project/src/` | Supporting network-analysis code |
| `results/` | Published stage exports, scenario tables, checks and final CSV/JSON results |
| `qgis/` | Editable QGIS projects, styles, map exports and atlases |
| `demo/` | Self-contained interactive HTML demonstration |
| `docs/` | Data-source register, methodology, limitations and these instructions |

The complete handover ZIP also contains data directories and supporting material that are intentionally not duplicated in GitHub. Refer to the ZIP's own directory structure and the source manifest when locating those files.

## Supported processing environment

The tested processing environment is Debian 13 with system Python, QGIS 3.40.6, PyQGIS and GDAL. The recorded environment used Python 3.13.5 and GDAL 3.10.3. Native Windows pipeline execution has not been tested.

On Windows, QGIS Desktop can be used to open projects and inspect/export layouts after the full handover has been extracted. For the processing workflow, use WSL with Debian 13. If Debian is not installed, run `wsl --install -d Debian` in an administrator terminal and verify the distribution after installation. Copy the extracted project into the Linux home directory for better filesystem performance.

Do not try to install PyQGIS with pip. Install QGIS, PyQGIS and GDAL through the Debian/QGIS packages. The project also uses NumPy, SciPy, Matplotlib, Pillow and Leaflet assets supplied by the system packages in the tested environment.

Example Debian package installation:

```bash
sudo apt update
sudo apt install qgis python3-qgis python3-gdal python3-numpy \
  python3-scipy python3-matplotlib python3-pil libjs-leaflet \
  poppler-utils git curl
```

Use `/usr/bin/python3` for processing in the tested environment. The root `requirements.txt` records the pip-managed NumPy pin; it does not replace the native QGIS/GDAL system dependencies. Avoid mixing pip packages with Debian's system Python. If installing the pip requirements separately, use a compatible virtual environment and ensure the PyQGIS/GDAL runtime remains available.

## Run the workflow

Run commands from inside the `project/` directory. The stage runner scripts change to that directory themselves, but using it as the working directory keeps the expected relative paths clear.

Before running, make a separate working copy of the complete handover. Stage builders replace derived outputs. Keep the original handover and pinned source files unchanged.

The following commands require the complete handover inputs and supporting files, not just a Git clone:

- **Prepared workflow:** when the prepared study GeoPackage, native population window and pinned feeds are available in the expected `project/data/` structure, run:

  ```bash
  cd project
  bash scripts/run_reference.sh prepared
  ```

  This runs the prepared Stage 2–7 workflow.

- **Network workflow:** when the Stage 2 outputs, including `TransitGap.gpkg` and the graph arrays, are already present, run:

  ```bash
  cd project
  bash scripts/run_reference.sh network
  ```

  This starts at Stage 3 and runs through Stage 7.

- **Cold acquisition:** the `raw` option invokes `project/scripts/run.sh`, which is not part of the GitHub tree. Use it only if that acquisition runner is present in the complete handover package and its required upstream archives are available. The acquisition also depends on the pinned sources documented in [DATA_SOURCES.md](DATA_SOURCES.md). Do not expect `bash scripts/run_reference.sh raw` to work from a Git clone alone.

- **Stage 5 only:** when Stage 4 inputs and the corresponding stage runner are available, run `bash scripts/run_stage5.sh` from `project/`. This is a stage-specific reproduction, not a clean end-to-end run.

- **Stage 7 publication build:** `bash scripts/run_stage7.sh` rebuilds the final QGIS layouts, HTML and atlas. It requires Stage 6 GeoPackages/results, the demo template, Leaflet assets, validation scripts and other supporting files. Some of those inputs are not included in the GitHub tree. The published `demo/TransitGap.html` and Stage 7 outputs can be viewed without rerunning this build.

The final QGIS project and browser demo have published validation outputs under `results/stage7/`. These are recorded results, not a substitute for rerunning the workflow in the complete handover environment.

## Configuration and interpretation

The configuration file in the repository is `project/config/project.json`. Make experimental changes only in a separate working copy. Walking and transfer cutoffs affect Stage 3 onward. Stage 4 uses `stage4.weights`, where the three values must sum to one. Stage 5 uses `stage5.length` and `stage5.ratio` for route-length and circuity limits. Later stages include reference sensitivity grids, publication captions and validation fixtures. A scientifically different scenario requires reviewing those values, labels and checks together.

The time of day and service frequency were not independently established. Calendar activation records scheduled possibilities only; they do not establish actual service operation or passenger experience.

## Data attribution and licensing

Preserve the provider notices and attribution, especially the Vonter GTFS ODbL and OpenStreetMap ODbL notices. WorldPop 2025 is identified by the pinned constrained product and crop. The Bengaluru Votes source repository includes an MIT notice, but that does not settle rights to the underlying government-derived ward geometry. Confirm product-specific terms before further redistribution, and retain source attribution in any derived delivery.

The original team archive, national raster, raw street extract and timetable images are not stored in this GitHub repository. The full handover package contains the associated data/metadata where supplied. See [DATA_SOURCES.md](DATA_SOURCES.md) for source descriptions and licensing notes.
