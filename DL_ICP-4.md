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
### 2. Load (cidfar dataset)[https://www.kaggle.com/c/cifar-10].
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
### 4. Use to_categorical function from (np_utils)[https://www.tensorflow.org/api_docs/python/tf/keras/utils/to_categorical] for making it into categorical value.
```
y_train = np_utils.to_categorical(y_train)
y_test = np_utils.to_categorical(y_test)
num_classes = y_test.shape[1]
```
### 5. Train the model.
```
model = Sequential()
```
### 6. Question 1
### 7. Question 2 & 3<br>
Visualize the graphand losswith TensorBoard3. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.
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