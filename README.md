# Rural domestic wastewater discharge and governance scenarios in China

Code for the settlement-scale nutrient accounting and governance decision
framework of "Accounting for landscape retention and operational capacity shifts
rural domestic wastewater governance toward nutrient stewardship".

The workflow maps rural settlements at 30 m for 2000, 2010 and 2020, allocates
census rural population to settlement cells, computes wastewater N and P loads
with the pollutant generation and discharge coefficients of the Ministry of
Ecology and Environment (MEE), separates direct (Dir) from indirect (Indir)
discharge with the Direct Discharge to Water Body Risk Index (DDWR), quantifies
landscape retention with the InVEST Nutrient Delivery Ratio (NDR) model, assigns
three governance modes under nine scenarios and evaluates the scenarios over
financial pressure (FP), environmental pressure (EP) and operational capacity
(OC). The modes are agronomic reuse (RU), connection to urban wastewater
treatment plants (CP) and rural centralized wastewater treatment (CT).

The repository holds the processing code and the coefficient table. Third-party
input layers are read from local paths given on the command line and are not
redistributed; `data/README.md` lists them with the expected schemas.

## Layout

```
data/                     coefficient table and input schemas
src/step1_settlement/     rural building footprints, rural land use, settlement rasters
src/step2_population/     census aggregation and population allocation
src/step3_emission/       wastewater, N and P loads per cell and their totals
src/step4_index/          DDWR, CPS and RUS components, standardization, thresholds
src/step5_scenario/       mode assignment, NDR, removal accounting, decision scoring
src/step6_figures/        national accounts and the panels of Figs. 3 to 5
```

The scripts do not import one another. Each takes explicit input paths, writes
to `outputs/` by default and lists its options with `--help`.

## Installation

Python 3.12.3 was used for the analysis.

```
python -m venv .venv
.venv/Scripts/activate        # Linux and macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
```

`rasterio`, `geopandas`, `fiona` and `natcap.invest` depend on GDAL, and
`ndr_run.py` also imports the GDAL Python bindings (`osgeo`). Binary wheels
cover the common platforms; otherwise install GDAL first. Reading
`data/emission_coefficients.xls` requires `xlrd`.

`step4_index/distance_factors.py` computes the cost distance with Numba CUDA
kernels and CuPy and needs an NVIDIA GPU; install the CuPy build that matches
the local CUDA version (see the comment in `requirements.txt`). All other
scripts run on the CPU.

## Indices

Four composite fields are weighted sums of standardized components:

```
DDWR = 0.5 * maximum buffer flow + 0.5 * SD buffer flow
     + wastewater load + inverse assimilative-land adequacy

CPS  = 0.5 * Euclidean distance to the nearest town + 0.5 * cost distance
     + wastewater load

SS   = 0.5 * CEC + 0.5 * SOC

RUS  = inverse wastewater load + assimilative-land adequacy + SS
```

`maximum buffer flow` and `SD buffer flow` are the maximum and the standard
deviation of D8 flow accumulation in the 3 x 3 window around a settlement cell,
with the DEM resampled to the land-cover grid. `wastewater load` is the
wastewater discharged in the same 3 x 3 window per 100 m2. `assimilative-land
adequacy` is the number of cropland, forest, grassland and wetland cells
(GlobeLand30 classes 10, 20, 30 and 50) in the 7 x 7 window per unit of
wastewater of the cell. Large tiles use FFT convolution for the window sums.
`CEC` and `SOC` are the cation exchange capacity and soil organic carbon of the
0-20 cm layer of HWSD 2.0. Distances run from each settlement cell to the
nearest town government seat.

Every component is min-max scaled on the 5th and 95th percentiles of its 2020
distribution and the same anchors are applied to 2000 and 2010. Values outside
the anchors are kept. Distances are reversed so that a nearer town scores
higher, and the inverse terms are one minus the scaled value.
`standardize_anchor.py` scales the four DDWR components for the three epochs,
`standardize_indicators.py` scales the distance and soil terms of 2020, and
`sewage_load_inverse.py` adds the inverse wastewater load.

The intermediate tables keep the column names `Sewage Load` for the scaled
wastewater load and `Absorption_Land_Adequacy` for the assimilative-land term.

## Thresholds and scenarios

| Index | Rule                                                  | Values                             | Source                                                       |
| ----- | ----------------------------------------------------- | ---------------------------------- | ------------------------------------------------------------ |
| DDWR  | Dir if DDWR >= threshold                              | 1.493055                           | maximum Youden index, `threshold_calibration_ddwr.py`        |
| RUS   | RU if RUS > threshold                                 | L 1.137671, M 1.418107, H 1.737199 | 2020 percentiles P30, P50, P70, `rus_cps_analysis.py`        |
| CPS   | CP if CPS > threshold, among cells not assigned to RU | L 0.430506, M 0.599270, H 0.858730 | P30, P50 and the ROC optimum, `threshold_calibration_cps.py` |

