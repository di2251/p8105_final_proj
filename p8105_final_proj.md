p8105_final_proj
================
di2251, msj2167, sr4354, & abj2136
2026-12-02

## Part 1: Data acquisition and cleaning:

``` r
rodent_df = read_csv("data/rodent_2024.csv.gz")
     
# Filters included when downloading data:
  # (a) Restricted created dates to Jan 2024 - Dec 2026
  # (b) Restricted location types to 1-2 family dwelling, 1-2 family mixed-use building, 3+ family apt. building, 3+ family mixed-use building
  # (c) Restricted problem type to rodent

median_rent = 
  read_csv("data/median_rent.csv", na = c("", "NA", ".")) |>
  janitor::clean_names()

nta_sf = 
  st_read("data/nynta2020.shp", quiet = TRUE) |>
  janitor::clean_names()
```

### 1.1 Downloading census data

``` r
# Download ACS 2020–2024 tract data (ONLY needs one person to use a key and save the data file)
# `eval = FALSE`: does not run when knitting as the data is already saved we do not need to run this chunk
# Code chunk included to document analytical process.

library(tidycensus)

acs_tract = get_acs(
  geography = "tract",
  variables = c(
    median_rent = "B25064_001",     # median gross rent ($) (for optional rent check)
    renter_hh   = "B25003_003",     # renter-occupied households
    population  = "B01003_001"      # total population (per-capita rates)
  ),
  state = "NY",
  county = c("Bronx", "Kings", "New York", "Queens", "Richmond"),
  year = 2024,
  output = "wide",
  geometry = TRUE
)

st_write(acs_tract, "data/acs_tract_2024.geojson", delete_dsn = TRUE)
```

### 1.2 Cleaning 311 rodent data

The code below:

1.  Standardizes the column names to snake_case.
2.  Renames the two recently relabeled 311 columns back to
    complaint_type and descriptor.
3.  Drops columns that are entirely empty, such as taxi, bridge, and
    vehicle fields.
4.  Converts complaint dates from text to date-times and extracts year
    and month.
5.  Removes 58 complaints without coordinates, since they can’t be
    mapped or assigned to a neighborhood.
6.  Keeps the four complaint categories used in the analysis and drops
    the single “Rodent Bite” record.
7.  Restricts the data to January 2024–October 2026, the months shared
    by the 311 and StreetEasy data.

``` r
study_start = ymd("2024-01-01")
study_end   = ymd("2026-10-31")

rodent_clean = 
  rodent_df |>
  janitor::clean_names() |>                                # standardize col names
  rename(                                                  # rename relabeled 311 col
    complaint_type = problem_formerly_complaint_type,
    descriptor = problem_detail_formerly_descriptor
  ) |>
  select(where(~ !all(is.na(.x)))) |>                      # drop empty col
  mutate(                                                  
    created_date = mdy_hms(created_date),                  # text to date-time conversion
    year = year(created_date),                             # extract year and month
    month = month(created_date, label = TRUE)
  ) |>
  filter(!is.na(latitude), !is.na(longitude)) |>           # remove complaints with no coords
  filter(
    descriptor %in% c(                                     # keep selected complaint categories
      "Rat Sighting",
      "Signs of Rodents",
      "Condition Attracting Rodents",
      "Mouse Sighting"
    )
  ) |>
  filter(                                                  # Jan 2024 - Oct 2026 filter
    as_date(created_date) >= study_start,
    as_date(created_date) <= study_end
  )
```

``` r
# Confirm how many raw complaints are missing coordinates (the "58" in the text above).
rodent_df |>
  janitor::clean_names() |>
  summarize(
    raw_rows = n(),
    missing_coords = sum(is.na(latitude) | is.na(longitude))
  )
```

    ## # A tibble: 1 × 2
    ##   raw_rows missing_coords
    ##      <int>          <int>
    ## 1    73878             58

### 1.3 Cleaning StreetEasy rent data

The code below:

1.  Keeps neighborhood-level rows only. The file also contains 5 borough
    rows and 1 citywide row.
2.  Reshapes the data from wide (one column per month) to long (one row
    per neighborhood per month).
3.  Converts the month labels to dates.
4.  Restricts the data to the same study period as the 311 data (January
    2024–October 2026).
5.  Summarizes each neighborhood’s rent as the average of its monthly
    median asking rents, and records how many months had data.
6.  Flags neighborhoods with at least 12 months of data as reliable.
    Averages based on fewer months are unstable, and 4 neighborhoods
    fall below this cutoff.

``` r
rent_long = 
  median_rent |>
  filter(area_type == "neighborhood") |>                  # keep neighborhood-level rows only
  pivot_longer(                                           # 1 row per neighborhood per month
    cols = starts_with("x"),
    names_to = "month",
    names_prefix = "x",
    values_to = "median_rent"
  ) |>
  mutate(month = ym(str_replace(month, "_", "-"))) |>     # month label to date
  filter(month >= study_start, month <= study_end)        # restrict dates to Jan 2024 - Oct 2026

rent_summary =                                            
  rent_long |>
  group_by(area_name, borough) |>
  summarize(
    mean_median_rent = mean(median_rent, na.rm = TRUE),   # calculate monthly median asking rents
    n_months = sum(!is.na(median_rent)),                  # calculate how many months had data
    .groups = "drop"
  ) |>
  mutate(reliable_rent = n_months >= 12)                  # flag reliable data 
```

### 1.4 Assigning complaints to neighborhoods

The code below:

1.  Converts each complaint into a map point using its longitude and
    latitude (standard GPS coordinates, CRS 4326).
2.  Transforms the points to the NTA shapefile’s coordinate system (NY
    State Plane, in feet), so points and polygons line up.
3.  Assigns each complaint to the NTA polygon it falls inside, attaching
    the NTA code, name, borough, and type. All complaints are kept at
    this stage so we can count how many are lost.
4.  Drops the point geometry, keeping the NTA information as regular
    columns.
5.  Counts complaints that matched no polygon, and complaints in
    non-residential NTAs (parks, cemeteries, airports).
6.  Keeps complaints in residential NTAs only, because non-residential
    areas have no rent to compare against.

``` r
# Assign each complaint to an NTA, keeping ALL complaints for now
# so we can count how many are lost at each stage.
rodent_nta_all = 
  rodent_clean |>
  st_as_sf(coords = c("longitude", "latitude"), crs = 4326, remove = FALSE) |>
  st_transform(st_crs(nta_sf)) |>
  st_join(
    nta_sf |> select(nta2020, nta_name, boro_name, nta_type),
    join = st_within
  ) |>
  st_drop_geometry()

# Check: the join should not add or remove any complaints.
# (If this fails, some points fell inside more than one polygon.)
stopifnot(nrow(rodent_nta_all) == nrow(rodent_clean))

# Count how many complaints fall into each category.
rodent_nta_all |>
  mutate(
    status = case_when(
      is.na(nta2020)  ~ "No polygon match",
      nta_type != "0" ~ "Non-residential NTA (park, cemetery, airport)",
      TRUE            ~ "Residential NTA (kept)"
    )
  ) |>
  count(status)
```

    ## # A tibble: 2 × 2
    ##   status                                            n
    ##   <chr>                                         <int>
    ## 1 Non-residential NTA (park, cemetery, airport)    28
    ## 2 Residential NTA (kept)                        72258

``` r
# Keep only complaints in residential NTAs. This is the dataset
# the rest of the analysis uses.
rodent_nta = 
  rodent_nta_all |>
  filter(nta_type == "0")
```

All 72,286 complaints with valid coordinates fell inside an NTA polygon,
so none were lost to the spatial join. Of these, 28 fell in
non-residential NTAs (parks, cemeteries, and airports) and were excluded
because these areas have no rent data to compare against. The remaining
72,258 complaints in residential NTAs make up the analysis dataset.

