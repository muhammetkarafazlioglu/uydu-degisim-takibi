# Satellite Change Detection

Mapping green area change around Başakşehir, Istanbul, between the
summers of 2019 and 2026 using Sentinel-2 imagery.

## Method
- Median composite of June-August images
- NDVI = (B8 - B4) / (B8 + B4)
- Loss: NDVI > 0.4 in 2019 and < 0.2 in 2026
- Gain: NDVI < 0.2 in 2019 and > 0.4 in 2026

## Results (estimated)
| Loss | Gain | Net change |
|---|---|---|
| 413.8 ha | 98.9 ha | -314.9 ha |

<img width="831" height="557" alt="Change map" src="https://github.com/user-attachments/assets/3c4459c5-f8ff-4fc5-956d-4afdf994c7f6" />


Red: loss. Blue: gain.

## Limitations
- Results depend on the chosen thresholds and have not been validated.
- Harvested fields or dry grass may appear as loss.
- Clouds are filtered only at image level.

## Tools
Python, Google Earth Engine, geemap, Google Colab
