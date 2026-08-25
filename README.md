#  Time-Series Forecasting using Deep Learning (LSTM)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/TensorFlow-DeepLearning-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/Model-LSTM-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge">
</p>

---

##  Project Overview
This project implements a **Deep Learning-based Time-Series Forecasting system** using LSTM networks to predict weather conditions.<br>
It captures temporal dependencies in sequential data to forecast:<br>

- 🌡️ Temperature  
- 💧 Humidity  
- 🌬️ Wind Speed  

Unlike traditional models, this approach effectively learns **long-term patterns and non-linear relationships** in time-series data.

---

##  Key Highlights
-  Multivariate Time-Series Forecasting<br>
-  Deep Learning using LSTM & Bidirectional LSTM<br>
-  Optimized using Early Stopping & Dropout<br>
-  Achieved low error rates (MAE < 2.5)<br>
-  Strong generalization without overfitting<br>

---

##  Model Architecture
Input Sequence → LSTM → LSTM → Dropout → Dense → Output

### 🔹 Advanced Model
- Bidirectional LSTM  
- Batch Normalization  
- Dense Layers  

✔ Designed to capture both **short-term & long-term dependencies**

---

## Results & Performance

| Feature        | MAE   | RMSE  | MAPE |
|----------------|------|------|------|
| Temperature 🌡️ | 0.16 | 1.60 | 2.79 |
| Humidity 💧     | 1.88 | 1.50 | 3.22 |
| Wind Speed 🌬️  | 0.82 | 1.03 | 2.08 |

 Model shows highest accuracy in **temperature prediction** and stable performance across all features.

---

## 📊 Visual Results
- Training vs Validation Loss Curve  
- Actual vs Predicted Graphs  
- Clear temporal pattern learning  

 Model converges around **~15 epochs without overfitting** 

---

##  Tech Stack
- Python 
- Pandas & NumPy  
- Matplotlib  
- Scikit-learn  
- TensorFlow / Keras  

---
## How It Works
- 1.Data preprocessing & normalization
- 2.Convert time-series → sequences
- 3.Train LSTM model
- 4.Predict future values
- 5.Evaluate using MAE, RMSE, MAPE
## ⚠️ Limitations
- Depends on historical data quality
- Fixed window size
- High computational cost
## Future Improvements
- Attention Mechanism
- Transformer Models
- Real-time deployment
- Weather API integration
## Why This Project Stands Out
✔ Real-world problem (Weather Forecasting)<br>
✔ Advanced Deep Learning (LSTM)<br>
✔ Strong evaluation metrics<br>
✔ Clean pipeline from data → model → results<br>
## Result Graphs
<img width="700" height="436" alt="Screenshot 2026-04-01 211045" src="https://github.com/user-attachments/assets/cb76414f-9d83-4787-9552-cf38d0444a33" />
<img width="738" height="433" alt="Screenshot 2026-04-01 211051" src="https://github.com/user-attachments/assets/d0bbf693-4e27-4e6f-8e00-05447587a5a1" />
<img width="774" height="513" alt="Screenshot 2026-04-01 211056" src="https://github.com/user-attachments/assets/8dd22df9-8a2a-433f-8e36-54bb976da363" />
<img width="756" height="467" alt="Screenshot 2026-04-01 211101" src="https://github.com/user-attachments/assets/e02fde47-c6b9-46a7-bfb6-2832d96156f9" />

