## ICP-6<br>
## Table of Contents<br>
1. [Import libraries and dataset](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-6#1-import-libraries-and-dataset)<br>
2. [Replace null values with a mean value](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-6#2-replace-null-values-with-a-mean-value)<br>
3. [Use elbow method](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-6#3-use-elbow-method)<br>
4. [Fit KMeans clustering](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-6#4-fit-kmeans-clustering-and-print-silhouette-score)<br>
5. [Apply PCA on dataset](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/wiki/ICP-6#5-apply-pca-on-dataset)<br>
## 1. Import libraries and dataset<br>
1. import libraries<br>
```
import pandas as pd
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans
import matplotlib.pyplot as plt
import seaborn as sns
from pathlib import Path
import warnings
warnings.filterwarnings("ignore")
```
2. import dataset<br>
```
data = pd.read_csv(Path('data/CC.csv'))
```
3. print first 10 values<br>
```
data.head(10)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/1.PNG)<br>
4. print count of labels in the target column<br>
```
print(data["TENURE"].value_counts())
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/2.PNG)<br>
## 2. Replace null values with a mean value<br>
1. count number of null values<br>
```
nulls = pd.DataFrame(data.isnull().sum().sort_values(ascending=False)[:25])
nulls.columns  = ['Null Count']
nulls.index.name  = 'Feature'
print(nulls)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/3.PNG)<br>
2. replace null values with mean value<br>
```
data.loc[(data['MINIMUM_PAYMENTS'].isnull()==True),'MINIMUM_PAYMENTS']=data['MINIMUM_PAYMENTS'].mean()
data.loc[(data['CREDIT_LIMIT'].isnull()==True),'CREDIT_LIMIT']=data['CREDIT_LIMIT'].mean()
```
3. count number of null values<br>
```
nulls = pd.DataFrame(data.isnull().sum().sort_values(ascending=False)[:25])
nulls.columns  = ['Null Count']
nulls.index.name  = 'Feature'
print(nulls)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/4.PNG)<br>
## 3. Use elbow method<br>
1. Use the elbow method to find a good number of clusters with the KMeans algorithm<br>
```
wcss = []
for i in range(1,7):
    kmeans = KMeans(n_clusters=i,init='k-means++',max_iter=300,n_init=10,random_state=0)
    kmeans.fit(x)
    wcss.append(kmeans.inertia_)
print(wcss)
plt.plot(range(1,7),wcss)
plt.title('the elbow method')
plt.xlabel('Number of Clusters')
plt.ylabel('Wcss')
plt.show()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/5.PNG)<br>
## 4. Fit KMeans clustering and print Silhouette Score<br>
```
km = KMeans(n_clusters=3)
km.fit(x)
y_cluster_kmeans= km.predict(x)
from sklearn import metrics
score = metrics.silhouette_score(x, y_cluster_kmeans)
print(score)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/6.PNG)<br>
## 5. Apply PCA on dataset<br>
```
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
scaler.fit(x)

x_scaler = scaler.transform(x)
pca = PCA(3)
x_pca = pca.fit_transform(x_scaler)
df2 = pd.DataFrame(data=x_pca)
finaldf = pd.concat([df2,data[['TENURE']]],axis=1)
print(finaldf)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/7.PNG)<br>
## 6. Silhouette Score after applying PCA<br>
```
km = KMeans(n_clusters=3)
km.fit(x_pca)
y_cluster_kmeans= km.predict(x_pca)
from sklearn import metrics
score = metrics.silhouette_score(x_pca, y_cluster_kmeans)
print(score)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/ICP-6/documentation/8.PNG)<br>