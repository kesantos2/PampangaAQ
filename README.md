PampangaAQ

Air quality data and analysis for Pampanga, Philippines. This repository contains scripts, data, and notebooks used to process and analyze PM₂.₅ and other air quality parameters.

📂 Repository Structure

Notebooks/PM2.5/
Jupyter notebooks for PM₂.₅ data analysis and visualization.

Outputs/
Processed results, figures, and exported datasets from analyses.

SD/
Satellite data or supporting datasets used for analysis.

Shapefile/
Geographic shapefiles for Pampanga and study area boundaries.

Main.ipynb
Main analysis notebook that ties together data preprocessing, visualization, and interpretation.

PSU-AQ - Locations.csv
Metadata file containing locations of monitoring stations or study points.

⚙️ Requirements

Before running the notebooks, install the following dependencies (Python ≥ 3.8 recommended):

pip install numpy pandas matplotlib geopandas rasterio gdal jupyter


Other packages may be required depending on specific analyses.

🚀 Usage

Clone the repository:

git clone https://github.com/kesantos2/PampangaAQ.git
cd PampangaAQ


Open JupyterLab or Jupyter Notebook:

jupyter lab


Then open Main.ipynb.

Update file paths in the notebook if needed (especially for shapefiles and datasets).

Run the cells to reproduce analyses and generate outputs.

🎯 Purpose

This repository supports ongoing research and coursework on air quality monitoring and analysis in Pampanga, with emphasis on:

PM₂.₅ monitoring

Use of satellite data and ground-based observations

GIS-based spatial analysis

Visualization of pollutant distribution

📌 Notes

Data files may be large and are not all included in this repo. Contact the maintainer for access if necessary.

Outputs shown here are for demonstration and research purposes.

👤 Maintainer

Krishna Santos
Institute of Environmental Science and Meteorology (IESM)
University of the Philippines Diliman
