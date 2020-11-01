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
dataset = dataset.reshape(40, 10, 2)
label = []
for i in range(5, 445):
    if 94 < i <105 or 194 < i <205 or 294 < i <305 or 394 < i <405:
        continue
    y_data = [dataset_x[i]/100, dataset_y[i]/100]
    label.append(y_data)
label = np.array(label, dtype=float)
label = label.reshape(40, 20)
```
