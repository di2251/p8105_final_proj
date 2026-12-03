p8105_final_proj
================
di2251, msj2167, sr4354, & abj2136
2026-12-02

``` r
rodent_df = read_csv("data/rodent_2024.csv.gz")
```

    ## Rows: 73878 Columns: 44
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (29): Created Date, Closed Date, Agency, Agency Name, Problem (formerly ...
    ## dbl  (7): Unique Key, Incident Zip, BBL, X Coordinate (State Plane), Y Coord...
    ## lgl  (8): Due Date, Vehicle Type, Taxi Company Borough, Taxi Pick Up Locatio...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
median_rent = 
  read_csv("data/median_rent.csv", na = c("", "NA", ".")) |>
  janitor::clean_names() 
```

    ## Rows: 182 Columns: 205
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr   (3): areaName, Borough, areaType
    ## dbl (202): 2010-01, 2010-02, 2010-03, 2010-04, 2010-05, 2010-06, 2010-07, 20...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
rental_index = 
  read_csv("data/rental_index.csv", na = c("", "NA", ".")) |>
  janitor::clean_names()
```

    ## Rows: 238 Columns: 5
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (1): month
    ## dbl (4): Brooklyn, Manhattan, NYC, Queens
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.
