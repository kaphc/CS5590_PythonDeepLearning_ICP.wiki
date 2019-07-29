## Deep Learning - ICP-6
### 1. import libraries<br>
a. import [numpy](https://numpy.org/) - NumPy is the fundamental package for scientific computing with Python<br> 
b. import [keras](https://keras.io/) - Keras is an open-source neural-network library written in Python. It is capable of running on top of TensorFlow, Microsoft Cognitive Toolkit, Theano, or PlaidML.<br>
c. import [matplotlib](https://matplotlib.org/) - Matplotlib is a Python 2D plotting library which produces publication quality figures in a variety of hardcopy formats and interactive environments across platforms.<br>
```
import numpy as np

from keras.layers import Input, Dense
from keras.models import Model
from keras.callbacks import TensorBoard
from keras.datasets import fashion_mnist

from matplotlib import pyplot as plt
```
### 2. import dataset<br>
import [fashion mnist data](https://www.kaggle.com/gpreda/cnn-with-tensorflow-keras-for-fashion-mnist) - Fashion-MNIST is a dataset of Zalando's article images—consisting of a training set of 60,000 examples and a test set of 10,000 examples. Each example is a 28x28 grayscale image, associated with a label from 10 classes. Zalando intends Fashion-MNIST to serve as a direct drop-in replacement for the original MNIST dataset for benchmarking machine learning algorithms.<br>
```
(x_train, _), (x_test, _) = fashion_mnist.load_data()
```
### 3. data preprocessing<br>
We then normalize the data dimensions so that they are of approximately the same scale.<br>
```
x_train = x_train.astype('float32') / 255.
x_test = x_test.astype('float32') / 255.
x_train = x_train.reshape((len(x_train), np.prod(x_train.shape[1:])))
x_test = x_test.reshape((len(x_test), np.prod(x_test.shape[1:])))
```
### [doing encoding and decoding](https://blog.keras.io/building-autoencoders-in-keras.html)
### 4. encoding<br>
```
encoding_dim = 32
input_img = Input(shape=(784,))
encoded = Dense(8 * encoding_dim, activation='relu')(input_img)
encoder_layer = Dense(encoding_dim, activation='relu')(encoded)
```
### 5. decoding<br>
```
decoded_layer = Dense(8 * encoding_dim, activation='relu')(encoder_layer)
decoded = Dense(784, activation='sigmoid')(decoded_layer)
```
### 6. create [autoencoder](http://ufldl.stanford.edu/tutorial/unsupervised/Autoencoders/) model<br>
```
autoencoder = Model(input_img, decoded)
autoencoder.summary()
autoencoder.compile(optimizer='adadelta', loss='binary_crossentropy')

tensorboard = TensorBoard(log_dir='./autoEn_new_logs', histogram_freq=0,
                          write_graph=True, write_images=False)
```
### 7. fit model using dataset<br>
```
hist = autoencoder.fit(x_train, x_train,
                       epochs=10,
                       batch_size=128,
                       shuffle=True,
                       validation_data=(x_test, x_test))
```
### 8. predicting test data<br>
```
prediction = autoencoder.predict(x_test)
```
### 9. plot the test data<br>
```
plt.imshow(x_test[0].reshape(28, 28))
plt.show()
plt.imshow(prediction[0].reshape(28, 28))
plt.show()
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q1_o1.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q1_o2.PNG)<br>
test image:<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q1_o3.png)<br>
predicted image:<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q1_o4.png)<br>
## Question - 1 OUTPUT
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q2_o1.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q2_o3.PNG)
test image:<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q2_o4.png)<br>
predicted image:<br>
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q2_o5.png)<br>
## Question - 2 OUTPUT
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q3_o1.png)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-6/documentation/q3_o2.PNG)