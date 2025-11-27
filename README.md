# Medical Insurance Cost Prediction

## Project Overview
This project predicts **medical insurance costs** using **Python**, **pandas**, and **machine learning models**.  
The goal is to help insurance companies estimate expected charges for clients based on demographic and health-related features.

---

## Dataset
The dataset used is the **Medical Insurance Cost Dataset** (`insurance.csv`) and contains the following columns:

| Column   | Description |
|----------|-------------|
| age      | Age of the individual |
| sex      | Gender (`male`/`female`) |
| bmi      | Body Mass Index |
| children | Number of children covered by insurance |
| smoker   | Whether the person smokes (`yes`/`no`) |
| region   | Residential region (`northeast`, `northwest`, `southeast`, `southwest`) |
| charges  | Annual medical insurance charges (target variable) |

Dataset source: [Kaggle - Medical Cost Personal Dataset](https://www.kaggle.com/mirichoi0218/insurance)

---

## Project Workflow
1. **Data Loading**  
2. **Data Cleaning**  
3. **Exploratory Data Analysis (EDA)**  
4. **Feature Engineering**  
5. **Modeling**  
6. **Hyperparameter Tuning**  
7. **Predictions**  
8. **Model Saving**

---

## Libraries Used
- pandas, numpy, matplotlib, seaborn  
- scikit-learn  
- joblib  

---

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/vishalyadav0403/Medical_Insurance_Cost_Prediction.git
   ```
2. Navigate to the project folder and open the notebook.
3. Install dependencies if needed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn joblib
   ```
4. Run the notebook cells sequentially.

---

## Example Prediction
```python
new_patient = pd.DataFrame([{
    'age': 40,
    'sex': 'female',
    'bmi': 28.5,
    'children': 2,
    'smoker': 'no',
    'region': 'southeast'
}])

predicted_charge = best_model.predict(new_patient)[0]
print(f"Predicted insurance charge: ${predicted_charge:.2f}")
```

---

## Author
**Vishal Yadav**  
[GitHub](https://github.com/vishalyadav0403)

