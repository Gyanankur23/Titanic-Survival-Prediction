# Titanic Survival Prediction (Streamlit App)  
This project implements a Titanic Survival Prediction model using Logistic Regression. The app is built with Streamlit to provide an interactive interface where users can upload the Titanic dataset, preprocess data, train the model, view accuracy, visualize confusion matrices, and explore survival predictions.  

## Features  
- Interactive Streamlit UI  
- Sidebar controls for test size and Logistic Regression max iterations  
- Upload Titanic dataset in CSV format  
- Automatic preprocessing of missing values and categorical encoding  
- Train a Logistic Regression classifier on passenger data  
- Display model accuracy  
- Visualize confusion matrix with Seaborn heatmap  

## Requirements  
Install dependencies with:  
`pip install -r requirements.txt`  

requirements.txt should contain:  
`streamlit`  
`pandas`  
`scikit-learn`  
`seaborn`  
`matplotlib`  
`numpy`  

## Usage  
Run the app with:  
`streamlit run app.py`  
Then open the provided local URL (usually http://localhost:8501) in your browser.  

## Example Dataset  
The dataset should contain columns such as:  
- `Pclass`: Passenger class  
- `Age`: Age of passenger  
- `SibSp`: Number of siblings/spouses aboard  
- `Parch`: Number of parents/children aboard  
- `Fare`: Ticket fare  
- `Sex`: Gender  
- `Embarked`: Port of embarkation  
- `Survived`: Target column (0 = Did not survive, 1 = Survived)  

## Notes  
- Missing values in Age and Fare are filled with median values  
- Embarked missing values are dropped  
- Categorical features (Sex, Embarked) are one-hot encoded  
- Logistic Regression is trained with configurable iterations  

## License  
MIT License  
