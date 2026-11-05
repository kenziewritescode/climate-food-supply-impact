# Climate Change Impact on Global Food Supply and Related Factors

## Description

This repository contains research and analysis around food supply globally, as well as additional impacting factors of climate change and pollinators. 

## Structure

Within `raw_data`, the folders are suffixed with the date of data retrieval.

```text
climate-food-supply-impact/
├── outputs/
│   ├── 01_clean_faostat_crops.ipynb
│   ├── 02_basic_explore.ipynb
│   └── 03_basic_load_clean.ipynb
├── output/
├── processed_data/
├── raw_data/
│   ├── chirps_11022026/
│   ├── croppol_pollination_11042026/
│   ├── faostat_food_balance_sheets_11032026/
│   ├── faostat_livestock_crop_data_11022026/
│   ├── global_bee_interaction_data_11032026/
│   ├── global_spei_11022026/
│   ├── spam_harvested_data_11032026/
│   └── usda_psd_food_stock_data_11022026/
├── scripts/
│   └── crop_data/
│       └── data_preprocessing.ipynb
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

* [FAOSTAT Crop and Livestock Data](https://www.fao.org/faostat/en/#data/QCL)
* [USDA PSD Food Stocks](https://apps.fas.usda.gov/psdonline/app/index.html#/app/home)
* [Global SPEI Data (Drought)](https://spei.csic.es/database.html)
* [Climate Hazards Center Precipitation](https://www.chc.ucsb.edu/data)
* [FAOSTAT Food Balance Sheets](https://www.fao.org/faostat/en/#data/FBS)
* [MapSPAM 2020 Harvested Area (V2r2)](https://www.mapspam.info/data/)
* [Global Bee Interaction Data](https://zenodo.org/records/17957582) (includes derived files: bee family counts and unique citations, plus the filter script)
* [CropPol / OBservData Pollination Data](https://doi.org/10.1002/ecy.3614) (OBservData v2.0.1, the `1PUB` pollination-limitation dataset, and the accompanying paper, s41597-023-02797-6)
* [MapSPAM 2020 Harvested Area (V2r2)](https://www.mapspam.info/data/)

## AI Disclosure

In accordance with the program's AI policy, below are the ways AI have been used for this project and repository:

* AI was used to help compile a list of potential datasets that exist, but the chosen datasets were validated and manually retrieved. The sources are provided above.
* When searching for syntax or programmatic conventions, there is an AI Overview in the search engine that sometimes is used as reference.