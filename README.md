# Final Project

<!-- EDIT with your badge link -->
[![Reproducibility Check](https://github.com/espm-157/final-group-keshwanth-viti-final/actions/workflows/main.yml/badge.svg)](https://github.com/espm-157/python-final-template/actions/workflows/main.yml)

## Team Members

🦸 Keshwanth Puligulla
🦹 Viti Eachambadi


## Project Background

Global electricity access is a major indicator of economic development, public health, and overall quality of life. Yet many regions still experience unreliable or limited access, especially rural and historically marginalized communities. These disparities influence everything from education and healthcare to economic opportunities. Understanding where access gaps exist and what factors correlate with them can help policymakers and researchers design more targeted infrastructure interventions.

Satellite-based datasets like the High Resolution Electricity Access (HREA) dataset make it possible to study electricity access at a fine spatial scale across many countries. By using nighttime lights as a proxy for electrification and pairing it with metrics of access, reliability, and usage, we can explore both geographic patterns and broader socioeconomic trends. This context drove our project’s specific focus on regional inequality, economic correlations, and environmental justice.

## Methods

We accessed HREA raster tiles for multiple countries using rasterio, downsampled them for efficiency, and converted nodata values to NaN. For Kenya and Bangladesh, we transformed raster pixels into latitude and longitude coordinates and loaded them into Ibis tables, which allowed us to filter clean values and generate spatial visualizations of nighttime lights. To compare regions, we repeated this process for selected countries in Sub-Saharan Africa and South Asia, combined their lightscores, and computed summary statistics and Gini coefficients to quantify inequality.

To examine the relationship between access and reliability, we loaded Kenya’s lightscore and reliability rasters, aligned them at the pixel level, removed missing values, and created a dataset for correlation and simple OLS regression analysis. Finally, to identify potential environmental injustice, we applied K-means clustering to jointly analyze lightscore and reliability, then mapped each cluster back to its spatial location to visualize where low-access and low-reliability communities are concentrated.

## Results

Spatial maps of Kenya and Bangladesh show clear differences in how electricity access is distributed. Kenya displays sharp divides between brightly lit urban centers and extensive rural areas with very low lightscores, while Bangladesh shows more continuous illumination and fewer extreme low-access zones. Regional summaries further support that South Asia has higher median lightscores, tighter distributions, and lower inequality, whereas Sub-Saharan Africa shows widespread low access and greater internal variation.

The relationship between nighttime lights and reliability in Kenya is strong and positive. The computed correlation was 0.903, indicating that settlements with brighter nighttime illumination almost always experience more stable grid performance. The OLS regression confirms this trend, suggesting that nighttime lights serve as a reliable proxy for electricity reliability and, by extension, basic economic activity.

Clustering analysis reveals four distinct groups of settlements based on access and reliability. The “Low Access, Low Reliability” cluster appears in dispersed pockets outside major cities, highlighting areas likely to face structural disadvantages. In contrast, the “High Access, High Reliability” cluster aligns with urban regions that benefit from stronger infrastructure investment. Mapping these clusters makes the spatial separation clear and demonstrates that weaker electrification disproportionately affects certain geographic and socioeconomic communities.

## Discussion & Connection to Environmental Justice

The results highlight substantial geographic and socioeconomic disparities in electricity access at both national and regional scales. Kenya’s patchwork of high and low lightscore areas shows how infrastructure investment remains unevenly distributed, particularly between urban cores and rural or historically marginalized communities. In contrast, Bangladesh’s more uniform illumination pattern reflects stronger nationwide electrification efforts, which is consistent with South Asia’s overall higher median lightscores and lower inequality. These visual and statistical differences emphasize that regional development trajectories play a central role in shaping energy access outcomes.

The strong correlation between nighttime lights and grid reliability in Kenya also has important implications for global energy research. In settings where direct reliability data is scarce or inconsistent, nighttime lights can serve as a viable proxy for assessing service quality and economic activity. The clustering analysis further shows that access and reliability disparities are not random; instead, they form identifiable spatial patterns that align with underlying social and economic divides. This supports the idea that energy injustice is geographically structured, and spatial data can help reveal the extent of inequities that traditional national statistics might obscure.

## Conclusion

Overall, our analysis shows regional and within-country disparities in electricity access and reliability, with Sub-Saharan African countries experiencing lower and more unequal access than those in South Asia. The strong correlation between lightscore and reliability suggests that nighttime satellite imagery can serve as a useful proxy where direct data is limited, and clustering results reveal that disadvantaged communities tend to be geographically concentrated, highlighting patterns of environmental injustice.

However, this study is limited by downsampled rasters, the reliance on outdoor illumination as a proxy for energy use, and the use of only one year of data. Future steps could incorporate multi-year HREA data to examine trends, integrate socioeconomic and demographic layers to better link energy access with vulnerability, and apply more advanced spatial analysis or machine learning methods.

## Citations

Relevant datasets and background sources include the High Resolution Electricity Access (HREA) dataset from Microsoft Planetary Computer (https://planetarycomputer.microsoft.com/dataset/hrea), VIIRS Nighttime Lights documentation from NASA (https://viirs.gsfc.nasa.gov/), and the World Bank’s Global Electrification Database for broader electrification context (https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS).

## Statement on AI Use

We used AI, such as Gemini, ChatGPT, and built-in Jupyter models, in this project to help refine code, resolve syntax issues, and improve the overall simplicity of our code. AI helped simplify repetitive code, suggest more efficient ways to load and process raster data, and organize functions so the analysis was easier to read and reproduce. It also helped troubleshoot plotting syntax for visualizations such as spatial tile maps, density plots, and cluster scatterplots. All analytical choices, including data selection, parameter settings, interpretation of results, and the overall structure of this project, were made by us. AI did not generate or alter any data, run analyses, or draw conclusions. Its role was limited to helping clean up code, resolve errors, and ensure that our visualizations were constructed correctly.