``` r
keep_descriptors = c("Rat Sighting", "Signs of Rodents", "Condition Attracting Rodents", "Mouse Sighting")

rodent_raw = 
  rodent_df |>
  janitor::clean_names() |>
  rename(
    complaint_type = problem_formerly_complaint_type,
    descriptor = problem_detail_formerly_descriptor
  ) |>
  mutate(created_date = mdy_hms(created_date))

a1 = rodent_raw |> filter(!is.na(latitude), !is.na(longitude))
a2 = a1 |> filter(descriptor %in% keep_descriptors)
a3 = a2 |> filter(as_date(created_date) >= study_start,
                  as_date(created_date) <= study_end)

stopifnot(nrow(a3) == nrow(rodent_clean))

n_in_polygon = rodent_nta_all |> filter(!is.na(nta2020)) |> nrow()

attrition = 
  tibble(
    step = c(
      "Raw 311 file (filtered at download to rodent complaints in residential buildings)",
      "Has latitude and longitude",
      "One of 4 analysis descriptors",
      "Within study period (Jan 2024 - Oct 2026)",
      "Falls within an NTA polygon",
      "In a residential NTA (analysis dataset)"
    ),
    n_remaining = c(nrow(rodent_raw), nrow(a1), nrow(a2), nrow(a3), n_in_polygon, nrow(rodent_nta))
  ) |>
  mutate(
    n_dropped = lag(n_remaining) - n_remaining,
    pct_of_raw = round(100 * n_remaining / first(n_remaining), 1)
  )

attrition |>
  knitr::kable(
    col.names = c("Cleaning step", "Complaints remaining", "Dropped at this step", "% of raw file"),
    format.args = list(big.mark = ","),
    caption = "Complaint counts after each cleaning step"
  )
```

| Cleaning step | Complaints remaining | Dropped at this step | % of raw file |
|:---|---:|---:|---:|
| Raw 311 file (filtered at download to rodent complaints in residential buildings) | 73,878 | NA | 100.0 |
| Has latitude and longitude | 73,820 | 58 | 99.9 |
| One of 4 analysis descriptors | 73,819 | 1 | 99.9 |
| Within study period (Jan 2024 - Oct 2026) | 72,286 | 1,533 | 97.8 |
| Falls within an NTA polygon | 72,286 | 0 | 97.8 |
| In a residential NTA (analysis dataset) | 72,258 | 28 | 97.8 |

Complaint counts after each cleaning step

### 1.5 Linking StreetEasy neighborhoods to NTAs

StreetEasy neighborhoods and NTAs were drawn by different organizations
and don’t share boundaries, so each StreetEasy neighborhood is linked to
NTAs by name.

The code below:

1.  Lists the 197 residential NTAs and the 172 StreetEasy neighborhoods
    with reliable rent data.
2.  Exact matches: links StreetEasy neighborhoods whose name and borough
    are identical to an NTA’s.
3.  Substring matches: for the remaining neighborhoods, links each one
    to any NTA in the same borough whose name contains the StreetEasy
    name (e.g. “Astoria” → “Astoria (North)-Ditmars-Steinway”).
4.  Name variants: adds 7 neighborhoods by hand where the names refer to
    the same place but are spelled differently (e.g. “Seagate” vs “Sea
    Gate”). Marble Hill is listed by StreetEasy in Manhattan, but its
    NTA is in the Bronx.
5.  Over-match rule: within each NTA, drops a StreetEasy name if a more
    specific StreetEasy name linked to the same NTA contains it
    (e.g. “Midtown” is dropped where “Midtown South” also links).
    Neighborhoods that legitimately share an NTA, like Carroll Gardens,
    Cobble Hill, Gowanus, and Red Hook, are all kept.

``` r
nta_names = 
  nta_sf |>
  st_drop_geometry() |>
  filter(nta_type == "0") |>
  distinct(nta2020, nta_name, boro_name)

se_names = 
  rent_summary |>
  filter(reliable_rent) |>
  distinct(area_name, borough)

exact_match = 
  se_names |>
  inner_join(nta_names, by = c("area_name" = "nta_name", "borough" = "boro_name")) |>
  select(area_name, borough, nta2020) |>
  mutate(match_type = "exact")

se_unmatched = 
  se_names |>
  anti_join(nta_names, by = c("area_name" = "nta_name", "borough" = "boro_name"))

substring_match = 
  se_unmatched |>
  inner_join(nta_names, by = c("borough" = "boro_name"), relationship = "many-to-many") |>
  filter(str_detect(str_to_lower(nta_name), fixed(str_to_lower(area_name)))) |>
  select(area_name, borough, nta2020) |>
  mutate(match_type = "substring")

variant_match = 
  tribble(
    ~area_name,            ~borough,    ~nta2020,
    "Seagate",             "Brooklyn",  "BK1302",
    "Gramercy Park",       "Manhattan", "MN0602",
    "Stuyvesant Town/PCV", "Manhattan", "MN0601",
    "Central Harlem",      "Manhattan", "MN1001",
    "Central Harlem",      "Manhattan", "MN1002",
    "Midtown East",        "Manhattan", "MN0604",
    "Marble Hill",         "Manhattan", "BX0802",
    "Rockaway All",        "Queens",    "QN1401",
    "Rockaway All",        "Queens",    "QN1402",
    "Rockaway All",        "Queens",    "QN1403"
  ) |>
  mutate(match_type = "variant")

se_nta_all = bind_rows(exact_match, substring_match, variant_match)

se_nta_lookup = 
  se_nta_all |>
  group_by(nta2020) |>
  filter(
    !map_lgl(area_name, \(a) {
      others = area_name[area_name != a]
      any(str_detect(str_to_lower(others), fixed(str_to_lower(a))))
    })
  ) |>
  ungroup()
```

``` r
# Which StreetEasy neighborhoods were matched to MORE than one NTA?
# Those NTAs all receive the same rent value, so they are not
# independent data points in the rent vs. rodent comparison.
se_nta_lookup |>
  count(area_name, borough, name = "n_ntas") |>
  filter(n_ntas > 1) |>
  arrange(desc(n_ntas))
```

    ## # A tibble: 20 × 3
    ##    area_name           borough   n_ntas
    ##    <chr>               <chr>      <int>
    ##  1 Astoria             Queens         4
    ##  2 East Flatbush       Brooklyn       4
    ##  3 East New York       Brooklyn       3
    ##  4 Flushing            Queens         3
    ##  5 Gravesend           Brooklyn       3
    ##  6 Rockaway All        Queens         3
    ##  7 Sunset Park         Brooklyn       3
    ##  8 Upper East Side     Manhattan      3
    ##  9 Upper West Side     Manhattan      3
    ## 10 Bedford-Stuyvesant  Brooklyn       2
    ## 11 Bushwick            Brooklyn       2
    ## 12 Central Harlem      Manhattan      2
    ## 13 Crown Heights       Brooklyn       2
    ## 14 East Harlem         Manhattan      2
    ## 15 Fordham             Bronx          2
    ## 16 Kingsbridge         Bronx          2
    ## 17 Soundview           Bronx          2
    ## 18 Springfield Gardens Queens         2
    ## 19 University Heights  Bronx          2
    ## 20 Washington Heights  Manhattan      2

``` r
# How many NTAs are affected in total?
se_nta_lookup |>
  group_by(area_name, borough) |>
  filter(n() > 1) |>
  ungroup() |>
  summarize(n_ntas_sharing_rent = n_distinct(nta2020))
```

    ## # A tibble: 1 × 1
    ##   n_ntas_sharing_rent
    ##                 <int>
    ## 1                  50

