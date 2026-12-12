Massachusetts Highway Stops
================
Arianne Fong
2026-11-30

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- NA_character_
df_data <- read_csv("data/ma_statewide_2020_04_01.csv")
```

    ## Rows: 3416238 Columns: 24
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr  (11): location, county_name, subject_race, subject_sex, type, outcome, ...
    ## dbl   (2): raw_row_number, subject_age
    ## lgl  (10): arrest_made, citation_issued, warning_issued, contraband_found, c...
    ## date  (1): date
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
df_data %>%
  glimpse()
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <dbl> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 64, 65, …
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <dbl> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <chr> "white", "white", "white", "white", "hispan…
    ## $ subject_sex                <chr> "male", "male", "female", "male", "female",…
    ## $ type                       <chr> "vehicular", "vehicular", "vehicular", "veh…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <chr> "citation", "warning", "warning", "warning"…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <chr> NA, "other", NA, NA, NA, NA, NA, NA, NA, NA…
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <chr> "MA", "MA", "MA", "MA", "MA", "MA", "MA", "…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
df_data %>%
  summary()
```

    ##  raw_row_number         date                 location          county_name     
    ##  Min.   :      1   Min.   :2007-01-01   Length   :3416238   Length   :3416238  
    ##  1st Qu.: 855935   1st Qu.:2009-04-22   N.unique :    350   N.unique :     14  
    ##  Median :1710139   Median :2011-07-08   N.blank  :      0   N.blank  :      0  
    ##  Mean   :1710025   Mean   :2011-07-16   Min.nchar:      3   Min.nchar:     12  
    ##  3rd Qu.:2564234   3rd Qu.:2013-08-27   Max.nchar:     18   Max.nchar:     17  
    ##  Max.   :3418298   Max.   :2015-12-31   NAs      :   6666   NAs      :   6666  
    ##                                                                                
    ##   subject_age        subject_race        subject_sex             type        
    ##  Min.   :10.00    Length   :3416238   Length   :3416238   Length   :3416238  
    ##  1st Qu.:25.00    N.unique :      6   N.unique :      2   N.unique :      1  
    ##  Median :34.00    N.blank  :      0   N.blank  :      0   N.blank  :      0  
    ##  Mean   :36.47    Min.nchar:      5   Min.nchar:      4   Min.nchar:      9  
    ##  3rd Qu.:46.00    Max.nchar:     22   Max.nchar:      6   Max.nchar:      9  
    ##  Max.   :94.00    NAs      :   1664   NAs      :  15623                      
    ##  NAs    :158006                                                              
    ##  arrest_made     citation_issued warning_issued       outcome       
    ##  Mode :logical   Mode :logical   Mode :logical   Length   :3416238  
    ##  FALSE:3323303   FALSE:1244039   FALSE:2269244   N.unique :      3  
    ##  TRUE :92019     TRUE :2171283   TRUE :1146078   N.blank  :      0  
    ##  NAs  :916       NAs  :916       NAs  :916       Min.nchar:      6  
    ##                                                  Max.nchar:      8  
    ##                                                  NAs      :   6858  
    ##                                                                     
    ##  contraband_found contraband_drugs contraband_weapons contraband_alcohol
    ##  Mode :logical    Mode :logical    Mode :logical      Mode :logical     
    ##  FALSE:28256      FALSE:36296      FALSE:53237        FALSE:3400070     
    ##  TRUE :27474      TRUE :19434      TRUE :2493         TRUE :16168       
    ##  NAs  :3360508    NAs  :3360508    NAs  :3360508                        
    ##                                                                         
    ##                                                                         
    ##                                                                         
    ##  contraband_other frisk_performed search_conducted    search_basis    
    ##  Mode :logical    Mode :logical   Mode :logical    Length   :3416238  
    ##  FALSE:51708      FALSE:51029     FALSE:3360508    N.unique :      3  
    ##  TRUE :4022       TRUE :3602      TRUE :55730      N.blank  :      0  
    ##  NAs  :3360508    NAs  :3361607                    Min.nchar:      5  
    ##                                                    Max.nchar:     14  
    ##                                                    NAs      :3365209  
    ##                                                                       
    ##   reason_for_stop       vehicle_type     vehicle_registration_state
    ##  Length   :3416238   Length   :3416238   Length   :3416238         
    ##  N.unique :      7   N.unique :      7   N.unique :     51         
    ##  N.blank  :      0   N.blank  :      0   N.blank  :      0         
    ##  Min.nchar:      5   Min.nchar:      2   Min.nchar:      2         
    ##  Max.nchar:     24   Max.nchar:     11   Max.nchar:      2         
    ##  NAs      :1659589   NAs      :   4963   NAs      :   9814         
    ##                                                                    
    ##       raw_Race      
    ##  Length   :3416238  
    ##  N.unique :      8  
    ##  N.blank  :      0  
    ##  Min.nchar:      1  
    ##  Max.nchar:     45  
    ##  NAs      :   1664  
    ## 

