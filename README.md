# Netflix Movie Recommendation System - Capstone Project

## Overview
This project performs an in-depth analysis of Netflix viewing habits and builds a recommendation engine using collaborative filtering. It processes millions of data points to predict user preferences and suggest top-rated content across various genres.

## Dataset
The project utilizes the **Netflix Prize Dataset**, focusing on:
- **Ratings:** ~24 million user ratings.
- **Users:** ~470,000 unique customers.
- **Movies:** 4,499 movie titles.

## Features
- **Data Cleaning:** Efficiently reorganizes raw Netflix data into a structured format and filters out low-activity users and obscure movies to improve model accuracy.
- **Visual Analysis:** Provides insights into the distribution of ratings and identifies viewership trends.
- **Machine Learning Model:** Implements the **SVD (Singular Value Decomposition)** algorithm from the `Surprise` library to handle the sparse ratings matrix.
- **Personalized Recommendations:** Predicts scores for unrated movies and generates "Top Recommended" lists for specific users by genre.

## Requirements
To run the notebook, you will need the following Python libraries:
- `pandas`
- `numpy`
- `matplotlib`
- `scikit-surprise`

## Project Structure
- `CAPSTONE PROJECT ON NETFLIX ON 14.05.2025 (1).ipynb`: The main Jupyter Notebook containing data processing, EDA, and model implementation.
- `combined_data_1.txt`: Raw rating data (Source: Netflix Prize).
- `movie_titles.csv`: Mapping of Movie IDs to titles and release years.

## How to Use
1. Clone the repository.
2. Ensure the dataset files are in the same directory as the notebook.
3. Run the cells in the notebook to preprocess the data, train the SVD model, and view the recommendation outputs.