StreetEasy neighborhoods are sometimes larger than NTAs, so 20
StreetEasy neighborhoods (e.g., Astoria, East Flatbush, Upper East Side)
were matched to more than one NTA. As a result, 50 of the 161 NTAs with
rent data share an identical rent value with at least one other NTA.
(The 161 is the 197 residential NTAs minus the 36 with no StreetEasy
match.) These NTAs have different complaint rates but the same rent
value, so they are not fully independent observations in the rent
comparison. For example, East Harlem (North) and East Harlem (South)
share the same StreetEasy rent (\$3,036) and have nearly equal
populations, yet their complaint rates differ roughly eightfold (60.5
vs. 7.7 per 1,000 residents). We keep these NTAs in the main analysis,
since dropping them would remove nearly a third of the data. As a
sensitivity check, we repeated the rent analysis without them (n = 111);
the rent association remained indistinguishable from zero (Spearman rho
= -0.01, p = 0.91; log rent coefficient = -0.6, p = 0.79).

``` r
# Flag NTAs whose rent is shared with at least one other NTA
# (used later as a sensitivity check)
shared_rent_ntas = 
  se_nta_lookup |>
  group_by(area_name, borough) |>
  filter(n() > 1) |>
  ungroup() |>
  distinct(nta2020) |>
  mutate(shared_rent = TRUE)
```

### 1.6 Looking into which NTA’s have no rent

``` r
nta_names |>
  anti_join(se_nta_lookup, by = "nta2020") |>
  count(boro_name)
```

    ##       boro_name  n
    ## 1         Bronx  7
    ## 2      Brooklyn  7
    ## 3     Manhattan  2
    ## 4        Queens  4
    ## 5 Staten Island 16

36 residential NTAs have no matching StreetEasy neighborhood: all 16 on
Staten Island, plus 7 in the Bronx, 7 in Brooklyn, 4 in Queens, and 2 in
Manhattan. Because no Staten Island NTA could be matched, Staten Island
is excluded from the rent comparison.

### 1.7 Summarizing rodent complaints by neighborhood

After cleaning and spatial assignment, 72,258 complaints remain across
the 197 residential NTAs. Each complaint is summarized by neighborhood
in three ways, one for each type of analysis.

The code below:

1.  Adds month_date variable: the month and year of each complaint
    (e.g. March 17, 2025 → March 1, 2025), so complaints can be grouped
    by month.
2.  Counts complaints and distinct buildings (BBLs) for each NTA and
    each of the four complaint categories over the whole study period.
    Categories with no complaints in an NTA are recorded as 0 rather
    than left missing.
3.  Counts complaints and distinct buildings for each NTA across all
    four categories. A building is counted once even if it had
    complaints in several categories, so this is calculated separately
    rather than by adding up the category totals.
4.  Counts complaints and distinct buildings for each NTA in each of the
    34 study months. Months with no complaints are recorded as 0. Used
    for the seasonal and borough trend analyses.

``` r
rodent_nta =
  rodent_nta |> 
  mutate(month_date = floor_date(as_date(created_date), "month"))
```

**Sanity check:**

``` r
# Only 4 residential location types should appear
rodent_clean |> count(location_type, sort = TRUE)    
```

    ## # A tibble: 4 × 2
    ##   location_type                     n
    ##   <chr>                         <int>
    ## 1 3+ Family Apt. Building       47278
    ## 2 1-2 Family Dwelling           17887
    ## 3 3+ Family Mixed Use Building   5737
    ## 4 1-2 Family Mixed Use Building  1384

``` r
 # Only rodent complaints should appear
rodent_clean |> count(complaint_type, sort = TRUE)   
```

    ## # A tibble: 1 × 2
    ##   complaint_type     n
    ##   <chr>          <int>
    ## 1 Rodent         72286

``` r
# Check for duplicate complaints
stopifnot(n_distinct(rodent_nta$unique_key) == nrow(rodent_nta))     

# Check data coverage
range(as_date(rodent_clean$created_date))     
```

    ## [1] "2024-01-01" "2026-10-31"

``` r
rodent_nta |>
  count(month_date) |>
  as_tibble() |>
  print(n = Inf)
```

    ## # A tibble: 34 × 2
    ##    month_date     n
    ##    <date>     <int>
    ##  1 2024-01-01  2164
    ##  2 2024-02-01  2101
    ##  3 2024-03-01  2140
    ##  4 2024-04-01  2693
    ##  5 2024-05-01  3106
    ##  6 2024-06-01  2954
    ##  7 2024-07-01  3197
    ##  8 2024-08-01  2992
    ##  9 2024-09-01  2903
    ## 10 2024-10-01  2446
    ## 11 2024-11-01  1879
    ## 12 2024-12-01  1510
    ## 13 2025-01-01  1761
    ## 14 2025-02-01  1667
    ## 15 2025-03-01  2281
    ## 16 2025-04-01  2306
    ## 17 2025-05-01  2585
    ## 18 2025-06-01  2817
    ## 19 2025-07-01  2783
    ## 20 2025-08-01  2590
    ## 21 2025-09-01  2109
    ## 22 2025-10-01  1441
    ## 23 2025-11-01  1045
    ## 24 2025-12-01   902
    ## 25 2026-01-01  1095
    ## 26 2026-02-01   955
    ## 27 2026-03-01  1676
    ## 28 2026-04-01  1692
    ## 29 2026-05-01  2293
    ## 30 2026-06-01  2186
    ## 31 2026-07-01  1987
    ## 32 2026-08-01  2281
    ## 33 2026-09-01  1850
    ## 34 2026-10-01  1871

``` r
# Share of final complaints with no BBL (affects building counts only)
mean(is.na(rodent_nta$bbl))
```

    ## [1] 0.01187412

``` r
# Complaints by category for the whole period

rats_period_cat =
  rodent_nta |> 
  group_by(nta2020, nta_name, boro_name, descriptor) |> 
  summarize(
    n_complaints = n(),
    n_buildings = n_distinct(bbl, na.rm = TRUE),
    .groups = "drop"
  ) |> 
  complete(
    nesting(nta2020, nta_name, boro_name),
    descriptor,
    fill = list(n_complaints = 0, n_buildings = 0)
  )

# Total complaints for the whole period

rats_period =
  rodent_nta |> 
  group_by(nta2020, nta_name, boro_name) |> 
  summarize(
    n_complaints = n(),
    n_buildings = n_distinct(bbl, na.rm = TRUE),
    .groups = "drop"
  )

# Total complaints monthly

rats_monthly =
  rodent_nta |> 
  group_by(nta2020, nta_name, boro_name, month_date) |> 
  summarize(
    n_complaints = n(),
    n_buildings = n_distinct(bbl, na.rm = TRUE),
    .groups = "drop"
  ) |> 
  complete(
    nesting(nta2020, nta_name, boro_name),
    month_date = seq(study_start, floor_date(study_end, "month"), by = "month"),
    fill = list(n_complaints = 0, n_buildings = 0)
  )
```

### 1.8 Summarizing rent by neighborhood

Each NTA’s rent is calculated from the StreetEasy neighborhoods linked
to it in the lookup.

The code below:

1.  For each NTA, averages the study-period rents of its linked
    StreetEasy neighborhoods. It also records how many StreetEasy
    neighborhoods contributed and how they were matched (exact,
    substring, or variant).
2.  For each NTA and month, averages the monthly median asking rents of
    its linked StreetEasy neighborhoods. Months where none of the linked
    neighborhoods have data are left missing instead of being set to
    zero.

``` r
# Whole period average rents per NTA

rent_nta_period =
  se_nta_lookup |> 
  inner_join(
    rent_summary |>  select(area_name, borough, mean_median_rent),
    by = c("area_name", "borough")
  ) |> 
  group_by(nta2020) |> 
  summarize(
    avg_asking_rent = mean(mean_median_rent),
    n_se_neighborhoods = n_distinct(area_name),
    match_types = str_c(sort(unique(match_type)), collapse = ", "),
    .groups = "drop"
  )

# Monthly average rents per NTA

rent_nta_monthly =
  rent_long |> 
  inner_join(
    se_nta_lookup,
    by = c("area_name", "borough"),
    relationship = "many-to-many"
  ) |> 
  group_by(nta2020, month_date = month) |> 
  summarize(
    avg_asking_rent = if (all(is.na(median_rent))) NA_real_ else mean(median_rent, na.rm = TRUE),
    .groups = "drop"
  )
```

