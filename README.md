
# E-commerce Recommendation System (Recruiter-ready)

**Project:** E-commerce Recommendation System  
**Built for:** Demonstrating end-to-end AI + Data Analytics skills (data engineering, EDA, modelling, evaluation, visualization, and business insights).

---
## Project Overview
This project creates a scalable and interpretable recommendation system for an e-commerce store. It includes:
- Data generation / ingestion (sample synthetic dataset provided)
- Data preprocessing and EDA with clear visualizations
- A collaborative filtering approach using matrix factorization (SVD-style) + item/user nearest neighbors for recommendations
- Model evaluation using Recall@K and business-focused metrics
- A visualization dashboard (Matplotlib/Seaborn) inside the Jupyter Notebook
- All files arranged in a GitHub-ready structure

---
## Folder Structure
```
ecommerce_recommender_project/
├── data/
│   └── interactions.csv        # synthetic dataset
├── notebooks/
│   └── ecommerce_recommender.ipynb
├── requirements.txt
├── README.md
└── LICENSE
```

---
## Dataset
A synthetic interactions dataset (`data/interactions.csv`) is included. It has the following columns:
- user_id: integer user identifier
- item_id: integer product identifier
- event_type: one of ['view','cart','purchase']
- event_value: numeric weight for event (purchase=3, cart=2, view=1)
- timestamp: unix timestamp of event

This synthetic dataset is realistic enough to run the notebook and demonstrate the full pipeline. For production, replace `data/interactions.csv` with your real event logs (user-item interactions).

---
## How to run
1. Create a virtual environment (recommended) and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate   # or venv\Scripts\activate on Windows
   pip install -r requirements.txt
   ```
2. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook notebooks/ecommerce_recommender.ipynb
   ```
3. Run cells from top to bottom. The notebook generates visualizations and a recommendations example.

---
## Business Impact
- Improve user retention and average order value by surfacing relevant products.
- Increase conversion rate with personalized recommendations in cart and product pages.
- Provide analytics to merchandising teams about cross-sell and frequently co-purchased items.

---
## Notes
- A Power BI version of the dashboard can be built by exporting the datasets and visuals or by re-creating the charts in Power BI Desktop.
- For production recommender systems, consider using scalable libraries (e.g., implicit, LightFM), and model-serving infrastructure (APIs, caching, AB testing).

