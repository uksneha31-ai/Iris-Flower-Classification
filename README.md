
# Iris Flower Classification

## Project Description
This project uses Machine Learning to predict the species of Iris flowers based on their measurements.

## Dataset
The Iris dataset contains four input features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target variable:
- Species

The three species are:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## Machine Learning Algorithms
Three classification algorithms were trained:
1. K-Nearest Neighbors
2. Logistic Regression
3. Decision Tree

## Model Accuracy

| Model | Accuracy |
|---|---:|
| KNN | 100% |
| Logistic Regression | 96.67% |
| Decision Tree | 93.33% |

KNN was selected as the best-performing model.

## How to Run the Project

1. Install the required libraries:

   pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter

2. Open Iris_Classification.ipynb in VS Code.
3. Select the Python kernel.
4. Run all notebook cells.

## Example Prediction

```python
import joblib
import pandas as pd

model = joblib.load("best_iris_model.pkl")

sample = pd.DataFrame(
    [[5.1, 3.5, 1.4, 0.2]],
    columns=[
        "sepal_length",
        "sepal_width",
        "petal_length",
        "petal_width"
    ]
)

prediction = model.predict(sample)

print(prediction[0])
```

Output:

Iris-setosa

## Conclusion
The project successfully demonstrates Iris flower classification using Machine Learning. KNN achieved the highest test accuracy of 100%.
