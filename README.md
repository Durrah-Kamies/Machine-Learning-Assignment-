# ITMLA2-44 Machine Learning Assignment

**Student:** Durrah Kamies  
**Module:** ITMLA2-44  
**Assignment:** MOWBRAY-CT.2023.Q5Q9Y7_806063_1228649507  

## Overview

This assignment consists of three machine learning tasks covering classification, decision trees, and clustering algorithms. Each question implements different ML techniques to solve real-world scenarios.

## Assignment Structure

### Question 1: Twitter Bot Detection (35 Marks)
**Objective:** Build a machine learning model to predict whether a Twitter user is a bot based on their activity and profile characteristics.

**Dataset:** `twitter_bots.csv`

**Key Features:**
- User ID, Username, Tweet content
- Retweet Count, Mention Count, Follower Count
- Verified status, Bot Label, Location
- Created At, Hashtags

**Implementation Steps:**
1. Data cleaning (6 marks)
2. Feature selection and standardization (6 marks)
3. Train/test split (2 marks)
4. Model fitting (5 marks)
5. Model evaluation with plots (6 marks)
6. Algorithm justification and approach description (10 marks)

### Question 2: HR Employee Selection (35 Marks)
**Objective:** Design an automatic selection criterion for Prek Hi Tech to pre-select quality job candidates.

**Dataset:** `Prek_HR_data.csv`

**Tasks:**
1. Generate dataset with NQF level, age, experience vs quality score (6 marks)
2. Design and evaluate decision tree classifier (19 marks)
3. Predict performance for 5 candidate profiles (5 marks)
4. Determine eligible candidate profile (5 marks)

**Candidate Profiles to Evaluate:**
- Age 23, NQF 7, Experience 1 year
- Age 30, NQF 9, Experience 3 years
- Age 60, NQF 8, Experience 3 years
- Age 45, NQF 10, Experience 8 years
- Age 36, NQF 6, Experience 10 years

### Question 3: Customer Clustering (30 Marks)
**Objective:** Segment customers into three groups based on shopping behavior using K-Means clustering from scratch.

**Data:** 8 customers with (items purchased, store visits)
- Customer 1: (2, 10), Customer 2: (2, 5), Customer 3: (8, 4)
- Customer 4: (5, 8), Customer 5: (7, 5), Customer 6: (6, 4)
- Customer 7: (1, 2), Customer 8: (4, 9)

**Requirements:**
- Implement K-Means from scratch (no scikit-learn)
- Run for 3 epochs with specified initial centroids
- Create visualization charts for each round
- Use Euclidean distance for clustering

## Project Files

```
PROJECT/
├── Question1.ipynb          # Twitter Bot Detection implementation
├── Question2.ipynb          # HR Employee Selection implementation
├── Question3.ipynb          # Customer Clustering implementation
├── twitter_bots (1).csv     # Twitter bot detection dataset
├── Prek_HR_data.csv         # HR employee dataset
├── decision_tree            # Decision tree visualization file
├── decision_tree.pdf        # Decision tree plot
└── ITMLA ASSIGNMENT.docx    # Assignment documentation
```

## Requirements

### Python Libraries
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical operations
- `scikit-learn` - Machine learning algorithms (Questions 1 & 2)
- `matplotlib` - Data visualization
- `seaborn` - Statistical plotting
- `graphviz` - Decision tree visualization (Question 2)

### Data Files
- `twitter_bots (1).csv` - Twitter user data for bot detection
- `Prek_HR_data.csv` - Employee profiling data

## Getting Started

1. **Extract the datasets:** Unzip `Project datasets-20260328.zip` to access the CSV files
2. **Install dependencies:**
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn graphviz
   ```
3. **Run the notebooks:** Open each Jupyter notebook in the PROJECT folder:
   - `Question1.ipynb` for Twitter bot detection
   - `Question2.ipynb` for HR employee selection
   - `Question3.ipynb` for customer clustering

## Important Notes

- All graphs must include titles, axis labels, and grids
- Python code should be printed below each graph in documentation
- Question 3 requires manual K-Means implementation without built-in clustering functions
- Decision tree visualization uses graphviz library
- Follow the 85/15 train-test split for Question 2

## Submission

Complete all three questions and submit:
- Jupyter notebooks with working code
- Generated visualizations and plots
- Decision tree visualization
- Assignment documentation with results

**Total Marks:** 100 (35 + 35 + 30)
