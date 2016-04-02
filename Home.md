# Welcome to the IOT-Rally-2016-MQTT wiki!

## 1. Interfaces
### 1.1 Arduino Mega2560 - esp8266 serial bridge 

This robot is a Genuine IOT device with large set of sensors. Internet access is based on the ESP8266 Wifi-bridge chipset. Communication with the cloud server takes place via a bi-directional MQTT protocol. The robot is act as MQTT client and MQTT broker is located to the cloud server by publishing a sensor data to the cloud location and also subscribing control commands from MQTT broker.

Communication between esp8266 and Arduino is based on UART serial port.
Arduino Mega Serial1 (pins D18-19) are connected to esp UART serial port (pins UTXD-URXD). The communication bridge is bidirectional.
Arduino is sending json formated reports to the esp unit and receiving the json formated data feed for robot controlling purposes.    

### Examples of json string formats and usage:    


**Uplink for sensor data:**  

* DHT 11 sensor report:    
`{"sensor":"temp_hum","time","2000/1/1:4:28:32"},"data":[22.00,36.00]}`    
_-> e.g. 1st part of data is temperature 22°C and 2nd part humidity 36_   

* RFID sensor report:   
`{"sensor":"rfid"},"data":[99178202247]}`    
_-> e.g RFID card NUID number_    

* Distance sensor report:   
`{"sensor":"distance","time":"2000/1/1:4:28:32","data":[20]}`    
_-> e.g 20 cm distance has measured_    

* Edge sensor report:   
`{"sensor":"edge","time":"2000/1/1:4:28:32","data":[1,0]}`   
_-> e.g left sensor has hit the edge_     

* ACC & Gyro sensor report:   
`{"sensor":"acc_gyro","time","2000/1/1:4:28:32"},"data":[1,2,3,4,5,6]}`   
_-> e.g. ax=1,ay=2,az=3,gx=4,gy=5,gz=6_

* Magneto (Compass) sensor report:   
`{"sensor":"magneto","time","2000/1/1:4:28:32"},"data":[1,2,3]}`   
_-> e.g. mx=1, my=2, mz=3_ 

**Downlink to control the device:**  

* Controlling lights: _(note that pins 13-11 only supported)_    
`{"command":"lights","data":[12,1,0]}`   
_-> e.g pin 12 is _on, not blinking:_    
`{"command":"lights","data":[12,1,500]}`    
_-> e.g pin 12 is _on, blinking with 500 ms delay:_    

* Controlling mobility:    
`{"command":"drive","mdata":[100,100,500]}`
_-> e.g json format:where course is forward, Power for both wheels is 100% and 500 ms driving period. The speed range 0-100%_    

* More examples for robot mobility controlling:   
_As an input value the relative definition of the used power range 0-100% which is converted to the corresponding PWM range 75-255. In theory the PWM range is 0-255. However in practice with this setup the operating range will be around 75-255 PWM. Formula: "PWM value to Motor driver" = "Min PWM" + (("Max PWM" - "Min PWM")/100))* Power%)   Driving direction can be defined by +/- values. Value (+) -> forward and Value(-) -> backward 
Note that PWM operating range will be depending on several factors like capacity of batteries, overall system load, etc. And finally each of the droid setup is different. Each of the devices are unique and requires case-by-case fine tunings._   
 `{"command":"drive","mdata":[100,100,500]}`_-> drive forward:_     
`{"command":"drive","mdata":[-100,-100,500]}`_-> drive backward:_    
`{"command":"drive","mdata":[100,-100,500]}`_-> turn right, direction forward:_    
`{"command":"drive","mdata":[-100,100,500]}`_-> turn left, direction forward:_    
`{"command":"drive","mdata":[0,0,]}`_-> full stop:_    

**JSON string format description:**    

* Sensor data formats:    
_DHT11 reports:_    
`{"sensor":"temp_hum","time":"[format YYYY/M/D:H:M:S]"},"data":[<integer: temperature celcius>,<integer: humidity>]}` 
_RFID reports:_    
`{"sensor":"rfid","data":["<string: DEC value>"]}`   
_Edge reports:_     
`{"sensor":"edge","time":"[format YYYY/M/D:H:M:S]"},"data":[<integer: left value 1/0>, <integer: right value 1/0>]}`  
_Distance reports:_     
`{"sensor":"distance","time":"[format YYYY/M/D:H:M:S]"},"data":[<integer: distance in centimeters, max value 51 cm]}`   
_ACC_Gyro reports:_     
`{"sensor":"acc_gyro","time":"[format YYYY/M/D:H:M:S]"},"data":[<integer:ax,ay,az,gx,gy,gz]}`     
_Magneto (Compass) reports:_     
`{"sensor":"magneto","time":"[format YYYY/M/D:H:M:S]"},"data":[<integer: mx,my,mz]}`     

* Controlling formats:     
_Controlling lights:_    
`{"command":"lights","data":[<integer: arduino pin nr>,<integer: on=1, off=0>,<integer: blinking interval delay ms]}`    
_Controlling mobility:_    
`{"command":"drive","mdata":[<integer: 1= forward, 2 = backward, 3 = turn right, 4 turn left, 0 = stop>,<integer: speed range 0-255 (recommeded range 100-255)>, <integer: driving period ms>]}`    

### 1.2 MQTT interface

This MQTT interface in this setup is located on the esp-wifi unit. The hardware is based on model esp8266-01. The esp firmware is powered by the [esp-link](https://github.com/jeelabs/esp-link). Arduino is using ELClient library with communication of MQTT client on ESP8266 unit.

Note: In order to use this version then updates for esp-link SW is required as well, Release 2.2 beta2 or later. https://github.com/jeelabs/esp-link/releases.

**IOT-uplink: Publishing the sensor data to the mqtt broker**   

* MQTT topic `iot-uplink` is defined to publish the sensor data to the mqtt broker where the other mqtt client could subscribe the events.  

**IOT-downlink: Subscribing the control commands from the mqtt broker**   

* MQTT topic `iot-downlink` is defined to subscribe the control commands from the mqtt broker where the other mqtt client could publish the control commands.  