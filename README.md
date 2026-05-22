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

## Source Landscape Map

```mermaid
flowchart TD
    T["Target dataset:<br/>DES systems for phenolic compound extraction<br/>One row = one reported extraction result from one experiment"]

    subgraph D["1. Source discovery layer"]
        SP["Search platforms<br/>Examples: Google Scholar, Scopus, Web of Science, Semantic Scholar, Crossref<br/>Source type: discovery tool<br/>Priority: discovery<br/>Use: find candidate literature"]
        RV["Review papers<br/>Examples: reviews on DES extraction, natural DES, green extraction methods<br/>Source type: review article<br/>Priority: medium<br/>Use: find primary experimental studies"]
    end

    subgraph P["2. Primary data sources"]
        PA["Primary research articles<br/>Source type: research paper<br/>Priority: high<br/>Use: experimental context, methods, conditions, interpretation"]
        SF["Supplementary files<br/>Examples: XLSX, CSV, PDF tables<br/>Source type: supplementary data<br/>Priority: very high<br/>Use: numerical extraction results and detailed tables"]
    end

    subgraph S["3. Supporting sources"]
        CDB["Chemical databases<br/>Examples: PubChem, ChemSpider<br/>Source type: database / API<br/>Priority: supporting<br/>Use: normalize DES components and target compounds"]
        META["Metadata sources<br/>Examples: Crossref, publisher pages<br/>Source type: metadata source<br/>Priority: supporting<br/>Use: DOI, publication year, journal, article metadata"]
        SEC["GitHub / Kaggle / ready-made datasets<br/>Source type: secondary dataset<br/>Priority: low<br/>Use: only if provenance is clear"]
    end

    SP --> RV
    SP --> PA
    RV --> PA
    PA --> SF

    PA --> SCR["4. Screening by inclusion and exclusion criteria"]
    SF --> SCR
    SEC --> SCR

    SCR --> INC["Included records<br/>DES composition reported<br/>component molar ratio reported<br/>plant material or byproduct reported<br/>extraction method reported<br/>temperature reported<br/>extraction time reported<br/>solid-liquid ratio reported<br/>quantitative phenolic result reported<br/>measurement unit reported"]

    SCR --> EXC["Excluded records<br/>non-DES solvent only<br/>non-phenolic target only<br/>review without original experimental data<br/>purely computational study<br/>missing DES ratio<br/>missing extraction conditions<br/>missing quantitative result<br/>missing or unclear units<br/>antioxidant activity only"]

    INC --> EXT["5. Data extraction"]

    EXT --> DES["DES composition fields<br/>component_1_name<br/>component_2_name<br/>component_3_name<br/>component_1_molar_ratio<br/>component_2_molar_ratio<br/>component_3_molar_ratio<br/>water_content_percent"]

    EXT --> MAT["Plant matrix fields<br/>source_material<br/>plant_part<br/>food-processing byproduct type"]

    EXT --> COND["Extraction condition fields<br/>extraction_method<br/>temperature_C<br/>extraction_time_min<br/>solid_liquid_ratio<br/>pH"]

    EXT --> RES["Extraction result fields<br/>target_type<br/>target_compound<br/>extraction_result_value<br/>extraction_result_unit<br/>analytical_method"]

    CDB --> NORM["6. Normalization and enrichment"]
    META --> NORM
    DES --> NORM
    RES --> NORM

    NORM --> N1["Chemical normalization<br/>standardized component names<br/>SMILES<br/>InChIKey<br/>molecular formula<br/>molar mass"]

    NORM --> N2["Source normalization<br/>source_id<br/>DOI<br/>publication_year<br/>source type<br/>provenance level"]

    NORM --> N3["Result normalization<br/>controlled target_type<br/>controlled analytical_method<br/>unit checking<br/>dry weight / fresh weight basis checking"]

    MAT --> VAL["7. Validation and harmonization"]
    COND --> VAL
    N1 --> VAL
    N2 --> VAL
    N3 --> VAL

    VAL --> OVER["Expected overlaps<br/>same articles found in several search platforms<br/>reviews cite the same primary studies<br/>supplementary files duplicate or expand article tables<br/>PubChem and ChemSpider overlap in chemical identifiers<br/>secondary datasets may reuse literature values"]

    VAL --> GAP["Coverage gaps and risks<br/>missing DES molar ratios<br/>unclear water-content basis<br/>incompatible result units<br/>dry weight vs fresh weight unclear<br/>only figures without tables<br/>vague target definition<br/>inconsistent plant material names<br/>antioxidant activity reported without phenolic content"]

    OVER --> FINAL["Final structured dataset"]
    GAP --> FINAL

    FINAL --> FIELDS["Final record structure<br/>record_id<br/>source_id<br/>doi<br/>publication_year<br/>des_id<br/>DES composition<br/>plant material<br/>extraction conditions<br/>phenolic target<br/>quantitative extraction result<br/>analytical method<br/>notes"]
```

## Source Summary Table

| Source group | Source type | Access method | Record unit | Available fields | Provenance level | Priority | Main risk |
|---|---|---|---|---|---|---|---|
| Primary research articles | Research paper | Manual search / publisher website | Extraction experiment | DES composition, matrix, conditions, result, method | Primary | High | Values may be in text or figures |
| Supplementary files | XLSX / CSV / PDF tables | Download from article page | Extraction experiment / table row | Numerical results, conditions, ratios | Primary / article-linked | Very high | Messy format, missing metadata |
| Review papers | Review article | Search platforms / publisher website | Cited source | Candidate articles, topic overview | Secondary | Medium | No original extractable data |
| Search platforms | Discovery tool | Web search | Article metadata | Title, DOI, abstract, links | Discovery only | Discovery | Duplicate records, incomplete indexing |
| Chemical databases | Database / API | API / manual lookup | Chemical compound | SMILES, InChIKey, formula, molar mass | Supporting | Supporting | Does not contain extraction results |
| GitHub / Kaggle | Secondary dataset | Repository / dataset download | Dataset row | Possibly processed extraction data | Secondary / unclear | Low | Weak provenance, possible copied data |
