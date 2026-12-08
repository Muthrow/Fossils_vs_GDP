---
title: "Semester Project"
execute:
  keep-md: true
  warning: false
format:
  html:
    self-contained: true
    code-fold: true
    embed-resources: true
editor_options: 
  chunk_output_type: console
---


::: {.cell}

```{.r .cell-code}
library(tidyverse)
library(rio)
library(purrr)
library(paleobioDB)
library(divDyn)
library(leaflet)
library(wbstats)
library(ggrepel)
library(knitr)
library(directlabels)
```
:::



> Paleontological data from [paleobiodb](https://paleobiodb.org/classic/displayDownloadGenerator)

## GDP vs BIODIVERSITY

### Is there a correlation between GDP and how many fossils we find? How does it affect our view of the past?



::: {.cell}

```{.r .cell-code}
arch_raw <- pbdb_occurrences(
  vocab = "pbdb",
  limit = "all",
  base_name = "Archosauria",
  interval = "Mesozoic",
  show = c("coords", "classext", "ident", "class", "genus", "loc", "paleoloc", "timebins", "crmod", "ref", "timecompare")
)
```
:::

::: {.cell}

```{.r .cell-code}
# use GDP for last year
gdp_data <- wb_data(indicator = "NY.GDP.PCAP.CD", start_date = 2024, end_date = 2024)
```
:::

::: {.cell}

```{.r .cell-code}
arch <- arch_raw %>%
  filter(
    # if there's no country, it won't help with the gdp data
    !is.na(cc),
    # if there's no actual species assignment, it'll mess up the biodiversity calculations
    !is.na(genus)
  ) %>%
  mutate(
    avg_ma = (max_ma + min_ma) / 2
  )
```
:::

::: {.cell}

```{.r .cell-code}
diversity <- arch %>%
  group_by(cc) %>%
  summarise(
    bio_div = n_distinct(genus),
    fossil_cnt = n()
  )

# get total number of fossils, because that's a good number to have
tot_fos <- arch_raw %>%
  group_by(cc) %>%
  summarise(
    tot_fossil_cnt = n()
  ) %>%
  select(
    tot_fossil_cnt,
    cc
  )

# add on total fossils
diversity <- diversity %>%
  left_join(tot_fos)
```
:::

::: {.cell}

```{.r .cell-code}
# combine gdp and fossil data
gdp_div <- gdp_data %>%
  mutate(
    cc = iso2c,
    gdp = NY.GDP.PCAP.CD
    ) %>%
  select(
    cc,
    country,
    gdp
  ) %>%
  left_join(diversity) %>%
  filter(
    !is.na(bio_div),
    !is.na(gdp)
  )
```
:::

::: {.cell}

```{.r .cell-code}
# pull out higlighted countries
highlight <- c(
  "US",
  "CN",
  "AR",
  "GB",
  "DE",
  "CA",
  "MN",
  "ES",
  "BR",
  "FR",
  "MA"
)

gdp_div_focus <- gdp_div %>% filter(cc %in% highlight)
```
:::



Paleontology has always been a smaller scientific discipline, despite the ambivalence of extinct creatures in pop culture. The US Bureau of Labor Statistics [estimates](https://www.bls.gov/ooh/life-physical-and-social-science/geoscientists.htm) only 25,000 geoscientist jobs, with only 3% projected growth over the next 10 years. Other countries have far smaller paleontology programs than the US, though this is slowly changing. 

This small pool means that resources for research and fossil digs are tight and hard to come by. As such, it may be reasonable to assume that nations with higher GDP are exclusively able and willimg to fund these paleontology programs. This, however, creates a bias. If only the wealthier countries are digging up fossils, then those nation's prehistoric ecosystems will be grossly overrepresented, and paint an incorrect picture of our ancient biospaces.

As the number of fossils found increases, so does the biodiversity for that ancient nation. Biodiversity, in this context, is defined as **the number of unique species living in an area.** A more detailed study would separate these ecosystems by time period and less arbitrary boindaries than modern national borders, but these abstractions are sufficient for the scope of this study. We will limit context to all fossils identified as [archosaurs](https://en.wikipedia.org/wiki/Archosaur) from the [Mesozoic Era](https://en.wikipedia.org/wiki/Mesozoic). The top 10 fossil-producing nations have been highlighted to ease readability.

As the number of Fossils discovered in an area increases, so does biodiversity, but only after a certain point.



::: {.cell}

```{.r .cell-code}
ggplot(gdp_div, aes(x = tot_fossil_cnt, y = bio_div)) +
  # geom_smooth(method = "lm", linetype = "dashed", color = "black", alpha = 0.07) +
  geom_smooth(color = "red3", alpha = 0.07) +
  geom_point() +
  geom_point(
    data = gdp_div_focus,
    aes(color = country),
    size = 4,
    show.legend = FALSE
  ) +
  scale_x_log10() +
  geom_dl(data = gdp_div_focus, aes(label = country, color = country), method = "smart.grid") +
  theme_bw() +
  labs(
    title = "Fossils Found vs. Biodiversity per Country",
    y = "# of Unique Species Identified",
    x = "Total Fossils Discovered (Logarithmic)",
    caption = "Source: Paleobiology Database (2025) & World Bank Data (2024)"
  )
```

::: {.cell-output-display}
![](Semester-Project_files/figure-html/unnamed-chunk-7-1.png){width=672}
:::
:::



It takes a few hundred fossils before enough can be identified to meaningfully contribute to biodiversity. So, is there a relationship between GDP and the number of fossils discovered?



::: {.cell}

```{.r .cell-code}
ggplot(gdp_div, aes(y = tot_fossil_cnt, x = gdp)) +
  geom_smooth(method = "lm", linetype = "dashed", color = "black", alpha = 0.07) +
  geom_smooth(data = gdp_div_focus, method = "lm", color = "red3", alpha = 0.07) +
  geom_point() +
  geom_point(
    data = gdp_div_focus,
    aes(color = country),
    size = 4,
    show.legend = FALSE
  ) +
  scale_x_log10(labels = scales::dollar) +
  geom_dl(data = gdp_div_focus, aes(label = country, color = country), method = "smart.grid") +
  theme_bw() +
  labs(
    title = "Fossils Discovered vs. National GDP",
    y = "Fossils Discoverd",
    caption = "Source: Paleobiology Database (2025) & World Bank Data (2024)"
  )
```

::: {.cell-output-display}
![](Semester-Project_files/figure-html/unnamed-chunk-8-1.png){width=672}
:::
:::



The relationship is certainly present, particularly in the top fossil producing nations. Admittedly, this trend is likely skewed by the US having such a high fossil count. However, the question of this study is how this skew may be affecting our view of past ecology, so it has been left in the dataset. 

Finally, we turn to biodiversity.



::: {.cell}

```{.r .cell-code}
ggplot(gdp_div, aes(y = bio_div, x = gdp)) +
  geom_smooth(method = "lm", linetype = "dashed", color = "black", alpha = 0.07) +
  geom_smooth(data = gdp_div_focus, method = "lm", color = "red3", alpha = 0.07) +
  geom_point() +
  # geom_text(aes(label = country)) +
  geom_point(
    data = gdp_div_focus,
    aes(color = country),
    size = 4,
    show.legend = FALSE
  ) +
  # geom_smooth(method = "lm") +
  scale_x_log10(labels = scales::dollar) +
  geom_dl(data = gdp_div_focus, aes(label = country, color = country), method = "smart.grid") +
  theme_bw() +
  labs(
    title = "Biodiversity vs. National GDP",
    y = "# of Unique Species Identified",
    caption = "Source: Paleobiology Database (2025) & World Bank Data (2024)"
  )
```

::: {.cell-output-display}
![](Semester-Project_files/figure-html/unnamed-chunk-9-1.png){width=672}
:::
:::



This is perhaps the most interesting chart of all. The overall relationship between biodiversity and GDP is strongly positive, but basically zero among the top fossil performers. It is worth noting that, with the exception of Morocco and Mongolia, all the top fossil nations are also in the top 50th percentile for GDP. 

Based on this analysis, it seems that GDP plays a strong factor in represented biodiversity, but only up to a point. This makes sense, as paleontology is rarely a national priority, so a nation would need a non-trivial amount of free capital before they would consider investing in such a field, much like a space program. However, once that threshold has been crossed, geology takes precedence and plays a far bigger role. 

::: {layout="[75,25]"}

The US itself is an example of this geographical bias. Almost all Mesozoic fossils come from the Rocky Mountain Area, as that layer of sedimentary rock was still being formed during the Cretaceous period and was next to a large [inland sea](https://en.wikipedia.org/wiki/Western_Interior_Seaway) for millennia, providing excellent conditions for fossilization. Compare this to the Appalachian Mountains, whose formation predates the evolution of most terrestrial life, causing nearly nonexistent fossil output. 

![The Western Interior Seaway]("Semester Project_files/weisw.png")

:::