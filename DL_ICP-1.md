## Deep Learning - ICP-1
## 1. Add more Dense layer to the existing code and check how the accuracy change.<br>
1. import dataset using read_csv from pandas library.<br>
```
import pandas as pd

diabetes_dataset = pd.read_csv("diabetes.csv", header=None).values
```
2. split data into X_train, X_test, Y_train, Y_test by 75% as train size and 25% as test size.<br>
```
from sklearn.model_selection import train_test_split

X_train, X_test, Y_train, Y_test = train_test_split(diabetes_dataset[:, 0:8], diabetes_dataset[:, 8], test_size=0.25,
                                                    random_state=87)
```
3. create sequential model.<br>
```
my_first_nn = Sequential()
```
4. add relu dense layer.<br>
```
my_first_nn.add(Dense(40, input_dim=8, activation='relu'))
my_first_nn.add(Dense(40, input_dim=8, activation='relu'))
my_first_nn.add(Dense(40, input_dim=8, activation='relu'))
my_first_nn.add(Dense(40, input_dim=8, activation='relu'))
```
5. add sigmoid dense layer.<br>
```
my_first_nn.add(Dense(1, input_dim=8, activation='sigmoid'))
```
6. fit model on the dataset.<br>
```
my_first_nn_fitted = my_first_nn.fit(X_train, Y_train, epochs=100, verbose=0, initial_epoch=0)
```
7. print summary and accuracy.<br>
```
print(my_first_nn.summary())
print(my_first_nn.evaluate(X_test, Y_test, verbose=0))
```
OUTPUT:<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-1/question-1.PNG)
## 2. Change the data source to Breast Cancer dataset * available in the source folder and make the required changes.<br>
1. import csv file using read_csv from pandas library.<br>
```
dataset = pd.read_csv('Breas Cancer.csv')
```
2. create LabelEncoder model.<br>
```
le = LabelEncoder()
```
3. use train_test_split from pandas library to split the dataframe.<br>
```
X_train, X_test, Y_train, Y_test = train_test_split(x, y, test_size=0.25, random_state=87)
```
4. create sequential model.<br>
```
my_first_nn = Sequential() 
```                                 
5. add relu layer.<br>
```
my_first_nn.add(Dense(30, input_dim=29, activation='relu'))  # hidden layer
```
6. add sigmoid layer.<br>
```
my_first_nn.add(Dense(1, activation='sigmoid'))              # output layer
```
7. fit the sequential model on the splitted dataset.<br>
```
my_first_nn_fitted = my_first_nn.fit(X_train, Y_train, epochs=100, verbose=0, initial_epoch=0)
```
8. print the accuracy and summary of the model.<br>
```
print(my_first_nn.summary())
loss, ac = my_first_nn.evaluate(X_test, Y_test, verbose=0)
print("The loss is: ", loss)
print("The accuracy is: ", ac)
```
OUTPUT<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-1/question-2.PNG)
