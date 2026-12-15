# Examining spatial and social dimensions of prenatal care visitation in Florida
Home to the code and figures used in the Health &amp; Place manuscript "Examining spatial and social dimensions of prenatal care visitation in Florida". Led by Anastasia Soukhov, Ava Hudson, Justin Yu, Yuhao Kang, Hanqi Li, Peiyin Hung, Armita Kar.

Only the code is included here as the prenatal care flow dataset cannot be shared publicly. So while reproducing this analysis would require access to the underlying data, those curious in the methods taken can review. 

## Repository contents

The analysis is organized into three Quarto notebooks:

- `code/01-travel-time-calc.qmd`: Calculates road network driving times and distances between residential ZIP codes and healthcare facilities using OpenStreetMap and OSRM.
- `code/02-modelling.qmd`: Prepares the origin-destination flow data, explores spatial and socioeconomic characteristics, estimates negative binomial regression models, and generates figures and supplementary analyses.
- `code/03-SAC.qmd`: Examines spatial autocorrelation.
  
The `figures/` directory contains figures accompanying the manuscript.

## Data availability

The prenatal care visitation dataset contains restricted administrative health records and cannot be shared publicly. Consequently, this repository provides the analytical code and figures rather than the underlying data. However, this code is made available to document the analytical methods and support transparency and reproducibility.