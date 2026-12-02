# Student Performance Prediction Using Machine Learning

## Project information

Student name: Mukhtar Abdiwali Omar
- **Group number: M636i


## Project overview

This project applies a machine learning workflow to the Student Performance dataset. The aim is to explore student-related information and build regression models that predict the final grade (`G3`).

The workflow includes:

1. Problem definition
2. Dataset loading and exploration
3. Data preparation and preprocessing
4. Exploratory data analysis and visualisation
5. Model training and comparison
6. Hyperparameter tuning
7. Model evaluation
8. Interpretation of results

The models explored include Linear Regression, Ridge Regression, Lasso Regression, Decision Tree, Random Forest, Gradient Boosting, K-Nearest Neighbours (KNN), and a Dummy Baseline.

## Dataset source

The dataset is the **Student Performance** dataset from the UCI Machine Learning Repository.

- **Dataset page:** https://archive.ics.uci.edu/dataset/320/student+performance
- **Original ZIP download:** https://archive.ics.uci.edu/static/public/320/student+performance.zip
- **File used in this project:** `student-por.csv`

The dataset concerns student achievement in secondary education. This project uses the Portuguese-language student data file (`student-por.csv`). Keep the CSV file in the project folder so that the notebook can load it using a relative path.

## Project files

The project folder should have this structure:

```text
Student_Performance_ML_Project/
├── README.md
├── student_performance.ipynb
├── student-por.csv
└── Student_Performance_ML_Report_v2.pdf
```

If your report has a different filename, keep that filename and update this list. The notebook should be named `student_performance.ipynb`, or update the instructions below to match its actual name.

## Requirements

Install the required packages in your active Python environment:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

If you use VS Code, install the **Python** and **Jupyter** extensions and select the Python environment where these packages are installed.

## How to run the project

1. Download or clone this repository to your computer.
2. Make sure `student_performance.ipynb` and `student-por.csv` are in the same project folder.
3. Open the folder in Visual Studio Code.
4. Open `student_performance.ipynb`.
5. Select the Python kernel/environment where the required packages are installed.
6. Run the notebook from the first cell to the last cell.

For a reproducibility check in Jupyter, use **Restart Kernel and Run All**. Confirm that all cells finish without errors and that the figures and evaluation results are generated.

## Important reproducibility note

The notebook expects the dataset file at the relative path:

```text
student-por.csv
```

Do not move the CSV to another folder unless you also update the file path in the notebook. The report's numerical results should be checked against the outputs produced by the final version of the notebook.

## Results

The project compares several regression models using RMSE and other evaluation measures. The final selected model and its test-set metrics are reported in the project report and notebook. 

