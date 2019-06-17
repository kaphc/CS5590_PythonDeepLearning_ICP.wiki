## ICP-4
1. Find the correlation between two columns for the [Titanic dataset](https://www.kaggle.com/c/titanic)
2. Implement [Naive Bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) on the [dataset]( https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)
3. Implement linear [SVM](https://medium.com/machine-learning-101/chapter-2-svm-support-vector-machine-theory-f0812effc72) on the [dataset]( https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)
4. Implement SVM with [RBF kernel](https://en.wikipedia.org/wiki/Radial_basis_function_kernel) on the [dataset]( https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)
## 1. Find the correlation between two columns for the [Titanic dataset](https://www.kaggle.com/c/titanic)
1.1 import libraries.<br>
1.2 read csv file using pandas library (pd.read_csv). <br>
1.3 find correlation using grouping by 'Sex' and finding mean and sorting.<br>
### Code
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q1_code.PNG)
### Output
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q1_output.PNG)
## 2. Implement [Naive Bayes](https://en.wikipedia.org/wiki/Naive_Bayes_classifier) on the [dataset]( https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)
2.1 import libraries.
2.2 load glass data set.
2.3 select the feature column.
2.4 select the target column.
2.5 split the dataset as 70% for training and 30% for testing.
2.6 print the train and test shape.
2.7 create a naive bayes model using GaussianNB().
2.8 train the model using fit() method
2.9 print the model accuracy
### Code
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q2_code.PNG)
### Output
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q2_output.PNG)
## 3. Implement linear [SVM](https://medium.com/machine-learning-101/chapter-2-svm-support-vector-machine-theory-f0812effc72) on the [dataset]( https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)
3.1 import libraries.
3.2 load glass data set.
3.3 select the feature column.
3.4 select the target column.
3.5 split the dataset as 70% for training and 30% for testing.
3.6 print the train and test shape.
3.7 create an SVM model using LinearSVC().
3.8 train the model using fit() method
3.9 print the model accuracy
### Code
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q3_code.PNG)
### Output
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q3_output.PNG)
## 4. Implement SVM with [RBF kernel](https://en.wikipedia.org/wiki/Radial_basis_function_kernel) on the [dataset]( https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd)
4.1 import libraries.
4.2 load glass data set.
4.3 select the feature column.
4.4 select the target column.
4.5 split the dataset as 70% for training and 30% for testing.
4.6 print the train and test shape.
4.7 Implement SVM method with RBF Kernel using the scikit library.
4.8 train the model using fit() method
4.9 print the model accuracy
### Code
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q4_code.PNG)
### Output
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-4/documentation/Q4_output.PNG)