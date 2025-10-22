# Data Quality Insights

- Filtered to US medium/large airports; kept 1,827,557 legs.
- Excluded all cancelled flights from analysis.
- Clipped OCCUPANCY_RATE to [0,1] and imputed missing with route/global mean.
- Filled missing delays with 0 (conservative for delay cost).