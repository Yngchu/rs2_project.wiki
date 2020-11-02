### Packages
For training the LSTM/GRU model by using Tensorflow Architecture, the following packages are required,
```python 
from tensorflow.keras.layers import Dense, Activation, Dropout
from tensorflow.keras.layers import LSTM, GRU
from tensorflow.keras.models import Sequential
```

***

### Read the recorded data
Reading CSV file and storing the data into the dataset_x and dataset_y matrixes separately. `import pandas as pd` then using pandas to read CSV file,
``` python
data_dir = "csv_file/"
stock_name = "trajectory2"
stock_dataset = pd.read_csv(data_dir + stock_name + ".csv", sep=',')
stock_dataset.head()
dataset_x = stock_dataset.get('x')
dataset_y = stock_dataset.get('y')
```

***
### Prepare train and test data

Due to the dataset is recorded continually, then the intersection part between the current data group (such as group 1) and the next data group (group 2 ) needs to be adjusted manually due to the sequence step is 5 or 10, otherwise, the labels of training data would be wrong. Therefore, implementing the following filters can handle the label problem.
```python
for i in range(0, 440):
    if 89 < i <100 or 189 < i <200 or 289 < i <300 or 389 < i <400:
        continue
    x_data = [dataset_x[i]/100, dataset_y[i]/100]
    dataset.append(x_data)
dataset = np.array(dataset, dtype=float)
dataset = dataset.reshape(40, 10, 2) #reshape is very in
label = []
for i in range(5, 445):
    if 94 < i <105 or 194 < i <205 or 294 < i <305 or 394 < i <405:
        continue
    y_data = [dataset_x[i]/100, dataset_y[i]/100]
    label.append(y_data)
label = np.array(label, dtype=float)
label = label.reshape(40, 20)
```
Reshape is a significant procedure for preparing training and testing dataset. The above example shows the method of building 10 sequence steps data and label. For each sequence contains 10 coordinates of Duckiebot B and coordinates also contain two values, x and y, and there are 40 sequences consist the training data. 

Label preparing is similar to train preparing, but the output of `Dense` layer cannot be three dimensions, then the shape of the label is  (40,20), and it will be `reshape(40,10,2)` after the `Dense` layer   
***
### Split dataset
For training the LSTM model, x_train, x_test, y_train, y_test are required. `x_train` is the training data and `y_train` is its label. `x_test `is the validation data and `y_test `is the actual result(label) of `x_test `.
```python
# split data and labels into train and test
x_train, x_test, y_train, y_test = train_test_split(dataset, label, test_size=0.2, random_state=4)
```
***
### LSTM Model Setup & Train
The number of `GRU `layer is 50 in the first level, and 50 `GRU `layers in the next level as well. There are 20 `Dense `layers at the end of the model. 
```python
model =Sequential()
model.add(GRU(units=50, return_sequences=True, input_shape = (x_train.shape[1],2)))
model.add(GRU(units=50))
model.add(Dense(20))
model.compile(loss='mean_absolute_error', optimizer='adam', metrics=['accuracy'])
model.summary()
history = model.fit(x_train, y_train, epochs=500, validation_data=(x_test, y_test))
```
***
### Results
Using `plt.plot(history.history['loss'])` to show the result of model loss, and the loss is converted at 120 epochs.
```python
loss = plt.figure(2)
plt.plot(history.history['loss'])
plt.title('model loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.show()
```
![](https://github.com/Yngchu/rs2_project/blob/main/images/loss.png)

The following diagrams show the comparison between predicted results and actual results in 5 steps and 10 steps. The red points are predicted results and the green points are labels of testing data, the actual results.
```python
compare = plt.figure(1)
plt.scatter(a_axis,b_axis,c='g')
plt.scatter(a_r_axis,b_r_axis,c='r')
```
![5 steps comparison](https://github.com/Yngchu/rs2_project/blob/main/images/5%20steps%20comparison.png)![](https://github.com/Yngchu/rs2_project/blob/main/images/10%20stpes%20comparison.png)
***
### Save The Model And Weights
Using `model.save('10step_lstm_model.h5')` could save the model and weights at the same time and the saved file can be reloaded 
