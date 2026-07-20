# Revenue-Data-and-Building-a-Dashboard
Coursera - Python Project for Data Science

# Stock and Revenue Data Analysis Dashboard

This project analyzes and visualizes the historical stock prices and quarterly revenue of **Tesla (TSLA)** and **GameStop (GME)**.

The notebook combines financial data extraction with web scraping and presents the results as comparative time-series charts.

## Project Objectives

- Extract historical stock data using `yfinance`
- Collect quarterly revenue data through web scraping
- Clean and prepare financial data for analysis
- Visualize stock prices and revenue over time
- Compare market price movements with company revenue trends

## Technologies Used

- Python
- pandas
- yfinance
- requests
- Beautiful Soup
- Matplotlib
- Jupyter Notebook

## Project Workflow

### 1. Stock Data Extraction

Historical stock data is downloaded using the `yfinance` library:

- Tesla ticker: `TSLA`
- GameStop ticker: `GME`
- Maximum available historical period is requested

The index is reset so that the date becomes a regular DataFrame column.

### 2. Revenue Data Collection

Quarterly revenue data is extracted from HTML pages using:

- `requests` to download the page
- `BeautifulSoup` with the `html.parser` parser
- HTML table rows and cells to build pandas DataFrames

Two revenue datasets are created:

- `tesla_revenue`
- `gme_revenue`

### 3. Data Cleaning

The revenue columns are cleaned by removing:

- Dollar signs
- Commas
- Missing values
- Empty strings

The cleaned revenue values are converted to a numeric format before visualization.

### 4. Data Visualization

The custom `make_graph()` function creates two charts for each company:

1. Historical share price
2. Historical quarterly revenue

The visualizations cover data up to:

- Stock prices: June 14, 2021
- Revenue: April 30, 2021

## Key Observations

- Tesla's stock price and revenue both showed substantial growth, especially toward 2020–2021.
- GameStop's stock price increased sharply around 2021, while its revenue did not show a comparable increase.
- The comparison demonstrates that stock-price movements do not always directly follow changes in company revenue.

## Installation

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Install the required packages:

```bash
pip install yfinance pandas requests beautifulsoup4 matplotlib nbformat
```

## Usage

Open the notebook:

```bash
jupyter notebook "Revenue Data and Building a Dashboard.ipynb"
```

Run all cells in sequence to:

1. Install and import the required libraries
2. Download stock data
3. Scrape revenue data
4. Clean the datasets
5. Generate the Tesla and GameStop charts

## Example Function Call

```python
make_graph(tesla_data, tesla_revenue, "Tesla")
make_graph(gme_data, gme_revenue, "GameStop")
```

## Repository Structure

```text
.
├── Revenue Data and Building a Dashboard.ipynb
└── Revenue Data and Building a Dashboard.html
└── Q1.png
└── Q2.png
└── Q3.png
└── Q4.png
└── Q5.png
└── Q6.png
```

## Data Sources

- Historical stock data: Yahoo Finance through `yfinance`
- Revenue tables: IBM Skills Network course datasets

## Notes

This project was completed as part of a practical data-analysis assignment focused on extracting and visualizing financial data.

The graphing function uses Matplotlib to generate static charts suitable for notebook and GitHub display.
