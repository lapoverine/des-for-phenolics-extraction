# DES for Phenolics Extraction

This repository contains a reproducible pipeline for collecting, cleaning, and structuring literature data on deep eutectic solvent systems used for the extraction of phenolic compounds from plant materials and food-processing byproducts.

The resulting dataset is intended to support comparison of solvent compositions and extraction conditions, with a focus on identifying DES systems that provide high extraction efficiency under mild conditions.

## Dataset record definition

One dataset entry is one reported extraction result from one experiment, where a specific DES composition is used to extract phenolic compounds from a specific plant material or byproduct under defined extraction conditions.

### Inclusion criteria:
The dataset will include experimental studies that report the use of DES solvents for the extraction of phenolic compounds from plant materials or food-processing byproducts. A record can be included only if the DES composition, component ratio, extraction conditions, and quantitative extraction result are reported. The target compounds must be phenolic compounds, total phenolic content, total flavonoid content, or individual phenolic molecules.

### Exclusion criteria:
The dataset will exclude studies that use only conventional non-DES solvents, studies focused only on non-phenolic compounds, review papers without original experimental data, purely computational studies, and records without quantitative extraction results. Records will also be excluded if the DES composition, component ratio, extraction conditions, or measurement units are missing or unclear. Antioxidant activity alone will not be considered sufficient unless phenolic content or phenolic yield is also reported.

## Initial Dataset Schema

| Field | Status | Description | Expected format |
|---|---|---|---|
| `record_id` | Required | Unique identifier of one dataset row | string, e.g. `REC_000001` |
| `source_id` | Required | Unique identifier of the literature source | string, e.g. `SRC_0001` |
| `doi` | Optional | DOI of the original research article, if available | string / null |
| `publication_year` | Required | Year of publication | integer, e.g. `2022` |
| `des_id` | Optional | Identifier used to group records with the same DES composition | string / null, e.g. `DES_0001` |
| `component_1_name` | Required | Name of the first DES component | string |
| `component_2_name` | Required | Name of the second DES component | string |
| `component_3_name` | Optional | Name of the third DES component, if present | string / null |
| `component_1_molar_ratio` | Required | Molar ratio of the first DES component | float |
| `component_2_molar_ratio` | Required | Molar ratio of the second DES component | float |
| `component_3_molar_ratio` | Optional | Molar ratio of the third DES component, if present | float / null |
| `water_content_percent` | Optional | Water content in the DES or extraction solvent | float / null |
| `source_material` | Required | Plant material or food-processing byproduct used for extraction | string |
| `plant_part` | Optional | Part of the plant or byproduct type | string / null |
| `extraction_method` | Required | Extraction technique used in the experiment | controlled string, e.g. `maceration`, `heating-stirring`, `ultrasound-assisted extraction`, `microwave-assisted extraction` |
| `temperature_C` | Required | Extraction temperature | float, in °C |
| `extraction_time_min` | Required | Extraction time | float, in minutes |
| `solid_liquid_ratio` | Required | Ratio between solid sample and solvent | string, e.g. `1:20 g/mL` |
| `pH` | Optional | pH of the extraction medium, if reported | float / null |
| `target_type` | Required | Type of extracted phenolic target | controlled string: `total_phenolic_content`, `total_flavonoid_content`, `individual_phenolic_compound` |
| `target_compound` | Required | Name of the target compound or phenolic index | string, e.g. `total phenolics`, `gallic acid`, `rutin` |
| `extraction_result_value` | Required | Quantitative extraction result | float |
| `extraction_result_unit` | Required | Unit of the extraction result | string, e.g. `mg GAE/g DW`, `mg/g`, `µg/g` |
| `analytical_method` | Required | Method used to measure phenolic content | controlled string, e.g. `Folin-Ciocalteu`, `HPLC`, `LC-MS`, `UV-Vis` |
| `notes` | Optional | Additional comments, ambiguity, or extraction details | string / null |
