# Storm Impact Profile Analysis
------------
This project was performed as a group assignment for the Info 523 Data Mining final project. Another group member performed the initial data cleaning and exploratory analysis, including creating the feature-engineered columns `has_injuries`, `has_casualties`, `damage_crops_usd`, and `damage_property_usd`. Unless noted above all code, analysis, documentation, and the research question presented in this repository are my own work. 

### Data Source
--------------
This project uses data from the National Oceanic and Atmospheric Administration (NOAA) Storm Events Database for the years 2020-2025.
- Source Link: https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/

### Key Findings
-------------------
- 5 distinct storm impact profiles were identified from clustering:
    1. Large property damage combined with the presence of both injuries and fatalities.
    2. Large property damage combined with fatalities.
    3. Moderate property damage.
    4. Moderate crop damage.
    5. High average crop damage combined with moderate property damage.
- Cluster 1: Winter Weather (lift 14.75) and the Western region (lift 2.01) are strongly overrepresented, though they make up only 8% and 15% of the cluster respectively.
- Cluster 4: Drought (lift 22.45) and the Midwest (lift 1.92) are overrepresented, making up 22% and 40% of the cluster respectively.

### Key Tools Used
---------------
- R
- HDBSCAN for clustering with DBCV for validation
- Ggplot2
- Gt (tables)
- Recipes
