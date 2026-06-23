# Machine-Learning-Approach-to-Minimize-Hotel-Revenue-Loss-from-Booking-Cancellations
Machine learning model to predict hotel booking cancellations and support smart overbooking decisions. By identifying high-risk reservations, hotels can accept a controlled number of additional bookings, reduce empty-room revenue loss, improve occupancy, and minimize the risk of overselling.
# Smart Overbooking Strategy Using Machine Learning for Hotel Cancellation Prediction

## Overview

Hotel booking cancellations can lead to empty rooms, lost revenue, and inaccurate occupancy planning. However, accepting too many additional bookings may result in overselling, guest relocation costs, compensation expenses, and lower customer satisfaction.

This project uses machine learning to predict hotel booking cancellations and support a controlled overbooking strategy. Instead of applying the same overbooking rate to every date, the model estimates cancellation risk for each reservation and helps hotel management decide how many additional bookings can be accepted safely.

---

## Business Problem

Hotel cancellations create uncertainty in room inventory and revenue forecasting.

Without an effective strategy, hotels may face two problems:

1. **Underbooking**  
   Rooms remain empty after cancellations, resulting in lost revenue.

2. **Overbooking too aggressively**  
   Too many confirmed guests arrive, causing room shortages, guest relocation, compensation costs, and reputational damage.

The challenge is to balance occupancy maximization with the risk of overselling rooms.

---

## Business Objective

Develop a machine learning model to predict the probability of booking cancellation and use the prediction results to support smart overbooking decisions.

The model helps answer:

> “Based on expected cancellations, how many additional bookings can the hotel accept without creating excessive overselling risk?”

---

## Dataset

The dataset contains historical hotel booking records, including:

- Hotel type
- Lead time
- Arrival date
- Length of stay
- Deposit type
- Market segment
- Distribution channel
- Previous cancellations
- Booking changes
- Customer type
- Special requests
- Average daily rate
- Reservation status

### Target Variable

`is_canceled`

- `0` = Booking was not cancelled
- `1` = Booking was cancelled

---

## Project Workflow

1. Business understanding
2. Data cleaning and preprocessing
3. Exploratory data analysis
4. Feature engineering
5. Train-test split
6. Model development
7. Hyperparameter tuning
8. Model evaluation
9. Probability threshold selection
10. Overbooking strategy simulation
11. Business recommendations

---

## Data Preprocessing

The preprocessing steps include:

- Handling missing values
- Encoding categorical variables
- Removing irrelevant variables
- Preventing data leakage
- Creating meaningful features
- Splitting data into training and testing sets

Features that are only known after cancellation or after guest arrival should not be used, because they may cause data leakage.

---

## Models Evaluated

The following classification models were evaluated:

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- XGBoost
- LightGBM

The final selected model was a tuned **XGBoost Classifier**.

---

## Evaluation Metrics

Since booking cancellations are an imbalanced classification problem, accuracy alone is not sufficient.

The models were evaluated using:

- ROC-AUC
- PR-AUC
- Precision
- Recall
- F1-score
- Confusion Matrix

### Why PR-AUC?

PR-AUC is useful because it focuses on the model’s ability to identify cancelled bookings, which is the positive class in this project.

---

## Final Model Performance

| Metric | Score |
|---|---:|
| Best Model | Tuned XGBoost |
| ROC-AUC | 0.909 |
| PR-AUC | 0.798 |
| Selected Threshold | 0.75 |
| Precision for Cancelled Booking | 86.1% |
| Recall for Cancelled Booking | 42.0% |

At a threshold of `0.75`, bookings predicted as cancelled have a relatively high probability of actually being cancelled. This makes the model suitable for identifying reservations that may be considered when planning overbooking capacity.

---

