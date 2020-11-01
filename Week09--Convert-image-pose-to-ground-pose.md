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
Then the ROS node ground_pose_collector subscribes coordinates matrix from target_coordinats topic, the information of the matrix will be extracted if the length of the matrix is bigger than zero. 
```python
def coordinates_callback(MultiArray):
	info_m = np.array(MultiArray.data)
	if len(info_m) > 0:
		target_width = info_m[2]
		target_height = info_m[3]
		target_centroid = [info_m[0], info_m[1]]
		image_2_ground(target_width, target_centroid)
```
After we know the centroid and width of the target bounding box, then we can use the average width of the real target(Duckiebot) and focal length and width to estimate the distance between the target and observer's camera.
```python
def image_2_ground(width, centroid):
	global l_distance 
	global l_x_cam
	distance = (Duckie_width * ave_f) / width #calculate the distance from Duckiebot A to Duckiebot B
	target = [[centroid[0] * distance], [centroid[1] * distance], [distance]]
	x_cam = np.matmul(inv_k, target)
	if l_distance != distance or l_x_cam != x_cam[0][0]:#avoid repetitive coordinates inputs
		write_csv(x_cam[0][0], distance) #write 
		l_distance = distance
		l_x_cam = x_cam[0][0]
		rospy.loginfo('Done')
```
x_cam[0][0] and distance are shown in the below. The value of x_cam[0][0] is negative when the Duckiebot B at the left of the Duckiebot A, and positive when it is at the right of Duckiebot A. And the distance is always positive when the Duckiebot B is in front of the Duckiebot A.
![](https://github.com/Yngchu/rs2_project/blob/main/images/overlook.png)