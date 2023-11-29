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

**Important** This class uses the GPIO number to address the pins on the Raspberry Pi. These are different than the physical pins. (See [Tom's Hardware](https://www.tomshardware.com/reviews/raspberry-pi-gpio-pinout,6122.html) for more details and [GPIO pin mapping](https://github.com/dajomas/MoRaPi/wiki/GPIO-pin-mapping) on this Wiki) (ie. GPIO17 should be referenced as 17 and not 11 (it's physical pin number))

The example below uses the defaults to manage a track connected to the Raspberry Pi this is run on and start the train running forward at top speed, let it run for 10 seconds and then stop:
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
|max_speed|```1```|A value between 0 and 1 to define the maximum amount of power that is allowed to the track by the H-Bridge (1 means 100%)|
|steps|```10```|When accelerating or decelerating, this number defines how many steps the class uses to go from 0 to the maximum speed or from the maximum speed to 0|
|ctime|```5```|Number of seconds the class uses to go from 0 to maximum speed or from maximum speed to 0. This number, together with ```steps``` is used to calculate the delay between each acceleration or deceleration step|
|sensor_pins|```[]```|list of all the sensor pins|
|point_pins|```[]```|list of all the point pins|
|debug|```0```|Hight debug value cause more debug output|
|help|```False```|Set this to True to display help. No Tracks, Sensors nor Points are initialized.|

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

### Examples

To connect to a remote Raspberry Pi with hostname myrailway.mydomain.net with 3 track segments connected to the first 3 connections on a [MotorShield from SB Components](https://shop.sb-components.co.uk/products/motorshield-for-raspberry-pi) (This is what I am using, hence the example), 2 points connected to a 4 channel relay board ([this](https://www.kiwi-electronics.com/nl/4-kanaals-5v-relais-module-1330) is the one I use in my setup) and 3 Reed switch sensors, use the following code snippet
```python
from railway import Track

myTrack = Track(host="myrailway.mydomain.net",
                tracks=[ [27, 22, 17], [23, 24, 25], [9, 11, 10] ],
                sensor_pins=[ 16, 20, 21],
                point_pins=[ 19, 26])
```
* *The MotorShield is a HAT for the Raspberry Pi so all pins are hard wired on the board*
* *GPIO pins 16,20 and 21 are physical pins 36,38 and 40*
* *GPIO pins 19 and 26 are physical pins 35 and 37*

## Properties

#### ```name```
Returns the name of the current track.

#### ```speed```
Returns the current speed of the current track segment. This value is retrieved from the Motor object associated to the current track segment

#### ```direction```
Returns the numeric value of the direction of movement for the current track segment. -1 is reversed, 0 is stopped, 1 is forward

#### ```direction_str```
Returns the string representation of the direction of movement for the current track segment

#### ```tracks```
List the pins for all the track segments

#### ```sensors```
Lists the pins for all the sensors

#### ```points```
Lists the pins for all the points

#### ```go_forward```
```myTrack.go_forward``` can be used to set the direction of movement instead of the numerical value (1)

For instance:
```python
myTrack.set_speed(speed=1, direction=myTrack.go_forward)
```
instead of:
```python
myTrack.set_speed(speed=1, direction=1)
```

#### ```go_backward```
Same as with ```go_forward```

#### ```go_stop```
Same as with ```go_forward```

#### ```force_stop```
use with the ```stop()``` property to immediately stop the movement on the current track without decellerating.

Example:
```python
myTrack.stop(myTrack.force_stop)
```

## Methods

### Track management

#### ```add_track(fwd_pin=None, rev_pin=None, enable_pin=None)```

#### ```add_sensor(sensor_pin=None)```

#### ```add_point(point_pin=None)```

#### ```on()```
Turn the current track segment on if it uses the enable pin and it's currently off. All movement methods will no longer perform any action.

Example:
```python
myTrack.on()
```

#### ```off()```
Turn the current track segment off if it uses the enable pin and it's currently on. All movement methods will perform their expected actions.

Example:
```python
myTrack.off()
```

#### ```set_track(track_nr=0)```
Make the mentioned track the active track and turn it on (if it uses an enable pin). By default, it will switch to, and turn on track number 0

Example:
```python
myTrack.set_track(2)
```
```python
myTrack.set_track(track_nr=2)
```
Both examples above make track number 2 (the third entry in the tracks list of lists, in the example above that would be the track with pins 9,11 and 10) active and turn it on

```python
myTrack.set_track()
```
Make track number 0 (the first entry in the tracks list of lists, in the example above that would be the track with pins 27,22 and 17) active and turn it on

### Movements

#### ```set_speed(speed=0, direction=1, force=False)```

#### ```run_for(speed=1, direction=1, delay=10)```

#### ```run_until(speed=1, direction=1, sensor_nr=0, count=1)```

#### ```wait_for_sensor(sensor_nr=0, count=1)```

#### ```stop(force=0)```

#### ```pause(delay)```

### points

#### ```point_state_0(point_nr)```

#### ```point_state_1(point_nr)```

#### ```point_toggle(point_nr)```

### Miscellaneous

#### ```sensor_id(pin=None)```

#### ```bind_track(callback)```

#### ```bind_speed(callback)```

#### ```bind_direction(callback)```

#### ```bind_sensor(callback)```

#### ```get_track_status(track_nr)```

#### ```show_settings()```

#### ```help()```

#### ```is_ok() -> Boolean```
