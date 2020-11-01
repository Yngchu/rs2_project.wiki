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

