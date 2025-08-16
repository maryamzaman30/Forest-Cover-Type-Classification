# Machine Learning Internship - Elevvo Pathways

This project is a part of my **Machine Learning Internship** at **Elevvo Pathways**, Egypt.

## Internship Details

- **Company:** Elevvo Pathways, Egypt
- **Internship Period:** July - August 2025

# Forest Cover Type Classification

## 🎯 Task Objective

This project implements a comprehensive machine learning pipeline for predicting forest cover types based on cartographic and environmental features. The goal is to classify forest areas into 7 different cover types using various environmental and geographical characteristics, enabling better forest management and ecological understanding.

## 📊 Dataset Used

### UCI Forest Cover Type Dataset
- **Source**: Kaggle - [Link to dataset](https://www.kaggle.com/datasets/aashish31476/covertype-dataset)
- **Size**: 581,012 samples with 54 features
- **Target Variable**: Cover_Type (7 classes representing different forest cover types)
- **Features**:
  - **10 Continuous Features**: Elevation, Aspect, Slope, Distances to hydrology/roadways/fire points, Hillshade measurements
  - **4 Wilderness Area Features**: Binary encoded wilderness area classifications
  - **40 Soil Type Features**: Binary encoded soil type classifications
- **Data Quality**: No missing values, clean dataset ready for analysis
- **Class Distribution**: Moderately imbalanced with Cover Type 2 being most common (48.76%)

## 🤖 Models Applied

### 1. Random Forest Classifier
- **Baseline Model**: 100 estimators, max_depth=20
- **Optimized Model**: Hyperparameter tuned using RandomizedSearchCV
- **Key Parameters**: n_estimators, max_depth, min_samples_split, min_samples_leaf, max_features

### 2. XGBoost Classifier
- **Baseline Model**: 100 estimators, max_depth=6, learning_rate=0.1
- **Optimized Model**: Comprehensive hyperparameter optimization
- **Key Parameters**: n_estimators, max_depth, learning_rate, subsample, colsample_bytree

### 3. Model Training Approach
- **Data Split**: 80% training, 20% testing with stratified sampling
- **Cross-Validation**: 5-fold CV for model stability assessment
- **Hyperparameter Tuning**: RandomizedSearchCV with cross-validation
- **Feature Scaling**: StandardScaler applied to continuous features

## 🏆 Key Results and Findings

### Model Performance Comparison

| Model | Test Accuracy | Weighted F1-Score | Training Time | Overfitting |
|-------|---------------|-------------------|---------------|-------------|
| Random Forest (Baseline) | 87.97% | 87.72% | Fast | 2.15% |
| Random Forest (Optimized) | 91.21% | 91.08% | Fast | 3.98% |
| XGBoost (Baseline) | 81.23% | 80.94% | Medium | 0.37% |
| XGBoost (Optimized) | **93.56%** | **93.55%** | Medium | 2.07% |

### 🥇 Best Performing Model
**XGBoost (Optimized)** achieved the highest performance:
- **Test Accuracy**: 93.56%
- **Weighted F1-Score**: 93.55%
- **Improvement over baseline**: +12.33%

### 🔍 Feature Importance Analysis

#### Top 5 Most Important Features (Random Forest):
1. **Elevation** (29.52%) - Most critical predictor
2. **Horizontal_Distance_To_Roadways** (9.71%)
3. **Horizontal_Distance_To_Fire_Points** (8.58%)
4. **Soil_Type3** (4.98%)
5. **Horizontal_Distance_To_Hydrology** (4.36%)

#### Top 5 Most Important Features (XGBoost):
1. **Soil_Type3** (16.00%)
2. **Elevation** (7.58%)
3. **Soil_Type25** (6.69%)
4. **Soil_Type5** (4.41%)
5. **Wilderness_Area2** (4.09%)

### 📈 Hyperparameter Tuning Impact
- **Random Forest**: +3.25% improvement (87.97% → 91.21%)
- **XGBoost**: +12.33% improvement (81.23% → 93.56%)

### 🎯 Per-Class Performance
Both models show strong performance across most classes, with some variation:
- **Cover Type 1 & 2**: Excellent performance (>90% accuracy)
- **Cover Type 3 & 7**: Very good performance (>85% accuracy)
- **Cover Type 4 & 6**: Good performance (>75% accuracy)
- **Cover Type 5**: Lower performance (~35% accuracy) - rare class with complex patterns

## 🚀 Key Insights

### 1. **Model Selection**
- XGBoost outperforms Random Forest for this dataset
- Better handling of complex feature interactions
- Superior predictive performance after optimization

### 2. **Feature Engineering**
- Elevation is the most critical environmental factor
- Soil types and wilderness areas provide valuable categorical information
- Distance-based features contribute significantly to classification

### 3. **Data Characteristics**
- No missing values or data quality issues
- Moderate class imbalance handled well by both models
- Categorical features (soil types, wilderness areas) are effectively utilized

### 4. **Business Value**
- 93.6% accuracy enables reliable forest cover prediction
- Feature importance insights guide forest management decisions
- Scalable solution for large geographical areas

## 🛠️ Technical Implementation

### Libraries Used
- **Core ML**: scikit-learn, xgboost
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Model Selection**: GridSearchCV, RandomizedSearchCV

### Code Structure
- Comprehensive data exploration and preprocessing
- Baseline model training and evaluation
- Hyperparameter optimization
- Performance comparison and visualization
- Cross-validation analysis
- Feature importance analysis

## 📁 Project Files

```
├── forest_cover_classification.ipynb - Main analysis notebook
├── Covertype.csv - UCI Forest Cover Type dataset
├── requirements.txt - Python dependencies
└── README.md - Project documentation
```

## 🎓 Learning Outcomes

This project demonstrates:
- **Multi-class classification** with imbalanced datasets
- **Tree-based modeling** (Random Forest vs XGBoost)
- **Hyperparameter tuning** and optimization
- **Feature importance analysis** and interpretation
- **Model comparison** and evaluation
- **Cross-validation** for robust model assessment

## 🔮 Future Enhancements

Potential improvements could include:
- Ensemble methods combining both models
- Advanced feature engineering techniques
- Deep learning approaches (Neural Networks)
- Real-time prediction API development
- Integration with GIS systems for practical applications

---

*Analysis completed with 93.56% accuracy using optimized XGBoost model*