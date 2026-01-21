# 📊 Student Performance Analysis using EDA & Unsupervised Clustering  
### ENCS5141 – Intelligent Systems Lab – Assignment 1  
#### Birzeit University – Department of Electrical & Computer Engineering  
#### First Semester 2025/2026 | Due Date: December 5, 2025  

---

## 📌 Project Overview  
This project applies **Exploratory Data Analysis (EDA)** and **unsupervised clustering** to a real-world educational dataset of 1,000 students. The goal is to identify natural student groupings based on academic performance, study habits, attendance, and online engagement. The analysis provides actionable insights for personalized educational interventions at Birzeit University.

---

## 🎯 Key Objectives  
- Perform comprehensive **EDA** to understand data structure, distributions, and correlations.  
- Preprocess data: handle missing values, encode categorical variables, normalize numerical features.  
- Apply and compare **K-Means, Hierarchical Clustering, and DBSCAN**.  
- Determine the **optimal number of clusters** using the Elbow Method, Silhouette Score, and Davies–Bouldin Index.  
- Profile clusters and derive **educational recommendations** based on findings.

---

## 📂 Repository Structure  
Student-Performance-Clustering-Analysis/
│
├── data/
│ ├── student_performance.csv # Original dataset│
├── notebooks/
│ └── LayanBuirat_1211439.ipynb # Complete Jupyter notebook
│
├── reports/
│ ├── Report_Lab_AI_LeyanBuirat_1211439.pdf # Final project report (PDF)
│ └── ENCS5141_Case_Study_Report_Guidelines.pdf (optional)
│
├── images/
│ ├── correlation_matrix.png
│ ├── elbow_plot.png
│ ├── radar_chart.png
│ ├── pca_visualization.png
│ └── ... (other figures from the report)
├── README.md # This file

text

---

## 🔧 Installation & Setup  

### 1. Clone the repository  
```bash
git clone https://github.com/your-username/Student-Performance-Clustering-Analysis.git
cd Student-Performance-Clustering-Analysis
2. Install dependencies
bash
pip install -r requirements.txt
3. Run the Jupyter notebook
bash
jupyter notebook notebooks/Student_Performance_Clustering.ipynb
📊 Main Findings
🔍 Identified Clusters:
Cluster	Size (%)	Profile Name	Key Characteristics
0	37.7%	Online High Achievers	100% online classes, high attendance, balanced gender ratio
1	27.7%	Improvers	+16.6 grade improvement, mixed learning mode, higher female ratio
2	34.6%	Traditional High Performers	0% online classes, highest study hours, strong parental support
📈 Optimal Clustering Method:
K-Means with k=3 was selected based on:

Balanced cluster sizes

Clear educational interpretability

Best trade-off between Silhouette Score (0.0903) and Davies–Bouldin Index (2.756)

❌ DBSCAN Failed:
All points were labeled as noise, indicating no natural density-based clusters in the dataset.

📄 Deliverables Submitted
✅ 1. Jupyter Notebook (LayanBuirat_1211439.ipynb)
Includes:

Full EDA with visualizations

Data preprocessing pipeline

Clustering implementation and evaluation

Cluster profiling and interpretation

✅ 2. Case Study Report (Report_Lab_AI_LeyanBuirat_1211439.pdf)
Contains:

Abstract & introduction

Detailed methodology

Results with tables and figures

Educational implications & recommendations

Full references

🧠 Technologies Used
Python 3.8+

Libraries: pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter

Clustering Algorithms: K-Means, Hierarchical Clustering, DBSCAN

Validation Metrics: Elbow Method, Silhouette Score, Davies–Bouldin Index

📈 Key Visualizations (Included in Report)
Correlation Matrix Heatmap

Elbow Plot & Silhouette Scores

Radar Chart of Cluster Profiles

2D PCA Visualization of Clusters

Dendrogram for Hierarchical Clustering

👥 Author
Layan Buirat (ID: 1211439)

Supervisor: Dr. Aziz Qaroush

Teaching Assistant: Ahmad Abass

Course: ENCS5141 – Intelligent Systems Lab, Birzeit University

📜 License
This project is for academic purposes as part of ENCS5141 at Birzeit University.

📚 References
Pedregosa et al., Scikit-learn: Machine Learning in Python, JMLR 2011

ENCS5141 Lab Manual, Birzeit University, 2025
