# Data Science Projects

A collection of three Python and Jupyter Notebook projects completed as part of the Oasis Infobyte Data Science internship (OIBSIP). The notebooks cover classification, exploratory analysis of unemployment data in India, and used-car price prediction.

## Projects

### 1. Iris Flower Classification

Classifies Iris flowers into Setosa, Versicolor, or Virginica using four measurements: sepal length, sepal width, petal length, and petal width. The notebook explores the dataset and compares Logistic Regression with a Decision Tree classifier. The project README reports 96.67% test accuracy for Logistic Regression and 93.33% for the Decision Tree.

- [Open the Iris notebook](Data-Science-Task-1-Iris-Flower-Classification/Iris_Flower_Classification.ipynb)
- [Project details](Data-Science-Task-1-Iris-Flower-Classification/README.md)

### 2. Unemployment Analysis

Explores unemployment trends in India, including regional and monthly patterns, labour participation, employment estimates, and a pre-/post-COVID comparison. The repository includes the unemployment dataset used by the notebook.

- [Open the analysis notebook](Data-Science-Task-2-Unemployment-Analysis/Unemployment_Analysis.ipynb)
- [Dataset (CSV)](Data-Science-Task-2-Unemployment-Analysis/Unemployment_Rate_upto_11_2020.csv)
- [Project details](Data-Science-Task-2-Unemployment-Analysis/README.md)

### 3. Used Car Price Prediction

Uses the Car Dekho dataset to explore and predict used-car selling prices. The notebook covers data cleaning, feature engineering (car age and brand), visual analysis, categorical encoding, regression models, and evaluation with MAE, RMSE, and R².

- [Open the prediction notebook](Data-Science-Task-3-Car-Price-Prediction/Car_Price_Prediction.ipynb)
- [Dataset (CSV)](Data-Science-Task-3-Car-Price-Prediction/CAR%20DETAILS%20FROM%20CAR%20DEKHO.csv)
- [Project details](Data-Science-Task-3-Car-Price-Prediction/README.md)

## Tools and Libraries

- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn

## Run the Notebooks Locally

Clone the repository:

```bash
git clone https://github.com/manikantavinay/OIBSIP.git
cd OIBSIP
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows, activate it with:

```bash
.venv\Scripts\activate
```

Install the libraries used by the notebooks and start Jupyter:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Open the notebook for the project you want to explore. The Iris notebook uses scikit-learn's Iris dataset; the unemployment and car-price projects include their datasets in the repository.

## Repository Structure

```text
OIBSIP/
├── Data-Science-Task-1-Iris-Flower-Classification/
│   ├── Iris_Flower_Classification.ipynb
│   └── README.md
├── Data-Science-Task-2-Unemployment-Analysis/
│   ├── Unemployment_Analysis.ipynb
│   ├── Unemployment_Rate_upto_11_2020.csv
│   └── README.md
├── Data-Science-Task-3-Car-Price-Prediction/
│   ├── Car_Price_Prediction.ipynb
│   ├── CAR DETAILS FROM CAR DEKHO.csv
│   └── README.md
└── README.md
```

## Notes

The notebooks are exploratory learning projects, not production prediction services. Results depend on the datasets and train/test splits used. Dependencies are not pinned in a requirements file; the install command above lists the libraries needed to run the notebooks.