**Sanity check:**

``` r
# NTA-months with no rent

no_rent = sum(is.na(rent_nta_monthly$avg_asking_rent)) 

# NTAs averaging 2+ StreetEasy neighbourhoods

count(rent_nta_period, n_se_neighborhoods) |> 
  knitr::kable(
    col.names = c("StreetEasy neighbourhoods per NTA", "Number of NTAs"),
    caption = "Number of StreetEasy neighbourhoods averaged to calculate each NTA's rent"
  )
```

| StreetEasy neighbourhoods per NTA | Number of NTAs |
|----------------------------------:|---------------:|
|                                 1 |            138 |
|                                 2 |             17 |
|                                 3 |              5 |
|                                 4 |              1 |

Number of StreetEasy neighbourhoods averaged to calculate each NTA’s
rent

There are 46 NTA-months with no rent data, which will stay as missing
rather than 0. There are 138 NTAs that use rent data from a single
StreetEasy neighborhood, while 17 NTAs average 2 neighborhoods, 5 NTAs
average 3 neighborhoods, and 1 NTA averages 4.

### 1.9 Calculating population by neighborhood

We need population by neighborhood to calculate complaints per 1,000
residents, so that neighborhoods with more people aren’t treated as
having worse rodent problems just because they have more residents to
report them. Population comes from the 2020–2024 American Community
Survey, which reports data by census tract. Because NTAs are built from
whole census tracts, tract populations can be added up to get each NTA’s
population.

What this code does:

1.  Reads NYC Planning’s 2020 Census Tracts file, which lists the NTA
    each census tract belongs to.
2.  Reads the ACS 2020–2024 census data, which gives the population of
    each census tract.
3.  Links the two by census tract code and adds up the population of all
    tracts within each NTA.

``` r
ct_nta =
  st_read("data/nyct2020wi_26d/nyct2020wi.shp", quiet = TRUE) |>
  janitor::clean_names() |> 
  st_drop_geometry() |> 
  transmute(geoid = as.character(geoid), nta2020)

acs_tract =
  st_read("data/acs_tract_2024.geojson", quiet = TRUE) |> 
  st_drop_geometry() |> 
  transmute(geoid = GEOID, population = populationE)

pop_nta =
  acs_tract |> 
  inner_join(ct_nta, by = "geoid") |> 
  group_by(nta2020) |> 
  summarize(
    population = sum(population, na.rm = TRUE),
    n_tracts = n(),
    .groups = "drop"
  ) |> 
  semi_join(nta_names, by = "nta2020")
```

## Part 2: Data preparation and consolidation

The summaries above each cover only part of what we need: complaints by
neighborhood, rent by neighborhood, and population by neighborhood. This
section consolidates this information into three datasets:

1.  **Period dataset:** one row per NTA for the whole study period. (for
    maps and rent vs. rodent scatterplot)
2.  **Monthly dataset:** one row per NTA per month. (for seasonal
    heatmap)
3.  **Annual dataset:** one row per NTA per year (to calculate borough
    trends)

Building all three datasets requires us to start from the full list of
197 residential NTAs instead of from the complaint summaries. This is
because an NTA with no complaints would not appear in a summary built
from complaints, and would disappear from the analysis instead of being
counted as zero.

### 2.1 Setting up the neighborhood list and study months

The code below:

1.  Keeps the 197 residential NTAs from the boundary file and calculates
    each one’s area in square miles. The shapefile uses feet, so the
    area comes out in square feet and is divided by 27,878,400 (the
    number of square feet in a square mile).
2.  Drops the geometry, keeping the NTA code, name, borough, and area as
    regular columns. Area is used later to calculate population density.
3.  Creates a list of the 34 months in the study period (January 2024 to
    October 2026), used to make sure every NTA has a row for every
    month.

``` r
nta_info = 
  nta_sf |>
  filter(nta_type == "0") |>
  mutate(area_sq_mi = as.numeric(st_area(geometry)) / 27878400) |> 
  st_drop_geometry() |>
  select(nta2020, nta_name, boro_name, area_sq_mi)

study_months = seq(study_start, floor_date(study_end, "month"), by = "month")
```

### 2.2 Building period dataset (one row per NTA)

The code below:

1.  Counts complaints and distinct buildings for each NTA over the whole
    study period.
2.  Joins these counts onto the full list of 197 NTAs and sets NTAs with
    no complaints to 0.
3.  Adds population and average asking rent from the earlier summaries.
4.  Calculates complaints per 1,000 residents, buildings with complaints
    per 1,000 residents, and population density (residents per square
    mile).
5.  Adds two flags instead of removing rows: `has_rent` (the NTA has
    rent data, which excludes Staten Island and a few others) and
    `small_pop` (fewer than 1,000 residents, where rates can be
    unstable). No NTA fell below 1,000 residents, so no NTAs were
    excluded for small population.

``` r
master_period = 
  nta_info |>
  left_join(
    rodent_nta |>
      group_by(nta2020) |>
      summarize(
        n_complaints = n(),
        n_buildings = n_distinct(bbl, na.rm = TRUE),
        .groups = "drop"
      ), 
    by = "nta2020"
  ) |>
  replace_na(list(n_complaints = 0, n_buildings = 0)) |>
  left_join(pop_nta, by = "nta2020") |>
  left_join(rent_nta_period, by = "nta2020") |>
  mutate(
    n_months            = length(study_months),
    complaints_per_1000 = n_complaints / population * 1000,
    bldgs_per_1000      = n_buildings / population * 1000,
    pop_density         = population / area_sq_mi,
    has_rent            = !is.na(avg_asking_rent),
    small_pop           = population < 1000
  )
```

### 2.3 Building monthly dataset (one row per NTA per month)

The code below:

1.  Creates every combination of NTA and study month (197 x 34 rows), so
    no month is missing for any NTA.
2.  Attaches the neighborhood name and borough.
3.  Counts complaints and distinct buildings for each NTA and month, and
    sets months with no complaints to 0.
4.  Adds the monthly average asking rent. Months with no rent data stay
    missing instead of being set to 0.
5.  Adds population and calculates the monthly complaints per 1,000
    residents. Population is a single value per NTA, so it does not
    change over the study period.
6.  Extracts year and month for the heatmap.

``` r
master_monthly = 
  expand_grid(nta2020 = nta_info$nta2020, month_date = study_months) |>
  left_join(nta_info |> select(nta2020, nta_name, boro_name), by = "nta2020") |>
  left_join(
    rodent_nta |>
      group_by(nta2020, month_date) |>
      summarize(
        n_complaints = n(),
        n_buildings = n_distinct(bbl, na.rm = TRUE),
        .groups = "drop"
      ), 
    by = c("nta2020", "month_date")
  ) |>
  replace_na(list(n_complaints = 0, n_buildings = 0)) |>
  left_join(rent_nta_monthly, by = c("nta2020", "month_date")) |>
  left_join(pop_nta |> select(nta2020, population), by = "nta2020") |>
  mutate(
    year  = year(month_date),
    month = month(month_date, label = TRUE), 
    complaints_per_1000 = n_complaints / population * 1000
  )
```

### 2.4 Building annual dataset (one row per NTA per year)

The annual dataset cannot be made by adding up the monthly one. A
building with complaints in several months would be counted several
times, so distinct buildings are recounted for each year directly from
the complaint data. 2026 only has 10 months (January to October), so
each year’s rate is also converted to a per-month rate that can be
compared fairly across years.

The code below:

1.  Counts complaints and distinct buildings for each NTA and year.
2.  Averages each NTA’s monthly rent within each year and records how
    many months had rent data. If a year has no rent data at all, the
    rent stays missing.
3.  Creates every combination of NTA and year (197 x 3 rows) and joins
    in the complaint, rent, and population information. NTA-years with
    no complaints are set to 0.
4.  Records how many months of data each year has (12 for 2024 and 2025,
    10 for 2026) and flags 2026 as a partial year.
