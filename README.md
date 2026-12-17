# giza-dahshour-landuse-ml
Multi-Temporal Land Cover &amp; Urban Encroachment Monitoring in the Giza -Saqqara-Dahshour Archaeological Corridor (2019-2026) using Sentinel-2 L2A, Copernicus DEM &amp; Random Forest ML
# Multi-Temporal Land Cover & Urban Encroachment Monitoring: Giza–Saqqara–Dahshour Archaeological Corridor (2019–2026)

![Satellite and DEM Setting](01_Satellite_RGB_and_DEM_Giza_Dahshour.png)

**Author:** Mahmoud Mohammed Ahmed Salem  
**Academic Background:** B.Sc. in Geophysics (First in Division) & Pre-Master Coursework in Applied Geophysics, Zagazig University  
**Portfolio:** [github.com/MAHMODSALEMGEO](https://github.com/MAHMODSALEMGEO)  

---

## 1. Project Objective
This Earth Observation and Machine Learning project quantifies multi-temporal land-cover dynamics, agricultural land loss, and peri-urban encroachment across the **Giza Plateau – Saqqara – Dahshour** archaeological corridor in Egypt (`2019` vs. `2026`). Combining calibrated **Sentinel-2 L2A** optical bands with **Copernicus 30 m DEM** topography inside a reproducible **Python / Scikit-learn** pipeline, the study evaluates environmental and urban pressures inside `3 km` protection buffers around major UNESCO heritage sites.

---

## 2. Data Sources & Pre-Processing
1. **Multispectral Satellite Imagery (`2019` Summer Baseline vs. `2026-09-04`):**
   - **Source:** Sentinel-2 L2A Surface Reflectance Cloud-Optimized GeoTIFFs via AWS Earth Search STAC (`earth-search.aws.element84.com/v1`), filtered for `< 10%` cloud cover and matched to the summer agricultural season (`July–September`) to minimize seasonal phenological bias.
   - **Bands Used:** `B02` (Blue), `B03` (Green), `B04` (Red), `B08` (NIR), and `B11` (SWIR1), radiometrically calibrated (`scale` & processing-baseline `offset`) and co-registered onto a `20 m` **UTM Zone 36N (`EPSG:32636`)** grid.
2. **Digital Elevation Model (`30 m`):**
   - **Source:** Public Copernicus DEM (`GLO-30`, tile `N29_00_E031_00`), reprojected via bilinear `WarpedVRT` resampling to extract terrain elevation (`m`) and slope (`deg`).

---

## 3. Machine Learning Workflow (`Python` & `Scikit-learn`)
- **Feature Engineering (Zero Target Leakage):** Spectral-topographic reference pools (`Water / Nile`, `Irrigated Agriculture`, `Urban / Built-Up`, `Desert / Plateau`) were constructed from conservative physical thresholds (`NDVI`, `NDBI`, `NIR/SWIR1`, and Nile floodplain elevation separation `< 42 m`). Crucially, the **Random Forest Classifier** (`n_estimators=120`, `max_depth=16`, stratified `70/30` split) was trained strictly on the **7 base physical features** (`Blue`, `Green`, `Red`, `NIR`, `SWIR1`, `Elevation`, `Slope`) rather than the derived indices used to construct the masks.
- **Validation Performance:** Achieved **`99.4%`** test accuracy against held-out reference validation samples, with strong contributions from `Red (B04)`, `SWIR1 (B11)`, `NIR (B08)`, and `Elevation (DEM)`.

---

## 4. Quantitative Findings (`2019` vs. `2026`)

![Land Cover Change 2019 vs 2026](02_LandCover_Change_2018_vs_2026.png)

### A. Total Corridor Land-Cover Transition (`giza_dahshour_landcover_stats.csv`)
| Land Cover Class | Area 2019 (`km²`) | Area 2026 (`km²`) | Net Change (`km²`) | Change (`%`) |
| :--- | :---: | :---: | :---: | :---: |
| **Water / Nile** | `0.48` | `0.79` | `+0.31` | `+64.63%` |
| **Irrigated Agriculture** | `72.54` | `66.34` | `-6.20` | `-8.54%` |
| **Urban / Built-Up** | `67.33` | `74.11` | `+6.78` | `+10.07%` |
| **Desert / Plateau** | `232.09` | `231.19` | `-0.89` | `-0.38%` |

### B. Archaeological `3 km` Buffer & Low-Elevation Exposure (`archaeological_buffer_impact.csv`)
| Heritage Site (`3 km` Buffer) | Urban 2019 (`km²`) | Urban 2026 (`km²`) | Urban Gain (`km²`) | Low-Elevation `< 24 m` (`km²`) |
| :--- | :---: | :---: | :---: | :---: |
| **Giza Plateau** | `5.69` | `6.20` | `+0.50` | `5.37` |
| **Saqqara** | `1.85` | `2.19` | `+0.35` | `5.33` |
| **Dahshour** | `0.05` | `0.15` | `+0.10` | `0.63` |

![ML Diagnostics and Impact Charts](03_ML_Diagnostics_and_Impact_Charts.png)

- **Key Environmental Takeaway:** Across the study corridor, built-up land expanded by **`+6.78 km²` (`+10.07%`)**, predominantly replacing **`-6.20 km²` (`-8.54%`)** of irrigated Nile alluvium. All three heritage buffers experienced measurable urban encroachment, with Giza and Saqqara also containing over `5.3 km²` of low-elevation (`< 24 m`) alluvial margins adjacent to irrigated groundwater-sensitive zones.

---

## 5. Repository Structure & Reproducibility
- `Giza_Dahshour_LandUse_ML.ipynb`: End-to-end Google Colab / Jupyter Notebook streaming Sentinel-2 & Copernicus DEM COGs, training Random Forest, and exporting all figures and metrics.
- `01_Satellite_RGB_and_DEM_Giza_Dahshour.png`: True-color Sentinel-2 & Copernicus DEM overview (`300 DPI`).
- `02_LandCover_Change_2018_vs_2026.png`: Classified `2019` vs. `2026` land-cover maps & urban encroachment overlay (`300 DPI`).
- `03_ML_Diagnostics_and_Impact_Charts.png`: Land-cover area bar plots, heritage buffer expansion, and Random Forest feature importance (`300 DPI`).
- `giza_dahshour_landcover_stats.csv` & `archaeological_buffer_impact.csv`: Quantitative change tables.

---

## 6. Scientific Limitations
1. **Spectral-Topographic Reference Validation:** Reported accuracy (`99.4%`) measures agreement with held-out multi-index/elevation reference pools rather than an independent field GPS survey campaign.
2. **Arid Limestone vs. Urban Confusion:** Dry carbonate plateau outcrops share high `SWIR1` and `Red` reflectance with concrete and asphalt; incorporating `Copernicus 30 m DEM` elevation substantially reduced desert plateau misclassification, though minor edge confusion can persist along quarry/road borders.
3. **Optical Sensor Constraints:** Multispectral `20 m` imagery captures *surface* urban expansion and water/moisture extent, whereas subsurface groundwater table monitoring and millimeter-scale land subsidence require piezometric networks and SAR interferometry (`InSAR`).
4. **Spatial Autocorrelation in Random Split:** Because the 70/30 stratified train-test split draws pixels randomly across the study area, the 99.4% validation accuracy may be optimistically influenced by spatial autocorrelation between nearby pixels rather than representing an independent GPS field survey or spatially blocked validation
