# ML-pipeline-for-customer-churn

 
This  project  predicts and profiles potential  banking churn using a multi-stage machine learning pipeline.   First,   classification models are utilized   to calculate churn probability.  The best model results are converted into SHAP values which are then used to cluster based on their likelihood to churn, resulting in groups that  have  propensities to cluster based on actionable behaviors. This three-step analytical pipeline includes:
1.  Classification model.  The data was inspected and exploratory data analysis was carried out. The data were then run through a preprocessing pipeline and the transformed data fed into several classification models. The models were compared and the winning model was evaluated on several key metrics,  notably the ROC  AU value.
2. Probabilities for each observation were then fed into a SHAP explainer which produced weights for each  input feature for each observation.
3. The  SHAP values were then  fed into a   k-means clustering  algorithm which were assessed using the silhouette technique. Thie resulting clusters reflected customer’s likelihood to churn based on key input features.

The silhouette solution  produced a  three-cluster solution, where the largest cluster where clients least likely to churn,  and two smaller clusters where clients were likely to churn for different reasons, including , age, number of products held,  credit score and  products with rewards attached.


