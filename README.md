# Berlin U-Bahn Site Selection with Machine Learning

In this project I used machine learning and GIS data to find suitable locations for new U-Bahn (metro) stations in Berlin. The city is divided into a grid of 100 m x 100 m cells, and a Random Forest model gives every cell a suitability score.

Cells that already have a U-Bahn station show what a good station location looks like, for example high population, many shops and restaurants, public services and good transport connections. The model learns this pattern from the existing stations. Cells that get a high score but do not have a station yet are the candidates for new stations.

![Kernel density of food and drink POIs in Berlin](outputs/result_2/food_kernel%20density.png)

*Example of an input feature: kernel density of food and drink points of interest, shown in ArcGIS Online.*

## Machine learning methods

| Method | How it is used in this project |
|---|---|
| Data preprocessing | Reprojection of all layers to EPSG:25833 (metres), clipping to the study area, cleaning the data and mapping about 125 OSM POI classes to 12 categories, kernel density estimation (KDE), area-weighted raster aggregation, log transform of population values, Min-Max scaling |
| Train-test splitting for imbalanced data | Only about 0.4% of the cells contain a station (163 of 43,452). I used a stratified 70/30 split so that train and test sets have the same class ratio. In v1.2 the training set is resampled (over- and under-sampling), and the test set is not changed, to avoid data leakage |
| Supervised learning | Binary classification with `RandomForestClassifier` (1 = cell has a station, 0 = no station) with `class_weight="balanced"` for the class imbalance |
| Dimensionality reduction | Correlation analysis of the features, PCA (explained variance and number of components for 95% of the variance) and removing highly correlated features. Both are compared with the model that uses all features |
| Model evaluation | ROC-AUC, precision-recall curve, PR-AUC, F1, confusion matrix, threshold tuning, precision@k and recall@k, 5-fold cross-validation, feature importance and permutation importance |
| Hyperparameter tuning | `RandomizedSearchCV` with 50 candidates and `StratifiedKFold` (5 folds) for `n_estimators`, `max_depth`, `max_features`, `min_samples_split`, `min_samples_leaf`, `class_weight` and `bootstrap` |

## Workflow

1. **Data preparation:** load OSM POIs, transport stops, U-Bahn stations and the population raster, reproject them to EPSG:25833, clip them to the study area and group the POIs into categories.
2. **Grid:** create a grid of 100 m x 100 m cells over the study area.
3. **Labels:** a cell gets label 1 if it contains a U-Bahn station, otherwise 0.
4. **Features (14):** KDE for each of the 12 POI categories, KDE of transport stops, and population.
5. **Model:** stratified train-test split, hyperparameter search with `RandomizedSearchCV`, Random Forest training.
6. **Evaluation:** ROC-AUC, PR curve, threshold tuning, cross-validation, feature importance and PCA.
7. **New station selection:** keep cells with a high probability that have no existing station within 600-700 m, then select sites so that they are at least 800 m apart.
8. **Export:** save the results as GeoJSON and CSV files for ArcGIS Online.

### Features

- **POI categories (12):** hotels, food and drink, retail and commerce, education, healthcare, finance and business, tourism and culture, leisure and sports, transport and mobility, public services, daily life, animal care.
- **Kernel density:** each POI affects the grid cells within a radius of 500 m (about 5 minutes walking). I used the quartic kernel `K = 3 / (pi * r^2) * (1 - (d/r)^2)^2` and a `scipy` `cKDTree` to find the nearby points quickly.
- **Population:** the population raster values are summed for each grid cell with `exactextract` (taking partial pixel overlap into account), then log-transformed and scaled.

## Results (v2.1, central Berlin, about 21 km x 20 km)

| | |
|---|---|
| Grid cells | 43,452 (163 with a station) |
| Train / test | 30,416 / 13,036 cells (stratified 70/30) |
| Best hyperparameters | `n_estimators=300, max_depth=10, max_features="sqrt", min_samples_split=5, min_samples_leaf=2, class_weight="balanced", bootstrap=False` |
| ROC-AUC (test) | 0.82 |
| Accuracy (test, threshold 0.64) | 0.95 |
| Recall / precision (station class) | 0.20 / 0.02 |

