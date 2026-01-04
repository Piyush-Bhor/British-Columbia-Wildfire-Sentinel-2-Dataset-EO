# British Columbia Wildfire Sentinel-2 Dataset EO

Jupyter notebooks and scripts to generate a BC wildfire dataset with paired RGB and SWIR Sentinel-2 imagery for wildfire detection and classification.

Author: Pi Bhor

Dataset available at Kaggle: [bc-wildfire-sentinel2-dataset](https://www.kaggle.com/datasets/thekernelpanic/bc-wildfire-sentinel2-dataset)

![Sentinel2](assets/sentinel2.png)

> Image of Sentinel2 satellite by ESA

## Dataset Description

This dataset contains paired RGB and SWIR Sentinel-2 image previews for wildfire and non-wildfire locations in British Columbia (BC), Canada.  
It is intended for machine learning, remote sensing research, and educational use.

## Dataset Overview

- **Region:** British Columbia, Canada
- **Sensor:** Sentinel-2 (Level-2A, Surface Reflectance – Harmonized)
- **Data Source:**
  - Wildfire locations: NASA FIRMS
  - Non-wildfire locations: Randomly sampled points within BC boundaries
- **Image Type:** Preview images (256 × 256 pixels)

## FIRMS Fire Hostspots inside BC

![FIRMS Hotspots](assets/FIRMS_hotspots.png)

## Bands Included

Each sample consists of a paired image:

- **RGB image**
  - Bands: B4 (Red), B3 (Green), B2 (Blue)
- **SWIR composite**
  - Bands: B11, B12, B8

Example:

| RGB                                              | SWIR                                               |
| ------------------------------------------------ | -------------------------------------------------- |
| ![fire_3_rgb](assets/samples/fire/fire3_rgb.png) | ![fire_3_swir](assets/samples/fire/fire3_swir.png) |

Both images correspond to the same geographic region and acquisition date. But the SWIR image helps pinpoint the location of the fire better, especially through smoke and clouds.

## Labels

| Label | Meaning                             |
| ----- | ----------------------------------- |
| `1`   | Wildfire (overlaps a FIRMS hotspot) |
| `0`   | No wildfire                         |

## CSV Format

`bc_wildfire.csv` contains one row per sample:

| Column     | Description                              |
| ---------- | ---------------------------------------- |
| `id`       | Unique sample identifier                 |
| `acq_date` | Sentinel-2 acquisition date (YYYY-MM-DD) |
| `label`    | 1 = wildfire, 0 = no wildfire            |
| `rgb_img`  | Relative path to RGB image               |
| `swir_img` | Relative path to SWIR image              |

Example:

| id           | acq_date   | label | rgb_img                                   | swir_img Path                              |
| ------------ | ---------- | ----- | ----------------------------------------- | ------------------------------------------ |
| 2025-07-09_5 | 2025-07-09 | 0     | data/no_fire/2025-07-09_5_no_fire_rgb.png | data/no_fire/2025-07-09_5_no_fire_swir.png |

## Sample Images

A small set of representative samples is provided below.  
These show both classes (fire and no-fire) and both modalities (RGB and SWIR).

### Fire samples

| RGB                                              | SWIR                                               |
| ------------------------------------------------ | -------------------------------------------------- |
| ![fire_1_rgb](assets/samples/fire/fire1_rgb.png) | ![fire_1_swir](assets/samples/fire/fire1_swir.png) |
| ![fire_2_rgb](assets/samples/fire/fire2_rgb.png) | ![fire_2_swir](assets/samples/fire/fire2_swir.png) |

### No-fire samples

| RGB                                                       | SWIR                                                        |
| --------------------------------------------------------- | ----------------------------------------------------------- |
| ![no_fire_1_rgb](assets/samples/no_fire/no_fire1_rgb.png) | ![no_fire_1_swir](assets/samples/no_fire/no_fire1_swir.png) |
| ![no_fire_2_rgb](assets/samples/no_fire/no_fire2_rgb.png) | ![no_fire_2_swir](assets/samples/no_fire/no_fire2_swir.png) |

## Methodology

- Wildfire samples were selected by spatially overlapping Sentinel-2 imagery with FIRMS hotspot detections.
- Non-wildfire samples were randomly sampled within BC boundaries while ensuring no overlap with fire locations.
- Seasonal filtering was applied to avoid winter imagery and reduce seasonal bias.
- Samples missing either RGB or SWIR images were removed to ensure strict pairing consistency.

## Intended Use

- Wildfire detection and classification
- Multispectral image analysis
- Machine learning and computer vision experiments
- Portfolio and educational projects

## Limitations

- Preview imagery only (not full-resolution Sentinel-2 tiles)
- No thermal bands included
- Dataset is region-specific (British Columbia)

## License

This dataset is released under the **GNU General Public License (GPL)**.

You are free to use, study, modify, and redistribute this dataset under the terms of the GPL.  
Any redistributed or modified versions of this dataset must also be released under the same license.

## Acknowledgements

- ESA / Copernicus Sentinel-2 Program
- NASA FIRMS (Fire Information for Resource Management System)
- [Aleksei Rozanov](https://medium.com/data-science/how-to-create-your-own-cv-dataset-using-satellite-imagery-wildfires-from-space-8295c0cca028)
