# GEODES tutorials for the CNES VRE

This directory contains GEODES tutorials adapted for use in the CNES VRE.

## Installation

Create the virtual environment before installing the requirements:

    mkdir -p ~/.venvs && python -m venv ~/.venvs/vre-augmented

Activate the virtual environment and install the required packages:

    source ~/.venvs/vre-augmented/bin/activate
    python -m pip install -r VRE_GEODES/requirements.txt

If the virtual environment already exists, the same command can be used to install or update packages when new dependencies are added to requirements.txt.

## Tutorials

The tutorials are available in the notebooks/ directory.

- ndsi-pyrenees-openeo-jupytergis.ipynb — Sentinel-2 NDSI and snow-cover workflow using the openEO environment and JupyterGIS visualization.
- ndsi-pyrenees-openeo-leafmap.ipynb — Sentinel-2 NDSI and snow-cover workflow using the openEO environment and Leafmap visualization.