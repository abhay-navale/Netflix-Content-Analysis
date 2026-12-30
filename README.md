# Netflix Content Analysis

## Project Summary

Analyzed **8,807 Netflix titles** using Python to explore content
distribution, yearly additions, countries, genres, ratings, movie
durations, and TV Show seasons through data cleaning, EDA, and
visualizations.

## Project Overview

The objective of this project is to explore Netflix catalogue data,
identify patterns and trends, and communicate the findings through data
visualizations and business insights.

-   **Dataset:** Netflix Movies and TV Shows
-   **Records analysed:** 8,807 titles
-   **Project type:** Exploratory Data Analysis (EDA)
-   **Environment:** Google Colab

## Tools & Technologies

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Google Colab

## Project Workflow

1.  **Data Loading:** Imported the Netflix dataset and inspected its
    structure.
2.  **Data Exploration:** Reviewed columns, data types, summary
    statistics, and missing values.
3.  **Data Cleaning:** Addressed missing and inconsistent values and
    prepared fields for analysis.
4.  **Exploratory Data Analysis:** Analysed content types, yearly
    additions, countries, genres, ratings, movie runtimes, and TV Show
    seasons.
5.  **Data Visualization:** Used charts to communicate patterns and
    distributions.
6.  **Insight Generation:** Summarised the findings and documented the
    limitations of the dataset.

## Key Business Insights

The analysis of the original catalogue containing **8,807 titles**
produced the following findings:

### 1. Content Distribution

-   Movies: **6,131 (69.6%)**
-   TV Shows: **2,676 (30.4%)**

Movies account for the larger share of titles in the catalogue.

### 2. Content Growth

-   Additions increased sharply from **429 titles in 2016** to a peak of
    **2,016 titles in 2019**.
-   The dataset records 1,879 additions in 2020 and 1,498 in 2021.
-   The 2021 figure covers only part of the year, with records through
    September 2021.

### 3. Geographical Distribution

The United States has the highest number of titles (**3,690**), followed
by:

-   India: **1,046**
-   United Kingdom: **806**
-   Canada: **445**
-   France: **393**
-   Japan: **318**
-   Spain: **232**
-   South Korea: **231**
-   Germany: **226**
-   Mexico: **169**

Country counts can overlap because a title may be associated with more
than one country.

### 4. Genre Distribution

The most represented genres are:

-   International Movies: **2,752**
-   Dramas: **2,427**
-   Comedies: **1,674**
-   International TV Shows: **1,351**
-   Documentaries: **869**
-   Action & Adventure: **859**
-   TV Dramas: **763**
-   Independent Movies: **756**
-   Children & Family Movies: **641**
-   Romantic Movies: **616**

Genre counts can overlap because a title may belong to multiple genres.

### 5. Content Ratings

The most common content ratings are:

-   TV-MA: **3,207**
-   TV-14: **2,160**
-   TV-PG: **863**
-   R: **799**
-   PG-13: **490**
-   TV-Y7: **334**
-   TV-Y: **307**
-   PG: **287**
-   TV-G: **220**
-   NR: **80**

The catalogue contains a larger proportion of titles classified for
mature and teenage audiences. These ratings describe content
classifications, not actual viewer demographics.

### 6. Movie Duration

Across **6,131 Movies**:

-   Average runtime: **99.56 minutes**
-   Median runtime: **98 minutes**
-   Standard deviation: **28.29 minutes**
-   Runtime range: **3--312 minutes**
-   Interquartile range: **87--114 minutes**
-   Most common runtime: **90 minutes (152 movies)**

The runtimes of 97, 94, and 93 minutes each occur in 146 movies.

### 7. TV Show Seasons

Across **2,676 TV Shows**:

-   One season: **1,793 shows (67.00%)**
-   Two seasons: **425 shows**
-   More than five seasons: **99 shows (3.70%)**
-   Maximum: **17 seasons**

The catalogue is concentrated in TV Shows with relatively few seasons.

## Conclusion

This project explored Netflix's catalogue through data cleaning,
exploratory analysis, and visualization. It identified patterns in
content distribution, catalogue growth, geographical representation,
genres, ratings, movie runtimes, and TV Show seasons. The project
provided practical experience in using Python to prepare data,
investigate trends, visualize findings, and communicate data-driven
insights.

## Limitations

-   **Data coverage:** The dataset contains records through September
    2021 and may not represent Netflix's current catalogue.
-   **Overlapping categories:** Titles may be associated with multiple
    countries and genres, so these counts are not mutually exclusive.
-   **Missing information:** Some records have missing values in fields
    such as director, cast, country, and date added.
-   **Catalogue metadata:** The dataset does not contain actual
    viewership, streaming hours, or audience engagement metrics.
-   **Recorded addition dates:** The date a title was added to Netflix
    may differ from its original release date.
-   **Descriptive scope:** This project focuses on historical
    descriptive analysis and does not include predictive modelling or
    forecasting.

## Dataset

The dataset used in this project is available on Kaggle:

[Netflix Movies and TV Shows
Dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows)

The analysis uses the original dataset containing 8,807 records. Some
analyses may use subsets of the data where appropriate.

## Repository Structure
Netflix-Content-Analysis/
│
├── images/│
│   ├── yearly_additions.png
│   ├── top_countries.png
│   ├── top_genres.png
│   ├── content_ratings.png
│   ├── movie_duration.png
│   └── tv_show_seasons.png
│
├── Netflix_Content_Analysis.ipynb
├── netflix_titles-dataset.csv
└── README.md

## How to Run

1.  Download or clone this repository.
2.  Open `Netflix_Content_Analysis.ipynb` in Google Colab or Jupyter
    Notebook.
3.  Download the dataset from the Kaggle link above.
4.  Upload the CSV file when prompted, or update the notebook's dataset
    path.
5.  Run the notebook cells in order.

## Author

**Abhay Navale**
