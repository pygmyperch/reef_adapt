# ReefAdapt — Code & Hosting Overview

> Last updated: 2026-03-18

---

## What it is

ReefAdapt is an **R Shiny web application** for climate-smart marine restoration. It is a **provenancing tool**: given a target restoration site, it identifies which donor populations of a marine species are most likely to be genetically compatible — either under current conditions (local provenancing) or projected future climate conditions (climate-adjusted provenancing).

Written by Georgina Wood and Quinten van der Leest (2024).
Associated publication: *Wood et al., 2024, Communications Biology*, DOI: 10.1038/s42003-024-06970-4
Website: www.reefadapt.org (Wix site with embedded app iframe)

---

## What the user does

The user workflow is a linear sequence:

1. **Select a species** from cascading dropdowns: Genus → Species → Region → Genetic Marker
2. **Click Submit** — the species' geographic range appears on the map as a white polygon
3. **Click a target location** on the map (must be within the range)
4. **Select a year** — `2020` (current climate) or `2050` (projected climate)
5. **Click View Results** — the map shows:
   - **Green polygon** = populations genetically suitable for local provenancing (current climate)
   - **Red polygon** = populations suitable for climate-adjusted provenancing (2050 RCP8.5 scenario)
6. **Advanced options** (hidden panel): adjust the FST genetic distance threshold (default 0.05), show survey gaps, select genomic region type (neutral/adaptive/overall)
7. **Generate and download a PDF report** summarising the analysis, GDM model statistics, and a map screenshot

---

## The science under the hood

The app uses **Generalised Dissimilarity Modelling (GDM)** — a technique that models pairwise genetic differentiation (FST) between populations as a function of environmental distance. For each species/region/marker combination, a GDM has been pre-fitted and saved. When a user clicks on the map, the app:

1. Loads the pre-computed GDM model and its associated transformed environmental rasters
2. Extracts the environmental values at the focal (clicked) location
3. Computes the similarity (as predicted FST) between the focal point and every grid cell in the range
4. Highlights cells where predicted FST is ≤ the threshold (default 0.05) as suitable donor areas

For the 2050 scenario, the future BioOracle climate rasters (RCP 8.5) are used for both the focal site and donor location environmental values.

---

## Data stored in the app

Everything is pre-computed and bundled inside the Docker container. No live external data dependencies.

| Directory | Contents |
|---|---|
| `data/BioOracle_tiffs/` | Current climate rasters (temperature, salinity, light, currents, etc.) |
| `data/BioOracle_future_tiffs/` | Future climate rasters (2050/2100, RCP2.6 and RCP8.5) |
| `data/metadata.csv` | Per-study metadata: species, region, marker, reference, FST scaling bounds |
| `output/distributions/` | Species distribution rasters (~40 species, .rds files) |
| `output/species_ranges_bioregions/` | Per-study species range rasters (one per refid) |
| `output/gdmmodel/` | Pre-fitted GDM models in 4 connectivity variants |
| `output/transformed_gdm_rasters/` | Pre-transformed environmental rasters per species/region/marker |
| `output/gdmmodel/technical_info/gdm_results.csv` | QC-passed model list |
| `Covariates.csv` | Lookup table of BioOracle layer codes → human-readable descriptions |
| `report_template/reef_adapt_report_template.Rmd` | R Markdown template for PDF report generation |

Species covered include ~40 marine macroalgae (kelps, *Fucus*, *Sargassum*, *Ecklonia*, *Macrocystis*, *Undaria*, etc.) plus *Pocillopora damicornis* coral.

---

## Technical stack

| Component | Technology |
|---|---|
| App language | R |
| Web framework | R Shiny |
| Server | Shiny Server (open source), port 3838, path `/reefadapt` |
| Containerisation | Docker (based on `rocker/geospatial:4.3.3`) |
| Previous cloud hosting | AWS ECR (image registry) + AWS App Runner (runs the container) |
| Map tiles | Mapbox (hardcoded API token in `app.R` line 241) |
| Website embed | Wix iframe at www.reefadapt.org |

### Note on deprecated packages

The app uses `rgdal` and `rgeos`, which were retired from CRAN in 2023. Eratos pinned archived versions in the Dockerfile — this works for now but is technical debt. If the Docker image is ever rebuilt with a newer R version, these packages will require replacement with modern equivalents (`sf`, `terra`).

### Note on Eratos integration

Lines 67–75 of `app.R` show commented-out code for an `eratos.adapter` Python module and credentials. **This is fully disabled.** The app has no live dependency on Eratos infrastructure — all data is bundled in the Docker image.

---

## File structure

