# TransitGap Bengaluru

A GIS project studying public-transport accessibility and spatial gaps in Bengaluru, with a focused feeder-network improvement analysis.

## Repository contents

- `project/` — processing configuration, Python scripts and network-analysis source code.
- `results/` — final result tables, scenario comparisons, maps-related statistics and validation outputs.
- `qgis/` — editable QGIS project files, layer styles, map exports and atlases.
- `demo/` — self-contained interactive HTML demonstration.
- `docs/` — data sources, methodology, known limitations and reproducibility instructions.


## View the deliverables

1. Clone or download this repository.
2. Open `demo/TransitGap.html` in a modern browser. The demo is a single HTML file with its data and Leaflet assets embedded; it does not require a tile server.
3. To open `qgis/TransitGap_Bengaluru.qgz` with all data layers available, first extract the complete handover ZIP while preserving its original directory structure. See [Reproducibility](docs/REPRODUCIBILITY.md).

## Re-running the analysis

The processing scripts were developed and tested with Debian 13, QGIS 3.40.6, PyQGIS, GDAL and system Python. A Git clone alone is not a complete reproducible data package: the raw feeds, processed GeoPackages, graph arrays and some supporting scripts/templates are supplied in the complete handover ZIP.

Read [docs/REPRODUCIBILITY.md](docs/REPRODUCIBILITY.md) before running any stage. Run the scripts from inside `project/`, because their relative paths are based on that directory. Install PyQGIS and GDAL through the QGIS/OS packages, not with pip.

## Group No: 26

Punith M Reddy (IMT2024041), Avi Mathur (BT2024026), Harsh Kumar (BT2024008), Divyanshu Ghosh (IMT2024068).

## Important interpretation note

Accessibility and population values are modelled estimates, not observed ridership or independent field validation. Review [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md) before interpreting or reusing the results.
