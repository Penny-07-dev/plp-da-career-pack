# Interview Preparation – Nambafu Penina

## 1. Tell me about yourself and why you are interested in Data Analytics.

My name is Nambafu Penina. I have a Diploma in Accounting and Finance and professional experience in accounting and administration. I developed an interest in Data Analytics because I realised how important data is in helping organisations understand performance and make informed decisions. Through the PLP Data Analytics programme, I gained practical experience in Python, SQL, Excel, data cleaning and data analysis. My PesaPap capstone project allowed me to apply these skills to customer and transaction data. My goal is to combine my accounting knowledge and analytical skills to support better business decisions.

## 2. How would you identify and handle missing data?

First, I would inspect the dataset to understand its structure and identify missing values. Using Python and Pandas, I can use `isna().sum()` to count missing values in each column and `info()` to inspect data types and non-null counts.

I would then determine why values are missing and how important the affected columns are. Depending on the situation, I might remove records if appropriate, use the mean or median for numerical data, or use the mode or an Unknown category for categorical data. Finally, I would validate the cleaned dataset and check for duplicates and inconsistencies.

## 3. How would you retrieve all customers, including those who have never made a transaction?

I would use a LEFT JOIN. The customers table would be on the left, and the transactions table would be on the right. This returns every customer, including those without matching transactions. Customers without transactions would have NULL values in the transaction columns.

Example:

```sql
SELECT
    customers.customer_id,
    customers.customer_name,
    transactions.transaction_id
FROM customers
LEFT JOIN transactions
    ON customers.customer_id = transactions.customer_id;
```

## 4. Would you use the mean or median to represent salaries when there is an extreme outlier?

I would use the median because it is less affected by extreme values. For example, if most employees earn between UGX 1 million and UGX 3 million but one executive earns UGX 30 million, the high salary can pull the mean upwards. The median gives the middle value when salaries are arranged in order and is more representative of a typical employee's salary in this situation.

## 5. How would you investigate a sudden 30% decline in sales?

First, I would verify the reported decline by comparing sales for the current month with the previous month. I would check the data for missing values, duplicates and incorrect records.

Next, I would break down sales by product, branch and sales channel to identify where the decline occurred. I would investigate possible causes such as stock shortages, price changes, reduced demand or changes in marketing. I would then present the findings using Excel or an appropriate visualisation tool and recommend solutions based on evidence.

## 6. STAR behavioural story: Describe a challenge you faced during a project.

**Situation:** During my PesaPap customer analytics capstone, I discovered duplicate transaction records in the dataset.

**Task:** I needed to clean the data so that the analysis would be based on reliable records.

**Action:** I used Python and Pandas to inspect the transaction data, identify duplicate records and remove them. I then checked the cleaned dataset.

**Result:** I removed 30 duplicate transaction records, leaving 30,000 cleaned transactions for further analysis. This taught me the importance of data quality and validation before analysis.

## 7. STAR behavioural story: Tell me about a time you worked with others to achieve a common goal.

**Situation:** At Chester Investments Ltd, I worked with colleagues on creating customer portfolios and disbursing funds to clients.

**Task:** My responsibility involved verifying customer documents, preparing customer records and checking figures to support accurate and timely disbursements.

**Action:** I worked closely with my colleagues, coordinated the required tasks, checked customer information and figures carefully, and supported the disbursement process to ensure accuracy.

**Result:** We worked together to complete the customer portfolio and disbursement tasks. This experience strengthened my teamwork, communication, attention to detail and time-management skills.

## 8. What are your career goals?

My goal is to become a skilled Data Analyst who can combine accounting knowledge with technical analytical skills. I want to help organisations understand their data, identify trends, solve business problems and make informed decisions. I am committed to continuous learning and building practical experience through projects.
