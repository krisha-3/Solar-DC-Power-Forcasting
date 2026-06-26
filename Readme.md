# ☀️ Solar DC Power Forecasting App

A Machine Learning web application built with **Python**, **Streamlit**, and **Scikit-learn** to predict **Solar DC Power Generation** using real-world weather sensor and solar generation data.

The application allows users to input environmental conditions such as irradiation, module temperature, ambient temperature, and date/time to estimate the expected DC power output of a solar power plant.

---

## 🚀 Features

- Predict Solar DC Power Generation
- Interactive Streamlit web interface
- Weather sensor data preprocessing
- Date & Time feature extraction
- Machine Learning based prediction
- Fast and lightweight prediction using Joblib model loading
- User-friendly dark themed interface
- Real-time prediction results

---

## 🛠️ Tech Stack

- **Python**
- **Streamlit**
- **Scikit-learn**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Joblib**

---
## 📊 Dataset

The model is trained using two datasets collected from a solar power plant:

### Generation Data

Contains the historical solar power generation information including:

- DC Power
- AC Power
- Daily Yield
- Total Yield
- Timestamp

### Weather Sensor Data

Contains environmental parameters affecting solar power generation:

- Irradiation
- Module Temperature
- Ambient Temperature
- Timestamp

The datasets are merged using the timestamp to prepare the final training dataset.

---

## 🧠 Machine Learning Workflow

1. Load generation and weather datasets
2. Clean missing values
3. Merge datasets using timestamp
4. Extract Date & Time features
5. Select relevant input features
6. Split training and testing data
7. Train Machine Learning model
8. Save trained model using Joblib
9. Deploy using Streamlit

---

## ⚙️ Input Features

The application accepts the following inputs:

| Feature | Description |
|----------|-------------|
| Date & Time | Timestamp of prediction |
| Irradiation | Solar radiation intensity |
| Module Temperature | Temperature of solar panel |
| Ambient Temperature | Surrounding air temperature |

---

## 📈 Output

The model predicts:

- **Solar DC Power (kW)**

Example:

```
Predicted DC Power: 198912.47 kW
```

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Solar-DC-Power-Forecasting.git
```

Navigate into the project

```bash
cd Solar-DC-Power-Forecasting
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Streamlit application

```bash
streamlit run app.py
```

---

## 📚 Required Libraries

```text
streamlit
scikit-learn
pandas
numpy
matplotlib
joblib
```

Or install manually

```bash
pip install streamlit scikit-learn pandas numpy matplotlib joblib
```

---

## 🖥️ User Interface

The application provides a clean and interactive interface where users can:

- Select Date & Time
- Enter Irradiation
- Enter Module Temperature
- Enter Ambient Temperature
- Predict Solar DC Power instantly

---

## 📉 Model Performance

The machine learning model was trained on historical solar generation and weather sensor datasets to learn the relationship between environmental conditions and DC power generation.

---

## 👨‍💻 Author

**Krisha Pandya**

Computer Engineering Undergraduate

Interested in Machine Learning, Full Stack Development, and Data Science.