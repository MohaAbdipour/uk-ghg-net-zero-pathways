UK LULUCF emissions and removals, 1990-2024
================
Moha Abdipour
20 December 2026

- [Purpose](#purpose)
- [Data](#data)
- [Read and tidy Table 1.2](#read-and-tidy-table-12)
- [Quality checks](#quality-checks)
- [LULUCF by subsector](#lulucf-by-subsector)
- [Findings](#findings)
- [Reproducibility](#reproducibility)

## Purpose

This report summarises net greenhouse gas emissions and removals from
the **land use, land use change and forestry (LULUCF)** sector of the UK
inventory, 1990-2024, by subsector. Every number in the text is
calculated from the data when the report is built, so rebuilding it
after a data update refreshes the whole report.

## Data

The source is Table 1.2 of the DESNZ *Final UK greenhouse gas emissions
statistics: 1990 to 2024* (Accredited Official Statistics, Open
Government Licence v3.0). Values are in million tonnes of carbon dioxide
equivalent (MtCO2e); negative values are removals.

``` r
workbook <- "../data/raw/final-greenhouse-gas-emissions-tables-2024.xlsx"

# The checksum recorded in docs/data-sources.md when the file was downloaded.
# If the file is replaced or altered, this check fails and the report stops.
expected_sha256 <- "39849813643d6ed812c10030fb4fdcba98e598d7f8a890a446450c74baba66fa"
actual_sha256   <- digest::digest(file = workbook, algo = "sha256")
```

## Read and tidy Table 1.2

In the workbook, a sector or subsector name appears only on the first
row of its group, and each sector ends with a “total” row. The code
below fills the names down and labels each row as a category, a sector
total or the grand total.

``` r
years <- as.character(1990:2024)

coverage <- read_excel(workbook, sheet = "1.2", range = "A5", col_names = FALSE)[[1]]

raw <- read_excel(workbook, sheet = "1.2", skip = 5, col_types = "text")

table_1_2 <- raw |>
  select(sector = 1, subsector = 2, category = 3, any_of(years)) |>
  filter(!is.na(sector) | !is.na(subsector) | !is.na(category)) |>
  mutate(
    row_type = case_when(
      sector %in% "Grand total" ~ "grand total",
      grepl(" total$", sector)  ~ "sector total",
      TRUE                      ~ "category"
    ),
    # A new block starts on the row after each total row.
    block = cumsum(lag(row_type != "category", default = FALSE))
  ) |>
  group_by(block) |>
  fill(sector, subsector) |>
  mutate(sector = first(sector)) |>   # the total row takes its block's name
  ungroup() |>
  mutate(subsector = if_else(row_type == "category", subsector, NA_character_))

# Long format: one row per category per year.
long <- table_1_2 |>
  pivot_longer(any_of(years), names_to = "year", values_to = "mtco2e") |>
  mutate(year = as.integer(year), mtco2e = as.numeric(mtco2e))

lulucf_name <- "Land use, land use change and forestry (LULUCF)"
lulucf <- long |> filter(sector == lulucf_name)
```

## Quality checks

The report stops if any check fails, so a published version has always
passed all of them.

``` r
# 1. Categories add up to their sector total, for every sector and year.
sum_check <- long |>
  filter(row_type != "grand total") |>
  group_by(sector, year) |>
  summarise(
    categories = sum(mtco2e[row_type == "category"], na.rm = TRUE),
    total      = sum(mtco2e[row_type == "sector total"]),
    .groups = "drop"
  )

# 2. Sector totals add up to the grand total, for every year.
grand_check <- long |>
  group_by(year) |>
  summarise(
    sectors = sum(mtco2e[row_type == "sector total"]),
    grand   = sum(mtco2e[row_type == "grand total"]),
    .groups = "drop"
  )

# 3. The same sector totals as the project's independent Python pipeline.
python <- read.csv("../outputs/tables/sector_change_1990_2024.csv")
r_totals <- long |>
  filter(row_type == "sector total", year %in% c(1990, 2024)) |>
  mutate(sector = if_else(sector == lulucf_name, "LULUCF", sector)) |>
  select(sector, year, mtco2e) |>
  pivot_wider(names_from = year, values_from = mtco2e, names_prefix = "r_")
python_check <- inner_join(python, r_totals, by = "sector")

tolerance <- 1e-6
qa <- tibble::tribble(
  ~check, ~passed,
  "Source file matches the recorded SHA-256 checksum",
    identical(actual_sha256, expected_sha256),
  "Table covers the United Kingdom",
    identical(coverage, "Geographical coverage of table: United Kingdom."),
  "All 35 years from 1990 to 2024 are present",
    all(years %in% names(raw)),
  "No missing values in the LULUCF rows",
    !anyNA(lulucf$mtco2e),
  "Categories sum to their sector total (all sectors, all years)",
    max(abs(sum_check$categories - sum_check$total)) < tolerance,
  "Sector totals sum to the grand total (all years)",
    max(abs(grand_check$sectors - grand_check$grand)) < tolerance,
  "R and Python give the same 1990 and 2024 sector totals",
    nrow(python_check) == 8 &&
      max(abs(python_check$emissions_1990_mtco2e - python_check$r_1990),
          abs(python_check$emissions_2024_mtco2e - python_check$r_2024)) < tolerance
)

knitr::kable(qa, col.names = c("Check", "Passed"))
```

| Check                                                         | Passed |
|:--------------------------------------------------------------|:-------|
| Source file matches the recorded SHA-256 checksum             | TRUE   |
| Table covers the United Kingdom                               | TRUE   |
| All 35 years from 1990 to 2024 are present                    | TRUE   |
| No missing values in the LULUCF rows                          | TRUE   |
| Categories sum to their sector total (all sectors, all years) | TRUE   |
| Sector totals sum to the grand total (all years)              | TRUE   |
| R and Python give the same 1990 and 2024 sector totals        | TRUE   |

``` r
stopifnot(all(qa$passed))
```

## LULUCF by subsector

The seven LULUCF subsectors are grouped into five for the table and
figure. Settlements, bioenergy crops and other LULUCF are small and are
combined.

``` r
groups <- c(
  "Forestry"                       = "Forestry",
  "Cropland mineral soils change"  = "Cropland (mineral soils)",
  "Grassland mineral soils change" = "Grassland (mineral soils)",
  "Peatland"                       = "Peatland",
  "Settlement"                     = "Settlement, bioenergy and other",
  "Bioenergy crops"                = "Settlement, bioenergy and other",
  "Other LULUCF"                   = "Settlement, bioenergy and other"
)
stopifnot(setequal(unique(na.omit(lulucf$subsector)), names(groups)))

by_group <- lulucf |>
  filter(row_type == "category") |>
  mutate(group = factor(groups[subsector], levels = unique(groups))) |>
  group_by(group, year) |>
  summarise(mtco2e = sum(mtco2e), .groups = "drop")

net <- lulucf |> filter(row_type == "sector total") |> select(year, mtco2e)

by_group |>
  filter(year %in% c(1990, 2024)) |>
  pivot_wider(names_from = year, values_from = mtco2e) |>
  mutate(change = `2024` - `1990`) |>
  bind_rows(tibble(group = "Net LULUCF",
                   `1990` = net$mtco2e[net$year == 1990],
                   `2024` = net$mtco2e[net$year == 2024],
                   change = `2024` - `1990`)) |>
  knitr::kable(digits = 2,
               col.names = c("Subsector", "1990 (MtCO2e)", "2024 (MtCO2e)", "Change"))
```

| Subsector                       | 1990 (MtCO2e) | 2024 (MtCO2e) | Change |
|:--------------------------------|--------------:|--------------:|-------:|
| Forestry                        |        -17.30 |        -18.09 |  -0.78 |
| Cropland (mineral soils)        |         11.21 |          9.25 |  -1.96 |
| Grassland (mineral soils)       |         -6.31 |         -8.97 |  -2.65 |
| Peatland                        |         18.28 |         14.70 |  -3.58 |
| Settlement, bioenergy and other |          4.40 |          3.39 |  -1.01 |
| Net LULUCF                      |         10.27 |          0.28 |  -9.98 |

``` r
# Colours: the first five slots of a colour-blind-checked categorical palette,
# in fixed order. The net line uses the text colour, not a series colour.
palette <- c("#257de0", "#f47230", "#00b894", "#f2a600", "#ee7fac")

ggplot(by_group, aes(year, mtco2e)) +
  geom_col(aes(fill = group), width = 0.75, colour = "white", linewidth = 0.3) +
  geom_hline(yintercept = 0, colour = "#666666", linewidth = 0.4) +
  geom_line(data = net, aes(year, mtco2e, linetype = "Net LULUCF"),
            colour = "#191919", linewidth = 0.8) +
  scale_fill_manual(values = palette, name = NULL) +
  scale_linetype_manual(values = "solid", name = NULL) +
  guides(fill = guide_legend(nrow = 2, order = 1), linetype = guide_legend(order = 2)) +
  labs(x = NULL, y = "MtCO2e (negative = removals)",
       caption = "Source: DESNZ, Final UK greenhouse gas emissions statistics 1990-2024, Table 1.2 (OGL v3.0).") +
  theme_minimal(base_size = 11) +
  theme(panel.grid.minor = element_blank(),
        panel.grid.major.x = element_blank(),
        legend.position = "bottom",
        legend.box = "vertical",
        plot.caption = element_text(colour = "#666666", hjust = 0))
```

<img src="lulucf_report_files/figure-gfm/subsector-figure-1.png" alt="Stacked columns of UK LULUCF emissions and removals by subsector for each year from 1990 to 2024, with a line for the net total."  />

## Findings

- Net LULUCF emissions were 10.3 MtCO2e in 1990 and 0.3 MtCO2e in 2024,
  a change of -10.0 MtCO2e.
- Forestry was a net sink in 2024 (-18.1 MtCO2e), compared with -17.3
  MtCO2e in 1990.
- Peatland emitted 14.7 MtCO2e in 2024 (18.3 MtCO2e in 1990).
- The largest net source among the five groups in 2024 was peatland
  (14.7 MtCO2e).

These are reported values from the inventory, not new estimates.

## Reproducibility

To rebuild this report, open `reports/lulucf_report.Rmd` in RStudio and
click **Knit**, or run in R from the project folder:

``` r
rmarkdown::render("reports/lulucf_report.Rmd", output_format = "all")
```

``` r
sessionInfo()
```

    ## R version 4.6.1 (2026-06-24 ucrt)
    ## Platform: x86_64-w64-mingw32/x64
    ## Running under: Windows 11 x64 (build 26300)
    ## 
    ## Matrix products: default
    ##   LAPACK version 3.12.1
    ## 
    ## locale:
    ## [1] LC_COLLATE=English_United Kingdom.utf8 
    ## [2] LC_CTYPE=English_United Kingdom.utf8   
    ## [3] LC_MONETARY=English_United Kingdom.utf8
    ## [4] LC_NUMERIC=C                           
    ## [5] LC_TIME=English_United Kingdom.utf8    
    ## 
    ## time zone: Europe/London
    ## tzcode source: internal
    ## 
    ## attached base packages:
    ## [1] stats     graphics  grDevices utils     datasets  methods   base     
    ## 
    ## other attached packages:
    ## [1] ggplot2_4.0.3 tidyr_1.3.2   dplyr_1.2.1   readxl_1.6.0 
    ## 
    ## loaded via a namespace (and not attached):
    ##  [1] rematch_2.0.0      gtable_0.3.6       compiler_4.6.1     tidyselect_1.2.1  
    ##  [5] scales_1.4.0       yaml_2.3.12        fastmap_1.2.0      R6_2.6.1          
    ##  [9] labeling_0.4.3     generics_0.1.4     knitr_1.52         tibble_3.3.1      
    ## [13] pillar_1.11.1      RColorBrewer_1.1-3 rlang_1.3.0        xfun_0.62         
    ## [17] S7_0.2.2           otel_0.2.0         cli_3.6.6          withr_3.0.3       
    ## [21] magrittr_2.0.5     digest_0.6.39      grid_4.6.1         lifecycle_1.0.5   
    ## [25] vctrs_0.7.3        evaluate_1.0.5     glue_1.8.1         farver_2.1.2      
    ## [29] cellranger_1.1.0   rmarkdown_2.32     purrr_1.2.2        tools_4.6.1       
    ## [33] pkgconfig_2.0.3    htmltools_0.5.9
