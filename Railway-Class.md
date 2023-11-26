*** This is a placeholder, under construction ***

# Create an instance

Create the instance using a call to the Track object
```python
class Track(name="track",
            host='localhost', port=8888,
            pin_enable=None, pin_fwd=17, pin_rev=18, tracks=[],
            max_speed=1.0, steps=10, ctime=5,
            sensor_pins=[], point_pins=[],
            debug=0, help=False)
```

**Important** This class uses the GPIO number to address the pins on the Raspberry Pi. These are different than the physical pins. (See [Tom's Hardware](https://www.tomshardware.com/reviews/raspberry-pi-gpio-pinout,6122.html) for more details) (ie. GPIO17 should be referenced as 17 and not 11 (it's physical pin number))

The example below uses the defaults to manage a track on connected to the Raspberry Pi this is run on and start the train running forward at top speed, let it run for 10 seconds and then stop:
```python
from railway import Track

myTrack = Track()

myTrack.set_speed(1, myTrack.go_forward)
myTrack.pause(10)
myTrack.stop()
```
## Class options

|Option|default|description|
|---|---|---|
|name|```track```|The name of this track, arbitrary name that is not used except when showing the settings|
|host|```localhost```|Hostname or ip address of the Raspberry Pi that controls the tracks|
|port|```8888```|Port on which pigpiod is listening on the host configured in the ```host``` option|
|pin_enable|```None```|When the motor driver (i.e. L298N H-Bridge) is using an enable pin, it is defined here with the GPIO number|
|pin_fwd|```17```|The GPIO pin that is connected to the forward pin of the motor driver|
|pin_rev|```18```|The GPIO pin that is connected to the reverse pin of the motor driver|
|tracks|```[]```|A list of lists that defines the different tracks. (See for more details below the table)|
|max_speed|||
|steps
|ctime
|sensor_pins
|point_pins
|debug
|help

### tracks

Each list element consists of 2 or 3 GPIO pin numbers.
* forward pin
* reverse pin
* enable pin (optional)

The default pin_enable, pin_fwd and pin_rev values will be converted into this list of lists if ```tracks``` is empty and will be as follows
```python
[ [ 17, 18 ] ]
```

The example below defines 3 tracks, one without an enable pin and 2 with an enable pin
```python
[ [ 23, 24, 25 ], [ 9, 11, 10 ], [ 13, 19 ] ]
```
* track[0] has forward pin 23, reverse pin 24 and enable pin 25
* track[1] has forward pin 9, reverse pin 11 and enable pin 10
* track[2] has forward pin 13 and reverse pin 19

## Methods

### Track management

#### on
```python
myTrack.on()
```

#### off
```python
myTrack.off()
```
#### set_track

### Movements

#### set_speed

#### run_for

#### run_until

#### wait_for_sensor

#### stop

#### pause

### points

#### point_state_0

#### point_state_1

#### point_toggle

### Miscellaneous

#### bind_speed_to

#### bind_direction_to

#### bind_sensor_to

#### show_settings 

#### is_ok

## Properties

#### name

#### speed

#### direction

#### direction_str
