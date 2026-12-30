# Simple Linear Regression From Scratch | Self-Made Implementation

## 📌 Project Overview

This project demonstrates the **manual implementation of Simple Linear Regression from scratch using Python**, without relying on Scikit-Learn's built-in `LinearRegression` model.

The primary objective is to understand the mathematical foundation behind linear regression by manually calculating the regression coefficients — **slope (m) and intercept (b)** — and using them to build a predictive model.

Using the `cgpa_placement.csv` dataset, this project explores the relationship between students' CGPA and their placement packages.

Instead of treating regression as a black-box algorithm, this implementation focuses on understanding how a machine learning model learns a relationship between input and output variables through mathematical calculations.

## 🎯 Project Objectives

- Understand the mathematical foundation of Simple Linear Regression.
- Implement a regression algorithm manually using Python.
- Calculate the slope and intercept without built-in regression estimators.
- Understand the relationship between independent and dependent variables.
- Build a prediction function using the regression equation.
- Visualize actual observations and the best-fit regression line.
- Compare actual and predicted values.
- Develop a deeper understanding of how regression algorithms work internally.

## 📂 Dataset Information

**Dataset:** `cgpa_placement.csv`

The dataset contains information about students' academic performance and their corresponding placement packages.

| Variable | Description | Role |
|---|---|---|
| CGPA | Student's academic performance | Independent variable (X) |
| Package | Student's placement package | Dependent variable (Y) |

The objective is to understand how CGPA can be used as an input feature to estimate placement package values.

**Note:** Dataset size, exact column names, units, and data-quality details should be verified against the actual CSV file.

## 🧠 Mathematical Foundation

Simple Linear Regression models the relationship between one independent variable and one dependent variable using a straight-line equation.

### 1. Regression Equation

The general equation is:

\[
Y = mX + b
\]

Where:

- `Y` = Predicted output.
- `X` = Input feature.
- `m` = Slope of the regression line.
- `b` = Y-intercept.

In this project:

- `X` represents CGPA.
- `Y` represents the predicted placement package.

### 2. Calculate the Mean

First, calculate the mean of the independent and dependent variables.

\[
\bar X = \frac{\sum X_i}{n}
\]

\[
\bar Y = \frac{\sum Y_i}{n}
\]

Where `n` represents the total number of observations.

### 3. Calculate the Slope (m)

The slope determines how much the predicted target variable changes for a one-unit increase in the input feature.

It is calculated using:

\[
m = \frac{\sum (X_i-\bar X)(Y_i-\bar Y)}
{\sum (X_i-\bar X)^2}
\]

A positive slope indicates an increasing linear relationship, while a negative slope indicates a decreasing linear relationship.

### 4. Calculate the Intercept (b)

The intercept represents the predicted value of Y when X is zero.

\[
b = \bar Y-m\bar X
\]

### 5. Generate Predictions

After calculating the slope and intercept, predictions can be generated using:

\[
\hat Y = mX+b
\]

This equation forms the foundation of the manually implemented regression model.

## ⚙️ Implementation Workflow

### Step 1: Import Required Libraries

Use Python libraries for data manipulation, numerical calculations, and visualization.

- Pandas
- NumPy
- Matplotlib

### Step 2: Load and Explore the Dataset

- Load `cgpa_placement.csv`.
- Inspect the dataset structure.
- Understand the available features.
- Examine the relationship between CGPA and placement package.
- Check for missing or inconsistent values.

### Step 3: Separate Independent and Dependent Variables

Identify the two variables:

- Independent variable (X): CGPA.
- Dependent variable (Y): Placement package.

These variables are used in the mathematical calculations.

### Step 4: Calculate Slope and Intercept Manually

Calculate:

1. Mean of X.
2. Mean of Y.
3. Slope using the covariance-based formula.
4. Intercept using the calculated slope and means.

These calculations provide the parameters needed to construct the regression equation.

### Step 5: Build the Regression Model

Use the manually calculated slope and intercept to construct the regression equation:

\[
\hat Y = mX+b
\]

This demonstrates the fundamental working mechanism of Simple Linear Regression without using Scikit-Learn's built-in estimator.

### Step 6: Generate Predictions

Apply the regression equation to the input CGPA values to calculate predicted placement packages.

### Step 7: Visualize the Regression Line

Use Matplotlib to:

- Display the original data points.
- Plot the calculated regression line.
- Observe the relationship between CGPA and placement packages.
- Compare the fitted line with the actual observations.

### Step 8: Compare Actual and Predicted Values

