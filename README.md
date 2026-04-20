## Overview
This notebook builds a customer analytics pipeline for retail transaction data. It cleans and transforms raw sales data into a Customer 360 dataset, performs RFM segmentation, predicts customer lifetime value (CLV), and trains churn prediction models to identify high-risk customers.

## Data
- Source file: `retail_transaction_data.csv`
- Processed data in notebook: cleaned completed orders, removed duplicates, handled missing values, and excluded guest transactions (`customer_id = 0`).
- Key derived fields:
  - `gmv` = quantity × unit_price
  - `gmv_final` with suspicious high-price rows capped
  - `order_status`, `order_month`, `order_year`, `order_quarter`, `day_of_week`

  ## Notebook Workflow
1. **Data preparation**
   - Load raw CSV data
   - Standardize column names
   - Convert dates and customer identifiers
   - Filter to completed orders and valid transactions
   - Build the Customer 360 dataset for paying customers

2. **Customer 360 insights**
   - Generate summary metrics: total transactions, unique customers, products, period, and total GMV

3. **RFM analysis**
   - Calculate Recency, Frequency, Monetary value per customer
   - Score each customer on a 1–5 scale for R, F, and M
   - Create combined RFM score and total RFM score

4. **Customer segmentation**
   - Segment customers using business-focused RFM rules, including:
     - Champions
     - Cannot Lose Them
     - Loyal Customers
     - New Customers
     - Potential Loyalists
     - Promising
     - At Risk
     - Hibernating
     - Lost
     - Need Attention
   - Generate segment-level metrics: customer count, average recency/frequency/monetary, and GMV contribution

5. **Visualization**
   - Bar charts for customer count and GMV by segment
   - Recency vs frequency bubble map
   - Segment contribution chart
   - Visual outputs saved as:
     - `11_rfm_segmentation.png`
     - `12_clv_prediction.png`
     - `12b_prob_alive_matrix.png`
     - `12c_clv_vs_prob_alive.png`
     - `13_churn_prediction.png`
     - `13_churn_prediction_fixed.png`

6. **CLV prediction**
   - Prepare transaction-level summary for the `lifetimes` library
   - Fit BG/NBD model for repeat purchase frequency
   - Fit Gamma-Gamma model for average transaction value
   - Compute 6-month customer lifetime value (CLV)
   - Merge CLV predictions back into the RFM dataset

7. **Churn definition and label creation**
   - Define churn as customers inactive for more than 90 days
   - Add a binary churn label to the dataset

8. **Feature engineering for churn**
   - Merge RFM, CLV, and behavioral features
   - Create a feature set including average order value, product breadth, and unit price behavior

9. **Churn modeling**
   - Train and compare models:
     - Logistic Regression
     - Random Forest
     - Gradient Boosting
   - Evaluate using classification reports and ROC AUC
   - Save churn evaluation visualizations

10. **Leakage prevention**
   - Rebuild models using a feature set that removes direct recency labels
   - Validate the final model using only behavior and predicted CLV signals

## Insights and Recommendations
- **Revenue concentration**: Champions account for a small share of customers but a large share of GMV.
- **Urgent retention targets**: `Cannot Lose Them`, `At Risk`, and `Hibernating` segments require immediate action.
- **CLV-driven budgeting**: Use predicted CLV to set maximum retention spend per segment.
- **Churn risk triage**: Prioritize outreach for high-risk, high-CLV customers.
- **Retention strategy**: Tailor actions by segment, with high-touch efforts for `Cannot Lose Them` and efficient digital campaigns for lower-priority segments.