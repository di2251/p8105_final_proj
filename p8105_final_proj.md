p8105_final_proj
================
di2251, msj2167, sr4354, & abj2136
2026-12-02

## Part 1: Data acquisition and cleaning:

### 1.1 Downloading census data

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

<!-- -->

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

<!-- -->

    ## # A tibble: 2 × 2
    ##   status                                            n
    ##   <chr>                                         <int>
    ## 1 Non-residential NTA (park, cemetery, airport)    28
    ## 2 Residential NTA (kept)                        72258

All 72,286 complaints with valid coordinates fell inside an NTA polygon,
so none were lost to the spatial join. Of these, 28 fell in
non-residential NTAs (parks, cemeteries, and airports) and were excluded
because these areas have no rent data to compare against. The remaining
72,258 complaints in residential NTAs make up the analysis dataset.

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

<!-- -->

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

### 1.6 Looking into which NTA’s have no rent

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

**Sanity check:**

    ## # A tibble: 4 × 2
    ##   location_type                     n
    ##   <chr>                         <int>
    ## 1 3+ Family Apt. Building       47278
    ## 2 1-2 Family Dwelling           17887
    ## 3 3+ Family Mixed Use Building   5737
    ## 4 1-2 Family Mixed Use Building  1384

    ## # A tibble: 1 × 2
    ##   complaint_type     n
    ##   <chr>          <int>
    ## 1 Rodent         72286

    ## [1] "2024-01-01" "2026-10-31"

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

    ## [1] 0.01187412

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

**Sanity check:**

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

### 2.5 Saving and loading master datasets as CSV files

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

**Selecting NTAs for the rent comparison:**

The rent vs. rodent analysis can only use NTAs that have both rent and
population data. This leaves out Staten Island and the other NTAs with
no matching StreetEasy neighborhood. The maps and descriptive plots
still use all 197 NTAs.

**Sanity check:**

    ## [1] 8475754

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

    ## # A tibble: 0 × 4
    ## # ℹ 4 variables: nta_name <chr>, boro_name <chr>, population <dbl>, n_complaints <dbl>

    ## # A tibble: 10 × 5
    ##    nta_name                              boro_name n_complaints population complaints_per_1000
    ##    <chr>                                 <chr>            <dbl>      <dbl>               <dbl>
    ##  1 East Harlem (North)                   Manhattan         3825      63246                60.5
    ##  2 Highbridge                            Bronx             1014      30812                32.9
    ##  3 Harlem (South)                        Manhattan         1318      48446                27.2
    ##  4 Flatbush (West)-Ditmas Park-Parkville Brooklyn           861      39803                21.6
    ##  5 Bushwick (West)                       Brooklyn          1120      52698                21.3
    ##  6 Crown Heights (North)                 Brooklyn          1797      85819                20.9
    ##  7 Astoria (Central)                     Queens             998      48044                20.8
    ##  8 Bedford-Stuyvesant (East)             Brooklyn          1836      92769                19.8
    ##  9 Flatbush                              Brooklyn          1295      65759                19.7
    ## 10 Clinton Hill                          Brooklyn           572      29205                19.6

**Sanity check:**

    ## # A tibble: 197 × 5
    ##   nta_name                             boro_name population area_sq_mi pop_density
    ##   <chr>                                <chr>          <dbl>      <dbl>       <dbl>
    ## 1 Upper East Side-Yorkville            Manhattan      78549      0.489     160486.
    ## 2 Upper West Side-Lincoln Square       Manhattan      69909      0.567     123372.
    ## 3 Fordham Heights                      Bronx          30863      0.265     116602.
    ## 4 Upper West Side (Central)            Manhattan     101153      0.911     110976.
    ## 5 Stuyvesant Town-Peter Cooper Village Manhattan      22040      0.200     110202.
    ## # ℹ 192 more rows

    ## # A tibble: 197 × 5
    ##   nta_name                                             boro_name     population area_sq_mi pop_density
    ##   <chr>                                                <chr>              <dbl>      <dbl>       <dbl>
    ## 1 Tottenville-Charleston                               Staten Island      17425       4.55       3832.
    ## 2 Todt Hill-Emerson Hill-Lighthouse Hill-Manor Heights Staten Island      33910       6.68       5074.
    ## 3 New Springville-Willowbrook-Bulls Head-Travis        Staten Island      42601       7.51       5672.
    ## 4 Annadale-Huguenot-Prince's Bay-Woodrow               Staten Island      42159       6.47       6514.
    ## 5 Hunts Point                                          Bronx              14219       1.62       8802.
    ## # ℹ 192 more rows

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##    3832   25809   41064   47055   65828  160486

