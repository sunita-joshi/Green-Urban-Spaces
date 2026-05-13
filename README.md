# Analysis of Green Urban Spaces using Open Data

## Introduction

This repository contains a semester project focused on the analysis of green urban spaces in the Stuttgart region, Germany, and the Accra region, Ghana. The project uses open geospatial data to examine the distribution and accessibility of green spaces in two different urban contexts.

The aim of the project was to apply GIS-based spatial analysis methods to better understand how green spaces are distributed and how accessible they are to nearby buildings and population areas.

## Project Overview

The analysis was carried out using open-source geospatial datasets, mainly from OpenStreetMap/Geofabrik, together with population data. Green-space features such as parks, forests, meadows, recreational areas, farmlands, orchards, vineyards, and other open green areas were extracted and analysed.

An Analytic Hierarchy Process (AHP)-based approach was used to support the green-space rating analysis. The workflow included distance-based analysis, raster reclassification, weighted overlay, and accessibility assessment.

## Study Areas

The project focuses on two study areas:

- Stuttgart region, Germany
- Accra region, Ghana

## Data Used

The project used open geospatial datasets, including:

- OpenStreetMap/Geofabrik land-use data
- OpenStreetMap/Geofabrik building data
- Population data
- Green-space related land-use classes

## Methodology

The general workflow included:

1. Extracting green-space features from open land-use data.
2. Creating distance-based accessibility rasters.
3. Reclassifying distance values into green-space accessibility ratings.
4. Applying AHP-based weighting for green-space suitability/rating analysis.
5. Analysing building accessibility to green spaces.
6. Analysing population distribution within green-space accessibility zones.
7. Creating final maps and workflow/model diagrams.

## Repository Structure

```text
Urban-Green-Space-Accessibility/
│
├── README.md
├── maps/
│   └── selected project maps
├── model_builder/
│   └── ArcGIS ModelBuilder workflow
└── report/
    └── project report or documentation
```
## Outputs

This repository includes selected maps and the ModelBuilder workflow used for the analysis. 
The outputs show green-space distribution, accessibility/rating zones, and spatial analysis results for the Stuttgart and Accra regions.

## Tools Used
ArcGIS Pro
ArcGIS ModelBuilder
Raster Calculator
Euclidean Distance
Weighted Overlay
AHP-based weighting
OpenStreetMap/Geofabrik data

## Notes

This project was completed as part of a semester GIS practice project. 
The focus was on applying GIS spatial analysis methods using open data rather than developing a software application.

## Keywords

GIS, Urban Green Spaces, Open Data, Stuttgart, Accra, AHP, Weighted Overlay, Spatial Accessibility, ArcGIS Pro, ModelBuilder, OpenStreetMap
