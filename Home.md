Welcome to the polynomial wiki!
import numpy as np\
from sklearn.linear_model import LinearRegression\
from sklearn.preprocessing import PolynomialFeatures\
import matplotlib.pyplot as plt

 Sample data\
 Replace this with your own dataset\
X = np.array([1, 2, 3, 4, 5, 6]).reshape(-1, 1)  # Independent variable\
y = np.array([2, 8, 18, 32, 50, 72])  # Dependent variable

Create polynomial features\
poly = PolynomialFeatures(degree=2)  # You can change the degree as needed\
X_poly = poly.fit_transform(X)

Create a linear regression model\
model = LinearRegression()

Fit the model to the polynomial features\
model.fit(X_poly, y)

Predict using the model\
new_data = np.array([7, 8, 9]).reshape(-1, 1)  # New data for prediction\
new_data_poly = poly.transform(new_data)  # Transform the new data with the same polynomial features\
predictions = model.predict(new_data_poly)

Plot the results\
plt.scatter(X, y, color='blue', label='Actual Data')\
plt.plot(X, model.predict(X_poly), color='green', label='Polynomial Regression')\
plt.legend()\
plt.xlabel('X')\
plt.ylabel('y')\
plt.show()

Print the predictions\
print("Predictions:")\
for i in range(len(predictions)):\
    print(f"Sample {i + 1}: {predictions[i]}")



![download](https://github.com/ABHISHEKANGADI33/polynomial/assets/105427401/c2962ee3-3183-48fa-bdf9-64bad94b9207)
Predictions:
Sample 1: 98.00000000000001
Sample 2: 128.00000000000003
Sample 3: 162.00000000000006
