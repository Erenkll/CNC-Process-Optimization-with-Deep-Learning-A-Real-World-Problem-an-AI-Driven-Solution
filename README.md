# 🤖 CNC Process Optimization: A Real-World Problem, an AI-Driven Solution  

---

## 🏭 Introduction  

In the realm of CNC (Computer Numerical Control) manufacturing, continuous process monitoring plays a crucial role in ensuring **efficiency, quality, and reliability**. Traditional methods often rely on manual inspection or basic statistics, which can miss subtle but important process changes.

With the advent of **deep learning**, it has become possible to analyze complex multivariate time series data from CNC sensors to detect inefficiencies, predict failures, and optimize machining operations.

This project represents a **real-world industrial problem** — optimizing a CNC machining process through **AI-driven time series analysis** using real sensor data collected from an operational CNC setup.

---

## 🎯 Project Purpose  

The primary goal of this project is to leverage **deep learning methodologies** for **time series analysis** in CNC process optimization.  
By using real multivariate sensor data, this study aims to:

- 🔍 **Detect anomalies and inefficiencies** in CNC processes.  
- ⚙️ **Forecast machine behavior** and temperature trends in real-time.  
- 🧩 **Enable predictive maintenance** and reduce downtime.  
- 📊 **Improve process stability** and energy efficiency through data-driven insights.

Ultimately, this project bridges **AI research and industrial application**, providing an early step toward **intelligent manufacturing systems**.

---

## 📚 Dataset Overview  

The dataset used in this project originates from a **university lecture on industrial automation**, containing **real sensor readings** from a CNC machine during machining operations.  
Each row represents a timestamped set of sensor measurements recorded during real machining sessions.

| Column | Description |
|:--------|:-------------|
| **Humidity** | Humidity level recorded during machining. |
| **Pressure** | Pressure measured inside the CNC machine. |
| **AccelX, AccelY, AccelZ** | Linear acceleration across X, Y, Z axes. |
| **GyroX, GyroY, GyroZ** | Angular velocity (rotational motion) along each axis. |
| **T** | Temperature in °C (target variable for prediction). |
| **Noise** | Noise level captured during machining (related to tool wear and vibration). |
| **Light** | Light intensity detected by environmental sensors. |
| **Timestamp** | The exact moment of data recording, enabling time series analysis. |

---

## 🔍 Methodology  

### 1️⃣ Data Preprocessing  
- Time series normalization and window segmentation for sequence learning.  
- Handling sensor synchronization and missing values.  
- Standardized scaling of features for neural network training.  

### 2️⃣ Model Architecture  
The model was designed using **TensorFlow/Keras** with a deep LSTM-based architecture:  

- `LSTM(128, return_sequences=True)`  
- `Dropout(0.2)`  
- `LSTM(64)`  
- `Dense(32, activation='relu')`  
- `Dense(1)`  

### 3️⃣ Training Configuration  

| Parameter | Value |
|:-----------|:-------|
| **Optimizer** | Adam |
| **Loss Function** | Mean Squared Error (MSE) |
| **Epochs** | 50 |
| **Batch Size** | 32 |
| **Framework** | TensorFlow / Keras |
| **Target Variable** | Temperature (T) |
| **Input Features** | Multivariate sensor data |

---

## ⚙️ Configuration Summary  

- **Optimizer:** Adam  
- **Loss:** Mean Squared Error (MSE)  
- **Framework:** TensorFlow / Keras  
- **Input Features:** Multivariate sensor data  
- **Target:** Temperature (T) prediction  

---

## 🔬 Hyperparameter Exploration  

Despite extensive tuning of **learning rate**, **batch size**, **dropout**, and **layer depth**, improvement was **limited**.  
The model proved **robust** but highlighted the non-linear and highly dynamic nature of CNC sensor data — meaning that performance gains depend more on **better feature engineering** than pure parameter tuning.

This experimentation provided valuable insights into the **sensitivity of the model** and possible directions for future work, including advanced architectures or ensembling techniques.

---

## 📈 Model Performance Summary  

After comprehensive training and evaluation, the model achieved the following metrics:

| Metric | Training | Testing |
|:-------|:---------:|:--------:|
| **MAE (Mean Absolute Error)** | **0.0463** | **0.0473** |
| **RMSE (Root Mean Squared Error)** | **0.0612** | **0.0634** |
| **MAPE (Mean Absolute Percentage Error)** | **4.62 %** | **4.73 %** |
| **R² (Coefficient of Determination)** | **0.8575** | **0.8537** |

---

## ✅ Interpretation of Metrics  

- **Low MAE and RMSE:** Minimal average deviation between predicted and actual values.  
- **MAPE < 5 %:** Predictions are within a few percent of true temperature readings.  
- **High R² (~0.85):** The model explains approximately **85 % of variance** in temperature data.  
- **No overfitting:** Similar train/test performance confirms stable generalization.  

These results validate the effectiveness of the model for **real-time CNC temperature forecasting**.

---

## 📉 Detailed Analysis  

- **Prediction Accuracy:** Model predictions align closely with actual sensor data.  
- **Residual Distribution:** Errors are symmetrically centered around zero, confirming low bias.  
- **Volatility Sensitivity:** Slight lag observed during rapid temperature shifts — a known LSTM behavior.  

---

## 📊 Visual Results  

Below is a visual comparison of **actual vs predicted temperature values**:

![Model Performance](model_performance.png)

### Visual Interpretation  
- The blue line (**actual**) and orange line (**predicted**) follow nearly identical patterns.  
- Small deviations appear during high-volatility intervals, representing real thermal shocks in machining.  

---

## 🚀 Results Summary  

| Key Finding | Description |
|--------------|-------------|
| **Real Industrial Data** | Based on real CNC sensor recordings collected in an educational-industry collaboration. |
| **Accurate Forecasting** | Achieved **R² = 0.8537** and **MAE = 0.0473** on test data. |
| **Stable Training** | No overfitting observed — consistent generalization across datasets. |
| **Volatility Limitation** | Minor delay in rapid process changes, typical for sequence models. |
| **Industrial Relevance** | Enables proactive fault detection and predictive maintenance in CNC environments. |

---

## 🧠 Insights and Future Work  

While hyperparameter tuning yielded limited improvement, this project successfully demonstrated the **real-world applicability of deep learning** in CNC process monitoring.  

### Future directions include:  
- Introducing **feature-level engineering** (frequency domain transforms, spectral features).  
- Implementing **hybrid CNN-LSTM** architectures for enhanced temporal-spatial learning.  
- Exploring **transfer learning** across different CNC materials or machining setups.  
- Integrating models into **real-time CNC dashboards** for operator feedback and automated control.

---

## 🏁 Conclusion  

This project demonstrates that **deep learning can effectively model and forecast CNC process behavior** using multivariate time series sensor data.  
Even with modest architecture and simple preprocessing, the system achieved **strong predictive performance**, confirming the potential of AI-driven optimization in manufacturing.

By applying such techniques, **manufacturers can minimize downtime, enhance process stability, and improve overall efficiency**, bridging the gap between human expertise and machine intelligence.

---

## 🧩 Tech Stack  

- **Programming Language:** Python  
- **Frameworks:** TensorFlow, Keras  
- **Data Libraries:** Pandas, NumPy, Scikit-learn  
- **Visualization:** Matplotlib, Seaborn  
- **Notebook Environment:** Jupyter  