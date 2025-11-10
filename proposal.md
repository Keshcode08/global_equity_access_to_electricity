# Final Project Proposal

Title: Analysis of Global Electricity Access and Reliability
Team Members: Keshwanth Puligulla & Viti Eachambadi

# Project Description
This project will analyze global patterns of electricity access and reliability using the High Resolution Electricity Access (HREA) dataset from the Microsoft Planetary Computer. The dataset includes settlement-level measures of electricity access, reliability, usage, and nighttime lights intensity for 89 nations, derived from VIIRS satellite imagery. Using this dataset, we aim to examine geographic disparities in electricity infrastructure and explore relationships between electricity access, economic conditions, and environmental justice.


# Data Description

We will use the HREA dataset hosted on Microsoft Planetary Computer. The data is openly accessible and can be queried into Python via the Planetary Computer API. Moreover, we will be specifying a modifier so that we can access the data stored in the Planetary Computer's private Blob Storage Containers. The dataset contains data for countries across Africa, South Asia, Southeast Asia, and the Pacific, and provides country-level granlarity for the following metrics:

1. Access: Predicted likelihood that a settlement is electrified, based on night-by-night comparisons of each settlement against matched uninhabited areas over a calendar year.

2. Reliability: Proportion of nights a settlement is statistically brighter than matched uninhabited areas. Areas with more frequent power outages or service interruptions have lower rates.

3. Usage: Higher levels of brightness indicate more robust usage of outdoor lighting, which is highly correlated with overall energy consumption.

4. Nighttime Lights: Annual composites of VIIRS (Visible Infrared Imaging Radiometer Suite) nighttime light output.

Data Source: https://planetarycomputer.microsoft.com/dataset/hrea

We will access the data using the pystac_client, planetary_computer, and rasterio Python libraries, consistent with class assignments.


# Analysis Questions/ Tasks

1. How do spatial disparities in electricity access and reliability differ across world regions (e.g., Sub-Saharan Africa vs. South Asia)?
We will quantify regional inequality using summary statistics and visualize differences through maps and data visualizations.

2. To what extent does nighttime lights intensity correlate with electricity reliability, and can nighttime lights serve as a proxy for economic activity in areas with low grid reliability?
We will compute correlations and run basic regression-style analyses to explore the relationship between nighttime lights intensity and grid reliability.

3. Are there patterns of environmental injustice in electricity access and reliability, particularly in historically marginalized or low-income regions?
Using spatial clustering, such as K-means, on the HREA dataset, we will identify clusters of low access and reliability and assess which populations are most affected using built-in population coverage layers. This approach allows us to explore infrastructure-related inequities.