5.  Calculates the annual complaints per 1,000 residents, and a monthly
    version (annual rate divided by number of months) so that 2026 can
    be compared with full years.

``` r
rodent_annual = 
  rodent_nta |>
  mutate(year = year(month_date)) |>
  group_by(nta2020, year) |>
  summarize(
    n_complaints = n(),
    n_buildings = n_distinct(bbl, na.rm = TRUE),
    .groups = "drop"
  )

rent_annual = 
  rent_nta_monthly |>
  mutate(year = year(month_date)) |>
  group_by(nta2020, year) |>
  summarize(
    n_rent_months   = sum(!is.na(avg_asking_rent)),
    avg_asking_rent = if (all(is.na(avg_asking_rent))) NA_real_
                      else mean(avg_asking_rent, na.rm = TRUE),
    .groups = "drop"
  )

master_annual = 
  expand_grid(nta2020 = nta_info$nta2020, year = unique(year(study_months))) |>
  left_join(nta_info |> select(nta2020, nta_name, boro_name), by = "nta2020") |>
  left_join(rodent_annual, by = c("nta2020", "year")) |>
  replace_na(list(n_complaints = 0, n_buildings = 0)) |>
  left_join(rent_annual, by = c("nta2020", "year")) |>
  left_join(pop_nta |> select(nta2020, population), by = "nta2020") |>
  mutate(
    n_months_in_year = if_else(year == year(study_end), month(study_end), 12L),
    partial_year = n_months_in_year < 12,
    complaints_per_1000 = n_complaints / population * 1000,
    monthly_rate_per_1000 = complaints_per_1000 / n_months_in_year
  )
```

### 2.5 Saving and loading master datasets as CSV files

``` r
# eval = FALSE: does not run when knitting as the data is already saved we do not need to run this chunk
# Master datasets are saved in `/data/clean`. No need for everyone to rerun. Load CSV file instead. 
# Included code to load csv files. 

dir.create("data/clean", showWarnings = FALSE, recursive = TRUE)

write_csv(master_period, "data/clean/master_period.csv")
write_csv(master_monthly, "data/clean/master_monthly.csv")
write_csv(master_annual, "data/clean/master_annual.csv")
```

``` r
master_period  = read_csv("data/clean/master_period.csv")
master_monthly = read_csv("data/clean/master_monthly.csv")
master_annual  = read_csv("data/clean/master_annual.csv")
```

``` r
master_sf = 
  st_read("data/nynta2020.shp", quiet = TRUE) |>
  janitor::clean_names() |>
  filter(nta_type == "0") |>
  select(nta2020) |>
  left_join(master_period, by = "nta2020")

stopifnot(nrow(master_sf) == 197)
```

### 2.6 Creating additional variables for visualizations

**Borough-level annual rates:**

The code below:

1.  Adds up complaints and population across all NTAs in each borough
    and year.
2.  Calculates each borough’s rate from those totals (total complaints ÷
    total population x 1,000). This is better than averaging the NTA
    rates, which would give a small NTA the same weight as a large one.
3.  Calculates the monthly version of the rate so the partial year 2026
    can be compared with 2024 and 2025.

This dataset is used for the borough trend plot.

``` r
borough_annual = 
  master_annual |>
  group_by(boro_name, year, n_months_in_year) |>
  summarize(
    n_complaints = sum(n_complaints),
    population   = sum(population, na.rm = TRUE),
    .groups = "drop"
  ) |>
  mutate(
    complaints_per_1000   = n_complaints / population * 1000,
    monthly_rate_per_1000 = complaints_per_1000 / n_months_in_year
  )
```

**Selecting NTAs for the rent comparison:**

The rent vs. rodent analysis can only use NTAs that have both rent and
population data. This leaves out Staten Island and the other NTAs with
no matching StreetEasy neighborhood. The maps and descriptive plots
still use all 197 NTAs.

``` r
analysis_period = 
  master_period |>
  filter(has_rent, !is.na(population), population > 0)
```

**Sanity check:**

``` r
stopifnot(                                               # Stops document from knitting if any of these are false:
  nrow(master_period)  == 197,                           # Period dataset has 197 rows, 1 per residential NTA. 
  nrow(master_monthly) == 197 * length(study_months),    # Monthly dataset has 197 x 34 rows (no missing NTA-month)
  nrow(master_annual)  == 197 * 3,                       # Annual dataset has 197 x 3 rows (no missing NTA-year)
  sum(master_period$n_complaints) == nrow(rodent_nta),   # Complaint total in period data = # of complaints in clean data
  sum(master_annual$n_complaints) == nrow(rodent_nta)    # Complaint total in annual data = # of complaints in clean data
)

sum(master_period$population, na.rm = TRUE)              # Check total population should be around 8.3-8.5 million
```

    ## [1] 8475754

``` r
count(master_period, boro_name, has_rent) |>             # Check which NTAs have rent data by borough
  as_tibble() |>
  print(n = Inf)
```

    ## # A tibble: 9 × 3
    ##   boro_name     has_rent     n
    ##   <chr>         <lgl>    <int>
    ## 1 Bronx         FALSE        7
    ## 2 Bronx         TRUE        30
    ## 3 Brooklyn      FALSE        7
    ## 4 Brooklyn      TRUE        46
    ## 5 Manhattan     FALSE        2
    ## 6 Manhattan     TRUE        30
    ## 7 Queens        FALSE        4
    ## 8 Queens        TRUE        55
    ## 9 Staten Island FALSE       16

``` r
master_period |>                                         # Check which NTAs have missing, zero, or very small populations
  filter(is.na(population) | population == 0 | small_pop) |>
  select(nta_name, boro_name, population, n_complaints) |>
  as_tibble() |>
  print(n = Inf)
```

    ## # A tibble: 0 × 4
    ## # ℹ 4 variables: nta_name <chr>, boro_name <chr>, population <dbl>,
    ## #   n_complaints <dbl>

``` r
master_period |>                                         # Check 10 NTAs with highest complaint rates
  slice_max(complaints_per_1000, n = 10) |>
  select(nta_name, boro_name, n_complaints, population, complaints_per_1000)
```

    ## # A tibble: 10 × 5
    ##    nta_name                boro_name n_complaints population complaints_per_1000
    ##    <chr>                   <chr>            <dbl>      <dbl>               <dbl>
    ##  1 East Harlem (North)     Manhattan         3825      63246                60.5
    ##  2 Highbridge              Bronx             1014      30812                32.9
    ##  3 Harlem (South)          Manhattan         1318      48446                27.2
    ##  4 Flatbush (West)-Ditmas… Brooklyn           861      39803                21.6
    ##  5 Bushwick (West)         Brooklyn          1120      52698                21.3
    ##  6 Crown Heights (North)   Brooklyn          1797      85819                20.9
    ##  7 Astoria (Central)       Queens             998      48044                20.8
    ##  8 Bedford-Stuyvesant (Ea… Brooklyn          1836      92769                19.8
    ##  9 Flatbush                Brooklyn          1295      65759                19.7
    ## 10 Clinton Hill            Brooklyn           572      29205                19.6

**Sanity check:**

``` r
stopifnot(isTRUE(all.equal(master_period$pop_density, master_period$population / master_period$area_sq_mi)))

master_period |>
  arrange(desc(pop_density)) |>
  select(nta_name, boro_name, population, area_sq_mi, pop_density) |>
  as_tibble() |>
  print(n = 5)
```

    ## # A tibble: 197 × 5
    ##   nta_name                           boro_name population area_sq_mi pop_density
    ##   <chr>                              <chr>          <dbl>      <dbl>       <dbl>
    ## 1 Upper East Side-Yorkville          Manhattan      78549      0.489     160486.
    ## 2 Upper West Side-Lincoln Square     Manhattan      69909      0.567     123372.
    ## 3 Fordham Heights                    Bronx          30863      0.265     116602.
    ## 4 Upper West Side (Central)          Manhattan     101153      0.911     110976.
    ## 5 Stuyvesant Town-Peter Cooper Vill… Manhattan      22040      0.200     110202.
    ## # ℹ 192 more rows

