# E-Commerce Sales and Customer Behaviour Analytics Dashboard

## 1. Introduction
This project focuses on analysing e-commerce sales data using Python. It explores product sales, customer purchasing patterns, and category-wise performance through data analysis and visualisation.

## 2. Project Objectives
- Analyse e-commerce sales data.
- Compare sales across product categories.
- Understand the relationship between product price and quantity sold.
- Create visualisations to present important findings.
- Build an interactive dashboard using Plotly.

## 3. Dataset Description
The project uses a sample dataset containing **20 records**.

The dataset includes:
- Product
- Category
- Price
- Quantity
- Order_Date
- Sales

Sales is calculated by multiplying Price by Quantity.

## 4. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Plotly
- Google Colab

## 5. Project Implementation
The following steps were performed:

1. Created a sample e-commerce dataset.
2. Inspected the dataset using `shape`, `info()`, `describe()` and `value_counts()`.
3. Checked for missing values and duplicate records.
4. Performed correlation analysis between Price and Quantity.
5. Used `groupby()` to calculate category-wise sales.
6. Created visualisations for category sales, product sales, and price versus quantity.
7. Created an interactive dashboard using Plotly.
8. Exported the dashboard as an HTML file.

## 6. Project Files

| File | Description |
|---|---|
| ECommerce_Analysis.ipynb | Python analysis notebook |
| dataset.csv | Sample e-commerce dataset |
| dashboard (1).html | Interactive Plotly dashboard |
| ReflectioN.docx | Project reflection |

## 7. Results and Findings
The analysis helps compare sales across product categories and individual products. It also shows the relationship between product prices and quantities sold. The visualisations make the sales information easier to understand.

## 8. Conclusion
This project demonstrates how Python libraries can be used for basic e-commerce data analysis and visualisation. The interactive dashboard presents the results in an easy-to-understand format.

## 9. How to Run
1. Download the project files.
2. Open `ECommerce_Analysis.ipynb` in Google Colab.
3. Upload `dataset.csv` if required.
4. Run the notebook cells in order.
5. Open `dashboard (1).html` in a web browser to view the interactive dashboard.
