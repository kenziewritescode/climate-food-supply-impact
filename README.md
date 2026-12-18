# Climate Change Impact on Global Food Supply and Related Factors

## Description

This repository contains research and analysis around food supply globally, as well as additional impacting factors of climate change and pollinators. 

## Structure

Within `raw_data`, the folders are suffixed with the date of data retrieval.

```text
climate-food-supply-impact/
├── processed_data/            cleaned files written by the scripts (not in git)
│   └── faostat_crops/  faostat_food_balance/  era5_land/  spei/  reference/
├── raw_data/                  downloaded source files (not in git)
│   ├── chirps_11022026/
│   ├── croppol_pollination_11042026/
│   ├── era5_land_monthly_2020_11062026/
│   ├── faostat_food_balance_sheets_11032026/
│   ├── faostat_livestock_crop_data_11022026/
│   ├── global_bee_interaction_data_11032026/
│   ├── global_spei_11022026/
│   ├── naturalearth_12172026/
│   ├── noaa_oni_enso_11062026/
│   ├── spam_harvested_data_11032026/
│   ├── terraclimate_11062026/
│   └── usda_psd_food_stock_data_11022026/
├── results/                   charts and summary tables written by the EDA notebook
├── scripts/                   one data_processing.ipynb per dataset, plus the EDA
│   ├── crop_data/  faostat_food_balance/  era5_land/  spei/
│   └── eda/basic_eda.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Datasets

### Goal

These datasets were selected because from data alone, we need to be able to understand:

* What crops are grown where and if they are grown for the purpose of eating
* Potential pollinators of those crops in those locations
* The climate, including the temperature and rainfall of those areas

### Sources

#### Current datasets

* [FAOSTAT Crop and Livestock Data](https://www.fao.org/faostat/en/#data/QCL)
  * Country-level area harvested, yield and production for crops and livestock, 1961 to 2024. Downloaded as the normalized file with flags, so estimated and imputed values can be told apart. Country-reported, with FAO estimates filling gaps.
* [FAOSTAT Food Balance Sheets](https://www.fao.org/faostat/en/#data/FBS)
  * National food supply by item, 2010 to 2023: production, trade, stock change, and where each item goes (food, feed, seed, losses, processing, other uses), plus kcal and protein per person. Used to tell which crops feed people and which mostly feed livestock. Supply is apparent availability, not measured consumption. The older 1961 to 2013 method is a separate series that is not included.
* [ERA5-Land Monthly Means](https://doi.org/10.24381/cds.68d2bb30) (temperature, soil moisture and precipitation)
  * Monthly averaged 2m temperature, total precipitation and soil moisture (layers 1 and 2) on a 0.1 degree (about 9 km) grid. The data so far is 2020 only; the record starts in 1950 and more years can be added. Modeled reanalysis rather than raw observations, from the Copernicus Climate Data Store (free account and API key), with about a two month delay.
* [Global SPEI Data (Drought)](https://spei.csic.es/database.html)
  * SPEIbase v2.11, 1-month timescale, 0.5 degree global grid, monthly from 1901 to 2024. Standardized drought index (below 0 is drier than normal, above 0 is wetter). Longer timescales (3, 6, 12 months) are available if slower drought effects are needed. Averaged by country and year (1981 to 2024) to test how yield changes in dry years.
* [Natural Earth Admin 0 Countries](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/) (1:50m)
  * Country polygons with ISO codes, used to turn gridded climate data into country-level values. The numeric ISO code matches the M49 code in the FAOSTAT files. Boundaries are current only, so historical entities such as the USSR have no polygon, and a few territories share a code with their country.

#### Pending datasets

These datasets were found and downloaded, but have not been actively used. They are kept as reference in case.

* [USDA PSD Food Stocks](https://apps.fas.usda.gov/psdonline/app/index.html#/app/home)
  * Production, imports, exports, consumption and beginning and ending stocks by commodity and country, by marketing year (not calendar year). Foreign figures are USDA analyst estimates.
* [Climate Hazards Center Precipitation](https://www.chc.ucsb.edu/data)
  * CHIRPS v3 monthly rainfall in mm, about 5 km grid, 60°N to 60°S. The files used cover 2015 to 2025; the full record starts in 1981 and can be added for a longer history. Used as a cross-check against ERA5-Land precipitation.
* [MapSPAM 2020 Harvested Area (V2r2)](https://www.mapspam.info/data/)
  * Harvested area per crop on a 5 arc-minute (about 10 km) grid, with one file each for all systems, irrigated and rainfed. A modeled single-year (2020) allocation rather than observed fields. Newer than the SPAM 2010 release first considered.
* [CropPol / OBservData Pollination Data](https://doi.org/10.1002/ecy.3614) (OBservData v2.0.1, the `1PUB` pollination-limitation dataset, and the accompanying paper, s41597-023-02797-6)
  * Field-level studies pairing crop yield with pollinator richness, abundance and visits, about 3,400 fields across 48 crops and 35 countries, mostly in Europe and North America. Contributed, published studies only. Non-commercial use, share-alike.
* [Global Bee Interaction Data](https://zenodo.org/records/17957582) (includes derived files: bee family counts and unique citations, plus the filter script)
  * GloBI records of which bee families visit or pollinate which plants, filtered to seven bee families, with coordinates and dates for many records. Records show where observers looked, not how common a species is.
* [NOAA Oceanic Niño Index (ENSO)](https://psl.noaa.gov/data/timeseries/month/ONI/)
  * Planned: monthly ENSO index from 1950, a single small file. Tracks Pacific sea surface temperature, so it is a driver of weather rather than a crop measure.
* [TerraClimate](https://www.climatologylab.org/terraclimate.html) (temperature, precipitation, soil moisture and vapor pressure deficit)
  * Planned: monthly temperature, precipitation, soil moisture and vapor pressure deficit on a roughly 4 km grid, interpolated from other climate datasets. An optional alternative or cross-check for ERA5-Land.

### Variables and units

* **Crops (FAOSTAT):** area harvested in hectares, production in tonnes, yield in kg per hectare.
* **Food balance (FAOSTAT):** food, feed and other uses in 1,000 tonnes, calories in kcal per person per day.
* **Weather (ERA5-Land):** temperature in degrees C, rainfall in mm per month, soil moisture in m3/m3.
* **Drought (SPEI):** unitless index, below 0 is drier than normal.

### Known issues

* FAOSTAT crops mix countries with regional totals and crop groups; these were dropped, along with missing, duplicate and negative values.
* FAOSTAT uses its own country codes. They were matched to Natural Earth through the M49 code, and 11 FAOSTAT areas (such as the USSR) have no modern boundary.
* Small countries fall between ERA5-Land and SPEI grid cells and have no weather value.
* ERA5-Land is 2020 only so far.
* In 6.4% of food balance rows, the listed uses differ from domestic supply by more than 5%. The cause is not yet known.

### How the datasets fit together

All files join on country (M49 code) and year. FAOSTAT crops give yield, the food balance sheets show which crops feed people, and ERA5-Land and SPEI are averaged to country level with the Natural Earth borders. Yield is detrended for each country and crop, then compared with SPEI.

## Reproducing the analysis

1. Install the packages with `pip install -r requirements.txt`.
2. Download the current datasets into `raw_data/` using the folder names above (`raw_data/` is not in git).
3. Run the notebooks in this order. Each reads `raw_data/` and writes `processed_data/`, except the last, which writes charts and tables to `results/`:
   1. `scripts/crop_data/data_processing.ipynb`
   2. `scripts/faostat_food_balance/data_processing.ipynb`
   3. `scripts/era5_land/data_processing.ipynb`
   4. `scripts/spei/data_processing.ipynb`
   5. `scripts/eda/basic_eda.ipynb`

## License

The code and documentation in this repository are free to use, share and adapt for educational and non-commercial purposes, with attribution, under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

The datasets are not covered by this license. Each one stays under its own provider's terms, and the data itself is not stored in the repository (`raw_data/` is kept local). In particular, CropPol is non-commercial and share-alike. Check each source's terms before reusing its data.

## AI Disclosure

In accordance with the program's AI policy, below are the ways AI have been used for this project and repository:

* AI was used to help compile a list of potential datasets that exist, but the chosen datasets were validated and manually retrieved. The sources are provided above. AI was also used to help provide slightly more meaningful explanations of the datasets for this file.
* When searching for syntax or programmatic conventions, there is an AI Overview in the search engine that sometimes is used as reference.

