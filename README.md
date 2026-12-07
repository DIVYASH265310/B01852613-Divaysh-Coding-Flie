# B01852613-Divaysh-Coding-Flie
# UK Online Retail Business Intelligence Dashboard

An interactive Python-based Business Intelligence (BI) dashboard for
analysing historical e-commerce transactions from a UK online retailer.
The project uses the **Online Retail II** dataset from the UCI Machine
Learning Repository to explore revenue, orders, products, customers and
geographical performance.

## Project overview

This dissertation project develops an end-to-end analytical workflow
that transforms raw retail transactions into business metrics and
interactive visualisations. The workflow is implemented in a Jupyter
Notebook and uses Python for data preparation, analysis, KPI
calculation, visualisation, dashboard development and software testing.

**Research period:** 1 December 2009 -- 9 December 2011\
**Original combined dataset:** 1,067,371 transaction rows\
**Dataset source:** UCI Machine Learning Repository -- Online Retail II\
**Dashboard framework:** Streamlit\
**Interactive charts:** Plotly

> The dataset represents one online retailer and should not be
> interpreted as a complete representation of the UK e-commerce sector.

## Dataset

Download the Online Retail II dataset from:

[UCI Machine Learning Repository -- Online Retail
II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The original workbook contains two worksheets covering the periods
2009--2010 and 2010--2011. The notebook combines the worksheets into one
dataset and adds a `Source_Sheet` field to retain the origin of each
record.

The notebook expects the Excel workbook to be named:

``` text
online_retail_II.xlsx
```

Place the workbook in the notebook's working directory, or upload it
when prompted in Google Colab.

### Main source fields

  -----------------------------------------------------------------------
  Field                               Description
  ----------------------------------- -----------------------------------
  `Invoice`                           Invoice / transaction identifier

  `StockCode`                         Product or stock identifier

  `Description`                       Product description

  `Quantity`                          Number of units in the transaction
                                      line

  `InvoiceDate`                       Date and time of the transaction

  `Price`                             Unit price

  `Customer ID`                       Customer identifier; may be missing

  `Country`                           Customer / transaction country

  `Source_Sheet`                      Original worksheet from which the
                                      record was obtained
  -----------------------------------------------------------------------

## Main features

### 1. Data loading and quality assessment

-   Loads and combines both worksheets from the Excel workbook.
-   Inspects dataset dimensions, data types, descriptive statistics and
    date boundaries.
-   Audits missing values and exact duplicate records.
-   Examines unusual quantities, prices, invoice prefixes and product
    descriptions.

### 2. Data cleaning

The notebook applies explicit cleaning rules to prepare the transaction
data:

-   Removes exact duplicate transaction lines.
-   Excludes records identified as bad-debt or adjustment entries,
    including invoice identifiers beginning with `A`, descriptions equal
    to `Adjust bad debt`, and negative unit prices.
-   Excludes zero-price records from the cleaned analytical dataset.
-   Retains records with missing `Customer ID` where they remain useful
    for transaction, revenue or geographical analysis.
-   Identifies cancellation/return activity using invoice identifiers
    beginning with `C` and/or negative quantities.

These rules are part of the project's analytical methodology. They
should be reviewed before applying the workflow to a different retailer
or dataset.

### 3. Feature engineering

The notebook creates analytical fields including:

-   `Revenue`
-   `Gross_Revenue`
-   `Return_Value`
-   `Net_Revenue`
-   `Is_Cancellation`
-   `Transaction_Type`
-   `Year`, `Month`, `Month_Name`, `Year_Month`
-   `Day_Of_Week`, `Hour`
-   `Has_Customer_ID`
-   `Customer_ID_Clean`

### 4. Key Performance Indicators (KPIs)

The analysis calculates business performance measures including:

-   Gross sales revenue
-   Return value
-   Net revenue
-   Completed sales invoices and cancellation invoices
-   Average order value (AOV)
-   Return rate
-   Gross, returned and net quantities
-   Number of products, identified customers and countries

The dashboard recalculates the KPIs for the currently selected filters.

### 5. Exploratory data analysis and visualisation

The notebook investigates:

-   Monthly revenue trends
-   Annual revenue comparison by transaction type
-   Top products by gross revenue and units sold
-   Revenue by country and leading export markets
-   Customer order-frequency distribution
-   Quantity and revenue distributions
-   Geographical revenue share

Static analysis charts are produced with Matplotlib and Seaborn.
Interactive notebook charts use Plotly.

### 6. Interactive Streamlit dashboard

The dashboard provides interactive controls for:

-   Date range presets and custom date selection
-   Country selection
-   Transaction type (all transactions, completed sales, or
    cancellations/returns)
-   Registered-customer filtering
-   Product description or stock-code search
-   Resetting filters

Dashboard sections present KPI cards, revenue trends, product
performance, customer activity, geographical performance and data-driven
insights.

### 7. Automated testing

The notebook writes and runs a Pytest test suite
(`test_colab_suite.py`). The ten checks cover the cleaned data file,
required columns, revenue calculations, cancellation classification,
date filtering, country filtering, empty-filter handling, missing
customer identifiers and average order value.

The dissertation reports that all ten tests passed in its recorded test
run. Re-run the tests after changing the code or data to verify the
current environment.

## Technologies and libraries

-   **Python** -- core programming language
-   **Pandas** -- data manipulation and aggregation
-   **NumPy** -- numerical operations and feature engineering
-   **OpenPyXL** -- Excel workbook processing
-   **Matplotlib and Seaborn** -- exploratory visualisation
-   **Plotly Express and Plotly Graph Objects** -- interactive charts
-   **Streamlit** -- interactive web dashboard
-   **Pytest** -- automated testing

## Project files

The main submitted implementation is the Jupyter Notebook:

``` text
Dissertation_Divyansh.ipynb
```

The notebook generates the following supporting files when the relevant
cells are executed:

``` text
UK-Retail-BI-Dashboard/
│
├── Dissertation_Divyansh.ipynb
├── online_retail_II.xlsx
├── online_retail_cleaned.csv
├── dashboard_logic.py
├── app.py
├── test_colab_suite.py
└── README.md
```

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `Dissertation_Divyansh.ipynb`       Main workflow for data loading,
                                      cleaning, analysis, visualisation,
                                      export, testing and dashboard setup

  `online_retail_II.xlsx`             Original UCI Excel dataset;
                                      download separately

  `online_retail_cleaned.csv`         Cleaned and feature-engineered
                                      dataset exported by the notebook

  `dashboard_logic.py`                Reusable data loading, cleaning,
                                      filtering, KPI and aggregation
                                      functions generated by the notebook

  `app.py`                            Streamlit dashboard interface
                                      generated by the notebook

  `test_colab_suite.py`               Pytest test suite generated by the
                                      notebook

  `README.md`                         Project documentation
  -----------------------------------------------------------------------

**Note:** The Python support files and cleaned CSV are generated by
notebook cells; they are not separate source uploads in this submission.
Run the notebook through the relevant cells to create them.

## Installation

Python 3.9 or later is recommended. The notebook was developed for
Google Colab, but the generated dashboard can also be run locally.

### 1. Clone or download the project

Download the project files and open a terminal in the project directory.
Ensure the notebook and downloaded dataset workbook are available.

### 2. Create a virtual environment (recommended)

``` bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**

``` powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

``` bash
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install --upgrade pip
pip install openpyxl pandas numpy matplotlib seaborn plotly streamlit pytest
```

## Running the project in Google Colab

1.  Open Google Colab: <https://colab.research.google.com/>.
2.  Upload and open `Dissertation_Divyansh.ipynb`.
3.  Download the Online Retail II workbook from the UCI link above.
4.  Upload `online_retail_II.xlsx` when the notebook requests the
    dataset, if it is not already available in the working directory.
5.  Run the notebook cells in order, from dependency installation and
    data ingestion through cleaning, feature engineering, EDA and CSV
    export.
6.  Execute the cells that generate `dashboard_logic.py`, `app.py` and
    `test_colab_suite.py`.
7.  Run the automated test cell.
8.  Execute the final dashboard-launch cell. In Colab, it starts
    Streamlit and attempts to expose it through a Cloudflare Quick
    Tunnel. Use the generated temporary URL shown in the output to open
    the dashboard.

The temporary tunnel URL is session-dependent and should not be treated
as a permanent deployment address.

## Running the dashboard locally

First run the notebook's data preparation and file-generation steps, or
otherwise ensure that these files exist in the same project directory:

``` text
app.py
dashboard_logic.py
online_retail_cleaned.csv
```

Then start the application:

``` bash
streamlit run app.py
```

Open the local address shown in the terminal, normally:

<http://localhost:8501>

The dashboard loads `online_retail_cleaned.csv`. If this file is
missing, run the notebook's preprocessing and export cells first.

## Running the tests

After the notebook has generated `test_colab_suite.py` and
`online_retail_cleaned.csv`, run:

``` bash
pytest test_colab_suite.py -v
```

The test suite contains ten checks. A successful run should report all
ten tests as passed. If a test fails, check that the cleaned CSV exists
in the current working directory and that the generated files are up to
date.

## Important KPI interpretation

-   **Gross revenue:** Sum of qualifying positive-quantity sales line
    values (`Quantity × Price`).
-   **Return value:** Absolute monetary value of records classified as
    cancellations/returns by the implemented rules.
-   **Net revenue:** Gross revenue minus the separately identified
    return value in the dashboard KPI calculation.
-   **Average order value:** Gross revenue divided by the number of
    completed sales invoices in the dashboard logic.
-   **Return rate:** Return value divided by gross revenue, expressed as
    a percentage.

The notebook and dashboard contain related calculations for different
analytical views. Interpret metrics alongside the selected transaction
filter and the project's classification rules. In particular, the
implemented cancellation flag combines the `C` invoice prefix with
negative quantities; this is an analytical classification and may group
more than one type of credit/return activity.

## Limitations

-   The source data covers one retailer, not the entire UK e-commerce
    market.
-   The data is historical (December 2009 to December 2011), so it does
    not describe current retail conditions.
-   Some transactions have no customer identifier; these can contribute
    to sales and geographical analysis but cannot support
    identified-customer analysis.
-   Returns, cancellations, bad-debt entries and zero-price records are
    handled according to the project's defined rules. Different business
    definitions may produce different KPI values.
-   The dashboard supports descriptive and exploratory analysis. It is
    not a predictive model and does not establish causal relationships.
-   A Google Colab Cloudflare Quick Tunnel is temporary and is intended
    for session-based access, not permanent production hosting.

## Research context

This implementation supports the dissertation research on developing a
Python-based Business Intelligence dashboard for UK online retail
analytics. Its purpose is to integrate data preprocessing, KPI
development, exploratory analysis and interactive visualisation into one
analytical workflow to support tactical business-performance
exploration.

## Dataset citation and acknowledgement

Chen, D. (2012). *Online Retail II*. UCI Machine Learning Repository.\
<https://doi.org/10.24432/C5CG6D>

Dataset page: <https://archive.ics.uci.edu/dataset/502/online+retail+ii>

Please refer to the UCI dataset page for the dataset licence and usage
conditions.

------------------------------------------------------------------------

**Project:** UK Online Retail Business Intelligence Dashboard\
**Primary implementation:** Python / Jupyter Notebook\
**Dashboard:** Streamlit and Plotly