Cells left after RU and CP go to CT. The nine scenarios combine a RUS tier with
a CPS tier and are coded by the two tiers (`RUSL_CPSL` is LL, `RUSH_CPSH` is
HH); a lower threshold assigns more cells to the corresponding mode. Scenarios
that share a RUS tier form the RUS<sub>L</sub>, RUS<sub>M</sub> and
RUS<sub>H</sub> groups. The thresholds are the defaults of
`wastewater_statistics.py` and `raster_reclass_threshold.py` (DDWR) and the
constants of `classify_points.py`, `summary_statistics.py` and
`raster_reclass_value.py` (RUS and CPS).

## Workflow

### Step 1. Rural settlements

`urban_boundary.py` clips the Global Urban Boundaries to the national outline.
For 2020, `rural_buildings.py` removes buildings inside the urban boundary,
`county_clip.py` splits the rural footprints by county and
`rasterize_buildings.py` converts them to the footprint share of each 30 m cell
in ten density classes. `rural_landuse.py` removes the urban extent from the
GlobeLand30 county tiles. For 2000 and 2010, `impervious_overlay.py` merges
GISD30 impervious surface into the rural land-cover tiles as the settlement
proxy.

### Step 2. Population

For 2000 and 2010, `prefecture_population.py` sums census rural population by
prefecture and `population_recode.py` spreads each prefecture total evenly over
its settlement pixels, codes the resulting per-pixel population as raster
classes 81-89 and attaches the per-pixel loads. For 2020,
`population_allocation.py` splits the county totals over the settlement cells
with the ten density classes (181-190) as weights.

### Step 3. Wastewater loads

`emission_calculator.py` applies the MEE coefficients of each prefecture to the
gridded population and writes wastewater, COD, NH3-N, TN and TP discharge.
`wastewater_statistics.py` sums TN and TP by county, province and nation, for
all settlement cells and for the Dir cells above the DDWR threshold.

### Step 4. DDWR, CPS and RUS

`ddwr_index_2000_2010.py` and `ddwr_index_2020.py` compute the three window
components per county. After scaling, `ddwr_aggregation.py` writes DDWR for the
three epochs, and for 2020 `distance_factors.py`, `soil_indicators.py`,
`standardize_indicators.py` and `index_fields.py` add the distance and soil terms
and the fields DDWR, CPS, SS and RUS.

`validation_set.py` overlays settlement cells on the surveyed village polygons,
`quantile_filter.py` trims the Indir set at the 95th percentile and
the Dir set at the 5th, and `threshold_calibration_ddwr.py` sweeps candidate
thresholds, reports the ROC curve and AUC and takes the maximum Youden index.
`threshold_calibration_cps.py` does the same for CPS. `raster_reclass_threshold.py`
sets the settlement pixels at or above the DDWR threshold to value 80, and
`raster_value_stats.py` counts the pixel values of each epoch.

### Step 5. Scenarios, retention and decision scoring

`rus_cps_analysis.py` builds the national RUS and CPS distributions and their
percentiles. `classify_points.py` assigns every settlement cell to RU, CP or CT
under the nine scenarios, and `summary_statistics.py` tabulates the cell counts
and index statistics by county, province and nation. `raster_reclass_value.py`
sets the settlement pixels at or above the CPS H threshold to value 80.

`ndr_run.py` runs InVEST NDR county by county: it reprojects the land-cover
raster, DEM, watershed boundary and precipitation raster to a common grid,
reads the biophysical table and the flow accumulation threshold of the county,
and writes the NDR load and export rasters. The same script serves the Indir
pathway and the RU scenarios; only the land-cover and biophysical inputs
change. `ndr_summary.py` sums loads, exports and retention by county,
land-cover class, province and nation. `pollutant_removal.py` accounts the CP
and CT loads and their removal under the effluent standards (Class 1B of
GB 18918-2002 for CP, provincial rural discharge standards for CT).

`decision_scoring.py` aggregates the county cost-benefit workbook to the nine
scenarios and evaluates

```
kappa_M(OC) = 1 - s_M * (1 - OC)
rho_M(EP)   = 1 - u_M * EP / 2
Score(i)    = -FP * C_con(i) - FP * C_om(i) + B_pol,EP(i) + B_res,adj(i) - EP * C_ext(i)
NB(i)       = -C_con(i) - C_om(i) + B_pol,adj(i) + B_res,adj(i)
```

with C_ext the shortfall of B_pol,EP against the best of the nine scenarios.
O&M costs are tiered by OC band. The score is computed on a 300 x 300 grid over
FP and EP in [0, 2] at OC = 0.50, 0.70 and 0.90, and the workbook records the
recommended and runner-up scenario, the decision margin and the net benefit of
every cell, the area share of each scenario and the ranking at FP = EP = 1. The
parameters are collected in the dictionaries `P`, `COST` and `UC_TABLE` at the
top of the script; the `Spec` class holds the switches used in the sensitivity
tests.

