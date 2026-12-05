# A Master's Dissertation Project
### Geography of Crime in South West England: Built-Environment and Socioeconomic Associations in A Spatial Regression Framework


I became interested in this topic after learning about spatial dependency during my MSc coursework. This project examines how built-environment characteristics and socioeconomic deprivation are associated with recorded crime density across 3,406 LSOAs in South West England, using spatial regression to account for spatial dependence between neighbouring areas.

**Headline result:** Crime density is strongly spatially clustered, and built-environment variables explained more variation than income deprivation alone.

Several study highlights:

**Research area:** South West England, UK  
**Spatial unit:** Lower Layer Super Output Areas (LSOAs)  
**Study period:** 2025  
**Primary tools:** Python, GeoPandas, PySAL, Pandas, Matplotlib

---

## Project Overview

Crime is not evenly distributed across space, and differences in the built environment and socioeconomic conditions may be associated with these patterns. The project combines crime, built-environment and deprivation data at LSOA level, explores their spatial patterns, and then compares OLS with spatial regression models to account for dependence between neighbouring areas.

The project asks two things: how crime density is spatially distributed across South West England, and how much built-environment characteristics and income deprivation explain its variation once spatial dependence is accounted for. 

The analysis focuses on understanding spatial associations, not on establishing causal effects.

## Study Area

The study covers South West England, using Lower Layer Super Output Areas (LSOAs) as the unit of spatial analysis.

The initial study area contained 3,407 LSOAs. An area (the Isles of Scilly) was excluded from the modelling dataset because of its incompatibility with the Queen contiguity spatial weights specification, resulting in final 3,406 LSOAs as modelling units.

<div align="center">
  <img src="folders/images/study_area.png" alt="Study Area Map" width="640">
  <h4>Figure 1 - Study Area Map</h4>
</div>

<br>

## Data Sources and Variables

The analysis integrates crime, built-environment and socioeconomic datasets.

| Data category | Variables / indicators | Purpose |
|---|---|---|
| Recorded crime | Police-recorded crime data (2025) | Dependent variable |
| Built environment | Points of Interest (POI) categories | Represent local facilities and activities |
| Built environment | Intersection Density derived from OS MRN data | Represent road network characteristics |
| Built environment | ONS Spatial Signatures | Represent broader urban morphology characteristics |
| Socioeconomic conditions | IMD 2025 Income Rank | Represent income-related deprivation |
| Population characteristics | Population density | Control variable |

<br>

## Methods

### Data Preprocessing

For each dataset, the preprocessing was quite similar. The initial check consists of data cleaning; checking duplicates, null values, and data consistency, then merging datasets per variable. Afterwards, aggregated each dataset to LSOA boundaries, then integrated them into one final dataset.

### Exploratory Analysis

Exploratory analysis was conducted to understand the spatial and statistical distribution of each variable across the study area.

#### Descriptive Statistics

The descriptive statistics [descriptive statistics](folders/images/descriptive_stats.png) detail the spread of the data. Based on the that, most of the variables have high positive skewness. In order to regulate the highly irregular distribution of some variables, a variable transformation is carried out with log transformation, log(1+x), denote by log1p. See the transformation results below:

<div align="center">
  <img src="folders/images/hist_transformed2.png" alt="Exploratory analysis2" width="800">
  <h4>Figure 2 - POI group variables & the crime density variable before and after transformation</h4>
</div>

#### Spatial Distribution

The spatial distribution of several variables is shown to identify potential patterns of geographical correspondence, which the four variables exhibited widely similar spatial distributions.

<div align="center">
  <img src="folders/images/crime_public-infra_intersection_pop_density.png" alt="Four variables map" width="800">
  <h4>Figure 3 - Spatial Distribution of Crime Density, Public Infrastructure POI Density, Intersection Density, and Population Density across South West England</h4>
</div>

<br>

Then the spatial autocorrelation of the dependent variable is visualized with LISA Map.

<div align="center">
  <img src="folders/images/lisa_map-diss.png" alt="Spatial_autocorrelation" width="800">
  <h4>Figure 4 - LISA Map of Crime Density</h4>
</div>

<br>

### Feature Selection

A multicollinearity test was then carried out with [Pearson correlation heatmap](folders/images/corr_mat.png) and [VIF](folders/images/VIF.png). The consideration for feature selection was based on those tests results.

The independent variables selected to the dataset are POI groups (Intersection Density; Accommodation, Eating, and Drinking Density; Attractions Density; Education & Health Density; Manufacturing & Production Density; Public Infrastructure Density; Retail Density; Sport & Entertainment Density; Transport Density), Spatial Signatures subgroups (Urban Proportion & Suburban Proportion), Income Rank, and Population Density.

### Spatial Regression Modelling

The modelling stage examined associations between crime density and the selected explanatory variables.

The analysis included:

- Queen contiguity spatial weights to represent neighbourhood relationships between LSOAs,
- Ordinary Least Squares (OLS) regression as a baseline model,
- Spatial Error Model (SEM) and Spatial Lag Model (SLM) as alternatives to OLS,
- Model comparison using goodness-of-fit and information criteria, and
- Residual spatial autocorrelation assessment.