The model ranks the cells well (ROC-AUC 0.82), but the precision for the station class is low. This is expected because stations are very rare (about 1 station cell in 267 cells), and many cells without a station have the same characteristics as station cells. These cells are exactly the possible locations for new stations. For this reason I use the model output as a suitability score to rank locations and not as a yes/no prediction. The correlation analysis and permutation importance in the notebook also show that the density features are strongly correlated with each other.

![Model output in ArcGIS Online](outputs/result_2/all.png)

### PowerPoint

There is a PowerPoint of the project, [`Berlin_Ubahn_Site_Selection.pptx`](Berlin_Ubahn_Site_Selection.pptx), in the main folder. It shows the problem, the solution and the results.

## Repository structure

```
├── data/                       # input data (cleaned layers, EPSG:25833)
│   ├── clean_POI_25833.gpkg
│   ├── clean_transport_25833.gpkg
│   ├── clean_Ubahn_25833.gpkg
│   ├── clean_population_density_25833.tif
│   └── ...                     # raw OSM shapefiles, station lists
├── notebooks/
│   ├── prepare_data.ipynb                                   # cleaning, reprojection, clipping
│   ├── v1_1_berlin_Ubahn_site_selection.ipynb               # first version, whole Berlin
│   ├── v1_2_berlin_Ubahn_site_selection.ipynb               # whole Berlin, part of Berlin, resampled training set
│   ├── v2_1_small_berlin_Ubahn_site_selection_k_fold.ipynb  # main notebook: tuning, CV, PCA, site selection
│   └── v3_1_berlin_healthcare_site_selection.ipynb          # same method applied to healthcare facilities
├── outputs/
│   └── result_2/               # ArcGIS Online screenshots, kernel density maps, ROC curve
├── Berlin_Ubahn_Site_Selection.pptx   # PowerPoint: problem, solution and results
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone <this-repo-url>
cd <repo-folder>

python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt jupyter

cd notebooks
jupyter notebook v2_1_small_berlin_Ubahn_site_selection_k_fold.ipynb
```

The paths in the notebooks are relative to the project folder, so the notebooks can be run from the `notebooks/` folder on any computer.

The cleaned input data for the main notebook (v2.1) is included in the repository. The original population rasters (260-430 MB each) are too large for GitHub and are not included. They are only needed for `prepare_data.ipynb` and the notebooks for the whole of Berlin (v1.x). Large output files (GeoTIFFs and GeoJSON layers) are also not included, because the notebooks create them again.

## Tools and libraries

Python, pandas, NumPy, GeoPandas, Shapely, rasterio, exactextract, SciPy, scikit-learn, Matplotlib, seaborn, ArcGIS Online

## Data sources

| Dataset | Content | Download |
|---|---|---|
| Population density | Population density raster, reprojected and clipped to Berlin | [WorldPop](https://hub.worldpop.org/geodata/summary?id=26498) |
| POI Berlin | OpenStreetMap points of interest, grouped into 12 categories (see [Features](#features)) | [Geofabrik Berlin](https://download.geofabrik.de/europe/germany/berlin.html) |
| Transport | `bus_stop`, `railway_station`, `railway_halt`, `tram_stop`, `ferry_terminal`, `taxi` | [Geofabrik Berlin](https://download.geofabrik.de/europe/germany/berlin.html) |
| Transport and mobility (POI category) | `car_rental`, `car_sharing`, `bicycle_rental`, `car_wash`, `track`, `vending_parking` | [Geofabrik Berlin](https://download.geofabrik.de/europe/germany/berlin.html) |
| U-Bahn stations | Locations of the existing U-Bahn (and S-Bahn) stations | [Overpass Turbo](https://overpass-turbo.eu/) (OpenStreetMap query) |
| Hospitals (healthcare version, v3.1) | Hospitals in Berlin (WFS) | [Berlin Open Data: Krankenhäuser](https://daten.berlin.de/datensaetze/krankenhauser-wfs-71ad834d) |

## Visualization

The exported GeoJSON layers were visualized in the ArcGIS Online Map Viewer ([Try Map Viewer](https://learn.arcgis.com/en/paths/try-map-viewer/)).

## References

1. Scientific Reports (2023): https://www.nature.com/articles/s41598-023-49877-6
2. ACM Digital Library: https://dl.acm.org/doi/epdf/10.1145/3493287.3493291
3. Scientific Reports (2024): https://www.nature.com/articles/s41598-024-64031-6
4. mediaTUM, Technical University of Munich: https://mediatum.ub.tum.de/doc/1738472/document.pdf#page=11
