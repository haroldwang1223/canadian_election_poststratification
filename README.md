# Canadian Election Support Post-Stratification

## Overview
This project estimates Canadian federal party support using 2021 Canadian Election Study survey data and 2021 Canadian Census demographic benchmarks. The goal is to compare raw survey proportions with post-stratified estimates adjusted for demographic differences.

## Methods
- Survey and census data cleaning
- Demographic harmonization
- One-vs-rest logistic regression
- Prediction to census demographic cells
- Post-stratification
- Bootstrap uncertainty intervals

## Tools
R, RMarkdown, tidyverse, dplyr, tibble, ggplot2

## Repository Structure
- `analysis/`: RMarkdown analysis file
- `data/`: instructions for obtaining the raw data
- `README.md`: project overview

## Notes
This is a cleaned portfolio version of a university group project. The raw datasets are not included because of file size and redistribution considerations.