From the figure below, OLS does not adequately account for spatial dependence, since its residual Moran's I is quite large (0.218). The spatial regression models, SLM and SEM, were therefore tested. The results were similar, but SEM gave smaller residual spatial autocorrelation, so it was selected for the blockwise comparison.

<div align="center">
  <img src="folders/images/model_comparison2.png" alt="Regression Models comp" width="800">
  <h4>Figure 5 - Comparison between Regression Models</h4>
</div>

### Model Diagnostics for Blockwise Models

To determine whether built environment, socioeconomic factors, or combinations of both gave significant influence to the crime density, SEM was applied to each domain: built-environment only, socioeconomic only, and combined, with control variable as baseline.

Moran's I was used to examine spatial autocorrelation in the model residuals, alongside comparisons of other metrics.

<div align="center">
  <img src="folders/images/model_comparison_blockwise.png" alt="Blockwise Models comp" width="800">
  <h4>Figure 6 - Comparison between Blockwise Models</h4>
</div>

From the figure above, it can be inferred that the combined model has the most improved metrics. Then to evaluate influence of each variable, standardized coefficient was estimated from the combined model.

<div align="center">
  <img src="folders/images/coefficient_std.png" alt="Standardized Coefficients" width="430">
  <h4>Figure 7 - Standardized Coefficients of Each Explanatory Variable</h4>
</div>

## Key Findings

- **Crime density is strongly spatially clustered.** Global Moran's I for (log-transformed) crime density is 0.7269. The LISA map shows Low-Low clusters across much of rural South West England and High-High clusters scattered along the big cities (Figure 4).
- **OLS was not enough.** Residuals from the OLS baseline still showed significant positive spatial autocorrelation (Moran's I = 0.218), so the predictors did not capture all of the geographical structure in crime. The Spatial Error Model (SEM) fit best, though SLM gave similar results; SEM was chosen for its smaller residual autocorrelation.
- **Built-environment variables explained more variation than Income Rank alone.** Compared with the control-only model, adding the built-environment block raised pseudo-R² from 0.59 to 0.91 (AIC 9,941.42 → 5,945.40) and reduced the spatial error coefficient from 0.74 to 0.48. Adding Income Rank alone raised pseudo-R² only to 0.64 (AIC 9,226.84). The combined model gave the best fit.
- **Key predictors.** Public Infrastructure POI density had the largest positive standardised coefficient in the built-environment model (β = 0.33), followed by suburban proportion (β = 0.30). Once Income Rank was added, suburban proportion became the largest (β = 0.32) and Public Infrastructure POI dropped to β = 0.28, suggesting some overlap with socioeconomic variation (Figure 7).
- **Deprivation matters independently.** Income Rank had a consistent negative coefficient, meaning more deprived LSOAs were associated with higher crime density, and this persisted in the combined model.
- **Accommodation, Eating & Drinking density** showed no statistically significant association, however it does not mean it has no relationship with crime. Its effect may overlap with other urban-intensity measures or vary by crime type.

| Evaluation metric      | Result                                        |
| ---------------------- | --------------------------------------------- |
| Global Moran's I (crime density) | 0.7269                              |
| OLS residual Moran's I | 0.218                                         |
| SEM residual Moran's I | -0.026                                        |
| SEM lambda             | 0.74 (control) → 0.48 (built environment) → 0.43 (combined) |
| SEM AIC                | 9,941.42 (control) → 5,945.40 (built environment) → 5,061.18 (combined) |

*Results describe spatial associations, not causal effects. The built-environment block has several variables while the socioeconomic block has only Income Rank, so the comparison reflects the variables included in this study, not the overall importance of the two domains.*

## Limitations

- **Unbalanced domains.** Socioeconomic conditions were represented only by Income Rank, while the built environment used several indicators. This limits direct comparison between the two.
- **Proxy variables.** POI density measures where facilities are, not footfall, usage or opening hours, so its coefficients may partly reflect general urban intensity. Population density was a control, so coefficients are conditional on it.
- **Spatial and temporal scope.** LSOAs may hide finer-scale variation, and results may change with a different unit (the modifiable areal unit problem). Findings apply to areas, not individuals or specific facilities. The data covers one year (2025) and one overall crime density measure, not crime types.
- **No causal inference.** The cross-sectional design means results show associations only, and unobserved factors may contribute.

**Future work:** add broader socioeconomic indicators (employment, education, housing, demographics), test other spatial units such as grids, analyse crime by category, add mobility or footfall data, and extend to multiple years.

## Repository Contents

| File | Description |
|---|---|
| `disertation.ipynb` | Initial datasets exploration |
| `analysis_regression - Copy.ipynb` | OLS, SEM/SLM and blockwise models *(being tidied)* |
| `LSOA_aggregation - Copy.ipynb` | Aggregation of datasets to LSOA level *(being tidied)* |
| `preprocessing` | Data preprocessing |
| `folders/images` | Figures used in this README |

*The notebooks are exploratory analysis code and have not been cleaned for reuse. I'm tidying the main pipeline and regression notebooks, and the data is not included because some of it is licence-restricted (Digimap).*
