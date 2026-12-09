# AI Terrain Risk & Exploration System

An AI-based project that analyzes satellite images to identify terrain types, segment land-cover regions, and estimate potential environmental risks.

The project combines image classification, semantic segmentation, and machine learning to study terrain characteristics and highlight areas that may require attention.

## What This Project Does

- Classifies satellite images into 10 terrain categories using MobileNetV2.
- Segments satellite images into different land-cover classes using U-Net.
- Checks whether the uploaded image resembles top-down satellite imagery.
- Calculates terrain risk scores using surface type, flood proximity, nearby terrain patterns, and model uncertainty.
- Uses DBSCAN to identify potential risk zones.
- Compares different regression models to improve risk estimation.

## Models Used

| Task | Model / Algorithm | Dataset |
|---|---|---|
| Terrain Classification | MobileNetV2 | EuroSAT |
| Land-Cover Segmentation | U-Net | DeepGlobe |
| Image Validation | PCA + Mahalanobis Distance | Image features |
| Risk Zone Detection | DBSCAN | Predicted risk map |
| Risk Estimation | Bagging, Random Forest, Gradient Boosting, Voting and Stacking | Extracted risk features |

## Datasets

**EuroSAT**
- 27,000 satellite images
- 10 terrain categories
- Used for image classification.

**DeepGlobe**
- 803 matched satellite image-mask pairs
- 7 land-cover categories
- Used for semantic segmentation.

## Results

| Model | Evaluation | Result |
|---|---|---:|
| MobileNetV2 | Test Accuracy | 96.54% |
| MobileNetV2 | Weighted F1 | 96.55% |
| U-Net | Mean IoU | 64.24% |
| U-Net | Mean Dice Score | 76.93% |
| Stacking Ensemble | R² | 0.8090 |
| Stacking Ensemble | MAE | 0.0351 |

*Segmentation metrics exclude the unknown class. Risk metrics measure agreement with the reference risk maps.*

## Technologies

- Python
- TensorFlow & Keras
- Scikit-learn
- NumPy & Pandas
- OpenCV
- Matplotlib
- Google Colab

## Workflow

`Satellite Image → Image Validation → Terrain Classification → Land-Cover Segmentation → Risk Analysis → Risk Zone Detection → Results`

## Running the Project

1. Open the notebook in Google Colab.
2. Install the required dependencies.
3. Download the EuroSAT and DeepGlobe datasets.
4. Run the notebook cells in order to train and evaluate the models.
5. Upload a satellite image when prompted.
6. View the terrain classification, segmentation, and risk analysis results.

## Limitations

Risk scores are experimental estimates based on the selected features and reference risk-generation method. They are not actual flood or landslide forecasts and should not be used as a substitute for professional safety assessments.