```
eratos/ReefAdapt/
├── Dockerfile                        # Container build definition
├── README.md                         # Eratos build/run instructions
├── shiny-server.conf                 # Shiny Server config (port 3838, serves /srv/shiny-server)
└── ReefAdapt/                        # The Shiny app (copied into container at build time)
    ├── app.R                         # Main application (UI + server logic, ~1100 lines)
    ├── Covariates.csv                # BioOracle layer descriptions for report
    ├── data/
    │   ├── metadata.csv              # Species/study metadata
    │   ├── BioOracle_tiffs/          # Current climate rasters
    │   ├── BioOracle_future_tiffs/   # Future climate rasters (2050/2100, RCP2.6 & RCP8.5)
    │   ├── environment.rds
    │   ├── land_raster.rds
    │   └── latlon.csv
    ├── output/
    │   ├── distributions/            # Species range rasters (.rds per species)
    │   ├── species_ranges_bioregions/# Range rasters per study refid
    │   ├── gdmmodel/                 # Fitted GDM models (4 connectivity variants)
    │   ├── transformed_gdm_rasters/  # Transformed env rasters (current + 2050_85 per refid)
    │   └── connectivity_matrix/
    └── report_template/
        └── reef_adapt_report_template.Rmd
```

---

## Current hosting setup (Eratos)

```
Docker image → AWS ECR (container registry) → AWS App Runner (runs container)
                                                        ↓
                                               Public HTTPS URL
                                                        ↓
                                          Wix iframe on reefadapt.org
```

App Runner serves the container continuously on port 3838. The public URL was embedded as an iframe in the Wix website.

---

## What you need to take over hosting

### 1. Docker (you have the source)

The `Dockerfile` is everything needed to rebuild the container. Install [Docker Desktop](https://docs.docker.com/desktop/) and you can build and run locally:

```sh
# Build the image (takes ~15-30 min first time due to R package compilation)
docker build --platform linux/amd64 -t reef-adapt:latest .

# Run locally
docker run -it -p 3838:3838 reef-adapt:latest
# App available at: http://localhost:3838/reefadapt
```

### 2. A cloud hosting platform for the container

Eratos used **AWS App Runner**. Options in rough order of simplicity:

| Platform | Notes | Approx. cost |
|---|---|---|
| **AWS App Runner** | Replicates what Eratos did; push image to ECR, point App Runner at it | ~$25–50/month |
| **Google Cloud Run** | Similar pay-per-use model, slightly simpler console | ~$20–40/month |
| **Render.com** | Very simple Docker hosting, good documentation | ~$25/month |
| **DigitalOcean App Platform** | Simple, well-documented | ~$25/month |
| **Plain VPS + Docker** | Cheapest option (Hetzner/DigitalOcean/Linode), more manual management | ~$10–20/month |

> **Important:** Shiny apps can be slow to start cold. Avoid platforms that spin down containers to zero when idle (e.g. Render free tier, Cloud Run without minimum instances). Use an always-on or minimum-1-instance configuration.

### 3. Replace the Mapbox API token (URGENT)

The map tile URL in `app.R` line 241 contains a Mapbox token belonging to the Eratos developer ("georgewood"). **This will stop working when that account is closed.**

Steps:
1. Create a free account at [mapbox.com](https://www.mapbox.com/)
2. Generate a public access token
3. Replace the token value in `app.R` line 241
4. Note: the custom map style (`cle6nzrlx000301rrklwf1173`) is also tied to the original account. You can either:
   - Recreate the style in your Mapbox Studio account, or
   - Switch the default to ESRI World Imagery, which is already built into the app as a layer toggle

### 4. Update the Wix embed URL

Once the app is running at a new URL:
1. Log into the Wix dashboard for reefadapt.org
2. Find the iframe/embed element
3. Update the URL to the new hosting address

> The app must be served over **HTTPS** for the Wix embed to work. All major cloud platforms provide this automatically.

---

## Action items checklist

| Priority | Task |
|---|---|
| Immediate | Test local build with `docker build` and `docker run` |
| Immediate | Set up cloud hosting account (AWS, GCP, Render, or DigitalOcean) |
| Before Eratos closes | Replace the Mapbox API token in `app.R` line 241 with your own |
| After hosting is live | Update the iframe embed URL in Wix |
| Optional / future | Replace deprecated `rgdal`/`rgeos` with `sf`/`terra` equivalents |
| Optional / future | Move large data files out of Docker image into cloud object storage (S3/GCS) to reduce image size and allow data updates without rebuilding |

---

## Key contacts / references

- **App authors:** Georgina Wood (george.valentine.wood@outlook.com), Quinten van der Leest
- **Publication:** Wood et al. 2024, *Communications Biology*, DOI: 10.1038/s42003-024-06970-4
- **Website:** www.reefadapt.org