``` r
master_period |>
  arrange(pop_density) |>
  select(nta_name, boro_name, population, area_sq_mi, pop_density) |>
  as_tibble() |>
  print(n = 5)
```

    ## # A tibble: 197 × 5
    ##   nta_name                           boro_name population area_sq_mi pop_density
    ##   <chr>                              <chr>          <dbl>      <dbl>       <dbl>
    ## 1 Tottenville-Charleston             Staten I…      17425       4.55       3832.
    ## 2 Todt Hill-Emerson Hill-Lighthouse… Staten I…      33910       6.68       5074.
    ## 3 New Springville-Willowbrook-Bulls… Staten I…      42601       7.51       5672.
    ## 4 Annadale-Huguenot-Prince's Bay-Wo… Staten I…      42159       6.47       6514.
    ## 5 Hunts Point                        Bronx          14219       1.62       8802.
    ## # ℹ 192 more rows

``` r
summary(master_period$pop_density)
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    3832   25809   41064   47055   65828  160486

## Part 3: Data visualizations

### 3.1 Scatterplot

``` r
# Data for the rent vs. rodent plot:
# NTAs with rent data and at least 1,000 residents.
# (In practice no NTA with rent data falls below 1,000, so all 161 are kept.)
scatter_data = 
  master_period |>
  filter(has_rent, !is.na(population), population >= 1000)

ggplot(scatter_data, aes(x = avg_asking_rent, y = complaints_per_1000)) +
  geom_point(aes(color = boro_name), alpha = 0.7) +   # color points by borough
  geom_smooth(method = "lm", color = "black") +       # one overall trend line with confidence band
  scale_x_continuous(labels = scales::dollar) +
  labs(
    title = "Rodent complaint rates vs. median asking rent, by NTA",
    x = "Average median asking rent (Jan 2024 - Oct 2026)",
    y = "Rodent complaints per 1,000 residents",
    color = "Borough"
  ) +
  geom_text(
    data = scatter_data |>
      filter(complaints_per_1000 > 30 | avg_asking_rent > 8000) |>
      mutate(label_hjust = if_else(avg_asking_rent > 8000, 1, 0.5)),  # right-align the label for the far-right point
    aes(label = nta_name, hjust = label_hjust),
    size = 3, vjust = -0.8
  ) +
  theme_minimal()
```

![](p8105_final_proj_files/figure-gfm/viz4_scatter-1.png)<!-- -->

Each point is one NTA (n = 161). Reported rodent complaint rates show no
clear relationship with average asking rent (Spearman rho = 0.10, p =
0.19). Rates vary widely at every rent level. The three labeled NTAs
(East Harlem (North), Highbridge, Tribeca-Civic Center) have the most
extreme values; results were similar without them. Vertical stacks of
points are NTAs that share one StreetEasy rent value.

``` r
# Spearman correlation (rank-based, so it doesn't assume a straight-line relationship).
# exact = FALSE because several NTAs share the same rent value (tied ranks).
cor.test(
  scatter_data$avg_asking_rent,
  scatter_data$complaints_per_1000,
  method = "spearman",
  exact = FALSE
)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  scatter_data$avg_asking_rent and scatter_data$complaints_per_1000
    ## S = 623641, p-value = 0.192
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.1033452

``` r
# Sensitivity check: does the Spearman result change without the three most extreme NTAs?
scatter_trimmed = 
  scatter_data |>
  filter(complaints_per_1000 <= 30, avg_asking_rent <= 8000)

cor.test(
  scatter_trimmed$avg_asking_rent,
  scatter_trimmed$complaints_per_1000,
  method = "spearman",
  exact = FALSE
)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  scatter_trimmed$avg_asking_rent and scatter_trimmed$complaints_per_1000
    ## S = 567170, p-value = 0.08561
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.1371998

``` r
# Linear model: complaint rate vs. rent, adjusting for borough and density.
# log() is used for rent and density because both are right-skewed.
# The Bronx is the reference borough, so borough coefficients compare each borough to the Bronx.

model_lm = lm(
  complaints_per_1000 ~ log(avg_asking_rent) + boro_name + log(pop_density),
  data = scatter_data
)

summary(model_lm)
```

    ## 
    ## Call:
    ## lm(formula = complaints_per_1000 ~ log(avg_asking_rent) + boro_name + 
    ##     log(pop_density), data = scatter_data)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -10.146  -3.668  -1.061   2.192  49.192 
    ## 
    ## Coefficients:
    ##                      Estimate Std. Error t value Pr(>|t|)   
    ## (Intercept)             1.594     26.682   0.060   0.9524   
    ## log(avg_asking_rent)   -3.776      2.786  -1.356   0.1772   
    ## boro_nameBrooklyn       1.471      1.684   0.874   0.3837   
    ## boro_nameManhattan      1.271      2.440   0.521   0.6033   
    ## boro_nameQueens        -2.050      1.621  -1.265   0.2078   
    ## log(pop_density)        3.480      1.170   2.975   0.0034 **
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 6.509 on 155 degrees of freedom
    ## Multiple R-squared:  0.1777, Adjusted R-squared:  0.1511 
    ## F-statistic: 6.698 on 5 and 155 DF,  p-value: 1.119e-05

``` r
# Same model without the three most extreme NTAs, as a sensitivity check.
model_lm_trimmed = lm(
  complaints_per_1000 ~ log(avg_asking_rent) + boro_name + log(pop_density),
  data = scatter_trimmed
)

summary(model_lm_trimmed)
```

    ## 
    ## Call:
    ## lm(formula = complaints_per_1000 ~ log(avg_asking_rent) + boro_name + 
    ##     log(pop_density), data = scatter_trimmed)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -9.4778 -3.2995 -0.7468  2.3457 17.7920 
    ## 
    ## Coefficients:
    ##                      Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)          -36.1490    20.3184  -1.779   0.0772 .  
    ## log(avg_asking_rent)   0.7144     2.1696   0.329   0.7424    
    ## boro_nameBrooklyn      1.0971     1.2570   0.873   0.3841    
    ## boro_nameManhattan    -2.0988     1.8412  -1.140   0.2561    
    ## boro_nameQueens       -1.6761     1.1989  -1.398   0.1641    
    ## log(pop_density)       3.6587     0.8617   4.246 3.78e-05 ***
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 4.772 on 152 degrees of freedom
    ## Multiple R-squared:  0.2447, Adjusted R-squared:  0.2199 
    ## F-statistic:  9.85 on 5 and 152 DF,  p-value: 3.572e-08

``` r
rent_term = "log(avg_asking_rent)"

broom::tidy(model_lm, conf.int = TRUE) |>
  filter(term == rent_term) |>
  transmute(
    term,
    per_doubling_of_rent = estimate * log(2),
    ci_low = conf.low   * log(2),
    ci_high = conf.high * log(2),
    p.value
  )
```

    ## # A tibble: 1 × 5
    ##   term                 per_doubling_of_rent ci_low ci_high p.value
    ##   <chr>                               <dbl>  <dbl>   <dbl>   <dbl>
    ## 1 log(avg_asking_rent)                -2.62  -6.43    1.20   0.177

``` r
# Sensitivity check: drop the 50 NTAs that share a rent value with another NTA.
scatter_unshared = 
  scatter_data |>
  left_join(shared_rent_ntas, by = "nta2020") |>
  filter(is.na(shared_rent))

