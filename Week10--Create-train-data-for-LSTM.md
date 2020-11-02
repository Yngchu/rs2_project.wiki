### Package
In the [image_2_ground.py](https://github.com/Yngchu/rs2_project/blob/main/src/image_2_ground.py), CSV package has been imported for saving the Duckiebot B trajectory as train data for LSTM.

***

### Data
In the [trajectory2.csv](https://github.com/Yngchu/rs2_project/blob/main/src/csv_file/trajectory2.csv) file, it contains two columns and the label of the first column is x another one is y.

| Num           |       x       |   y   |
| ------------- |:-------------:| -----:|
|27|-13.1474862566335|267.414606741573|
|28|-16.4806517864842|335.20985915493|
|29|-21.1712825656992|326.02602739726|
|30|-25.1130001042255|323.808163265306|
|31|-27.4308863302512|315.230463576159|
|32|-36.8306412563389|337.587234042553|

The chart shows Duckiebot B is driving ahead to the left， and the x value is decreasing during the target turning left

***

### write_csv function 
```python
def write_csv(target_x,target_y):
	with open(path,'a+') as f:
		csv_write_a = csv.writer(f)
		data_row = [target_x, target_y]
		csv_write_a.writerow(data_row)
```
***
### Plot Data
The project has collected 6 different groups of data for training, using `import matplotlib.pyplot as plt` to visualize the data.
```python
plt.scatter(x_cam[0][0], distance)
plt.show()
```
The first and the second groups of data are moving left of Duckiebot B, the third and the fourth groups of data are moving forward of Duckiebot B, and the fifth and the sixth groups of data are moving right of Duckiebot B
![](https://github.com/Yngchu/rs2_project/blob/main/images/dataset.png)