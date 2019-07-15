## Deep Learning - ICP-2
#### 1. Using the history object in the source code, plot the loss and accuracy for both training data and validation data. (try to analyze if the model had the overfitting or not?<br>
#### 2. plot one of the images in the test data, and then do inferencing to check what is the prediction of the fitted model on that single image in the test data.<br>
#### 3. We had used 2 hidden layers and relu activation. Try to change the number of hidden layers and the activation to tanh or sigmoid and see what happens.<br>
1. display the first image in the training data.<br>
```
plt.imshow(train_images[0, :, :], cmap='gray')
plt.title('Ground Truth : {}'.format(train_labels[0]))
plt.show()
```
2. convert each image of shape 28*28 to 784 dimensional which will be fed to the network as a single feature.<br>
```
dimData = np.prod(train_images.shape[1:])
train_data = train_images.reshape(train_images.shape[0], dimData)
test_data = test_images.reshape(test_images.shape[0], dimData)
```
3. convert data to float and scale values between 0 and 1.<br>
```
train_data = train_data.astype('float')
test_data = test_data.astype('float')
```
4. scale data<br>
```
train_data /= 255.0
test_data /= 255.0
```
5. change the labels from integer to one-hot encoding.<br>
```
train_labels_one_hot = to_categorical(train_labels)
test_labels_one_hot = to_categorical(test_labels)
```
6. creating network.<br>
```
model = Sequential()
model.add(Dense(512, activation='relu', input_shape=(dimData,)))
model.add(Dense(512, activation='tanh'))
model.add(Dense(128, activation='relu'))
model.add(Dense(64, activation='sigmoid'))
model.add(Dense(10, activation='softmax'))
```
```
model.compile(optimizer='rmsprop', loss='categorical_crossentropy', metrics=['accuracy'])
history = model.fit(train_data, train_labels_one_hot, batch_size=256, epochs=20, verbose=1,
                    validation_data=(test_data, test_labels_one_hot))

predict1 = model.predict_classes(test_data[[0], :])
print(predict1)

[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)
print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))
print("======================")
print(history.history.keys())
```
7. question 1.<br>
```
plt.plot(history.history['acc'])
plt.plot(history.history['val_acc'])
plt.title('model accuracy')
plt.ylabel('accuracy')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()
```
8. using history object for plotting loss.<br>
```
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.title('model loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'test'], loc='upper left')
plt.show()
```
9. question 2.<br>
```
plt.imshow(test_images[10, :, :], cmap='gray')
plt.title('Ground Truth : {}'.format(test_labels[0]))
plt.show()

predict_test = model.predict_classes(test_data[[10], :])
print("The prediction of the 10th in the test dataset is: ", predict_test)

[test_loss, test_acc] = model.evaluate(test_data, test_labels_one_hot)
print("Evaluation result on Test Data : Loss = {}, accuracy = {}".format(test_loss, test_acc))
```
#### OUTPUT
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-2/1.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-2/2.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-2/3.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-2/4.PNG)
