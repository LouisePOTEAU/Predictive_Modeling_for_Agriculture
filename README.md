**Crop Selection Advisor**

Measuring essential soil metrics—nitrogen, phosphorus, potassium, and pH—is key to understanding soil conditions. However, these measurements can be expensive and time-consuming, forcing farmers to prioritize based on budget constraints.
Crop choice is heavily influenced by soil quality, as each crop thrives under specific soil conditions. To help farmers make informed decisions, this project uses machine learning to predict the optimal crop based on soil properties.

**Dataset**

The provided dataset soil_measures.csv includes:
- N: Nitrogen content ratio
- P: Phosphorus content ratio
- K: Potassium content ratio
- pH: Soil pH value
- crop: Target variable containing various crops

Each row represents soil measurements for a particular field, with the "crop" column indicating the optimal crop for that soil.

**Project Goal**

Build multi-class classification models to predict the best crop based on soil features.
Identify the single most important soil feature for accurate crop prediction, helping farmers make cost-effective decisions.