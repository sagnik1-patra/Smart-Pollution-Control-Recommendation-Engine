# Smart Pollution Control Recommendation Engine using AIS
## 📌 Project Overview

The **Smart Pollution Control Recommendation Engine using AIS (Artificial Immune System)** is an intelligent machine learning system designed to analyze air pollution data, classify pollution severity, predict pollution levels, and generate actionable pollution control recommendations.

The system leverages:

- Random Forest Classification
- Random Forest Regression
- Artificial Neural Networks (ANN)
- Artificial Immune System (AIS) Optimization Framework
- Data Analytics and Visualization

to provide pollution monitoring and decision-support capabilities.

---

## 🎯 Objectives

The primary objectives of this project are:

- Predict pollution severity levels.
- Forecast pollution concentration values.
- Recommend pollution control measures.
- Analyze pollution patterns across locations.
- Generate visual analytics for decision making.
- Store trained models for future deployment.

---

![ANN Training Accuracy](ais_ann_training_accuracy_graph.png)

---

## 📂 Dataset Information

The dataset contains pollution monitoring records including:

| Feature | Description |
|----------|------------|
| Country | Country Name |
| State | State Name |
| City | City Name |
| Station | Monitoring Station |
| Latitude | Station Latitude |
| Longitude | Station Longitude |
| Pollutant ID | Pollutant Type |
| Pollutant Min | Minimum Recorded Value |
| Pollutant Max | Maximum Recorded Value |
| Pollutant Avg | Average Pollution Value |
| Last Update | Timestamp |

---

## 🏗️ System Architecture

```text
Pollution Dataset
        │
        ▼
Data Cleaning & Preprocessing
        │
        ▼
Feature Engineering
        │
        ▼
Severity Classification
        │
        ├─────────────► Random Forest Classifier
        │
        ├─────────────► ANN Classifier
        │
        ▼
Pollution Prediction
        │
        ▼
Random Forest Regressor
        │
        ▼
Recommendation Engine
        │
        ▼
Graphs + Reports + Saved Models
```

---

## ⚙️ Methodology

### Step 1: Data Preprocessing

The dataset is cleaned and transformed by:

- Handling missing values
- Converting timestamps
- Feature extraction
- Encoding categorical variables
- Feature scaling

---

### Step 2: Pollution Severity Classification

Pollution levels are categorized into four classes:

| Pollution Average | Severity |
|-------------------|-----------|
| ≤ 50 | Low |
| 51 – 100 | Moderate |
| 101 – 200 | High |
| > 200 | Critical |

---

### Step 3: Recommendation Generation

Based on pollutant type and severity, recommendations are generated automatically.

Examples:

| Condition | Recommendation |
|------------|---------------|
| High PM2.5 | Control road dust |
| Critical PM10 | Restrict construction |
| High NO₂ | Promote public transport |
| High SO₂ | Reduce coal burning |
| High CO | Improve traffic management |

---

### Step 4: Machine Learning Models

#### Random Forest Classifier

Used for:

- Pollution severity classification
- Multi-class prediction

Advantages:

- Robust
- Handles nonlinear relationships
- High interpretability

---

#### Artificial Neural Network

Architecture:

```text
Input Layer
     ↓
Dense (64)
     ↓
Dropout
     ↓
Dense (32)
     ↓
Dropout
     ↓
Output Layer (4 Classes)
```

Used for:

- Pollution severity prediction
- Deep pattern learning

---

#### Random Forest Regressor

Used for:

- Pollution concentration forecasting
- Numerical prediction

Outputs:

- Predicted Pollutant Average

---

## 🧠 AIS Optimization

Artificial Immune System (AIS) principles are applied to:

- Feature optimization
- Adaptive learning
- Pattern recognition
- Intelligent decision support

AIS improves:

- Prediction stability
- Model robustness
- Generalization performance

---

## 📊 Generated Visualizations

The project automatically generates:

### Accuracy Graph

```text
ais_accuracy_graph.png
```

Comparison of model classification accuracy.

---

### Confusion Matrix Heatmap

```text
ais_confusion_matrix_heatmap.png
```

Displays Random Forest classification performance.

---

### ANN Confusion Matrix Heatmap

```text
ais_ann_confusion_matrix_heatmap.png
```

Displays ANN classification performance.

---

### Model Comparison Graph

```text
ais_comparison_graph.png
```

Compares:

- Random Forest
- ANN

---

### Prediction Graph

```text
ais_prediction_graph.png
```

Shows:

- Actual Pollution Values
- Predicted Pollution Values

---

### Regression Metrics Graph

```text
ais_result_graph.png
```

Displays:

- MAE
- RMSE
- R² Score

---

### ANN Training Accuracy Graph

```text
ais_ann_training_accuracy_graph.png
```

Displays training and validation accuracy progression.

---

### ANN Training Loss Graph

```text
ais_ann_training_loss_graph.png
```

Displays training and validation loss progression.

---

## 📈 Evaluation Metrics

### Classification Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### Regression Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📁 Generated Files

### Models

```text
ais_ann_model.h5
ais_rf_classifier.pkl
ais_rf_regressor.pkl
ais_scaler.pkl
ais_label_encoders.pkl
```

---

### CSV Files

```text
ais_result_metrics.csv
ais_classification_report.csv
ais_prediction_results.csv
ais_processed_with_recommendations.csv
ais_model_comparison.csv
ais_regression_metrics.csv
```

---

### Graphs

```text
ais_accuracy_graph.png
ais_confusion_matrix_heatmap.png
ais_ann_confusion_matrix_heatmap.png
ais_comparison_graph.png
ais_prediction_graph.png
ais_result_graph.png
ais_ann_training_accuracy_graph.png
ais_ann_training_loss_graph.png
```

---

### Configuration Files

```text
ais_project_config.yaml
ais_final_results_summary.json
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/your-repository.git
cd Smart-Pollution-Control-Recommendation-Engine
```

### Install Dependencies

```bash
pip install pandas
pip install numpy
pip install matplotlib
pip install scikit-learn
pip install tensorflow
pip install pyyaml
```

---

## ▶️ Running the Project

Execute:

```bash
python smart_pollution_control_engine.py
```

or run the Jupyter Notebook.

---

## 📋 Results

The system successfully:

- Classified pollution severity.
- Predicted pollution concentrations.
- Generated pollution control recommendations.
- Produced multiple performance visualizations.
- Saved trained models for deployment.

---

## 🌍 Real-World Applications

### Smart Cities

- Pollution monitoring
- Air quality management

### Government Agencies

- Environmental regulation
- Pollution control planning

### Research Organizations

- Climate studies
- Environmental analytics

### Public Health Departments

- Risk assessment
- Health advisory generation

---

## 🔮 Future Enhancements

- Real-time AQI prediction
- IoT sensor integration
- Satellite pollution monitoring
- GIS visualization dashboard
- Streamlit web deployment
- Mobile application integration
- Explainable AI (XAI)

---

## 👨‍💻 Author

**Sagnik Patra**

M.Tech (Computer Science & Engineering)

Artificial Intelligence | Machine Learning | Data Science | Environmental Analytics

---

## 📜 License

This project is intended for educational, academic, and research purposes.

---