Examine actual placement package values alongside the model's predictions to understand prediction errors and the quality of the fitted line.

## 📊 Understanding Model Performance

A regression model can be evaluated using different statistical metrics.

### 1. Residuals

A residual represents the difference between an actual value and its predicted value.

\[
e_i = Y_i-\hat Y_i
\]

Smaller residuals generally indicate predictions closer to the actual observations.

### 2. Mean Absolute Error (MAE)

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|Y_i-\hat Y_i|
\]

Measures the average absolute prediction error.

### 3. Mean Squared Error (MSE)

\[
MSE = \frac{1}{n}\sum_{i=1}^{n}(Y_i-\hat Y_i)^2
\]

Measures the average squared prediction error and penalizes larger errors more heavily.

### 4. R² Score

\[
R^2 = 1-\frac{SS_{res}}{SS_{tot}}
\]

Measures the proportion of variation in the target variable explained by the regression model.

**Note:** These are useful evaluation concepts. Include only the metrics actually calculated in the implementation when describing the notebook's results.

## 🔍 Key Concepts Covered

| Concept | Description |
|---|---|
| Simple Linear Regression | Models a linear relationship between two variables |
| Mean | Calculates the average of observations |
| Slope | Determines the direction and rate of change |
| Intercept | Defines where the regression line crosses the Y-axis |
| Regression Equation | Combines slope and intercept for prediction |
| Residuals | Measure differences between actual and predicted values |
| Best-Fit Line | Represents the fitted linear relationship |
| Prediction | Estimates target values using the learned equation |

## 🔍 Key Observations

This project helps demonstrate:

- How regression coefficients can be calculated mathematically.
- How slope and intercept determine the regression line.
- How a prediction model can be created without a built-in ML estimator.
- How visualization helps interpret relationships between variables.
- How actual and predicted values can be compared to understand model behavior.

The actual relationship and prediction quality should be interpreted using the results generated by the notebook.

## 🛠️ Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Dataset loading and manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |

**Implementation approach:** Manual mathematical implementation of Simple Linear Regression.

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mani787060/Simple-LR-Self-Made.git
```

### 2. Navigate to the Project Directory

```bash
cd Simple-LR-Self-Made
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib
```

### 4. Run the Python File

Replace the filename below with the actual uploaded Python filename if it differs.

```bash
python Simple-LR-Self-Made.py
```

If the project is maintained as a Jupyter Notebook, open the notebook using Jupyter Notebook or JupyterLab.

## 📁 Project Structure

The repository may follow a structure similar to:

```text
Simple-LR-Self-Made/
│
├── cgpa_placement.csv
├── Simple-LR-Self-Made.py
└── README.md
```

Update the structure to reflect the actual files available in the repository.

## ⚖️ Advantages of Manual Implementation

- Develops strong mathematical intuition.
- Explains how regression works internally.
- Avoids dependence on built-in regression estimators.
- Improves understanding of numerical computation.
- Provides a foundation for implementing more advanced ML algorithms.

## ⚠️ Limitations

- The implementation focuses on a single independent variable.
- Assumes a linear relationship between input and output.
- Can be sensitive to outliers.
- Does not automatically handle missing or inconsistent data.
- Requires additional validation to assess generalization performance.
- A linear relationship does not establish a causal relationship between CGPA and placement package.

## 🚀 Possible Future Improvements

- Implement Multiple Linear Regression from scratch.
- Add MAE, MSE, and R² calculations manually.
- Compare manual predictions with Scikit-Learn's implementation.
- Perform residual analysis.
- Experiment with different datasets.
- Implement Gradient Descent to understand iterative optimization.
- Add train-test splitting and evaluate performance on unseen observations.

## 🏁 Conclusion

This project provides a mathematical and practical understanding of **Simple Linear Regression by implementing it from scratch**.

By manually calculating the mean, slope, and intercept, and constructing the regression equation, it demonstrates how a regression model learns a relationship between input and output variables.

The implementation helps move beyond simply using machine learning libraries and builds a stronger understanding of the mathematics behind predictive modeling.

It serves as an important foundation for exploring advanced regression techniques, optimization algorithms, and machine learning model development.

## 👨‍💻 Author

**Mani Ratan**

B.Tech | Computer Science and Engineering (AI & Data Science)

- GitHub: [mani787060](https://github.com/mani787060)
- LinkedIn: [Mani Ratan](https://linkedin.com/in/mani-ratan-159963289)

---

⭐ If you find this project useful, consider giving the repository a star!
