Welcome to the cordova-plugin-geolocation-x wiki!

This describes the interface implemented by each platfom's plugin.

### configure(data[])
Must be called before anything else. Expects an array of data with the following information:
* data[0] = locationTimeout  
* data[1] = debug
* data[2] = notificationTitle
* data[3] = notificationText
* data[4] = activityType
* data[5] = stopOnTerminate

### start()

### stop()

### finish()

### setMinimumDistance(value)

### setMinimumInterval(value)

### setPrecision(value)
