
<!-- ===================================================== -->
<!-- CLOUD-BASED ML MODEL DEPLOYMENT | DAY 48 -->
<!-- ===================================================== -->

<div align="center">

# ☁️ Cloud-Based ML Model Deployment

### Day 48 | Advanced Machine Learning Project

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&width=750&lines=Predictive+Latency+Analysis;Machine+Learning+Model+Comparison;Synthetic+Data+Engineering;Interactive+Streamlit+Dashboard" alt="Typing SVG" />

<br/>

<img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Machine-Learning-00D9FF?style=for-the-badge" />
<img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
<img src="https://img.shields.io/badge/Project-Day%2048-7B2FF7?style=for-the-badge" />

<br/><br/>

**An ML learning prototype for predicting system inference latency using synthetic workload and infrastructure features.**

</div>

---

## 📌 Project Overview

Cloud-Based ML Model Deployment is an advanced machine learning learning project that predicts **system latency (milliseconds)** using workload and infrastructure-related features.

The project generates synthetic tabular data, performs feature engineering, compares multiple regression algorithms, and selects a model using cross-validation.

It also includes an interactive Streamlit dashboard for predictions, visualizations, and CSV downloads.

> **Important:** This is a learning prototype, not a production cloud deployment. It uses synthetic tabular features and does not process real images, text, or documents, or integrate an LLM or agent framework.

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🧠 Machine Learning
- Synthetic dataset generation
- Feature engineering
- Four regression algorithms
- Cross-validation model selection
- Latency prediction

</td>
<td width="50%">

### 📊 Interactive Dashboard
- User-defined input features
- Real-time model predictions
- Performance visualizations
- Model comparison
- CSV download

</td>
</tr>
</table>

---

## 📥 Input Features

The model uses four input variables to estimate latency.

| Feature | Description |
|---|---|
| `requests_per_sec` | Incoming requests per second |
| `model_size_mb` | Model size in megabytes |
| `cpu_cores` | Available CPU cores |
| `batch_size` | Number of requests processed per batch |

### 🎯 Prediction Target

```python
target = "latency_ms"
```

The regression model estimates latency in milliseconds based on the supplied synthetic features.

---

## ⚙️ Machine Learning Workflow

```mermaid
flowchart TD
    A["Synthetic Data Generation"] --> B["Data Loading"]
    B --> C["Data Preprocessing"]
    C --> D["Feature Engineering"]
    D --> E["Train-Test Split"]
    E --> F["Model Training"]
    F --> G["Cross-Validation"]
    G --> H["Best Model Selection"]
    H --> I["Latency Prediction"]
    I --> J["Streamlit Dashboard"]
    J --> K["Charts and CSV Export"]

    style A fill:#16213e,stroke:#00d9ff,color:#fff
    style H fill:#16213e,stroke:#7b2ff7,color:#fff
    style J fill:#16213e,stroke:#00d9ff,color:#fff
```

---

## 🤖 Model Comparison

The project compares four regression algorithms.

| Algorithm | Model Type | Objective |
|---|---|---|
| Linear Regression | Linear | Baseline prediction |
| Random Forest | Ensemble | Nonlinear prediction |
| Extra Trees | Ensemble | Randomized tree learning |
| Gradient Boosting | Boosting | Sequential error reduction |

**Model selection:** The best-performing model is selected using cross-validation.

> Actual model scores depend on the generated synthetic dataset and execution results. No performance values are assumed here.

---

## 📊 Evaluation Metrics

Regression models can be evaluated using:

| Metric | Purpose |
|---|---|
| MAE | Average absolute prediction error |
| MSE | Average squared prediction error |
| RMSE | Prediction error in latency units |
| R² Score | Explained variance |

---

## 🖥️ Dashboard Preview

<div align="center">

<img src="https://placehold.co/1000x500/0d1117/00d9ff?text=Cloud-Based+ML+Model+Deployment+Dashboard" width="95%" alt="Dashboard preview placeholder" />

**Interactive Streamlit Dashboard**

</div>

> Replace this placeholder with an actual screenshot of your running Streamlit dashboard.

---

## 📁 Project Structure

```text
Cloud-Based-ML-Model-Deployment/
│
├── app.py
├── main.py
├── requirements.txt
├── LICENSE
├── .gitignore
│
├── outputs/
│
└── src/
    ├── __init__.py
    ├── generate_data.py
    ├── data_loader.py
    └── model.py
```

---

## 🚀 Installation & Execution

### 1. Clone the repository

```bash
git clone https://github.com/Divya-techie-cmd/Cloud-Based-ML-Model-Deployment.git
```

### 2. Navigate to the project

```bash
cd Cloud-Based-ML-Model-Deployment
```

### 3. Create a virtual environment

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the machine learning pipeline

```bash
python main.py
```

### 6. Launch the dashboard

```bash
streamlit run app.py
```

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,numpy,sklearn,matplotlib&theme=dark" />

<br/><br/>

<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white" />
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />

</div>

---

## 🎯 Learning Objectives

- Understand machine learning regression workflows.
- Generate and prepare synthetic datasets.
- Perform feature engineering on infrastructure-related variables.
- Compare multiple regression algorithms.
- Apply cross-validation for model selection.
- Build interactive ML dashboards using Streamlit.
- Visualize model performance and export prediction results.

---

## ⚠️ Project Scope & Limitations

- Uses synthetic tabular data.
- Predicts latency from four numerical input features.
- Does not deploy models to AWS, Azure, or Google Cloud.
- Does not include cloud infrastructure or production APIs.
- Does not process images, text, or documents.
- Does not integrate LLMs, RAG, or agent frameworks.
- Predictions are for educational experimentation, not production capacity planning.

---

## 👨‍💻 Author

<div align="center">

### Divytosh Upadhyay

**AI Engineer | Machine Learning | Data Science | Data Analytics**

<a href="https://github.com/Divya-techie-cmd">
<img src="https://img.shields.io/badge/GitHub-Divya--techie--cmd-181717?style=for-the-badge&logo=github" />
</a>

<a href="https://linkedin.com/in/divytosh-upadhyay-250387290">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
</a>

</div>

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00D9FF,100:7B2FF7&height=120&section=footer" width="100%" />

</div>
