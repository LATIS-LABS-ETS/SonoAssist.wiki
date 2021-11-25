This section details every entry in the acquisition tool's (.xml) configuration file.

**Note that for all Redis related configurations, the [redis executable](https://github.com/dmajkic/redis/downloads) must be running if data is to be streamed to Redis**. Starting from release 1.1 (inclusively) the acquisition tool comes with the proper Redis executable (x64) which it launches automatically when needed.

**Note that for the acquisition tool to be able to connect to the Clarius probe, the PC must be connected to the probe's wifi. Furthermore, all inbound UDP ports must be enabled on the machine.**

#### Parameter descriptions

|Entry Name|Description|
|:--- |:---|
|eye_tracker_to_redis|**("true" or "false")** When set to **true**, the recorder app will export data streamed from the eye tracker to Redis.|
|eye_tracker_redis_rate_div|**(Integer)** In theory, the Tobii 4C eye tracker can reach a sampling rate of 90Hz. If someone is using the Redis interface for testing or visualization purposes, they may not want to read data at this frequency. This parameter divides the hardware sampling rate to set the new frequency at which data will be written to Redis. Ex: if the actual hardware sampling rate is 60Hz and "eye_tracker_redis_rate_div" is set to 2, gaze data will be written to Redis at a frequency of 30Hz.|
|eye_tracker_redis_entry|**(String)** Defines the key for the Redis list containing the eye tracker data.|
|ext_imu_to_redis|**("true" or "false")** When set to **true**, the recorder app will export data streamed from the external IMU to Redis.|
|ext_imu_redis_rate_div|**(Integer)** same principle as the "eye_tracker_redis_rate_div" parameter.|
|ext_imu_redis_entry|**(String)** Defines the key for the Redis list containing the external IMU data.|
|us_probe_to_redis|**("true" or "false")** When set to **true**, the recorder app will export data streamed from the clarius probe to Redis.|
|us_probe_redis_rate_div|**(Integer)** same principle as the "eye_tracker_redis_rate_div" parameter.|
|us_probe_imu_redis_entry|**(String)** Defines the key for the Redis list containing the clarius IMU data.|
|us_probe_img_redis_entry|**(String)** Defines the key for the Redis string containing the latest image from the Clarius probe.|
|sc_to_redis|**("true" or "false")** When set to **true**, the recorder app will export images obtained by the screen recorder to Redis.|
|sc_redis_rate_div|**(Integer)** same principle as the "eye_tracker_redis_rate_div" parameter.|
|sc_img_redis_entry|**(String)** Defines the key for the Redis string containing the latest image from the screen recorder.|
|us_image_main_display_width|**(Interger)** Defines the width of the ultrasound image display (Clarius probe).|
|us_image_main_display_height|**(Interger)** Defines the height of the ultrasound image display (Clarius probe).|
|redis_server_path|**(String)** Defines the path to the redis server executable to be launched automatically when either (eye_tracker_to_redis, ext_imu_to_redis or us_probe_to_redis) are set to "true". |
|us_probe_ip_address|**(String)** Defines the IP address of the Clarius ultrasound probe to connect to.|
|gyroscope_ble_address|**(String)** Defines the Bluetooth address of the gyroscope device (MetaWear C) to connect to.|
|eye_tracker_target_path|**(String)** Defines the path to the image used as the eye tracker targets (for accuracy measurements).|
|eye_tracker_crosshairs_path|**(String)** Defines the path to the image used as the eye tracker crosshairs in the preview display.|