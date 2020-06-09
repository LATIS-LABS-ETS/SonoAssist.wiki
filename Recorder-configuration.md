The following is a description of every entry in the SonoAssist recorder configuration file.

| Entry Name    | Description|
| ------------- |:-------------:|
| eye_tracker_to_redis| (Boolean value : true or false) When set to "true", the recorder app will export data streamed from the eye tracker to redis. **Note that for data to be streamed to redis, the [redis server executable](https://github.com/dmajkic/redis/downloads) must be running.** The strings containing gaze data exported to redis have the following format : "(us timestamp),(x coordinate),(y coordinate)\n".|
| eye_tracker_redis_rate_div | In theory, the tobii 4C eye tracker can reach a sampling rate of 90Hz. If someone is using the redis interface for testing or visualizing purposes, they may not need to read data at this frequency. This parameter allows to divide the hardware sampling in order to set the new frequency at which data will be written to redis. Ex :  if the actual hardware sampling rate is of 60Hz and "eye_tracker_redis_rate_div" is set to "2", gaze data will be written to redis at a frequency of 45Hz.|
| eye_tracker_redis_entry| |
| gyroscope_to_redis ||
