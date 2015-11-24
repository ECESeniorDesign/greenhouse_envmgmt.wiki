#Operating Environment Configuration
For this project, a raspberry pi 2 model B running Raspbian Jessie is used to sense various environment parameters in real time and report this sensor data to software that interfaces to a web service. By polling the web service for parameters, the raspberry pi will then attempt to improve the greenhouse environment for optimal plant growth. 

Because polling for new data does not need to happen frequently and the power budget for the project is high, python will be used to interface to the I2C/SMBus sensors. Initial prototyping will be done using Python 2.7.9, though there is the possibility of moving over to a new version of Python pending support for SMBus packages. More will be explained about this later on in the Wiki.

####Summary of Required Configuration
* Raspberry Pi 2 Model B
* Raspbian Jessie(preferred) or Wheezy
* Python 2.7.9(preferred, used in development)
* Python SMBus Package