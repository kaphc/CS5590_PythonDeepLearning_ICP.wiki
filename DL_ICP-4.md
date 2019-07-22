## Deep Learning - ICP-4
### 1. Import libraries.
```
import numpy
from keras.datasets import cifar10
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Dropout
from keras.layers import Flatten
from keras.constraints import maxnorm
from keras.optimizers import SGD
from keras.layers.convolutional import Conv2D
from keras.layers.convolutional import MaxPooling2D
from keras.utils import np_utils
from keras import backend as K
from keras.callbacks import TensorBoard
```
### 2. Load [cidfar dataset](https://www.kaggle.com/c/cifar-10).
```
(X_train, y_train), (X_test, y_test) = cifar10.load_data()
```
### 3. Store train and test data.
```
X_train = X_train.astype('float32')
X_test = X_test.astype('float32')
X_train = X_train / 255.0
X_test = X_test / 255.0
```
### 4. Use to_categorical function from [np_utils](https://www.tensorflow.org/api_docs/python/tf/keras/utils/to_categorical) for making it into categorical value.
```
y_train = np_utils.to_categorical(y_train)
y_test = np_utils.to_categorical(y_test)
num_classes = y_test.shape[1]
```
### 5. Train the [sequential](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html) model.
```
model = Sequential()
```
### 6. Question 1
#### 6.1 Convolutional input layer, 32 feature maps with a size of 3×3 and a [rectifier activation function](https://www.kaggle.com/dansbecker/rectified-linear-units-relu-in-deep-learning). [Dropout layer](https://medium.com/@amarbudhiraja/https-medium-com-amarbudhiraja-learning-less-to-learn-better-dropout-in-deep-machine-learning-74334da4bfc5) at 20%.
```
model.add(Conv2D(32, (3, 3), input_shape=(3, 32, 32), padding='same', activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
```
#### 6.2 Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function. [Max Pool](https://computersciencewiki.org/index.php/Max-pooling_/_Pooling) layer with size 2×2.
```
model.add(Conv2D(32, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
```
#### 6.3 Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function. Dropout layer at 20%.
```
model.add(Conv2D(64, (3, 3), padding='same', activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
```
#### 6.4 Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function. Max Pool layer with size 2×2.
```
model.add(Conv2D(64, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
```
#### 6.5 Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function. Dropout layer at 20%.
```
model.add(Conv2D(128, (3, 3), padding='same', activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
```
#### 6.6 Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function. Max Pool layer with size 2×2.
```
model.add(Conv2D(128, (3, 3), activation='relu', padding='same', kernel_constraint=maxnorm(3)))
model.add(MaxPooling2D(pool_size=(2, 2)))
```
#### 6.7 [Flatten layer](https://www.superdatascience.com/blogs/convolutional-neural-networks-cnn-step-3-flattening).
```
model.add(Flatten())
```
#### 6.8 Dropout layer at 20%.
```
model.add(Dropout(0.2))
```
#### 6.9 Fully connected layer with 1024 units and a rectifier activation function. Dropout layer at 20%.
```
model.add(Dense(1024, activation='relu', kernel_constraint=maxnorm(3)))
model.add(Dropout(0.2))
```
#### 6.10 [Fully connected layer](https://leonardoaraujosantos.gitbooks.io/artificial-inteligence/content/fc_layer.html) with 512 units and a rectifier activation function.
```
model.add(Dense(512, activation='relu', kernel_constraint=maxnorm(3)))

```
#### 6.11 Dropoutlayer at 20%.
```
model.add(Dropout(0.2))
```
#### 6.12 Fully connected output layer with 10 units and a softmax activation function
```
model.add(Dense(num_classes, activation='softmax'))
```
### 7. Question 2 & 3<br>
Visualize the graph and loss with TensorBoard3. predict the first 4 images of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.
```
epochs = 4
lrate = 0.01
decay = lrate/epochs
sgd = SGD(lr=lrate, momentum=0.9, decay=decay, nesterov=False)
model.compile(loss='categorical_crossentropy', optimizer=sgd, metrics=['accuracy'])
print(model.summary())

tensorboard = TensorBoard(log_dir='./logs', histogram_freq=0,
                          write_graph=True, write_images=False)
hist = model.fit(X_train, y_train,
                 validation_data=(X_test, y_test),
                 epochs=epochs,
                 batch_size=32,
                 callbacks=[tensorboard])

scores = model.evaluate(X_test, y_test, verbose=0)
print("Accuracy: %.2f%%" % (scores[1]*100))
```
## OUTPUT
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-4/1.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-4/3.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-4/2.PNG)
