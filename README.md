# IBM Telco Customer Churn

End-to-end churn project on the IBM Telco customer churn dataset: data loading into PostgreSQL, a Power BI dashboard, and a machine-learning model to predict which customers are likely to churn.

## Files
| File | Description |
|---|---|
| `IBM Churn Analysis.ipynb` | Loads the dataset and writes it to a PostgreSQL table |
| `churn_prediction.ipynb` | Feature preparation and Random Forest churn classifier |
| `Churn Analysis.pbix` | Power BI churn dashboard |
| `Telco_customer_churn.csv` | Source dataset |
| `Prediction_Data.csv` | Data used for scoring / predictions |
| `Analysis.sql` | SQL queries |

## Setup
The PostgreSQL connection reads credentials from environment variables: `PG_PASSWORD` (required), and optionally `PG_USER`, `PG_HOST`, `PG_PORT`.

## Tech
Python · pandas · scikit-learn · seaborn · PostgreSQL · SQLAlchemy · Power BI
