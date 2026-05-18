# Case Study 2 — Airbnb Milan Data Analysis in R

This repository contains an R Markdown analysis of Airbnb listings in Milan. The project loads a CSV dataset, selects relevant variables, cleans categorical fields, filters listings by minimum stay, computes descriptive statistics, and generates visualizations to explore pricing, reviews, ratings, bathrooms, bedrooms, and security deposits.

## File

- `Caso Practico2.Rmd`: Main R Markdown file containing the full data analysis workflow.

## Objective

The objective of this case study is to perform an exploratory data analysis on Airbnb listings in Milan using R. The analysis focuses on understanding how host characteristics, review scores, prices, minimum nights, and property features relate to each other.

## Dataset

The analysis expects a CSV file named:

```text
Airbnb_Milan.csv
```

The CSV file must be available in the working directory before running the R Markdown file.

## Main Libraries Used

The notebook uses the following R libraries:

```r
library(tidyverse)
library(scales)
library(dplyr)
```

These libraries are used for data manipulation, summarization, formatting, and visualization.

## Analysis Workflow

### 1. Load the Dataset

The project begins by importing the Airbnb Milan dataset from a CSV file:

```r
df <- read.csv("Airbnb_Milan.csv", stringsAsFactors = FALSE)
```

### 2. Select Relevant Variables

A reduced dataframe is created with the variables required for the analysis:

- `host_is_superhost`
- `host_identity_verified`
- `bathrooms`
- `bedrooms`
- `daily_price`
- `security_deposit`
- `minimum_nights`
- `number_of_reviews`
- `review_scores_rating`

### 3. Recode Categorical Variables

The binary variable `host_is_superhost` is converted into readable labels:

- `1` → `SI`
- `0` → `NO`

The binary variable `host_identity_verified` is also converted into readable labels:

- `1` → `VERIFICA`
- `0` → `NO VERIFICA`

### 4. Generate Descriptive Statistics

A general statistical summary is produced for the selected dataframe using:

```r
summary(df_sel)
```

This provides an overview of the distribution, missing values, and central tendency of the selected variables.

### 5. Filter Listings by Minimum Stay

The analysis focuses on listings whose minimum stay is seven nights or fewer:

```r
df_7nights <- df_sel %>%
  filter(minimum_nights <= 7)
```

This creates a more practical subset of listings for short-term stays.

### 6. Analyze Daily Price by Host Verification Status

The project calculates the average and median daily price based on whether the host profile is verified:

- Number of listings
- Mean daily price
- Median daily price

This helps compare price behavior between verified and non-verified hosts.

### 7. Compare Reviews Between Superhosts and Non-Superhosts

The analysis compares the number of reviews for superhosts and non-superhosts by calculating:

- Number of listings
- Mean number of reviews
- Median number of reviews

This helps identify which host group tends to receive more reviews.

### 8. Compare Ratings Between Superhosts and Non-Superhosts

The project also compares review scores between superhosts and non-superhosts using:

- Mean review score
- Median review score

This helps evaluate whether superhosts tend to have higher average ratings.

### 9. Create a Rating Category Variable

A new categorical variable called `CATEGORIA` is created based on the review score:

| Review Score Range | Category |
|---|---|
| 0–49 | `NO ACONSEJABLE` |
| 50–75 | `ESTÁNDAR` |
| 76–100 | `TOP` |

Listings with missing review scores are kept as missing values.

### 10. Calculate Category Frequencies

The frequency and percentage of each rating category are calculated:

```r
freq_categoria <- df_7nights %>%
  count(CATEGORIA, name = "frecuencia") %>%
  mutate(porcentaje = frecuencia / sum(frecuencia, na.rm = TRUE))
```

This shows how listings are distributed across the rating categories.

## Visualizations

The R Markdown file includes several visual analyses using `ggplot2`.

### Daily Price Histogram

A histogram is generated to visualize the distribution of `daily_price`.

Purpose:

- Identify the most common price ranges
- Detect potential extreme values
- Understand the shape of the price distribution

### Bedrooms vs. Bathrooms Scatter Plot

A scatter plot is created to study the relationship between the number of bedrooms and bathrooms.

Purpose:

- Observe whether larger properties tend to have more bathrooms
- Identify unusual property configurations

### Number of Reviews by Host Verification Status

A faceted histogram shows the distribution of `number_of_reviews` according to host verification status.

Purpose:

- Compare review patterns between verified and non-verified hosts
- Observe whether verified hosts tend to accumulate more reviews

### Security Deposit by Rating Category and Superhost Status

A faceted histogram shows the distribution of `security_deposit`, grouped by `CATEGORIA` and colored by `host_is_superhost`.

Purpose:

- Compare security deposits across rating categories
- Observe whether superhosts and non-superhosts differ in deposit amounts

## Expected Outputs

Running the R Markdown file produces:

- A selected and cleaned dataframe
- Frequency tables for categorical variables
- Descriptive statistics
- Summary tables grouped by host verification and superhost status
- A rating category variable
- Category frequency and percentage table
- Histograms and scatter plots for exploratory analysis

## How to Run

1. Open the file `Caso Practico2.Rmd` in RStudio.
2. Make sure the file `Airbnb_Milan.csv` is in the same working directory.
3. Install the required packages if necessary:

```r
install.packages("tidyverse")
install.packages("scales")
install.packages("dplyr")
```

4. Run the chunks individually or knit the document to HTML.

## Project Structure

```text
.
├── Caso Practico2.Rmd
├── Airbnb_Milan.csv
└── README.md
```

## Notes

- The dataset file is not embedded in the R Markdown file; it must be provided separately.
- Missing values are handled using `na.rm = TRUE` in statistical calculations and plots.
- The labels in the analysis remain in Spanish because they reflect the original assignment instructions.
- The output format defined in the R Markdown header is `html_document`.

## Skills Demonstrated

This case study demonstrates practical use of:

- Data loading in R
- Data selection with `dplyr`
- Variable recoding
- Filtering observations
- Descriptive statistics
- Grouped summaries
- Categorical feature engineering
- Frequency analysis
- Data visualization with `ggplot2`
- Exploratory data analysis using R Markdown

## Author

Original R Markdown author: Maria Villamarin

README generated to document the purpose, workflow, and usage of the case study.
