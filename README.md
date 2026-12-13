# AeroFare | Flight Price Prediction & Analysis

### Exploring Airline Fare Patterns Through Data Analytics and Machine Learning

---

## Project Overview

**AeroFare** is a data analytics and machine learning project focused on understanding airline ticket pricing patterns and predicting flight fares using historical flight booking data.

The project explores how various factors, including airline selection, source and destination cities, number of stops, journey dates and departure and arrival timings, influence flight ticket prices.

Through data preprocessing, feature engineering, Exploratory Data Analysis (EDA) and Linear Regression, this project demonstrates the application of data-driven techniques to analyse airfare variations and develop a predictive model.

## Project Objectives

- Perform data cleaning and preprocessing on historical flight booking data.
- Identify key factors influencing airline ticket prices.
- Conduct Exploratory Data Analysis to uncover pricing patterns and trends.
- Apply feature engineering to prepare data for machine learning.
- Develop a Linear Regression model to predict flight ticket prices.
- Evaluate model performance using regression evaluation metrics.

## Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming and analysis |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Development environment |

## Dataset Description

The dataset contains historical flight booking information, covering airline details, journey dates, flight timings, routes, travel duration, seat class and ticket prices.

**Key Features:**

| Feature | Description |
|---|---|
| Airline | Airline operating the flight |
| Source | Departure city |
| Destination | Arrival city |
| Date of Journey | Scheduled journey date |
| Departure Time | Flight departure timing |
| Arrival Time | Flight arrival timing |
| Total Stops | Number of stops during the journey |
| Class | Travel class (Economy / Business) |
| Duration | Total journey duration |
| Days Left | Days remaining between booking and journey |
| Price | Flight ticket price (Target Variable) |

## Project Workflow

### 1. Data Loading & Preprocessing
- Imported the dataset using Pandas.
- Examined dataset structure, data types and descriptive statistics.
- Identified and handled missing values.
- Removed duplicate records.
- Standardised destination city names.

### 2. Feature Engineering
- Extracted day, month and year from journey dates.
- Extracted departure and arrival hours and minutes.
- Converted categorical stop information into numerical values.
- Applied One-Hot Encoding to categorical variables.

### 3. Exploratory Data Analysis (EDA)

Conducted visual and statistical analysis to understand the relationship between flight attributes and ticket prices.

Key analytical areas included:

- Flight Price Distribution
- Average Price by Airline
- Price Distribution by Source City
- Price Distribution by Destination City
- Price Variations by Number of Stops
- Average Price by Departure Hour

### 4. Machine Learning – Linear Regression

A Linear Regression model was developed to estimate flight ticket prices.

**Selected Model Features:**
- Airline
- Source City
- Destination City
- Total Stops
- Journey Date, Month and Year
- Departure Hour and Minute
- Arrival Hour and Minute

**Model Configuration:**

| Parameter | Value |
|---|---|
| Algorithm | Linear Regression |
| Train-Test Split | 80:20 |
| Random State | 42 |
| Target Variable | Price |
| Encoding Technique | One-Hot Encoding |

### 5. Model Evaluation

The model was evaluated using three standard regression metrics.

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | ₹2,001.48 |
| Root Mean Squared Error (RMSE) | ₹2,912.13 |
| R² Score | 0.5826 (58.26%) |

**Model Interpretation:**

The Linear Regression model achieved an R² score of 58.26%, indicating that the selected features explain approximately 58.26% of the variation in flight ticket prices within the test dataset.

The difference between MAE and RMSE suggests that some predictions have relatively larger errors, particularly for higher-priced tickets.

The model provides a baseline for flight fare prediction, with opportunities for further improvement through advanced regression algorithms and feature optimisation.

## Key Findings & Insights

- Flight ticket prices exhibit a positively skewed distribution, with most observations concentrated between ₹4,000 and ₹15,000.
- Jet Airways Business records substantially higher average ticket prices than other airline categories.
- Ticket prices vary considerably across source and destination cities.
- Non-stop flights record the lowest average fares in the analysed dataset.
- Departure timings demonstrate non-linear variations in average ticket prices.
- The model captures the general relationship between flight attributes and ticket prices but has limitations in predicting premium and extreme fares.

## Future Enhancements

Potential improvements and extensions to the project include:

- Implementing advanced algorithms such as Random Forest and Gradient Boosting.
- Comparing the performance of multiple regression models.
- Performing hyperparameter optimisation.
- Improving feature selection and engineering.
- Developing an interactive flight fare prediction dashboard.
- Deploying the prediction model through a web application.

## Repository Structure

```text
AeroFare-Flight-Price-Prediction/
│
├── Flight_Price_Analysis.ipynb
├── flight_price.xlsx
├── README.md
```

## Conclusion

This project analysed flight booking data to identify key factors influencing ticket prices through data cleaning, exploratory data analysis, statistical analysis and machine learning.

The analysis revealed significant fare variations across airlines and geographical routes. Jet Airways Business recorded the highest average fare (approximately ₹58,359), while non-stop flights had the lowest average price (₹5,018). The price distribution was positively skewed, with most fares concentrated between ₹4,000 and ₹15,000 and extreme outliers approaching ₹80,000. Departure timings also demonstrated considerable price fluctuations without a consistent linear trend.

A Linear Regression model was developed, achieving an **R² score of 58.26%, MAE of ₹2,001.48 and RMSE of ₹2,912.13**. While the model captured the general pricing trend, higher prediction errors for expensive tickets indicated scope for improvement.

## **Industry Perspective and Relevance**

The findings become particularly interesting when viewed against the evolution of the Indian aviation industry. The market has moved beyond a conventional low-cost versus full-service airline distinction, with increasing emphasis on differentiated passenger experiences, premiumisation and product segmentation.

Airlines such as IndiGo are expanding their offerings through products such as IndiGoStretch and UpFront, while Air India is strengthening its full-service proposition through Economy, Premium Economy and Business Class products, alongside fleet modernisation and cabin upgrades. These developments reflect an increasingly diverse range of passenger preferences and willingness to pay for different levels of comfort and convenience.


**Overall, this project demonstrates how airline selection, route characteristics and flight attributes contribute to fare variations, while highlighting the growing importance of understanding pricing behaviour in an evolving Indian aviation market.** Although the dataset represents historical pricing patterns and cannot directly capture today's market dynamics, the analytical framework provides a foundation for understanding airline pricing strategies and developing predictive models.

*Note: The current industry perspective is contextual; the model and numerical findings are based exclusively on the historical dataset.*

---
