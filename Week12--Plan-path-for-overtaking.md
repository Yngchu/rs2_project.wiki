### Path plan for overtaking 
Due to the limitation of the development time, the project only implemented a simple path planning method to demonstrate the entire system has abilities to predict the target path and overtake obstacles (Duckiebot B)

***

### Packages
In the [lstm_predict_path_plan.py](https://github.com/Yngchu/rs2_project/blob/main/src/lstm_predict_path_plan.py)
, here are some specific packages are required, `from tensorflow.keras.models import load_model` and `import numpy as np`

***

### Load the Trained Model
Take the 10 steps prediction as an example, the `10step_lstm_model.h5`file needs to be loaded in the initially and used in the prediction period.
```python
global model
model = load_model('/home/yingchu/catkin_ws/src/rs2_project/src/10step_lstm_model.h5')
model.summary()
```
***
### Collect Information for predicting
In this `predictor` node, the pose information still needs to be collected through the camera to make predictions, the procedures of pose information collection are similar to `ground_pose_collector` node.

The pose data will be appended in target_predic matrix for the next prediction step when the current pose is different from the last pose. The `target_predic_l` will be reshaped `reshape(1, 10, 2)` and inputted in the trained model when the length of `target_predict `matrix equals 10(10 steps). (`target_predict_l = target_predict`)
```python
if l_distance != distance or l_x_cam != x_cam[0][0]:
    data = [x_cam[0][0]/100, distance/100]
    target_predict.append(data)
    l_distance = distance/100
    l_x_cam = x_cam[0][0]/100	
    if len(target_predict) == 10:
        rospy.loginfo('Input Trajectory')
	target_predict_l = target_predict
	target_predict_l = np.array(target_predict_l, dtype=float)
	target_predict_l = target_predict_l.reshape(1, 10, 2)
```
***
### Target Prediction & Simple Path Plan Strategy
Input the reshaped `target_predict_l `matrix to `results = model.predict(target_predict_l)` to get the predicted results. `rito = (results[9][0] - results[0][0])/(results[9][1] - results[0][1])` calculates the movement angle of the next 10 steps, which are prediceted by trained LSTM model
```python
results = model.predict(target_predict_l)
results = results.reshape(10, 2)
rito = (results[9][0] - results[0][0])/(results[9][1] - results[0][1])
theta = np.arctan(rito) * 180 / np.pi
rospy.loginfo("predicted theta %s", theta)
target_predict = []
    if -20 < theta < 20:
	publishing_vel(0.3, 0.3)
    elif theta <= -20:
	publishing_vel(0.3, -0.3)
    else:
	publishing_vel(0.3, 0.1)
```
The testing ground limits the path plan because there is a big obstacle at the west of the ground, and the Duckiebot B moved from north to south during the testing, hence the path plan as follows:

>1. The target(Duckiebot B) is moving forward， when the calculated angle of prediction results is in the range >of plus-minus 20 degrees, and Duckiebot A will move left to achieve Duckiebot B avoidance and overtaking.
>2. The target(Duckiebot B) is moving left， when the calculated angle of prediction results is less than -20 degrees, and Duckiebot A will move right to achieve Duckiebot B avoidance and overtaking.
>2. The target(Duckiebot B) is moving right， when the calculated angle of prediction results is larger than 20 degrees, and Duckiebot A will move left to achieve Duckiebot B avoidance and overtaking.