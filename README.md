# Thirty years of surface heat in Dhaka, 1995 to 2025

**A spatio-temporal assessment of urban ecological quality influenced by land surface temperature dynamics and thermal field variance in Dhaka**

I. I. Mahfuj, N. F. Tamim, M. R. I. Rafi and **S. Ahmed** · 8th International Conference on Sustainable Development (ICSD 2026), Dhaka, 11–12 April 2026

[Read the paper](https://www.researchgate.net/publication/403723956) · [See it on the 3D map](https://sabbir-ahmed-ruet.github.io/#dhaka)

![Land surface temperature in Dhaka in 1995, 2010 and 2025](figures/dhaka-surface-temperature.png)

*Land surface temperature in 1995, 2010 and 2025. Each year has its own colour scale. Figure 3 in the paper.*

## The question

How has Dhaka's surface heat changed over 30 years, and what does that mean for the city's ecological quality?

## What the study found

- In 1995, 3% of the city had a surface temperature of 31–35 °C. By 2025 it was 71%.
- Land below 25 °C fell from 25.4% to 0.2% of the city.
- Scattered warm patches merged into one large heat core.
- The share of the city rated "excellent" on the ecological evaluation index fell from 52.5% to 30.0%. The share rated "worst" rose from 37.3% to 56.9%.

### Share of the city by surface temperature

| Surface temperature | 1995 | 2010 | 2025 |
|---|---:|---:|---:|
| Below 25 °C | 25.43% | 22.25% | 0.17% |
| 26–30 °C | 71.33% | 71.61% | 23.71% |
| 31–35 °C | 2.99% | 5.84% | 70.77% |
| Above 35 °C | 0.01% | 0.06% | 5.05% |

Areas in hectares are in [`data/surface-temperature-classes.csv`](data/surface-temperature-classes.csv).

## Study area and data

- **Area:** Dhaka city, about 306 km²
- **Imagery:** Landsat 5 TM, Landsat 7 ETM+ and Landsat 8 OLI/TIRS, 30 m, summer months, from the US Geological Survey
- **Years:** 1995, 2010 and 2025
- **Platform:** Google Earth Engine

## Method

1. Filter Landsat scenes to the summer months, mask clouds, apply scaling factors and clip to the city.
2. Convert the thermal band to brightness temperature, then correct for surface emissivity to get land surface temperature (LST).
3. Calculate urban heat island (UHI) intensity for each pixel from the city's mean LST and its standard deviation.
4. Calculate the urban thermal field variance index (UTFVI), which shows how far each pixel departs from the city's mean temperature.
5. Turn UTFVI into thermal comfort and ecological classes, then compare the three years.

| UTFVI | Thermal discomfort | Ecological evaluation |
|---|---|---|
| Below 0 | None | Excellent |
| 0–0.005 | Weak | Good |
| 0.005–0.010 | Middle | Normal |
| 0.010–0.015 | Strong | Bad |
| 0.015–0.020 | Stronger | Worse |
| Above 0.020 | Strongest | Worst |

![Urban thermal field variance index in 1995, 2010 and 2025](figures/dhaka-thermal-field-variance.png)

*Urban thermal field variance index in 1995, 2010 and 2025. Figure 5 in the paper.*

## Limits

- The ecological classes come from surface temperature alone, so they describe thermal stress, not biodiversity or pollution.
- Each year uses daytime satellite passes. Night-time heat is not covered.

## How to cite

> Mahfuj, I. I., Tamim, N. F., Rafi, M. R. I., & Ahmed, S. (2026). A spatio-temporal assessment of urban ecological quality influenced by land surface temperature dynamics and thermal field variance in Dhaka. *8th International Conference on Sustainable Development (ICSD 2026)*, Dhaka, Bangladesh. https://www.researchgate.net/publication/403723956

GitHub can also export this as APA or BibTeX: use **Cite this repository** in the sidebar.

## Files and reuse

This page summarises a conference paper. The original GIS files and processing scripts are held by a co-author and are not stored here. For access, contact the corresponding author, Imtiaj Iqbal Mahfuj, through the paper's ResearchGate page.

Text, tables and figures are © the authors. Please cite the paper if you use them. Basemaps shown in the figures belong to their providers.
