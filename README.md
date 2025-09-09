🖨️ Build Time Prediction in FDM 3D Printing

This project presents a machine learning-based approach for predicting build time in Fused Deposition Modeling (FDM) 3D printing. 
The model leverages geometric shape complexity and process parameters to estimate print time more accurately than traditional slicer software.

📌 Project Overview

Introduces a Feature Shape Complexity (FSC) metric to quantify CAD model complexity.
Uses Random Forest Regression to model the relationship between design/process parameters and build time.
Achieved R² score of 0.92 and MAPE of ~15.5% on test data.
Deployed as a Flask web app for user-friendly predictions.

📊 Dataset
   43 CAD models designed in SolidWorks.
   Features extracted using slicing software (Ultimaker Cura).

Input Features:
  Feature Shape Complexity (FSC)
  Number of STL triangles
  Bounding box volume
  Number of layers
  Support material weight

Target: Simulated build time (minutes)

⚙️ Methodology

CAD Model Creation → Standardized designs in SolidWorks.
Complexity Evaluation → Calculated FSC manually.
Slicing Simulation → Extracted process features & build time.
Data Preparation → Compiled dataset of 43 models.
Model Training → Random Forest Regressor with 80:20 split.
Validation → Tested on 8 unseen CAD models.
Deployment → Flask app for interactive prediction.

🚀 Deployment

The trained model is deployed using Flask with an HTML frontend form.

Steps to Run Locally:
# Clone repository
git clone https://github.com/yourusername/project-name.git
cd project-name

# Install dependencies
pip install -r requirements.txt

# Run Flask app
python app.py


App runs on: http://127.0.0.1:5000/

Enter input parameters (FSC, STL triangles, layers, support material, bounding box volume) → Get predicted print time instantly.

📈 Results
 R² Score: 0.92
 MAPE: ~15.54%
 MAE: ~30–40 minutes (depending on model size).

Validation on 8 new CAD models showed <10% error for most cases, with higher errors only on extremely complex geometries.

👩‍💻 Contributors
   Surbhi
   Pooja Deora

📚 References

Additive Manufacturing Journal (Elsevier)
Dataset & Appendix (Google Drive)
