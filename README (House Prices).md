# 🏡 House Price Prediction in India

This project predicts residential property prices in India using machine learning.  
It leverages a dataset with multiple property features such as size, number of rooms, year built, condition, grade, and location.

---

## 📂 Dataset
- Source: [Kaggle - House Prices India](https://www.kaggle.com/datasets/sukhmandeepsinghbrar/house-prices-india)  
- Features include:
  - Bedrooms, bathrooms
  - Living area & lot area
  - Floors, condition, grade
  - Year built & renovated
  - Geographic coordinates
  - Nearby schools, distance to airport
  - Target: **Price**

---

## ⚙️ Project Workflow
1. **Data Exploration**: Inspect dataset, structure, and summary statistics.  
2. **Data Preprocessing**: Handle missing values, duplicates, and feature scaling.  
3. **Visualization**: Correlation heatmaps, scatter plots, and distribution analysis.  
4. **Model Training**: Machine learning models for regression were applied.  
5. **Evaluation**: Model performance assessed using standard metrics (R², RMSE, MAE).  

---

## 📊 Results
Three models were tested to predict house prices:  

- **Decision Tree Regressor**: Showed slightly better performance in terms of **MAE (Mean Absolute Error)**, meaning it captured individual prediction errors fairly well.  
- **Linear Regression**: Produced the lowest **MSE (Mean Squared Error)**, making it the best model overall for minimizing squared prediction errors.  
- **Random Forest Regressor**: Did not significantly outperform the others, likely due to the limited number of feature vectors used.  

👉 Overall, **Linear Regression was the best model** in this setup, though all models could be improved with richer feature engineering and hyperparameter tuning.  

---

## 🚀 Future Enhancements
- Add new features (amenities, transport, crime rates, etc.)  
- Advanced algorithms (XGBoost, CatBoost, Deep Learning)  
- Hyperparameter tuning for optimization  
- Build a **web app** (Flask/Django/Streamlit) for user interaction  
- Deploy the model on cloud platforms (AWS, GCP, Heroku)  
- Create an **interactive dashboard** for visualization and insights  

---

## 📦 Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/your-username/house-price-india.git
cd house-price-india
pip install -r requirements.txt
```

---

## ▶️ Usage
Run the Jupyter Notebook:
```bash
jupyter notebook House_Prediction_(Inida).ipynb
```

Or execute predictions via Python script (if implemented):
```bash
python predict.py
```

---

## 🎥 Reference
- [YouTube Walkthrough](https://www.youtube.com/watch?v=Fw6cwl1KeqA&list=PLTsu3dft3CWg69zbIVUQtFSRx_UV80OOg&index=4)

---

## 👨‍💻 Author
Developed by Mohammed Zakyi
