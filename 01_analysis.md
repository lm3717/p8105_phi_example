PHI Example Analysis 1
================
Lina Marcinczyk
2026-12-01

First go to .gitignore and add data/

## Analysis

``` r
litter_df = read.csv("data/FAS_pups.csv")
```

INSTEAD

``` r
litter_df = read.csv(here::here("data", "FAS_litters.csv"))
```

in terminal: ln -s ~Desktop/data data

IDK look on website
