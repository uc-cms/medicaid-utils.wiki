# Working with Geographic Data

medicaid-utils includes geographic classification features for assigning rural/urban status and primary care service areas to beneficiaries based on their ZIP code.

## Rural-Urban Classification

The person summary preprocessing automatically assigns rural/urban codes when `preprocess=True`:

```python
from medicaid_utils.preprocessing import max_ps

ps = max_ps.MAXPS(year=2012, state="WY", data_root="/data/cms")
# df now has ruca_code, rucc_code, and rural/urban flags
```

### RUCA Codes (Rural-Urban Commuting Area)

Based on the [USDA RUCA 3.1 classification](https://www.ers.usda.gov/data-products/rural-urban-commuting-area-codes/):
- Codes **1–3**: Urban
- Codes **4–10**: Rural

### RUCC Codes (Rural-Urban Continuum)

Based on the [USDA Rural-Urban Continuum Codes](https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/):
- Codes **1–3**: Metro counties
- Codes **4–9**: Non-metro counties (4–7 urban, 8–9 rural)

## Primary Care Service Areas (PCSA)

PCSA codes are assigned based on ZIP code crosswalks from the Dartmouth Atlas.

## Geographic Crosswalk Module

The `other_datasets.zip` module provides utilities for building geographic crosswalks:

```python
from medicaid_utils.other_datasets import zip as zip_utils

# Generate a ZIP-to-PCSA-to-RUCA crosswalk
zip_utils.generate_zip_pcsa_ruca_crosswalk()
```

## Data Sources

The geographic data bundled with medicaid-utils was compiled from:

| Dataset | Source |
|---------|--------|
| RUCA 3.1 codes | [USDA Economic Research Service](https://www.ers.usda.gov/data-products/rural-urban-commuting-area-codes/) |
| RUCC codes | [USDA Economic Research Service](https://www.ers.usda.gov/data-products/rural-urban-continuum-codes/) |
| PCSA crosswalk | [Dartmouth Atlas](https://data.dartmouthatlas.org/supplemental/) |
| ZIP-ZCTA crosswalk | [UDS Mapper](https://udsmapper.org/zip-code-to-zcta-crosswalk/) |
| ZIP centroids | [SimpleMaps](https://simplemaps.com/data/us-zips), [GeoNames](http://download.geonames.org/export/zip/) |
