Train the YOLO object detector is based on [lasithaya/Robotics-studio-2/week6](https://github.com/lasithaya/Robotics-Studio-2/wiki/Week6-:-Train-the-YOLO-object-detector), the one which is provided by Teresa and Benny  

Technically, the trajectory requires relatively high frames per second(FPS) to ensure the timeliness of the predicted path, which means we need to use two methods to improve the detector performance:
1. CUDA acceleration
2. Lighter YOLO model

***
### Implementation of YOLO detector
The CUDA acceleration is abandoned in this project due to the installation problem, hence I am going to introduce the lighter YOLO model.
> The essential method to obtain a lighter YOLO model is reducing the number of filters in CNN modules.
>
>[yolov3-tiny-duckie-3.cfg](https://github.com/Yngchu/rs2_project/blob/main/src/yolov3-tiny-duckie-3.cfg)
>
>The main idea of this method is finding a balance between accuracy and FPS, using this model the detector gained 10.2 fps and 76% accuracy during the testing, which has a higher fps(9 times origin fps) compare with the default [yolov3-tiny-duckie](https://github.com/lasithaya/darknet/blob/master/cfg/yolov3-tiny-duckie.cfg) model. 

***

#### yolo_detector Node

The node subscribes `CompressedImage` from `/duckiebot01/camera_node/image/compressed` then it will call back process_image function, which will process the input compressed video flow, recognize the target and draw a bounding box on it, and calculate the centroid coordinates.

Furthermore, the node also publishes info_matrix in `In16MultiArray` format to target_coordinates. The matrix includes centroid x and y, bounding box width and height. The completed codes are in the [yolo_detector](https://github.com/Yngchu/rs2_project/blob/main/src/yolo_detector.py).