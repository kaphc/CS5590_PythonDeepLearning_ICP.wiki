## Deep Learning - ICP-5
### 1. Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”).
#### 1.1 Import Libraries
```
import pandas as pd
import numpy
from keras.preprocessing.text import Tokenizer
from keras.preprocessing.sequence import pad_sequences
from keras.models import Sequential, load_model
from keras.layers import Dense, Embedding, LSTM, SpatialDropout1D
from sklearn.model_selection import train_test_split
from keras.utils.np_utils import to_categorical
import re
from sklearn.preprocessing import LabelEncoder
from keras.callbacks import TensorBoard
```
#### 1.2 Load dataset and print the dataset description
```
data = pd.read_csv('Sentiment.csv')
data = data[['text', 'sentiment']]

data['text'] = data['text'].apply(lambda x: x.lower())
data['text'] = data['text'].apply((lambda x: re.sub('[^a-zA-z0-9\s]', '', x)))

print(data[data['sentiment'] == 'Positive'].size)
print(data[data['sentiment'] == 'Negative'].size)
print(data[data['sentiment'] == 'Neutral'].size)
```
#### 1.3 [Tokenization](https://nlp.stanford.edu/IR-book/html/htmledition/tokenization-1.html)
```
max_features = 2000
tokenizer = Tokenizer(num_words=max_features, split=' ')
tokenizer.fit_on_texts(data['text'].values)
X = tokenizer.texts_to_sequences(data['text'].values)
print("tokenizer.texts_to_sequences", X)
X = pad_sequences(X, maxlen=28)
print("\n pad_sequences \n", X)
```
#### 1.4 Change the target variable to categorical using [labelencoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html).
```
labelencoder = LabelEncoder()
integer_encoded = labelencoder.fit_transform(data['sentiment'])
y = to_categorical(integer_encoded)
```
#### 1.5 Split the dataset.
```
X_train, X_test, Y_train, Y_test = train_test_split(X, y, test_size=0.25, random_state=42)
print(X_train.shape, Y_train.shape)
print(X_test.shape, Y_test.shape)
```
#### 1.6 Define the [sequential](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html) model.
```
model = Sequential()
model.add(Embedding(max_features, embed_dim, input_length=X.shape[1]))
model.add(SpatialDropout1D(0.4))
model.add(LSTM(lstm_out, dropout=0.2, recurrent_dropout=0.2))
model.add(Dense(3, activation='softmax'))
model.compile(loss='categorical_crossentropy', optimizer='adam', metrics=['accuracy'])
tb = TensorBoard(log_dir="logs/{}", histogram_freq=0, write_graph=True, write_images=True)
```
#### 1.7 Fit the model.
```
model.fit(X_train, Y_train, epochs=5, batch_size=batch_size, verbose=2, callbacks=[tb])
```
#### 1.8 Save and load the model.
```
model.save('model.h5')
m = load_model('model.h5')

print(m.summary())
```
#### 1.9 Print the prediction and model summary.
```
text = [['A lot of good things are happening. We are respected again throughout the world, and thats a great '
         'thing.@realDonaldTrump']]
max_df = pd.DataFrame(text, index=range(0, 1, 1), columns=list('t'))
max_df['t'] = max_df['t'].apply(lambda x: x.lower())
max_df['t'] = max_df['t'].apply((lambda x: re.sub('[^a-zA-z0-9\s]', '', x)))
max_fatures = 2000
tokenizer = Tokenizer(num_words=max_fatures, split=' ')
tokenizer.fit_on_texts(max_df['t'].values)
X = tokenizer.texts_to_sequences(max_df['t'].values)
X = pad_sequences(X, maxlen=28)

output = m.predict(X)
print(output)
print(numpy.where(max(output[0])), ":", (max(output[0])))
print(numpy.argmax(output))
print(model.summary())
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-5/1a.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-5/1b.PNG)
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-5/1c.PNG)
### 2. Apply [GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html) on the source code provided in the class.
```
grid = GridSearchCV(estimator=model, param_grid=param_grid, n_jobs=1)
grid_result = grid.fit(X_train, Y_train)
print("Best: %f using %s" % (grid_result.best_score_, grid_result.best_params_))
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-5/2a.PNG)
### 3. Apply the code on spam data set availablein thesourcecode (text classification on the spam.csv data set)
```
score, acc = model.evaluate(X_test, Y_test, verbose=2, batch_size=batch_size)
print(model.metrics_names[0], ":", score)
print(model.metrics_names[1], ":", acc)
```
![](https://github.com/kaphc/CS5590_PythonDeepLearning_ICP/blob/master/DL_ICP-5/3.PNG)