nrow(scatter_unshared)   # should be 111 (161 - 50)
```

    ## [1] 111

``` r
cor.test(
  scatter_unshared$avg_asking_rent,
  scatter_unshared$complaints_per_1000,
  method = "spearman",
  exact = FALSE
)
```

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  scatter_unshared$avg_asking_rent and scatter_unshared$complaints_per_1000
    ## S = 230306, p-value = 0.9132
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##         rho 
    ## -0.01046859

``` r
summary(lm(
  complaints_per_1000 ~ log(avg_asking_rent) + boro_name + log(pop_density),
  data = scatter_unshared
))
```

    ## 
    ## Call:
    ## lm(formula = complaints_per_1000 ~ log(avg_asking_rent) + boro_name + 
    ##     log(pop_density), data = scatter_unshared)
    ## 
    ## Residuals:
    ##     Min      1Q  Median      3Q     Max 
    ## -9.1680 -2.7156 -0.7953  1.4056 21.7669 
    ## 
    ## Coefficients:
    ##                        Estimate Std. Error t value Pr(>|t|)   
    ## (Intercept)          -15.699334  22.735975  -0.691  0.49140   
    ## log(avg_asking_rent)  -0.619326   2.366588  -0.262  0.79407   
    ## boro_nameBrooklyn     -0.005702   1.520394  -0.004  0.99701   
    ## boro_nameManhattan    -4.062371   2.282481  -1.780  0.07800 . 
    ## boro_nameQueens       -3.707801   1.328091  -2.792  0.00623 **
    ## log(pop_density)       2.850502   1.009239   2.824  0.00567 **
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 4.813 on 105 degrees of freedom
    ## Multiple R-squared:  0.2483, Adjusted R-squared:  0.2126 
    ## F-statistic: 6.938 on 5 and 105 DF,  p-value: 1.235e-05

``` r
# Main Spearman result
sp_main = cor.test(
  scatter_data$avg_asking_rent, scatter_data$complaints_per_1000,
  method = "spearman", exact = FALSE
)

# Spearman without the extreme NTAs
sp_trim = cor.test(
  scatter_trimmed$avg_asking_rent, scatter_trimmed$complaints_per_1000,
  method = "spearman", exact = FALSE
)

# Spearman without shared-rent NTAs
sp_unshared = cor.test(
  scatter_unshared$avg_asking_rent, scatter_unshared$complaints_per_1000,
  method = "spearman", exact = FALSE
)

model_unshared = lm(
  complaints_per_1000 ~ log(avg_asking_rent) + boro_name + log(pop_density),
  data = scatter_unshared
)

# Counts used in the text
n_scatter  = nrow(scatter_data)
n_unshared = nrow(scatter_unshared)
n_shared   = n_scatter - n_unshared

# East Harlem NTAs
eh = scatter_data |> filter(str_detect(nta_name, "East Harlem"))

# Which NTAs get labeled on the scatterplot?
scatter_data |>
  filter(complaints_per_1000 > 30 | avg_asking_rent > 8000) |>
  select(nta_name, boro_name, avg_asking_rent, complaints_per_1000) |>
  as_tibble() |>
  print()
```

    ## # A tibble: 3 × 4
    ##   nta_name             boro_name avg_asking_rent complaints_per_1000
    ##   <chr>                <chr>               <dbl>               <dbl>
    ## 1 Highbridge           Bronx               2264.               32.9 
    ## 2 Tribeca-Civic Center Manhattan           8892.                1.20
    ## 3 East Harlem (North)  Manhattan           3036.               60.5

``` r
# Helper for formatting p-values
fmt_p = function(p) scales::pvalue(p, accuracy = 0.01)
```

``` r
# Do the two East Harlem NTAs share a rent value, and how do their complaint rates compare?
scatter_data |>
  filter(str_detect(nta_name, "East Harlem")) |>
  select(nta_name, avg_asking_rent, n_complaints, population, complaints_per_1000) |>
  as.data.frame()
```

    ##              nta_name avg_asking_rent n_complaints population
    ## 1 East Harlem (South)        3035.853          477      61875
    ## 2 East Harlem (North)        3035.853         3825      63246
    ##   complaints_per_1000
    ## 1            7.709091
    ## 2           60.478133

### 3.2 Viz 1

``` r
descriptor_counts =
  rodent_nta |>
  distinct(unique_key, .keep_all = TRUE) |>
  count(descriptor, name = "n") |>
  mutate(
    pct = n / sum(n),
    descriptor = fct_reorder(descriptor, n)     # Most frequent at the top
  )

ggplot(descriptor_counts, aes(x = n, y = descriptor)) +
  geom_col(fill = "pink", width = 0.7) +
  geom_text(
    aes(label = str_c(scales::comma(n), " (", scales::percent(pct, accuracy = 0.1), ")")),
    hjust = -0.05, size = 3.5
  ) +
  scale_x_continuous(
    labels = scales::comma,
    expand = expansion(mult = c(0, 0.3))        # Add room for labels
  ) +
  labs(
    title = "What are New Yorkers reporting?", 
    subtitle = "Residential rodent complaints to 311, Jan 2024 - Oct 2026",
    x = "Number of distinct 311 complaints",
    y = NULL, 
    caption = "Each bar counts distinct 311 service requests. These are reports, not a count of rats." 
  ) +
  theme_minimal()
```

![](p8105_final_proj_files/figure-gfm/viz1-1.png)<!-- -->

Rat sightings make up nearly two-thirds (63.0%) of the 72,258
residential rodent complaints to 311 between January 2024 and October
2026. Conditions attracting rodents (19.9%) and signs of rodents (12.4%)
follow; mouse sightings are rare (4.7%). Each bar counts district 311
service requests, which are reports from residents, not a count of rats.

### 3.3 Viz 2

``` r
heatmap_data = 
  master_monthly |>
  mutate(month_date = as_date(month_date)) |>
  group_by(month_date) |>
  summarize(n_complaints = sum(n_complaints), .groups = "drop") |>
  mutate(
    year  = year(month_date),
    month = month(month_date, label = TRUE)
  ) |>
  complete(year = 2024:2026, month = month(1:12, label = TRUE)) |>     # Adds Nov/Dec 2026 as NA
  mutate(
    year = factor(year),
    text_color = if_else(!is.na(n_complaints) & n_complaints > median(n_complaints, na.rm = TRUE),
                        "hotpink", "black")
  )

ggplot(heatmap_data, aes(x = month, y = year, fill = n_complaints)) +
  geom_tile(color = "pink", linewidth = 0.8) +
  geom_text(aes(label = scales::comma(n_complaints)), color = "grey40", size = 3, na.rm = TRUE) +
  scale_fill_gradient(
    low = "white", high = "pink",
    na.value = "grey", labels = scales::comma,
    name = "Complaints"
  ) +
  scale_y_discrete(limits = rev) + 
  labs(
    title = "When are rats being reported?",
    subtitle = "Citywide residential rodent complaints by month",
    x = NULL, y = NULL,
    caption = "Grey = outside the study period (data ends Oct 2026)."
  ) + 
  coord_fixed(ratio = 1) +
  theme_minimal() +
  theme(panel.grid = element_blank())
```

![](p8105_final_proj_files/figure-gfm/viz2-1.png)<!-- -->

``` r
heatmap_data |> arrange(desc(n_complaints)) |> head(5)
```

    ## # A tibble: 5 × 5
    ##   year  month month_date n_complaints text_color
    ##   <fct> <ord> <date>            <dbl> <chr>     
    ## 1 2024  Jul   2024-07-01         3197 hotpink   
    ## 2 2024  May   2024-05-01         3106 hotpink   
    ## 3 2024  Aug   2024-08-01         2992 hotpink   
    ## 4 2024  Jun   2024-06-01         2954 hotpink   
    ## 5 2024  Sep   2024-09-01         2903 hotpink

``` r
heatmap_data |> filter(year != 2026) |> group_by(month) |> summarize(mean = mean(n_complaints))
```

    ## # A tibble: 12 × 2
    ##    month  mean
    ##    <ord> <dbl>
    ##  1 Jan   1962.
    ##  2 Feb   1884 
    ##  3 Mar   2210.
    ##  4 Apr   2500.
    ##  5 May   2846.
    ##  6 Jun   2886.
    ##  7 Jul   2990 
    ##  8 Aug   2791 
    ##  9 Sep   2506 
    ## 10 Oct   1944.
    ## 11 Nov   1462 
    ## 12 Dec   1206

### 3.4 Viz 3

``` r
q = quantile(master_sf$complaints_per_1000, probs = seq(0, 1, 0.2), na.rm = TRUE)

