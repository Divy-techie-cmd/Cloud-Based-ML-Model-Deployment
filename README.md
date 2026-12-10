# Cloud-Based ML Model Deployment

## Overview
Day 48 (Advanced). Predicts **latency ms** from: requests_per_sec, model_size_mb, cpu_cores, batch_size.

> This is a learning prototype. It trains on synthetic tabular features and does not process real images, text or documents, or call any LLM or agent framework. Cloud deployment is not included.

## Features
- Synthetic data generation and feature engineering
- Comparison of four models, selected by cross-validation
- Streamlit dashboard with predictions, charts and CSV download

## Project structure
```
app.py  main.py  requirements.txt  LICENSE  .gitignore  outputs/
src/  __init__.py  generate_data.py  data_loader.py  model.py
```

## Run
```
pip install -r requirements.txt
python main.py
streamlit run app.py
```

## Tech stack
Python, pandas, NumPy, scikit-learn, Matplotlib, Streamlit

## Author
Divytosh Upadhyay, https://github.com/Divya-techie-cmd
