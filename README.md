# GDP and the Fossil Record: Is Our View of the Past Biased?

An exploratory data analysis, written as a Quarto document in R, that asks whether national wealth (GDP per capita) is correlated with the number of Mesozoic archosaur fossils discovered in a country, and whether that skew distorts our picture of ancient biodiversity.

## Research Question

> Is there a correlation between GDP and how many fossils we find? How does it affect our view of the past?

Paleontology is a small, resource-intensive field. If only wealthier nations can afford digs and research programs, their prehistoric ecosystems may be over-represented in the fossil record.

## Key Findings

- **Fossils vs. biodiversity:** Biodiversity (unique genera identified) only starts to climb meaningfully after a few hundred fossils are found in a country.
- **GDP vs. fossil count:** There is a positive relationship, especially among the top fossil-producing nations (partly driven by the US's very high fossil count).
- **GDP vs. biodiversity:** The overall relationship is strongly positive, but it is roughly flat among the top fossil producers. Most of those countries are in the top half of GDP, with Morocco and Mongolia as exceptions.
- **Conclusion:** GDP appears to matter up to a threshold (a country needs some free capital to fund paleontology). Beyond that, geology likely plays the bigger role. The US is an example: most of its Mesozoic fossils come from the Rocky Mountain region, which sat beside the Western Interior Seaway.

## Data Sources

| Source | Description | Access |
|---|---|---|
| [Paleobiology Database (PBDB)](https://paleobiodb.org/) | Occurrences of Archosauria during the Mesozoic, retrieved with `paleobioDB` | Downloaded live at render time |
| [World Bank](https://data.worldbank.org/) | GDP per capita (current US$), indicator `NY.GDP.PCAP.CD`, year 2024 | Downloaded live via `wbstats` |

## Methodology

1. Pull all Mesozoic Archosauria occurrences from PBDB.
2. Drop records missing a country code or genus (needed for GDP joins and diversity counts).
3. Per country, compute:
   - `bio_div`: number of distinct genera (the definition of biodiversity used here)
   - `fossil_cnt`: identified fossil records
   - `tot_fossil_cnt`: all fossil records, including unidentified ones
4. Join with 2024 World Bank GDP per capita on ISO2 country code.
5. Plot fossils vs. biodiversity, GDP vs. fossils, and GDP vs. biodiversity (log-scaled axes, with highlighted countries).

### Limitations

- Modern national borders are an arbitrary way to divide ancient ecosystems. A finer study would split by time period and paleo-geography.
- Today's GDP is used as a proxy for historical research funding.
- Genus is used as the unit of "species".
- Results depend on the PBDB contents at the time of download.

## Repository Contents

```
.
├── Semester Project.qmd        # Source document (analysis + narrative)
├── Semester Project_files/     # Supporting files (e.g. weisw.png map image)
└── README.md
```

## Requirements

- [R](https://www.r-project.org/) and [Quarto](https://quarto.org/)
- An internet connection (data is fetched from PBDB and the World Bank when rendering)
- R packages:

```r
install.packages(c(
  "tidyverse", "rio", "purrr", "paleobioDB", "divDyn",
  "leaflet", "wbstats", "ggrepel", "knitr", "directlabels"
))
```

## How to Run

```bash
quarto render "Semester Project.qmd"
```

This produces a self-contained HTML file (`embed-resources: true`) with code folding enabled. Alternatively, open the `.qmd` in RStudio and click **Render**.

> Note: The PBDB query uses `limit = "all"` and may take a while to download.

## Author

*Add your name, course, and date here.*

## Acknowledgments

Data from the Paleobiology Database and the World Bank. Background figures: US Bureau of Labor Statistics (geoscientist employment) and Wikipedia (Western Interior Seaway).
