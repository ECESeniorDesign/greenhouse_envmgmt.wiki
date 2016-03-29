## Installation
The sensor models are installed through the pip installer as part of the greenhouse_envmgmt package. Note that the smbus package must also be installed. 

### Object creation
To create a sensor object, the plant ID must be passed to the initializer. The SensorCluster bus object must also be initialized on startup. Initializing two plants would be done as follows.
```python
SensorCluster.bus = smbus.SMBus(1) # Initialize sensing bus and connect it to the sensor class
plant1_sense = SensorCluster(1)
plant2_sense = SensorCluster(2)
```

### Updating sensor values
There are multiple ways in which the user can update sensor values depending on what is needed. One method is to iterate over the SensorCluster class objects and update them all at once. This is the recommended way to update the sensors. This method, `SensorCluster.update_all_sensors()`, has an optional argument that can be used to also update the analog sensors attached to the greenhouse. This method is most useful as a background process that keeps the sensors up to date.

```python
SensorCluster.update_all_sensors() # Update the I2C/digital sensors.
SensorCluster.update_all_sensors("all") # Update all sensors, including analog sensors.
```

Another way to do the update is to use the instance method `sensor_values()`. This method will update an individual sensor object's values and return a dictionary of the new values. This may be preferable if the user wishes to immediately access and use the new values. Currently, this method forces the update of all sensors including analog sensors. 

```python
plant1_sense.sensor_values() # Update and return dictionary of all sensor values
```

### Fetching water reservoir levels
Checking the remaining water left in the water reservoir can be done with the method `SensorCluster.get_water_level()`. This method will update the SensorCluster class knowledge of the remaining water *volume*, and it will return the remaining *depth* to the user. The volume is intended to be utilized in the web or phone application. The remaining depth is made available to the calling script in order to more easily facilitate an automatic pump shutoff operation.


### A note on SensorCluster exceptions
The SensorCluster class has two associated exceptions, `SensorError` and `I2CBusError`. 

`SensorError` is used to signify a problem with a digital sensor component (the light sensor, humidity/temp sensor, or ADC) such as a loss of power, chip failure, etc. This error will also raise if the I2C multiplexor (which acts as the controller for the Sensorcluster) fails to correctly switch channels. 

`I2CBusError` is used to signify a more serious issue with the I2C bus such as completely unresponsive nodes, an unresponsive bus service, or if a SensorCluster object fails to turn off after its sensors have been accessed which - due to the way addressing is handled - would lead to address conflicts later on.