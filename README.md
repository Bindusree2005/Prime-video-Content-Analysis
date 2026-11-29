# Prime Video Content Analysis

An interactive Power BI dashboard analyzing a public dataset of **9,645 Prime Video titles (1924-2021)**. The project covers data cleaning in Power Query, KPI cards, and visuals that break down the catalog by type, genre, rating, country and release year.

> **Note:** This is an independent personal project built on a public dataset for learning and portfolio purposes. It is not affiliated with, endorsed by, or built for Amazon or Prime Video.

---

## Dashboard Preview

![Dashboard](images/dashboard.png)

*(Add a full-page screenshot of the dashboard to an `images` folder and keep the file name above.)*

---

## Objective

To understand what the Prime Video catalog looks like and how it has changed over time by answering:

- How much of the catalog is movies versus TV shows?
- Which genres and age ratings have the most titles?
- Which countries contribute the most content?
- How has the number of titles released per year changed over time?

---

## Dataset

- **Source:** Public Kaggle dataset - amazon_prime_video_titles 
- **Size:** 9,645 titles
- **Time span:** 1924 to 2021
- **Key columns:** title, type (Movie / TV Show), director, country, release year, rating, genre (listed in)

---

## Tools Used

| Tool | Purpose |
|---|---|
| Power Query | Data cleaning and transformation |
| Power BI | Dashboard and visuals |
| DAX | Measures for KPI cards |
| Excel | Initial data inspection |

---

## Data Cleaning and Transformation

Steps performed in Power Query:

1. Removed duplicate rows and checked for missing values.
2. Split multi-value columns (**genre, country, director**) into separate rows so each value is counted correctly.
3. Standardized text values (trimmed spaces, fixed inconsistent director and studio names).
4. Replaced blank rating values with "Not Rated".
5. Set correct data types for dates and numeric fields.


---

## Dashboard Features

- **KPI cards:** Total titles, rating categories, genres, directors, start year and end year
- **Movies vs TV Shows:** Donut chart showing the catalog split
- **Genres by total titles:** Bar chart of the most common genres
- **Ratings by total titles:** Bar chart of age-rating categories
- **Total shows by country:** Map visual
- **Titles by release year:** Area chart split by Movie and TV Show
- **Slicers:** Release-year range, country and director

---

## Key Insights

- **About 81% of the catalog is movies** (7.81K) and **about 19% is TV shows** (1.85K).
- **Drama is the leading genre** in the catalog.
- **13+ is the largest rating category** (about 2.1K titles), followed by 16+ (about 1.5K).
- **Content volume grew sharply after 2000**, peaking at **[X] titles in [year]**.
- Titles come from **[X] countries**, with **[top country]** contributing the most.

**[Fill in the bracketed values from your final dashboard.]**

---

## Data Limitations

- Ratings come from different systems (for example, 13+, PG-13, TV-14), so they are not directly comparable.
- Some records have missing director, country or rating values.
- The dataset is a snapshot up to 2021 and does not reflect the current catalog.

---

## Project Structure

```
Prime-Video-Content-Analysis/
|-- data/
|   |-- amazon_prime_titles.csv
|-- dashboard/
|   |-- Prime_Video_Analysis.pbix
|-- images/
|   |-- dashboard.png
|-- README.md
```

---

## How to Use

1. Download or clone this repository.
2. Open `Prime_Video_Analysis.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path to the CSV file in the `data` folder.
4. Use the slicers to filter by release year, country and director.

---

## Future Improvements

- Add a Python (Pandas) notebook for the cleaning and exploratory analysis.
- Compare the catalog with other streaming platforms.
- Add a genre-by-decade trend view.

---

## Author

**Bindu Sree Guddeti**
Data Analyst | SQL - Power BI - Excel

- LinkedIn: https://www.linkedin.com/in/bindu-sree-guddeti-13a147307
- GitHub: https://github.com/Bindusree2005
- Email: bindusree986@gmail.com
