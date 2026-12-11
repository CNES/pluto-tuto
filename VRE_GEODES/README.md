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

<!-- SENTINEL2-UPDATE-START -->
## Updated Sentinel-2 tutorials

| Notebook | Purpose |
|---|---|
| `notebooks/CDSE-EOPF.ipynb` | CDSE and EOPF NDVI datacubes with local Dask |
| `notebooks/ndsi-pyrenees-openeo-jupytergis.ipynb` | openEO NDSI with JupyterGIS |
| `notebooks/ndsi-pyrenees-openeo-leafmap.ipynb` | openEO NDSI with Leafmap |

### Environment (run from the repository root)

Create: `conda env create -f VRE_GEODES/environment-tutorial.yml`

Update: `conda env update -n tutos-vre-portable -f VRE_GEODES/environment-tutorial.yml`

Register the kernel after activation:

```bash
conda activate tutos-vre-portable
python -m ipykernel install --user --name tutos-vre-portable --display-name "Python (tutos-vre-portable)"
```

CDSE raster access requires CDSE S3 credentials. EOPF uses its Zarr sample catalogue.
The openEO notebooks use their configured backend, which must be reachable in the user's environment.
Local Dask threads are used, without SLURM. Processing large bounding boxes at 20 m may exceed available memory.
<!-- SENTINEL2-UPDATE-END -->
