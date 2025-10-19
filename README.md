Project Title:
Microbiome-Driven Cancer Modelling: Predicting Colorectal Cancer Using Simulated Microbial Pathogenicity, Host Gene Expression and Clinical Metadata via Machine Learning 
Supervisor: Dr Amina Souag
Academic Context:
A Thesis Submitted to The Department of Computing, School of Engineering, Technology and Design, Canterbury Christ Church University, United Kingdom
Overview
This project presents a machine learning framework for colorectal cancer (CRC) prediction using multi-omics integration. It combines simulated microbial pathogenicity profiles (PathoFact Output Results), host gene expression biomarkers, and clinical metadata to train interpretable ensemble models. Dimensionality reduction is performed using autoencoders to enhance generalisation and uncover latent biological patterns.
Objectives
•	Evaluate the predictive power of microbial, host, and clinical features in CRC classification.
•	Compare single-domain models to integrated multi-omics models.
•	Apply ensemble learning techniques to improve accuracy and interpretability.
Data Sources
•	Host Gene Expression: TP53, KRAS, CXCL1, IL6
•	Microbial Features: Virulence scores, toxin gene flags, AMR scores
•	Clinical Metadata: Age, BMI, cancer status, tumour stage
Methods
•	Preprocessing: imputation, encoding, outlier capping, normalization
•	Feature selection: SHAP, XGBoost, Random Forest
•	Dimensionality reduction: autoencoder embeddings
•	Classifiers: RF, XGBoost, MLP, Stacking Ensemble
•	Metrics: Accuracy, Precision, Recall, F1 Score




Top features included TP53_TPM, IL6_log, CXCL1_TPM, vf_score, and amr_score.
How to Run
1.	Clone the repo: git clone https://github.com/Anayo1107/Anayo-CRC-Project.git
2.	Install dependencies: pip install -r requirements.txt
3.	Run: python src/train_model.py
Contact
GitHub: Anayo1107 
Email: maduabuchi.anayo@example.com

<img width="451" height="712" alt="image" src="https://github.com/user-attachments/assets/1a45d776-2d53-42b7-979c-d8ce4a0afbff" />