`mahalanobis_matching.py` normalizes six indicators (rural population density,
runoff coefficient, mean elevation, elevation standard deviation, mean annual
temperature, annual precipitation) jointly over all countries and China's seven
geographic regions with 1st and 99th percentile anchors, and assigns each
country the region at the minimum Mahalanobis distance. It is the only module
that does not read the settlement layers.

### Step 6. Accounts and figures

`fig3_accounts.py` rebuilds the national N and P accounts (generation G,
septic-tank retention, baseline landscape retention, baseline riverine load E0
and incremental reduction dE) and the cost-benefit table from the county
workbook and draws Fig. 3. `fig4_decision.py` draws the decision landscapes
from the workbook of `decision_scoring.py`, `fig4_transition.py` draws the 2035
transition and stranded-cost panels (population contraction factors 0.588 and
0.687), and `fig5_modes.py` draws the governance-mode maps of Shanghai, Boluo
and Xinfeng. The scripts for Figs. 3 and 4 also write a source-data workbook
with every plotted value.

## Running a step

```
python src/step1_settlement/urban_boundary.py \
    --gub /data/gub/GUB_Global_2020.shp \
    --national-boundary /data/admin/country.shp \
    --output-dir outputs/step1/urban_2020

python src/step1_settlement/rural_buildings.py \
    --urban-boundary outputs/step1/urban_2020/china_urban_boundary_2020.shp \
    --building-input /data/footprints/tiles \
    --building-output outputs/step1/rural_buildings

python src/step2_population/population_recode.py \
    --population /data/census/2020_rural_population.xlsx \
    --boundary /data/admin/prefecture.shp \
    --rasters outputs/step1/rural_density \
    --emission-factors data/emission_coefficients.xls \
    --output outputs/step2

python src/step4_index/raster_reclass_threshold.py \
    --parquet-dir outputs/step4/tiles_2020 \
    --tif-dir outputs/step1/rural_density_2020 \
    --valid-values 181-190 \
    --output outputs/step4/reclass_2020

python src/step5_scenario/classify_points.py \
    --input outputs/step4/tiles_2020 \
    --output outputs/step5/scenarios

python src/step5_scenario/ndr_run.py \
    --lulc-dir /data/lulc/RUSL_CPSL \
    --dem-dir /data/ndr/dem \
    --bio-table-dir "/data/ndr/biophysical table" \
    --watershed-dir /data/ndr/watershed \
    --precip-dir /data/ndr/precipitation \
    --tfa /data/ndr/TFA_county.xlsx \
    --output outputs/ndr/RUSL_CPSL

python src/step5_scenario/decision_scoring.py \
    --county outputs/step5/county_cost_benefit.xlsx \
    --output outputs/step5/decision_landscape.xlsx

python src/step6_figures/fig3_accounts.py \
    --county outputs/step5/county_cost_benefit_detail.xlsx \
    --fert-sub outputs/step5/fertilizer_substitution.xlsx \
    --out outputs/figures
```

Settlement surfaces are built per epoch: pass the corresponding GUB, land-cover
or footprint directory for the 2000 and 2010 runs. The 2000 and 2010 settlement
classes are 81-89, the default of `--valid-values`.

## Outputs

Intermediate layers are GeoParquet files, one per county and epoch, named
`<prefix>_<Province>_<County>_<code>` with the six-digit county code last (for
example `20LCRB30_Jiangsu_Xinyi_320381.parquet`); they carry the components and
the composite fields as columns. Raster products are 30 m GeoTIFFs on the county
grid. Summary tables are multi-sheet workbooks under `outputs/`, and the figure
scripts write PNG and PDF panels, with source-data workbooks for Figs. 3 and 4.

## Reproducibility notes

- Standardization anchors are the 2020 5th and 95th percentiles for all three
  epochs.
- Monetary values are computed in CNY and converted to US$ with the World Bank
  2021 PPP factor (US$1 = CNY 3.99).
- Annualization uses a social discount rate of 8% (capital recovery factors of
  0.0888 for 30 years and 0.1168 for 15 years).
- Each script writes its products directly, overwrites existing files and stops at the
  first error; there is no resume mechanism.
- The point subsample drawn for the distribution plots is seeded.

## Data and code availability

The source layers (Global Urban Boundaries, GlobeLand30, GISD30, HWSD 2.0, DEM,
census tables, building footprints) are third-party products and are not
included; `data/README.md` lists them with the columns each step expects. The
MEE coefficient table is included. A few intermediate tables were assembled
manually between steps from the outputs of the preceding scripts.

The settlement-scale N and P load and governance-strategy dataset is archived
on Zenodo (https://doi.org/10.5281/zenodo.19721874).