## Part 3: Data visualizations

### 3.1 Scatterplot

![](p8105_final_proj_files/figure-gfm/viz4_scatter-1.png)<!-- -->

Each point is one NTA (n = 161). Reported rodent complaint rates show no
clear relationship with average asking rent (Spearman rho = 0.10, p =
0.19). Rates vary widely at every rent level. The three labeled NTAs
(East Harlem (North), Highbridge, Tribeca-Civic Center) have the most
extreme values; results were similar without them. Vertical stacks of
points are NTAs that share one StreetEasy rent value.

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  scatter_data$avg_asking_rent and scatter_data$complaints_per_1000
    ## S = 623641, p-value = 0.192
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.1033452

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  scatter_trimmed$avg_asking_rent and scatter_trimmed$complaints_per_1000
    ## S = 567170, p-value = 0.08561
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##       rho 
    ## 0.1371998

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

    ## # A tibble: 1 × 5
    ##   term                 per_doubling_of_rent ci_low ci_high p.value
    ##   <chr>                               <dbl>  <dbl>   <dbl>   <dbl>
    ## 1 log(avg_asking_rent)                -2.62  -6.43    1.20   0.177

    ## [1] 111

    ## 
    ##  Spearman's rank correlation rho
    ## 
    ## data:  scatter_unshared$avg_asking_rent and scatter_unshared$complaints_per_1000
    ## S = 230306, p-value = 0.9132
    ## alternative hypothesis: true rho is not equal to 0
    ## sample estimates:
    ##         rho 
    ## -0.01046859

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

    ## # A tibble: 3 × 4
    ##   nta_name             boro_name avg_asking_rent complaints_per_1000
    ##   <chr>                <chr>               <dbl>               <dbl>
    ## 1 Highbridge           Bronx               2264.               32.9 
    ## 2 Tribeca-Civic Center Manhattan           8892.                1.20
    ## 3 East Harlem (North)  Manhattan           3036.               60.5

    ##              nta_name avg_asking_rent n_complaints population complaints_per_1000
    ## 1 East Harlem (South)        3035.853          477      61875            7.709091
    ## 2 East Harlem (North)        3035.853         3825      63246           60.478133

### 3.2 Viz 1

![](p8105_final_proj_files/figure-gfm/viz1-1.png)<!-- -->

Rat sightings make up nearly two-thirds (63.0%) of the 72,258
residential rodent complaints to 311 between January 2024 and October
2026. Conditions attracting rodents (19.9%) and signs of rodents (12.4%)
follow; mouse sightings are rare (4.7%). Each bar counts district 311
service requests, which are reports from residents, not a count of rats.

### 3.3 Viz 2

![](p8105_final_proj_files/figure-gfm/viz2-1.png)<!-- -->

    ## # A tibble: 5 × 5
    ##   year  month month_date n_complaints text_color
    ##   <fct> <ord> <date>            <dbl> <chr>     
    ## 1 2024  Jul   2024-07-01         3197 hotpink   
    ## 2 2024  May   2024-05-01         3106 hotpink   
    ## 3 2024  Aug   2024-08-01         2992 hotpink   
    ## 4 2024  Jun   2024-06-01         2954 hotpink   
    ## 5 2024  Sep   2024-09-01         2903 hotpink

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

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

### 3.5 Viz 5

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

### Main interaction map illustrating average rent and rat activity

![](p8105_final_proj_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->
