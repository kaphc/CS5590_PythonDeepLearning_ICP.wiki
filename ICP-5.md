## ICP-5<br>
## Table of Contents<br>
1. [Question 1](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-5#2-question-2)<br>
2. [Question 2](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-5#1-question-1)<br>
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