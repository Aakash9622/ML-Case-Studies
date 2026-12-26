# Machine Learning Practice

Learning exercises in data analysis and classical machine learning with Python. These are small practice notebooks, not production models.

| Folder | Notebook | What it does | Result |
|---|---|---|---|
| `1. Airbnb Case Study` | Airbnb_Case_Study | Cleaning and exploration of New York City Airbnb listings | Price and listing comparisons by area |
| `2. Linear Regression` | Property_Price | Predicts property price from area, bedrooms and age | R² 0.69 (training data) |
| `3. Logistic Regression` | Breast_Cancer | Classifies tumour diagnosis | 93.6% test accuracy |
| `3. Logistic Regression` | Smoker_data | Predicts disease from age, gender and smoking status | 75% training accuracy |
| `4. Decision Tree` | Play_tennis | Visualises an entropy-based tree | Toy dataset |
| `4. Decision Tree` | Possum_Gender_Determiner | Compares Logistic Regression, Decision Tree and Random Forest | 72%, 78%, 72% on 32 test rows |
| `5. K-Means Clustering` | Cgpa_iq | Clusters students by CGPA and IQ, using an elbow curve | 4 clusters |
| `5. K-Means Clustering` | Mall_customers | Segments customers by income and spending score | 5 clusters, silhouette 0.55 |

The Airbnb notebook needs `AB_NYC_2019.csv`. Place it in `1. Airbnb Case Study` before running.

## Run it
```bash
pip install -r requirements.txt
jupyter notebook
```
