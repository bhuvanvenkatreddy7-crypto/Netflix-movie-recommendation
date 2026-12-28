# Netflix-movie-recommendation
Movie recommendation system using Python, Pandas and Singular Value Decomposition (SVD)

# Project Overview
This project implements a movie recommendation system using the Netflix ratings dataset. It uses collaborative filtering and Singular Value Decomposition (SVD) to estimate user ratings and generate movie recommendations.

# Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Surprise
- Jupyter Notebook / Google Colab.

# Project Workflow
1. Loaded and explored Netflix ratings data.
2. Handled missing values and separated movie identifiers from customer ratings.
3. Analysed rating distributions.
4. Filtered movies and customers based on rating activity.
5. Implemented an SVD collaborative-filtering model.
6. Evaluated the model using cross-validation and RMSE.
7. Generated estimated movie ratings and genre-based recommendations.

# Model Evaluation
- Algorithm: Singular Value Decomposition (SVD)
- Evaluation: 3-fold cross-validation
- Training sample: 100,000 ratings
- Average RMSE: Approximately 1.019

# How to Run
1. Clone or download this repository.
2. Open `NETFLIX.ipynb` in Google Colab or Jupyter Notebook.
3. Obtain the dataset separately and update the dataset file paths.
4. Install the required libraries.
5. Run the notebook cells in order

# Future Improvements
- Improve model training and recommendation accuracy.
- Exclude movies already rated by the user.
- Compare SVD with other recommendation algorithms.
- Build an interactive recommendation application.

# Dataset Link : 
https://drive.google.com/drive/folders/19zlaeu9IqGN5GqOTDqz5K75tNX_-xm9N

