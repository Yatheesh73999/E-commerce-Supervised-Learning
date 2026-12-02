# E-commerce Supervised Learning

An exploratory machine-learning project that applies supervised classification and regression to e-commerce order data. It compares multiple baseline models for predicting order status and estimating net sales.

## Project goals

- Predict `Order_Status` as a classification task.
- Estimate `Net_Sales` as a regression task.
- Compare linear, instance-based, margin-based, tree, and ensemble models using held-out test data.
- Demonstrate preprocessing with scikit-learn pipelines, including imputation, scaling, and one-hot encoding.

## Notebook

Open [`ecommerce_supervised_learning.ipynb`](ecommerce_supervised_learning.ipynb) and run its cells in order. The notebook:

1. Loads and inspects the data, including missing values and summary statistics.
2. Builds classification pipelines for Logistic Regression, Decision Tree, SVM, K-Nearest Neighbors, Random Forest, and Gradient Boosting.
3. Compares classification metrics and plots a confusion matrix for the selected classifier.
4. Builds regression pipelines for Linear, Ridge, Lasso, Decision Tree, SVR, K-Nearest Neighbors, Random Forest, and Gradient Boosting.
5. Compares regression errors and R-squared, and plots actual versus predicted sales.
6. Shows example predictions from the held-out test set.

The notebook uses a reproducible 80/20 train/test split. Its reported results are exploratory and depend on the supplied data; they are not performance guarantees.

## Data requirements

The source dataset is intentionally not included. It contains customer identifiers and transaction-level attributes, so confirm that you have permission to use and share your copy before placing it in this repository.

Save an authorized dataset as `ecommerce_customer.csv` in the repository root. The notebook expects these columns:

```text
Order_ID, Customer_ID, Order_Date, Customer_Age, Customer_Segment, City,
Region, Category, Product_Name, Sales_Channel, Payment_Method, Device,
Quantity, Unit_Price, Discount_Pct, Discount_Amount, Gross_Amount,
Net_Sales, Estimated_Cost, Profit, Profit_Margin_Pct, Shipping_Days,
Customer_Rating, Delivery_Rating, Return_Status, Order_Status,
Marketing_Source, Customer_Loyalty_Points, Website_Session_Minutes,
Items_Viewed, Previous_Orders, Customer_Satisfaction
```

The notebook imputes missing feature values within its preprocessing pipelines. It needs `Net_Sales` values for the regression target and valid `Order_Status` labels for the classification target.

## Run locally

Python 3.10 or newer is recommended.

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook from the repository root so its relative dataset path resolves. The dataset is ignored by Git; it will remain local.

## Evaluation

Classification is evaluated with accuracy, weighted precision, recall and F1, a classification report, and a confusion matrix. Regression uses mean absolute error (MAE), root mean squared error (RMSE), and R-squared (R²). These metrics summarize this dataset and split only.

## Limitations

- A random split does not establish that the models generalize to future orders, different regions, or other businesses.
- The project is exploratory and does not include temporal validation or deployment monitoring.
- Review input features for target leakage and suitability before interpreting scores or using predictions for business decisions.
- Customer and transaction data may be sensitive; do not commit private or unlicensed data.
