This section details every entry in the (.json) configuration file for the processing scripts.

#### Parameter descriptions

|Entry Name|Description|
|:--- |:---|
|phys_screen_width|**(Float)** Physical measurement of the width of the monitor used with the eye tracker in meters.|
|phys_screen_height|**(Float)** Physical measurement of the height of the monitor used with the eye tracker in meters.|
|max_gaze_speed|**(Float)** Maximum gaze speed in visual angles per second (deg/sec). This is used for gaze point filtering. Gaze points associated with higher speeds are filtered out.|
|head_data_slice_percentage|**(Integer)**  The size of the slices (in %) the head position data is divided in. Note that an average head position value is calculated for every slice of data. Because, the physical length associated with 1 degree of visual angle changes according to the head position, this value will be calculated for each slice.|
|default_head_position|**(Float)** Default value for the head to screen distance when no head position data was acquired from the eye tracker.|
|saliency_map_width|**(Integer)** The size in pixels of the with of the generated saliency maps. Only the width has to be specified because the aspect ratio of the US image display for the recorder tool is preserved.|
|saliency_point_max_reach|**(Integer)** In the saliency map, each gaze point is represented by a 2D gaussian distribution. The standard deviation of the gaussian is associated with the size of 1 degree of visual angle. This parameter **(saliency_point_max_reach)** defines an area limit for the spread of the 2D gaussian distribution. Each gaussian distribution will be represented in a (saliency_point_max_reach x saliency_point_max_reach) px area. The saliency map pixels outside of this area remain unchanged by the gaussian.|
|gaze_x_offset| **(Integer)** Offset value (in pixels) for gaze data on the x axis. Note that this value can be negative (towards the left) or positive (towards the right).|
|gaze_y_offset| **(Integer)** Offset value (in pixels) for gaze data on the x axis. Note that this value can be negative (towards the bottom) or positive (towards the top).|
