p8105_final_proj
================
di2251, msj2167, sr4354, & abj2136
2026-12-02

# Data acquisition, cleaning, and preparation:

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
     # Filters included when downloading data:
     # (a) restricted created dates to Jan 2024 - Dec 2026
     # (b) restricted location types to 1-2 family dwelling, 1-2 family mixed-use building, 3+ family apt. building, 3+ family mixed-use building
     # (c) restricted problem type to rodent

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
nta_sf = 
  st_read("data/nynta2020.shp", quiet = TRUE) |>
  janitor::clean_names()
```

## Download census data

``` r
# Download ACS 2020–2024 tract data (ONLY needs one person to use a key and save the datafile)
# eval = FALSE: does not run when knitting as the data is already saved we do not need to run this chunk
# This chunk is for documenting our analysis 

library(tidycensus)

acs_tract = get_acs(
  geography = "tract",
  variables = c(
    median_rent = "B25064_001",     # median gross rent ($), used for the optional rent check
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

## Cleaning the 311 Rodent Data

The code below:

1.  Standardizes the column names to snake_case.
2.  Renames the two recently relabeled 311 columns back to
    complaint_type and descriptor.
3.  Drops columns that are entirely empty, such as taxi, bridge, and
    vehicle fields.
4.  Converts complaint dates from text to date-times and extracts year
    and month.
5.  Removes 58 complaints without coordinates, since they can’t be
    mapped or assigned to a neighbourhood.
6.  Keeps the four complaint categories used in the analysis and drops
    the single “Rodent Bite” record.
7.  Restricts the data to January 2024–October 2026, the months shared
    by the 311 and StreetEasy data.

``` r
study_start = ymd("2024-01-01")
study_end   = ymd("2026-10-31")

rodent_clean = 
  rodent_df |>
  janitor::clean_names() |>
  rename(
    complaint_type = problem_formerly_complaint_type,
    descriptor = problem_detail_formerly_descriptor
  ) |>
  select(where(~ !all(is.na(.x)))) |>
  mutate(
    created_date = mdy_hms(created_date),
    year = year(created_date),
    month = month(created_date, label = TRUE)
  ) |>
  filter(!is.na(latitude), !is.na(longitude)) |>
  filter(
    descriptor %in% c(
      "Rat Sighting",
      "Signs of Rodents",
      "Condition Attracting Rodents",
      "Mouse Sighting"
    )
  ) |>
  filter(
    as_date(created_date) >= study_start,
    as_date(created_date) <= study_end
  )
```

## Cleaning the StreetEasy rent data

The code below:

1.  Keeps neighborhood-level rows only. The file also contains 5 borough
    rows and 1 citywide row.
2.  Reshapes the data from wide (one column per month) to long (one row
    per neighbourhood per month).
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
  filter(area_type == "neighborhood") |>
  pivot_longer(
    cols = starts_with("x"),
    names_to = "month",
    names_prefix = "x",
    values_to = "median_rent"
  ) |>
  mutate(month = ym(str_replace(month, "_", "-"))) |>
  filter(month >= study_start, month <= study_end)

rent_summary = 
  rent_long |>
  group_by(area_name, borough) |>
  summarize(
    mean_median_rent = mean(median_rent, na.rm = TRUE),
    n_months = sum(!is.na(median_rent)),
    .groups = "drop"
  ) |>
  mutate(reliable_rent = n_months >= 12)
```

## Assigning complaints to neighborhoods

The code below:

1.  Converts each complaint into a map point using its longitude and
    latitude (standard GPS coordinates, CRS 4326).
2.  Transforms the points to the NTA shapefile’s coordinate system (NY
    State Plane, in feet), so points and polygons line up.
3.  Assigns each complaint to the NTA polygon it falls inside, attaching
    the NTA code, name, borough, and type.
4.  Drops the point geometry, keeping the NTA information as regular
    columns.
5.  Keeps complaints in residential NTAs only. Parks, cemeteries, and
    airports have no rent to compare against, and they account for 28
    complaints.

``` r
rodent_nta = 
  rodent_clean |>
  st_as_sf(coords = c("longitude", "latitude"), crs = 4326, remove = FALSE) |>
  st_transform(st_crs(nta_sf)) |>
  st_join(
    nta_sf |> select(nta2020, nta_name, boro_name, nta_type),
    join = st_within
  ) |>
  st_drop_geometry() |>
  filter(nta_type == "0")
```

## Linking StreetEasy neighborhoods to NTAs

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

## Looking into which NTA’s have no rent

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
is excluded from the rent comparison

## Summarizing rodent complaints by neighborhood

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
    rather than by adding up the category totals. 4.Counts complaints
    and distinct buildings for each NTA in each of the 34 study months.
    Months with no complaints are recorded as 0. Used for the seasonal
    and borough trend analyses.

``` r
rodent_nta =
  rodent_nta |> 
  mutate(month_date = floor_date(as_date(created_date), "month"))

# complaints by category for the whole period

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

# total complaints for the whole period

rats_period =
  rodent_nta |> 
  group_by(nta2020, nta_name, boro_name) |> 
  summarize(
    n_complaints = n(),
    n_buildings = n_distinct(bbl, na.rm = TRUE),
    .groups = "drop"
  )

# total complaints monthly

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

## Summarizing rent by neighborhood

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

Quick checks:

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

## Calculating population by neighborhood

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

## Building master datasets

The summaries above each cover only part of what we need: complaints by
neighborhood, rent by neighborhood, and population by neighborhood. This
section consolidates this information into three datasets:

1.  **Period dataset:** One row per NTA for the whole study period.
    (Used for maps and rent vs. rodent scatterplot)
2.  **Monthly dataset:** One row per NTA per month. (Used for seasonal
    heatmap)
3.  **Annual dataset:** One row per NTA per year. (Used to calculate
    borough trends)

Building all three datasets requires us to start from the full list of
197 residential NTAs instead of from the complaint summaries. This is
because an NTA with no complaints would not appear in a summary built
from complaints, and would disappear from the analysis instead of being
counted as zero.

### Setting up the neighborhood list and study months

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
  mutate(area_sq_mi = as.numeric(st_area(geometry)) / 2787400) |> 
  st_drop_geometry() |>
  select(nta2020, nta_name, boro_name, area_sq_mi)

study_months = seq(study_start, floor_date(study_end, "month"), by = "month")
```

### Period dataset (one row per NTA)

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
    unstable). We decided whether to exclude these later, after looking
    at them.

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

### Monthly dataset (one row per NTA per month)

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
