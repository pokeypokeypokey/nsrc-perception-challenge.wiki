# Packages #
## cam_proc ##
### LED_dummy_image.py ###
Loads an image from `single_camera_images` in the `test_data` folder and publishes it to `/multisense/camera/left/image_raw`.

### LED_hunter.py ###
Gets images from `/multisense/camera/left/image_raw` and locates the centroid of the lit LED, if there is one (see [here](https://github.com/pokeypokeypokey/nsrc-perception-challenge/wiki/Development#led_huntinpy) for details).

Publishes a custom message `pixel_loc` to `/LED_im_loc`. The message consists of 5 fields: r, g, b, x and y. These are the red, green and blue as well as the x and y location respectively.

### LED_dummy_hunter.py ###
Gets images from `/multisense/camera/left/image_raw` and displays them. Publishes a `pixel_loc` message to `/LED_im_loc`. Clicking on the image selects the x,y location to send, and double clicking changes the LED colour (to send).

![LED Hunt](https://raw.githubusercontent.com/pokeypokeypokey/nsrc-perception-challenge/master/images/layout/LED_hunt.png)

On the displayed image, the node is sending a green location above and to the left of the actual LED (which is red).

## cloud_proc ##
### stereo_dummy_cloud & lidar_dummy_cloud ###
Loads .pcd files from `stereo_point_clouds` and `lidar_point_clouds` respectively in the `test_data` folder. Stereo point clouds are published to `/multisense/camera/points2` and lidar point clouds to `/multisense/lidar/points2`.

### stereo_point_locator ###
Subscribes to `/multisense/camera/points2` for stereo point clouds, and `/LED_im_loc` for pixel locations. Finds the corresponding 3D coordinate in the cloud (see [here](https://github.com/pokeypokeypokey/nsrc-perception-challenge/wiki/Development#cloud_find_xyz) for details). Publishes the resulting point to `/stereo_coordinate`

### lidar_point_locator ###
Subscribes to `/multisense/lidar/points2` for lidar point clouds, and `/stereo_coordinate` for pixel coordinate. Finds the corresponding 3D coordinate in the cloud (see [here](https://github.com/pokeypokeypokey/nsrc-perception-challenge/wiki/Development#cloud_find_in_new_cloud) for details). Publishes the resulting point to `/lidar_coordinate`

### point_aggregator ###
Subscribes to both `/stereo_coordinate` and `/lidar_coordinate`. Aggregates the two points for a final estimate of the point location. Note, could also subscribe to the IMU for a control input to the filter, accounting for head movements e.g. using Kalman filter.

## launch files ##

* `cam_proc dummy_LED_locator.launch` -> launches `LED_dummy_image.py` AND `LED_hunter.py`
* `cloud_proc dummy_stereo_locator.launch` -> launches `stereo_dummy_cloud` AND `stereo_point_locator`
* `cloud_proc dummy_data_all_nodes.launch` -> launches all nodes with dummy data, see  "Dummy/test message flow" below.

NOTE: both `dummy_LED_locator.launch` and `dummy_data_all_nodes.launch` take an optional argument `dummy_hunter`, which if set to 1, substitutes `LED_hunter.py` with `LED_dummy_hunter.py`

e.g. `roslaunch cam_proc dummy_LED_locator.launch dummy_hunter:=1`

## message flow ##
### Dummy/test message flow ###

![Dummy Flow](https://raw.githubusercontent.com/pokeypokeypokey/nsrc-perception-challenge/master/images/layout/dummy_flow.png)

### Final message flow ###

![Final Flow](https://raw.githubusercontent.com/pokeypokeypokey/nsrc-perception-challenge/master/images/layout/final_flow.png)
