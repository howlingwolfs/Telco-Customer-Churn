# Telco Customer Churn
Predict behavior to retain customers. You can analyze all relevant customer data and develop focused customer retention programs." 

Data Set Link: 
[IBM Sample Data Sets](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

Customer churn, or customer attrition, is the measure of customers who stop doing business with a company over a specific period, often seen in subscription models where customers cancel or fail to renew. It is expressed as a churn rate, and a lower rate indicates better customer retention, which is crucial because acquiring new customers is typically more expensive than keeping existing ones. Analyzing churn helps businesses understand customer satisfaction, identify issues with products or services, and improve long-term growth and profitability

## About Data:

Content
Each row represents a customer, each column contains customer’s attributes described on the column Metadata.

The data set includes information about:

Customers who left within the last month – the column is called Churn
Services that each customer has signed up for – phone, multiple lines, internet, online security, online backup, device protection, tech support, and streaming TV and movies
Customer account information – how long they’ve been a customer, contract, payment method, paperless billing, monthly charges, and total charges
Demographic info about customers – gender, age range, and if they have partners and dependents

### Column Details
* customerID: Customer ID
* gender: Whether the customer is a male or a female
* SeniorCitizen: Whether the customer is a senior citizen or not (1, 0)
* Partner: Whether the customer has a partner or not (Yes, No)
* Dependents: Whether the customer has dependents or not (Yes, No)
* tenure: Number of months the customer has stayed with the company
* PhoneService: Whether the customer has a phone service or not (Yes, No)
* MultipleLines: Whether the customer has multiple lines or not (Yes, No, No phone service)
* InternetService: Customer’s internet service provider (DSL, Fiber optic, No)
* OnlineSecurity: Whether the customer has online security or not (Yes, No, No internet service)
* OnlineBackup: Whether the customer has online backup or not (Yes, No, No internet service)
* DeviceProtection: Whether the customer has device protection or not (Yes, No, No internet service)
* TechSupport: Whether the customer has tech support or not (Yes, No, No internet service)
* StreamingTV: Whether the customer has streaming TV or not (Yes, No, No internet service)
* StreamingMovies: Whether the customer has streaming movies or not (Yes, No, No internet service)
* Contract: The contract term of the customer (Month-to-month, One year, Two year)
* PaperlessBilling: Whether the customer has paperless billing or not (Yes, No)
* PaymentMethod: The customer’s payment method (Electronic check, Mailed check, Bank transfer (automatic), Credit card
* MonthlyCharges: The amount charged to the customer monthly
* TotalCharges: The total amount charged to the customer
* Churn: Whether the customer churned or not (Yes or No)

### Columns Info:

<img width="364" height="479" alt="Capture" src="https://github.com/user-attachments/assets/87b29530-7d6a-43fb-8e1a-e11e5321446e" />

### Models Scores (Simple Model.ipynb)

<img width="406" height="242" alt="Capture" src="https://github.com/user-attachments/assets/5d629d29-1e41-478b-aec7-113ea20f439e" />

### Feature Importance
#### Decision Tree Classifier

<img width="892" height="522" alt="Capture" src="https://github.com/user-attachments/assets/665cf2ef-58d1-441a-bba9-8c3c6626360a" />

#### Random Forest

<img width="841" height="502" alt="Capture" src="https://github.com/user-attachments/assets/b21365d5-a403-4a62-b545-6a942cb3f8c0" />

#### Classification Using Keras

Model Summary

<img width="759" height="371" alt="Capture" src="https://github.com/user-attachments/assets/85fe75b8-231f-44d1-af26-7a7957389e97" />

#### Accuracy on training set is 79%

#### Accuracy on test set is 75%

<img width="743" height="480" alt="Capture" src="https://github.com/user-attachments/assets/15f522c5-24ce-474e-9ea8-851c585ce099" />

#### Loss: 0.4349 
#### Val Loss: 0.4565

<img width="707" height="479" alt="Capture" src="https://github.com/user-attachments/assets/eec221dd-be09-43b9-9d48-1f1d19da7f4a" />




