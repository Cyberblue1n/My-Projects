
# Spotify Song Popularity Prediction

**Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost, LightGBM, Streamlit

### Project Overview
Developed a Machine Learning-based prediction system to estimate a Spotify song's popularity using its audio characteristics and metadata. The system analyzes various musical features to predict how popular a song could become, helping musicians and artists gain insights into a track's potential performance before its release.

### Project Objective
The primary objective is to help musicians, independent artists, and music producers explore the potential popularity of a song based on its musical characteristics before releasing it on streaming platforms.

### Dataset & Features
- Used a dataset containing approximately **114,000 rows and 20 columns**.
- Analyzed several audio features, including:
  - Danceability, Energy, Valence and Tempo
  - Acousticness, Instrumentalness and Liveness
  - Loudness, Speechiness and Time Signature
  - Explicit Content, Key, Mode and Track Genre
- Performed Exploratory Data Analysis (EDA) to understand feature distributions, identify patterns, and examine relationships between variables.
- Preprocessed the dataset and divided it into training and testing sets.

### Machine Learning Models
Implemented and evaluated four machine learning algorithms:

| Algorithm | RMSE | R² Score |
|---|---:|---:|
| XGBoost | 17.313 | 0.348 |
| LightGBM | 17.604 | 0.325 |
| Decision Tree | 19.708 | 0.155 |
| Random Forest | 18.911 | 0.222 |

**Best Performing Model:** XGBoost achieved the best performance, with an RMSE of 17.313 and an R² score of 0.348.

### Deployment
- Deployed the trained machine learning model using **Streamlit**.
- Developed an interactive web application that allows users to input song characteristics and receive predicted popularity scores.
- Enabled users to experiment with different audio features to understand how they relate to predicted song popularity.



