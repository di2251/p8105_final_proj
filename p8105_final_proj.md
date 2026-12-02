p8105_final_proj
================
2026-12-02

# loading libraries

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
