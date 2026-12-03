# BookWise Analytics — Power BI Dashboard (CodeAlpha Task 3)

An interactive single-page Power BI report built for **CodeAlpha Data Analytics Internship (Task 3: Data Visualization)** using a curated dataset of **100 books** (`title`, `price_gbp`, `rating`, and `availability`).

## Key Features & Visuals

- **Header & Interactive Slicers:** Report title and subtitle (`Catalogue overview: price, rating and availability. All prices in £`) paired with dropdown slicers for **Rating** and **Availability**.
- **KPI Cards:** Quick overview of **Total Books** (`100`), **Avg Price** (`£34.56`), **Median Price** (`£34.78`), and **Max Price** (`£58.11`).
- **Star Rating Gauge:** Compares **Average Rating** (`2.93` out of `5.00`) against a target benchmark (`4.00`).
- **Distribution & Price Insights:**
  - Column chart showing book count across star ratings.
  - Horizontal bar chart highlighting the top expensive books.
  - Line chart tracking average price (`£`) across star ratings.
- **Book Catalogue Table:** Searchable/filterable table displaying book titles, ratings, prices in GBP (`£`), and stock availability.

## DAX Measures

- `Total Books`: Total count of books in the dataset.
- `Avg Price`: Average price formatted in GBP (`£`).
- `Median Price`: Median price formatted in GBP (`£`).
- `Max Price`: Maximum book price formatted in GBP (`£`).
- `Avg Rating`: Average star rating across filtered books.

## Repository Structure

```text
├── CodeAlpha_Books_Dashboard.pbix   # Power BI report file
├── books_data.csv                   # Dataset (100 books)
├── scraper.py                       # Data collection script (if included)
└── README.md                        # Project documentation
