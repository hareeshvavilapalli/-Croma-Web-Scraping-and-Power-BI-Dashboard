# 🛒 Croma Web Scraping & Power BI Dashboard

An end-to-end data extraction and visualization project using **Python, Selenium, Pandas, and Microsoft Power BI** to collect, process, analyze, and visualize electronic product information from Croma.

## 📌 Project Overview

This project automates the collection of electronic product details from the Croma e-commerce website using Selenium WebDriver.

The extracted information is processed and cleaned using Python and Pandas. The resulting dataset is used to build an interactive Power BI dashboard that helps users explore product categories, compare prices, and identify high-priced products.

The project demonstrates how web automation, data processing, and business intelligence tools can work together in a real-world data analytics workflow.

## 🎯 Project Objectives

- Automate product data collection from Croma.
- Extract product names, categories, prices, and product URLs.
- Collect information across multiple electronic product categories.
- Clean and organize raw data using Pandas.
- Perform basic exploratory data analysis.
- Create interactive visualizations using Power BI.
- Make product price comparisons easier.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Selenium | Browser automation and web scraping |
| Chrome WebDriver | Browser interaction |
| WebDriver Manager | ChromeDriver management |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Development and execution |
| Microsoft Power BI | Interactive dashboard creation |

## 🔄 Project Workflow

1. **Website Access:** Open the Croma website using Selenium WebDriver.
2. **Category Selection:** Navigate through different product categories.
3. **Data Extraction:** Collect product names, prices, categories, and URLs.
4. **Data Storage:** Store the extracted information in Python data structures.
5. **Data Cleaning:** Remove currency symbols, commas, and invalid records using Pandas.
6. **Data Analysis:** Calculate category-wise product counts, average prices, and maximum prices.
7. **CSV Export:** Save the processed dataset as a CSV file.
8. **Dashboard Development:** Import the cleaned dataset into Power BI and create interactive visualizations.

## 📂 Product Categories

The project is configured to collect product information from these categories:

- Mobiles
- Laptops
- Televisions
- Refrigerators
- Air Conditioners
- Washing Machines

Actual product availability and extraction results depend on the website and its current page structure.

## 📊 Data Collected

The extracted dataset contains the following fields:

| Column | Description |
|---|---|
| Category | Product category |
| Title | Product name |
| Price | Product price |
| Link | Product webpage URL |

## 📈 Data Analysis

The project performs basic exploratory data analysis, including:

- Category-wise product count.
- Average product price by category.
- Highest-priced product in each category.
- Product price comparisons.
- Identification of missing or invalid records.

## 📊 Power BI Dashboard

The Power BI dashboard is designed to provide insights through:

- Category-wise product price analysis.
- Top 10 highest-priced products.
- Product price distribution.
- Product details and clickable product links.

The dashboard is available in the repository as a Power BI `.pbix` file.

### Dashboard Preview

![Croma Power BI Dashboard](image.png)

## 📁 Repository Structure

```text
Selenium-Mini-Project-final/
│
├── Selenium.ipynb
│   └── Python Selenium web scraping and data analysis
│
├── project selenium.pbix
│   └── Power BI dashboard
│
├── image.png
│   └── Dashboard preview
│
└── README.md
    └── Project documentation
```

The cleaned CSV is generated when the notebook is executed. Add it to the repository if you want users to be able to reproduce the dashboard without running the scraper.

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9 or above
- Google Chrome
- Jupyter Notebook
- Microsoft Power BI Desktop (for opening the dashboard)

### Step 1: Clone the Repository

```bash
git clone https://github.com/hareeshvavilapalli/Selenium-Mini-Project-final.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Selenium-Mini-Project-final
```

### Step 3: Install Required Libraries

```bash
pip install selenium webdriver-manager pandas matplotlib seaborn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Selenium.ipynb` and execute the notebook cells in order.

### Step 5: Generate the Dataset

After successfully running the scraping and cleaning sections, the notebook generates CSV files, including:

- `croma_all_categories.csv`
- `croma_cleaned_products.csv`

### Step 6: Open the Power BI Dashboard

Open `project selenium.pbix` using Microsoft Power BI Desktop.

If necessary, update the dataset source to point to the generated cleaned CSV file and refresh the dashboard.

## ⚠️ Limitations

- Scraping results depend on the website's HTML structure.
- Website updates may require changes to CSS selectors.
- Dynamic product loading can affect the number of extracted records.
- Some product information may be unavailable or missing.
- The dataset represents the products collected during execution and is not a live price-tracking system.

## 🚀 Future Enhancements

- Implement explicit Selenium waits for more reliable scraping.
- Add pagination and repeated scrolling support.
- Improve error handling and logging.
- Implement duplicate product detection.
- Add automated data validation.
- Schedule periodic data collection.
- Expand dashboard KPIs and category comparisons.
- Develop a historical product price tracking system.

## 🎓 Learning Outcomes

Through this project, I explored:

- Browser automation using Selenium WebDriver.
- Web element identification using CSS selectors.
- Data extraction using Python.
- Data cleaning and transformation using Pandas.
- Exploratory data analysis.
- Interactive dashboard development using Power BI.
- Integration of data collection and business intelligence workflows.

## 👨‍💻 Author

**Hareesh Vavilapalli**

Computer Science and Engineering – Artificial Intelligence & Machine Learning

GitHub: [hareeshvavilapalli](https://github.com/hareeshvavilapalli)

---

⭐ If you find this project useful, feel free to explore the repository.

**Note:** This project is intended for educational purposes. Website access and data collection should respect the website's terms of service and applicable usage restrictions.
