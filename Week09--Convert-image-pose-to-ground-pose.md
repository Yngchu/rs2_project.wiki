**Parameters of Duckiebot**

In order to convert image pose to ground pose, some parameters of duckiebot are needed.

The average width of Duckiebot. Intrinsic matrix, K matrix. Inverse K matrix and average focal length.
```python
Duckie_width = (130 + 170) * 0.5  # millimeter
# Camera parameters
fx = 317.013
px = 305.586
fy = 317.651
py = 233.604
k_matrix = [[fx, 0, px],
	   [0, fy, py],
	   [0, 0, 1]]
inv_k = np.linalg.inv(k_matrix)
ave_f = (fx + fy) * 0.5
```
Then the ROS node ground_pose_collector subscribes  