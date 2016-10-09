Welcome to the ark_stateestimation wiki!

### Aim of this package:
* Combine data from various topics to a single topic of type `nav_msgs/Odometry`.
* Package where various sensor fusion methods can be built for fusing various types of sensors.

### List of nodes:
* grid_fusion_node: Uses 2 one-dimensional kalman filters to filter position X and Y from `/grid` and combine imu (`/mavros/imu/data`), barometer (`/mavros/global_position/local`) and kalman filtered values to a single topic `/odometry/filtered`.
    * Subscribed Topics: `/mavros/imu/data` , `/grid` , `/mavros/global_position/local`
    * Published Topics: `/odometry/filtered`
    * Dynamic Reconfigs: `kalman_q` , `kalman_t`
* node_detect: Detects nearest intersection of grid and publishes the difference between its X and Y position and the camera image's center.
    * Subscribed Topics: `/usb_cam/image_raw`
    * Published Topics: `/ark/pid_error`
* sensor_fusion_node: Uses 2 one-dimensional kalman filters to filter position X and Y from `/odom` and combine imu (`/mavros/imu/data`), barometer (`/mavros/global_position/local`) and kalman filtered values to a single topic `/odometry/filtered`.
    * Subscribed Topics: `/mavros/imu/data` , `/odom` , `/mavros/global_position/local`
    * Published Topics: `/odometry/filtered`
    * Dynamic Reconfigs: `kalman_q` , `kalman_t`

### References:
* One dimensional Kalman filter referred from : <http://interactive-matter.eu/blog/2009/12/18/filtering-sensor-data-with-a-kalman-filter/>

### Further developmental goals:
* Use square based or grid fitting methods to localize over IARC mission 7 grid using bottom facing camera.
* Fuse optical flow from bottom facing px4flow, imu and grid information for a robust state estimation over IARC mission 7 arena.
