The controls API is installed along with the greenhouse_envmgmt package using pip. This model is used to control the greenhouse environment using fans, lights, and a water pump. It is also easily expandable to control other devices. The ability to control a valve - though not used in the demo project - is added to illustrate how this could be done. 

## Instantiating Control Objects
Creating a control object is done the same way as creating a sensing object with one major difference. Only one control object is needed for each greenhouse box.

```python
ControlCluster.bus = smbus.SMBus(1) # attach SMBus object to the control cluster class
control1 = ControlCluster(1) # The integer ID argument is used to map IO pins and should start with 1.
```


## Controlling the environment
The ControlCluster object has one main interaction point, `control(on=[], off=[])`. This instance object receives a list of strings with the name of which module should be turned on and off. For example, if the user wants to turn the fans on while at the same time turning off the water pump and the lights, the user would make the following call. 

```python
control1.control(on=["fan"], off=["light","pump"])
``` 
Similarly, everything could be turned off or on as shown:
```python
control1.control(on="all")
control1.control(off="all")
```


## A note on ControlCluster Exceptions
The ControlCluster class has two exceptions associated with it, `IOExpanderFailure` and `InvalidIOMap`. The former is used to inform the user that the IO expander module failed to successfully change it's state or is otherwise nonresponsive. The second is used to tell the user that an IO map that is not supported has been requested. This would be caused by using an ID that is too high and has not yet been mapped out within the method `cls.form_GPIO_map()`. 

