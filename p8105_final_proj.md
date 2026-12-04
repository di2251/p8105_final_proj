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
nta_sf = 
  st_read("data/nynta2020.shp", quiet = TRUE) |>
  janitor::clean_names()
```

# DOWNLOAD CENSUS DATA

``` r
# Download ACS 2020–2024 tract data (ONLY needs one person to use a key and save the datafile)
# eval = FALSE: does not run when knitting as the data is already saved we do not need to run this chunk
# This chunk is for documenting our analysis 
library(tidycensus)

acs_tract = get_acs(
  geography = "tract",
  variables = c(
    median_rent = "B25064_001",   # median gross rent ($), used for the optional rent check
    renter_hh   = "B25003_003",   # renter-occupied households
    population  = "B01003_001"    # total population (per-capita rates)
  ),
  state = "NY",
  county = c("Bronx", "Kings", "New York", "Queens", "Richmond"),
  year = 2024,
  output = "wide",
  geometry = TRUE
)

st_write(acs_tract, "data/acs_tract_2024.geojson", delete_dsn = TRUE)
```

# Cleaning the 311 Rodent Data

The code below:

1.  Standardizes the column names to snake_case.
2.  Renames the two recently relabelled 311 columns back to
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

# Cleaning the StreetEasy rent data

The code below: 1. Keeps neighbourhood-level rows only. The file also
contains 5 borough rows and 1 citywide row. 2. Reshapes the data from
wide (one column per month) to long (one row per neighbourhood per
month). 3. Converts the month labels to dates. 4. Restricts the data to
the same study period as the 311 data (January 2024–October 2026). 5.
Summarizes each neighbourhood’s rent as the average of its monthly
median asking rents, and records how many months had data. 6. Flags
neighbourhoods with at least 12 months of data as reliable. Averages
based on fewer months are unstable, and 4 neighbourhoods fall below this
cutoff.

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

# Assigning complaints to neighbourhoods

The code below: 1. Converts each complaint into a map point using its
longitude and latitude (standard GPS coordinates, CRS 4326). 2.
Transforms the points to the NTA shapefile’s coordinate system (NY State
Plane, in feet), so points and polygons line up. 3. Assigns each
complaint to the NTA polygon it falls inside, attaching the NTA code,
name, borough, and type. 4. Drops the point geometry, keeping the NTA
information as regular columns. 5. Keeps complaints in residential NTAs
only. Parks, cemeteries, and airports have no rent to compare against,
and they account for 28 complaints.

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

# Linking StreetEasy neighbourhoods to NTAs

StreetEasy neighbourhoods and NTAs were drawn by different organizations
and don’t share boundaries, so each StreetEasy neighbourhood is linked
to NTAs by name.

The code below: 1. Lists the 197 residential NTAs and the 172 StreetEasy
neighbourhoods with reliable rent data. 2. Exact matches: links
StreetEasy neighbourhoods whose name and borough are identical to an
NTA’s. 3. Substring matches: for the remaining neighbourhoods, links
each one to any NTA in the same borough whose name contains the
StreetEasy name (e.g. “Astoria” → “Astoria (North)-Ditmars-Steinway”).
4. Name variants: adds 7 neighbourhoods by hand where the names refer to
the same place but are spelled differently (e.g. “Seagate” vs “Sea
Gate”). Marble Hill is listed by StreetEasy in Manhattan, but its NTA is
in the Bronx. 5. Over-match rule: within each NTA, drops a StreetEasy
name if a more specific StreetEasy name linked to the same NTA contains
it (e.g. “Midtown” is dropped where “Midtown South” also links).
Neighbourhoods that legitimately share an NTA, like Carroll Gardens,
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

# Looking into which NTA’s have no rent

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

36 residential NTAs have no matching StreetEasy neighbourhood: all 16 on
Staten Island, plus 7 in the Bronx, 7 in Brooklyn, 4 in Queens, and 2 in
Manhattan. Because no Staten Island NTA could be matched, Staten Island
is excluded from the rent comparison
