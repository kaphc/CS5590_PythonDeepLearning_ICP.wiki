## ICP-5<br>
## Table of Contents<br>
1. [Question 1](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-5#1-question-1)<br>
2. [Question 2](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-5#2-question-2)<br>
## 1. Question 1<br>
1. Import Libraries<br>
```
import pandas as pd
import matplotlib.pyplot as plt
```
2. Import dataset<br>
```
data = pd.read_csv('data/train.csv')
data.head(10)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/1.PNG)
3. define graph<br>
```
plt.style.use(style='ggplot')
plt.rcParams['figure.figsize'] = (20, 15)
```
4. plot the data<br>
```
garage_field = data['GarageArea']
sale_price = data['SalePrice']
plt.scatter(garage_field, sale_price, alpha=.70, color='r')
plt.xlabel('Garage_Field:Column')
plt.ylabel('Sale_Price:Target')
plt.show()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/2.png)
5. describe GarageArea<br>
```
data['GarageArea'].describe()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/3.PNG)
6. describe SalePrice<br>
```
data['SalePrice'].describe()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/4.PNG)
7. filter outliers<br>
```
data_without_outliers = data['GarageArea'] <= 800
data = data[data_without_outliers]
data_without_outliers = data['GarageArea'] > 260
data = data[data_without_outliers]
data_without_outliers = data['GarageArea'] != 0
data = data[data_without_outliers]
```
8. plot data without outliers<br>
```
garage_field = data['GarageArea']
sale_price = data['SalePrice']
plt.scatter(garage_field, sale_price, alpha=.70, color='g')
plt.xlabel('Garage_Field:Column')
plt.ylabel('Sale_Price:Target')
plt.show()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/5.png)
## 2. Question 2<br>
1. import libraries<br>
```
from pathlib import Path
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```
2. import dataset<br>
```
data = pd.read_csv(Path('data/winequality-red.csv'))
data.head(10)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/6.PNG)
3. include numeric features<br>
```
numeric_features = data.select_dtypes(include=[np.number])
```
4. find correlation<br>
```
corr = numeric_features.corr()
print(corr['quality'].sort_values(ascending=False)[:5], '\n')
print(corr['quality'].sort_values(ascending=False)[-5:], '\n')
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/7.PNG)
5. count null values<br>
```
nulls = pd.DataFrame(data.isnull().sum().sort_values(ascending=False))
nulls.columns = ['Null Count']
nulls.index.name = 'Feature'
print(nulls)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/8.PNG)
6. handling the missing values<br>
```
data = data.select_dtypes(include=[np.number]).interpolate().dropna()
print(sum(data.isnull().sum() != 0))
```
7. build a linear model<br>
```
y = np.log(data.quality)
X = data.drop(['quality'], axis=1)
```
8. split data<br>
```
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(
                                    X, y, random_state=42, test_size=.33)
```
9. fit linear regression<br>
```
from sklearn import linear_model
lr = linear_model.LinearRegression()
model = lr.fit(X_train, y_train)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/9.PNG)
10. evaluate performance<br>
```
print("R^2 is: \n", model.score(X_test, y_test))
predictions = model.predict(X_test)
from sklearn.metrics import mean_squared_error
print('RMSE is: \n', mean_squared_error(y_test, predictions))
```
11. visualizing the results<br>
```
actual_values = y_test
plt.scatter(predictions, actual_values, alpha=.70, color='g')
plt.xlabel('Predicted Quality')
plt.ylabel('Actual Quality')
plt.title('Regression Model')
plt.show()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-5/documentation/10.png)