**Observations**:

- What are the basic facts about this dataset?
  - it includes a lot of information about the car pulled over, and what
    resulted from the interaction (ex. arrest)
- the age of the youngest subject is 10, meaning that there was a 10
  year old driving a car.

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race

df_data %>%
  distinct(subject_race)
```

    ## # A tibble: 7 × 1
    ##   subject_race          
    ##   <chr>                 
    ## 1 white                 
    ## 2 hispanic              
    ## 3 black                 
    ## 4 asian/pacific islander
    ## 5 other                 
    ## 6 <NA>                  
    ## 7 unknown

``` r
df_data %>%
  distinct(raw_Race)
```

    ## # A tibble: 9 × 1
    ##   raw_Race                                     
    ##   <chr>                                        
    ## 1 White                                        
    ## 2 Hispanic                                     
    ## 3 Black                                        
    ## 4 Asian or Pacific Islander                    
    ## 5 Middle Eastern or East Indian (South Asian)  
    ## 6 American Indian or Alaskan Native            
    ## 7 <NA>                                         
    ## 8 None - for no operator present citations only
    ## 9 A

**Observations**:

- What are the unique values for `subject_race`?
  - white, hispanic, black, asian/pacific islander, other, NA, unknown
- What are the unique values for `raw_Race`?
  - White, Hispanic, Black, Asian or Pacific Islander, Middle Eastern or
    East Indian (South Asian), American Indian or Alaskan Native, NA,
    None - for no operator present citations only, A
- What is the overlap between the two sets?
  - white, hispanic, black, and asian or pacific islander. Middle
    Eastern or East Indian (South Asian) would also be counted under
    asian or pacific islander. Both sets also have NA.
- What is the difference between the two sets?
  - subject_race includes other and unknown, whereas raw_Race includes
    Middle Eastern or East Indian (South Asian), American Indian or
    Alaskan Native, None - for no operator present citations only, and
    A.

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.

# make a new column of boolean if subject_race and raw_Race match
df_data %>%
  mutate(race_match = str_equal(subject_race, raw_Race, ignore_case = TRUE)) %>%
  summarize(percent_race_match = mean(race_match, na.rm = TRUE))
```

    ## # A tibble: 1 × 1
    ##   percent_race_match
    ##                <dbl>
    ## 1              0.943

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- I think it’s most plausible that race_Raw is an unprocessed version of
  subject_race, because they match 94.3% of the time. If race_Raw was
  the race of the police officer in the stop, I would expect the race to
  match far less often.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
