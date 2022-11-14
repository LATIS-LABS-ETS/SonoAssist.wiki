This section details every entry in the acquisition tool's (.xml) configuration file.

**Note that for all Redis related configurations, the [redis executable](https://github.com/dmajkic/redis/downloads) must be running if data is to be streamed to Redis**. Starting from release 1.1 (inclusively) the acquisition tool comes with the proper Redis executable (x64) which it launches automatically when needed.

**Note that for the acquisition tool to be able to connect to the Clarius probe, the PC must be connected to the probe's wifi. Furthermore, all inbound UDP ports must be enabled on the machine.**

#### Acquisition parameter descriptions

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
|ext_imu_ble_address|**(String)** Defines the Bluetooth address of the gyroscope device (MetaWear C) to connect to.|
|eye_tracker_target_path|**(String)** Defines the path to the image used as the eye tracker targets (for accuracy measurements).|
|eye_tracker_crosshairs_path|**(String)** Defines the path to the image used as the eye tracker crosshairs in the preview display.|

#### CUGNet parameter descriptions

|Entry Name|Description|
|:--- |:---|
|cugn_active|**("true" or "false")** When set to **true**, images acquired from the screen recorder will be passed to the CUGNet evaluation pipeline. This means the CUGNet's evaluation depends on the screen recorder (the screen recorder needs to be active during the acquisition). We also recommended enabling the "passthrough" acquisition mode for better performance.|
|cugn_to_redis|**("true" or "false")** When set to **true**, the CUGNet model will export predictions to Redis (if it is active).|
|cugn_redis_entry|**(String)** Defines the key for the Redis list containing the CUGNet predictions.|
|cugn_model_path|**(String)** Path to the traced PyTorch model file (.pt) for the CUGNet.|
|cugn_n_gru_cells|**(Integer)** The number of GRU cells in the CUGNet's recursive module.|
|cugn_n_gru_neurons|**(Integer)** The number of hidden state neurons in the CUGNet's GRU cells.|
|cugn_sequence_lenght|**(Integer)** The length of the US frame sequences to be fed to the CUGNet.|
|cugn_sample_frequency|**(Integer)** The frequency at which US images need to be fed to the CUGNet. Take into consideration that the max sampling frequency of the screen recorder is around 18 Hz (tested on an Intel core I7 equipped laptop).|
|cugn_pixel_mean|**(Integer)** The mean pixel intensity value of the grayscale images used to train the CUGNet. This parameter is used in the input image normalization step.|
|cugn_pixel_std_div|**(Integer)** The std-div pixel intensity value of the grayscale images used to train the CUGNet. This parameter is used in the input image normalization step.|
|cugn_us_template|**(String)** Path to the grayscale image used for shape matching in the automatic US image detection process. The image contains a US image silhouette.|
|cugn_input_h|**(Integer)** The height dimension for the CUGNet input images. The auto-detected and cropped US images from the screen recorder feed will be resized to this dimension (the same applies for the width dimension).|
|cugn_input_w|**(Integer)** The width dimension for the CUGNet input images.|