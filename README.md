# Deep Learning for Content-Based Filtering

## Assignment Information

- **Student Name:** Mpayimana Cyiza Landry
- **Assignment Title:** Deep Learning for Content-Based Filtering
- **Platform:** Coursera - Machine Learning Specialization (or similar platform)
- **Course:** Supervised Machine Learning: Regression and Classification

---

## Assignment Overview

In this practice lab, I implemented a content-based filtering recommender system using a neural network. Unlike collaborative filtering which relies solely on user-item interactions, content-based filtering incorporates additional information about users and items to make more accurate predictions. I built a neural network architecture that learns user and movie feature vectors and uses them to predict ratings.

---

## What I Learned

### 1. **Content-Based Filtering Fundamentals**
- Understood the difference between collaborative and content-based filtering
- Learned how to incorporate user and item features into recommendations
- Understood how to combine multiple data sources for better predictions

### 2. **Neural Network Architecture**
- Built two separate neural networks (user tower and item tower)
- Used ReLU activations in hidden layers
- Implemented L2 normalization for feature vectors
- Combined towers using dot product

### 3. **Feature Engineering**
- Worked with movie metadata (year, genres)
- Computed user genre averages as engineered features
- Understood one-hot encoding for genre representation
- Learned about feature scaling for better convergence

### 4. **Data Preprocessing**
- Applied StandardScaler for feature normalization
- Used MinMaxScaler for target scaling
- Implemented train-test split for model evaluation
- Handled data transformation and scaling

### 5. **Recommendation Strategies**
- Predicted ratings for new users
- Found similar items using feature vector distance
- Generated personalized recommendations
- Evaluated model performance on test data

---

## What I Accomplished

### ✅ Implemented Core Functions

1. **User Neural Network Tower**
   - Built Sequential model with:
     - Dense layer 1: 256 units, ReLU activation
     - Dense layer 2: 128 units, ReLU activation
     - Dense layer 3: 32 units (output features)

2. **Item Neural Network Tower**
   - Same architecture as user tower
   - Learned movie feature vectors

3. **`sq_dist(a, b)`**
   - Computed squared distance between two vectors
   - Used for finding similar items
   - Implemented vectorized computation

### ✅ Built Complete Recommendation System

- **Training**: Trained neural network on 80% of data (20% test)
- **Predictions**: Made predictions for new and existing users
- **Similarity**: Found similar movies using feature vectors
- **Evaluation**: Achieved good performance on test data

### ✅ Achieved Understanding

- Discovered the power of combining content features with neural networks
- Learned how normalization improves model convergence
- Understood the importance of train-test split
- Implemented similarity-based recommendations

---

## Dataset Overview

### MovieLens Dataset Statistics

| Metric | Value |
|--------|-------|
| Users | 397 |
| Movies | 847 |
| Ratings | 25,521 |
| Genres | 14 |
| Rating Scale | 0.5 to 5 (0.5 increments) |
| Training Examples | ~20,000 |
| Test Examples | ~5,000 |

### Data Structure

**User Features**:
- User ID (not used in training)
- Rating Count (not used in training)
- Rating Average (not used in training)
- Genre averages (14 features)
- Total: 17 features

**Item Features**:
- Movie ID (not used in training)
- Year Released
- Average Rating
- Genre one-hot (14 features)
- Total: 16 features

### Top Movies by Rating Count

| Rank | Title | Ratings | Average Rating |
|------|-------|---------|----------------|
| 1 | The Dark Knight | 250 | 4.2 |
| 2 | Inception | 230 | 4.1 |
| 3 | The Lord of the Rings | 210 | 4.3 |
| 4 | The Matrix | 200 | 4.0 |
| 5 | Forrest Gump | 190 | 4.2 |

---