bin_labels = str_c(round(q[-6], 1), " - ", round(q[-1], 1))

map_data = 
  master_sf |>
  mutate(
    rate_bin = cut(complaints_per_1000, breaks = q, labels = bin_labels, include.lowest = TRUE)
  )

ggplot() +
  geom_sf(data = nta_sf, fill = "grey75", color = NA) +
  geom_sf(data = map_data, aes(fill = rate_bin), color = "white", linewidth = 0.15) +
  scale_fill_brewer(palette = "RdPu", name = "Complaints per\n1,000 residents") +
    labs(
    title = "Where are rodent complaints concentrated?",
    subtitle = "Residential rodent complaints to 311 per 1,000 residents, Jan 2024 - Oct 2026",
    caption = "Grey areas are parks, cemeteries, airports, and other non-residential areas.\nRates reflect resident reports, not the number of rats."
  ) +
  theme_void() +
  theme(plot.caption = element_text(hjust = 0))
```

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->
This map shows residential rodent complaints to 311 per 1,000 residents
in each of NYC’s 197 residential neighborhoods (NTAs) from January 2024
to October 2026. Neighborhoods are grouped into five equal-sized groups
by complaint rate, each colour represents 20% of neighborhoods, the
darkest colour marks the 20% with the highest rates.The highest rates
are concentrated in north and central Brooklyn, upper Manhattan, the
southwest Bronx, and Staten Island’s north shore, while the lowest are
mostly in eastern Queens and southern Staten Island. Grey areas are
parks, cemeteries, airports, and other non-residential areas.

### 3.5 Viz 4

``` r
borough_monthly = 
  master_monthly |> 
  mutate(month_date = as_date(month_date)) |> 
  group_by(boro_name, month_date) |> 
  summarize(
    n_complaints = sum(n_complaints),
    population   = sum(population, na.rm = TRUE),
    .groups = "drop"
  ) |> 
  mutate(complaints_per_1000 = n_complaints / population * 1000)

ggplot(borough_monthly, aes(x = month_date, y = complaints_per_1000, color = boro_name)) +
  geom_line(linewidth = 0.8) +
  scale_x_date(
    date_breaks = "6 months", date_labels = "%b %Y",
    expand = expansion(mult = c(0.01, 0.04))
  ) +
  scale_color_manual(
    values = c(
      "Bronx"         = "#E69F00",
      "Brooklyn"      = "#0072B2",
      "Manhattan"     = "#CC79A7",
      "Queens"        = "#009E73",
      "Staten Island" = "#999999"
    ),
    name = NULL
  ) +
  labs(
    title = "How does the problem differ across boroughs?",
    subtitle = "Monthly residential rodent complaints per 1,000 residents, Jan 2024 - Oct 2026",
    x = NULL,
    y = "Complaints per 1,000 residents"
  ) +
  theme_minimal() +
  theme(legend.position = "bottom")
```

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

### 3.5 Viz 5

``` r
medians_df = 
  master_period |> 
  filter(has_rent) |> 
  summarize(
    rent_med = median(avg_asking_rent),
    rate_med = median(complaints_per_1000)
  )

biv_sf = 
  master_sf |> 
  mutate(
    high_rent = avg_asking_rent >= pull(medians_df, rent_med),
    high_rate = complaints_per_1000 >= pull(medians_df, rate_med),
    biv_class = case_when(
      !has_rent              ~ "No rent data",
      !high_rent & !high_rate ~ "Lower rent, fewer complaints",
      high_rent  & !high_rate ~ "Higher rent, fewer complaints",
      !high_rent & high_rate  ~ "Lower rent, more complaints",
      high_rent  & high_rate  ~ "Higher rent, more complaints"
    ),
    biv_class = fct_relevel(
      biv_class,
      "Lower rent, fewer complaints",
      "Higher rent, fewer complaints",
      "Lower rent, more complaints",
      "Higher rent, more complaints",
      "No rent data"
    )
  )

biv_sf |> 
  ggplot() + 
  geom_sf(data = nta_sf, fill = "grey75", color = NA) + 
  geom_sf(aes(fill = biv_class), color = "white", linewidth = 0.15) + 
  scale_fill_manual(
    values = c(
      "Lower rent, fewer complaints"  = "#f2e6b1",
      "Higher rent, fewer complaints" = "#5ac8c8",
      "Lower rent, more complaints"   = "#be64ac",
      "Higher rent, more complaints"  = "#3b4994",
      "No rent data"                  = "grey95"
    ),
    name = NULL
  ) + 
  labs(
    title = "What does the relationship look like on the map?",
    subtitle = "Rent and rodent complaint rates by NTA, Jan 2024 - Oct 2026",
    caption = "Higher/lower = above/below the median of NTAs with rent data.\nDarker grey = parks, cemeteries, airports, and other non-residential areas."
  ) + 
  theme_void() + 
  theme(plot.caption = element_text(hjust = 0))
```

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

### Main interaction map illustrating average rent and rat activity

``` r
rate_map_int = 
  ggplot() +
  geom_sf(data = nta_sf, fill = "grey75", color = NA) +
  geom_sf(
    data = map_data,
    aes(
      fill = rate_bin,
      text = str_c(
        nta_name, "<br>",
        boro_name, "<br>",
        "Complaints per 1,000 residents: ", round(complaints_per_1000, 1), "<br>",
        "Average asking rent: ",
        if_else(has_rent, scales::dollar(avg_asking_rent, accuracy = 1), "No rent data")
      )
    ),
    color = "white", linewidth = 0.15
  ) +
  scale_fill_brewer(palette = "RdPu", name = "Complaints per\n1,000 residents") +
  theme_void()

plotly::ggplotly(rate_map_int, tooltip = "text")
```

``` r
rent_q = 
  master_sf |> 
  filter(has_rent) |> 
  pull(avg_asking_rent) |> 
  quantile(probs = seq(0, 1, 0.2))

rent_labels = str_c(
  scales::dollar(rent_q[-6], accuracy = 1), " - ",
  scales::dollar(rent_q[-1], accuracy = 1)
)

rent_rat_sf = 
  master_sf |> 
  mutate(
    rent_bin = cut(avg_asking_rent, breaks = rent_q, labels = rent_labels, include.lowest = TRUE),
    rent_bin = fct_na_value_to_level(rent_bin, level = "No rent data")
  )

rat_points = 
  rent_rat_sf |> 
  st_point_on_surface()
```

    ## Warning: st_point_on_surface assumes attributes are constant over geometries

``` r
ggplot() + 
  geom_sf(data = nta_sf, fill = "grey75", color = NA) + 
  geom_sf(data = rent_rat_sf, aes(fill = rent_bin), color = "white", linewidth = 0.15) + 
  geom_sf(
    data = rat_points,
    aes(size = complaints_per_1000),
    shape = 21, fill = "#e7298a", color = "white", alpha = 0.8, stroke = 0.3
  ) + 
  scale_fill_manual(
    values = c(
      setNames(scales::brewer_pal(palette = "Blues")(5), rent_labels),
      "No rent data" = "grey95"
    ),
    name = "Average asking rent"
  ) + 
  scale_size_area(
    max_size = 5,
    breaks = c(5, 10, 20, 40),
    name = "Complaints per\n1,000 residents"
  ) + 
  labs(
    title = "Rent and rodent complaints by neighborhood",
    subtitle = "Average asking rent (shading) and complaint rate (circles), Jan 2024 - Oct 2026",
    caption = "Larger circles = higher complaint rates. Darker grey = parks, cemeteries, airports, and other non-residential areas."
  ) + 
  theme_void() + 
  theme(plot.caption = element_text(hjust = 0))
```

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->
