# IPL Cricket Analysis and Match Winner Prediction System

## Project Overview

The **IPL Cricket Analysis and Match Winner Prediction System** is a Data Science project that analyses Indian Premier League (IPL) cricket data using Python, data visualization and machine learning techniques.

The project explores team performance, player statistics, match outcomes, season-wise trends and other important IPL insights. It also develops a machine learning model to predict match winners based on selected match details.

## Objectives

- Analyse IPL match and ball-by-ball delivery data.
- Perform data cleaning and preprocessing.
- Explore batting, bowling and team performance.
- Identify important patterns and trends across IPL seasons.
- Develop features for machine learning.
- Build and evaluate match winner prediction models.
- Create visualizations to present analytical findings.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset Description

The project uses two primary datasets:

**1. Matches Dataset**
- Match ID
- Season
- Venue
- Teams
- Toss winner and decision
- Match winner
- Result and winning margin
- Umpire details

**2. Deliveries Dataset**
- Match ID
- Batting and bowling teams
- Batter and bowler
- Runs scored
- Extra runs
- Wickets
- Dismissal details

**Dataset dimensions:**
- Matches: 1,095 records and 20 columns.
- Deliveries: 260,920 records and 17 columns.
- Seasons: 17.
- Venues: 58.

## Project Modules

### Module 1 – Data Loading and Understanding
Loaded the IPL datasets and explored their structure, dimensions, columns and statistical information.

### Module 2 – Data Cleaning and Preprocessing
Performed data cleaning, duplicate checking, whitespace removal and data type conversions.

### Module 3 – Exploratory Data Analysis (EDA)
Analysed:
- Season-wise match distribution
- Team performance and match wins
- Top batsmen and bowlers
- Toss decisions and match outcomes
- Venue-wise performance
- Batting and bowling statistics

### Module 4 – Feature Engineering
Created additional datasets and features for batting, bowling, team performance, match features and team run rates.

### Module 5 – Machine Learning Model Building
Developed and evaluated:
- Logistic Regression
- Decision Tree
- Random Forest

### Module 6 – Model Improvement
Performed feature importance analysis and hyperparameter tuning using GridSearchCV.

### Module 7 – Match Winner Prediction System
Developed a prediction system that accepts match details such as teams, toss winner, toss decision, venue and season to estimate the likely match winner.

### Module 8 – IPL Dashboard
Created visualizations for:
- Season-wise match count
- Top teams by wins
- Top batsmen by runs
- Top wicket-taking bowlers
- Top venues
- Season-wise total runs

### Module 9 – Project Organization
Organized the project notebooks, datasets, generated outputs and visualizations.

### Module 10 – Advanced IPL Data Analysis
Performed additional analyses:
- Season-wise frequent winning teams
- Super-over matches
- Umpire assignment analysis
- High-scoring matches (200+ team innings)
- Top batsmen comparison
- Top bowlers comparison
- Orange Cap statistical leaders
- Purple Cap statistical leaders

### Module 11 – Project Documentation
Verified project outputs and prepared the final project report.

## Machine Learning Results

| Model | Accuracy |

| Logistic Regression | 51.83% |
| Decision Tree | 52.75% |
| Random Forest | 47.71% |
| Tuned Decision Tree | 51.38% |

The Decision Tree model achieved the highest accuracy among the three initial models. Hyperparameter tuning did not improve the test accuracy.

**Note:** The model has modest predictive performance. Predictions are estimates and should not be considered guaranteed match results.

## Project Files

Important project files include:

- `IPL_Cricket_Analysis.ipynb` – Main Jupyter Notebook containing the Python code.
- `IPL_Cricket_Analysis_Project_Report.docx` – Detailed project report.
- `IPL_Dashboard.png` – IPL analysis dashboard.
- `ipl_ml_dataset.csv` – Dataset prepared for machine learning.
- `improved_ipl_model.pkl` – Saved trained model.
- Other CSV files – Cleaned datasets and analysis results.

## How to Run the Project

1. Install Python and Jupyter Notebook.
2. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn scikit-learn`

3. Download or obtain the IPL matches and deliveries datasets.
4. Place the datasets in the `Dataset` folder.
5. Open `IPL_Cricket_Analysis.ipynb` in Jupyter Notebook.
6. Update the dataset file paths in the notebook to match your computer.
7. Run the notebook cells in sequence.



## Conclusion

This project demonstrates the application of Python-based data analysis, exploratory data analysis, feature engineering, data visualization and machine learning to IPL cricket data.

It provides insights into team and player performance, match trends and season-wise statistics, along with an experimental match winner prediction system.

## Future Scope

- Improve prediction accuracy using additional features and advanced algorithms.
- Use time-based validation to evaluate future-season predictions.
- Develop an interactive web-based IPL prediction dashboard.
- Incorporate additional cricket statistics for better analysis.