df_age_arrest_rate <-
df_data %>%
  group_by(subject_age) %>%
  mutate(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  ungroup()

df_age_arrest_rate %>%
  ggplot(aes(subject_age, arrest_rate)) +
  geom_point()
```

    ## Warning: Removed 158006 rows containing missing values or values outside the scale range
    ## (`geom_point()`).

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
df_sex_arrest_rate <-
  df_data %>%
  group_by(subject_sex) %>%
  mutate(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  ungroup()

df_sex_arrest_rate %>%
  ggplot(aes(subject_sex, arrest_rate)) +
  geom_point()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

``` r
df_race_arrest_rate <-
  df_data %>%
  group_by(subject_race) %>%
  mutate(arrest_rate = mean(arrest_made, na.rm = TRUE)) %>%
  ungroup()
```

``` r
df_race_arrest_rate %>%
  mutate(subject_race = fct_reorder(subject_race, arrest_rate)) %>%
  ggplot(aes(subject_race, arrest_rate)) +
  geom_point()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?

  - Overall, there’s a peak in the arrest rate around 27 years of age at
    around 3.25% probability of getting arrested. It decreases pretty
    smoothly toward 0% probability around 85 years of age. There are a
    few points that don’t follow this pattern (especially low and high
    ages), which may be due to a lack of data points at those ages.

- How does `arrest_rate` tend to vary with `subject_sex`?

  - men are more likely to be arrested than women

- How does `arrest_rate` tend to vary with `subject_race`?

  - arrest_rate increases in the order of asian/pacific islander, white,
    other, black then hispanic.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.42    0.0150      -228.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexmale        0.755   0.00910       83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - black, hispanic and white
- Which `subject_race` levels have terms in the model?
  - hispanic and white

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race

fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")) %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )


fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.80    0.0128      -298.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexmale        0.755   0.00910       83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - hispanic has the highest probability of being arrested, and white
    has the lowest probability.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - Racism, police arresting more from neighbourhoods of colour, maybe
    people who are white get pulled over more often even if they get the
    same number of arrests.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - The location column relates to maybe police arresting more from
    neighbourhoods of colour.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")) %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.03    0.0392      -51.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexmale        0.306   0.0257       11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - the probability of being arrested for each race is reordered to
    black, white then hispanic, in order of increasing probability.
    However, subject_raceblack has a p-value of 0.058, which is lower
    than the typical threshold of a significant p-value being considered
    as smaller than 0.05. Thus, the subject_raceblack coefficient is not
    statistically significant. This lack of statistical significance is
    also shown because the confidence interval created with the
    calculated standard error overlaps zero, indicating that the
    coefficient is not distinguishable from zero.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - Finding contraband tells us that they conducted some sort of search
    for contraband. It does not tell us whether the subject was
    arrested, what type of contraband was found, or what the basis for
    the search was.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

Question: are vehicles from other states more likely to get arrested?

``` r
fit_q9 <-
  glm(
    formula = arrest_made ~ vehicle_registration_state,
    data = df_data %>%
      filter(!is.na(arrest_made)) %>%
      mutate(vehicle_registration_state = fct_relevel(vehicle_registration_state, "MA")),
    family = "binomial"
  )
```

``` r
fit_q9 %>%
  tidy() %>%
  select(term, estimate, p.value, everything()) %>%
  arrange(desc(estimate))
```

    ## # A tibble: 51 × 5
    ##    term                         estimate    p.value std.error statistic
    ##    <chr>                           <dbl>      <dbl>     <dbl>     <dbl>
    ##  1 vehicle_registration_stateSD   0.256  0.664         0.588      0.435
    ##  2 vehicle_registration_stateAK   0.243  0.559         0.416      0.585
    ##  3 vehicle_registration_stateLA   0.214  0.486         0.307      0.697
    ##  4 vehicle_registration_stateMS   0.0377 0.916         0.359      0.105
    ##  5 vehicle_registration_stateSC  -0.193  0.360         0.211     -0.916
    ##  6 vehicle_registration_stateGA  -0.254  0.0959        0.153     -1.67 
    ##  7 vehicle_registration_stateWY  -0.258  0.799         1.01      -0.255
    ##  8 vehicle_registration_stateVT  -0.263  0.00000124    0.0542    -4.85 
    ##  9 vehicle_registration_stateMT  -0.265  0.650         0.584     -0.454
    ## 10 vehicle_registration_stateUT  -0.276  0.542         0.452     -0.609
    ## # ℹ 41 more rows

**Observations**:

- Cars from most states have a lower probability of getting arrested
  than cars from Massachusetts. cars registered in the states of South
  Dakota, Alaska, Louisiana and Mississippi seem to have a higher
  probability of being arrested than cars from MA, though their p-values
  are greater than 0.05, so it’s not significant and may be due to
  random chance. This makes sense to me because these states are far
  from Massachusetts so there aren’t many data points.

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
