# AI-Driven Product Selection for E-Commerce Advertising

Ensemble model (XGBoost + LLM-derived features) that selects which products are worth advertising, evaluated on 331 historical men's clothing products.

## Results
- F1 = 0.6538, AUC-ROC = 0.8054 across the historical product set
- Ablation study: adding LLM-derived features improves XGBoost F1 by **+18.1%** over title-only features
- All five new candidate products predicted unanimously by the ensemble

## Contents
- `AI_Driven_Product_Selection_Ecommerce_Advertising.pdf` — full report (MGMT 687: AI for Business Decision)

Team: Prerna Jha, Tashfeen Khan, Debadri Sanyal, Sara Tariq
