# 🏏 T20 World Cup Final Score Prediction  

"""
This project predicts the final score of a T20 World Cup match using match statistics available after the first 6 overs.  
The model leverages features such as current score, wickets, and team details to give a robust estimate of the final innings total.  
"""

[model files](https://drive.google.com/drive/folders/1m_4z1jTSIGOIgZu0YEpSZz5zAhTn6B_A?usp=sharing) - download the model trained files from here
# 📌 Features Used
- **ball** → Current ball number (e.g., `7.2`, `7.6`, `8.5`)  
- **batting_team** → Name of the batting team  
- **bowling_team** → Name of the bowling team  
- **T_wicket** → Total wickets lost so far  
- **current_score** → Current score at the time of prediction  
- **wicket_last5_over** → Wickets lost in the last 5 overs  
- **score_last5_over** → Runs scored in the last 5 overs 

# 🏏 Teams Considered
```python
t20_wc_teams = [
    "India",
    "Pakistan",
    "England",
    "South Africa",
    "Sri Lanka",
    "Bangladesh",
    "Australia",
    "New Zealand",
    "West Indies",
    "Afghanistan"
]
 ```

# ⚙️ Model Workflow

Download the **model folder** from [this Google Drive link](https://drive.google.com/drive/folders/1m_4z1jTSIGOIgZu0YEpSZz5zAhTn6B_A?usp=sharing) and place it inside the project directory.  
This folder contains the necessary pickle files.  

Specifically, download the file **`XgBoost_RSC_pipe.pkl`** and place it in the `model/` folder.  
This file is required to **load and use the trained model**.  

```python
import pickle
 ```

- 1. Load the trained model
```python
model = pickle.load(open('model/XgBoost_RSC_pipe.pkl', 'rb'))
 ```
- 2. Prepare input features
```python
test_input = ['ball', 'batting_team', 'bowling_team', 
              'T_wicket', 'current_score', 
              'wicket_last5_over', 'score_last5_over']
 ```
- 3. Make prediction 
```python
prediction = model.predict([test_input])
 ```
