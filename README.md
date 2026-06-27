# 🧬 Breast Cancer Prediction with Azure Machine Learning

## 📌 Project Overview
This repository documents my **3MTT Deep Tech** journey, where I built end‑to‑end machine learning pipelines in **Microsoft Azure Machine Learning**.  
The project demonstrates:
- Data ingestion from Azure Blob Storage
- Cleaning and preprocessing
- Model training with multiple algorithms (Linear Regression, Decision Forest, Boosted Decision Tree)
- Evaluation with metrics such as MAE, RMSE, and R²
- Deployment-ready pipelines built in Azure ML Designer

---

## 📊 Dataset
The dataset is derived from breast cancer diagnostic measurements.  
Key features include:
- **Radius, Texture, Perimeter, Area, Smoothness, Compactness, Concavity, Symmetry, Fractal Dimension**
- Labels: **M (Malignant)** and **B (Benign)**

Files included:
- `breast-cancer-1.csv` → Mean values and standard errors  
- `breast-cancer-2.csv` → Worst-case values  
- `breast-cancer-3.csv` & `breast-cancer-4.csv` → Combined datasets with all features  
- `Output_Summary_Statistics-Azure_blop_storage.csv` → Summary statistics for exploratory analysis  

---

## ⚙️ Workflow
Here’s the pipeline I designed in Azure ML Designer:

![Pipeline Screenshot](attachments/kziDQirL3cAh62oDvqJ8h.png)

Steps:
1. **Import Data** → Load CSVs from Azure Blob Storage  
2. **Clean Missing Data** → Handle missing values and normalize features  
3. **Split Data** → Divide into training and testing subsets  
4. **Model Training** → Compare regression/classification models  
5. **Evaluation** → Assess performance with error metrics and R²  

---

## 📈 Results
Evaluation metrics from different models:

### Linear Regression (House Price Experiment)
![Linear Regression Pipeline](attachments/WxnbonqRaHYMgFdK5RjdF.png)  
- R² ≈ 0.71  
- RMSE ≈ 6.83  

### Boosted Decision Tree Regression
![Decision Forest Pipeline](attachments/zJFGV4h5vYFhfcAufM9rE.png)  
- R² ≈ 0.58  
- RMSE ≈ 8.25  

### Model Evaluation Tables
![Evaluation Results 1](attachments/1cMYYSvC7pKgYdFzrnBnH.png)  
![Evaluation Results 2](attachments/vHFHZUnA9kiMgWFM46mZR.png)

---

## ☁️ Cloud Resources
I configured compute clusters and storage containers in Azure to support training:

- **Compute Cluster**: Standard_DS11_v2 (2 cores, 14 GB RAM)  
![Cluster Screenshot](attachments/Umo9Gn2KacKyQg5e4GbEC.png)

- **Blob Storage**: Organized datasets for easy access  
![Storage Screenshot](attachments/zw144s3rXRCtVZYzEek6t.png)

---

## 🚀 How to Run
Clone the repository and open in Azure ML Studio or Jupyter Notebook:

```bash
git clone https://github.com/<your-username>/breast-cancer-azure-ml.git
cd breast-cancer-azure-ml

