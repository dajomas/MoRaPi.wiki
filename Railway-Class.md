*** This is a placeholder, under construction ***

```text
t = track(name, host, port, pin_enable, pin_fwd, pin_rev, tracks, max_speed, steps, ctime, switch_pins, point_pins debug, help)
Where:
    name of the instance (default=track)
    host is the system running pigpiod (default=localhost)
    port is the port pigpiod listens to (default=8888)
    pin_enable is the gpio pin# to enable the motor (default=None)
    pin_fwd is the gpio pin# for forward (default=17)
    pin_rev is the gpio pin# for backword (default=18)
    tracks is a list of lists, each sublist contains the forward pin, reverse pin and optionally the enable pin
        if empty, pin_fwd, pin_rev and pin_enable will be used
    max_speed is the highest allowed speed setting (default=1)
    steps is the number of steps taken to accelerate for 0 to max_speed and
        to decellerate from max_speed to 0
    ctime is the number of seconds taken to accelerate for 0 to max_speed and
        to decellerate from max_speed to 0
    switch_pins is a list of gpio pin numbers that are connected to switches (default empty)
    point_pins is a list of gpio pin numbers that are connected to point motor relays (default empty)
    if debug is greater than 0 messages are printed (higher number is more messages

* <direction> can be c.go_forward, c.go_backward or c.go_stop
> Set track speed and direction
    t.set_speed(<Speed>, <direction>, <force>)
> Run for a specific time and slow to stop
    t.run_for(<Speed (1)>,<direction (c.go_forward)>,<duration is seconds> (10))
> Run until a switch is passed 'count' number of times
    t.run_until(<Speed (1)>,<direction (c.go_forward)>,<switch# (0)>,<count (1)>
> slow the track down to stop
    t.stop()
> emergency stop
    t.stop(t.force_stop)
> wait for a specific time
    t.pause(<duration in seconds>)

> Set point to state 0
    t.point_state_0(<point_nr>)
> Set point to state 1
    t.point_state_1(<point_nr>)
> Toggle point state
    t.point_toggle(<point_nr>)

> Add callback function to monitor speed and direction. Can be called multiple times to add multiple callback functions.
  Each time speed or direction changes, all bound functions are called with the new speed or direction as argument
    t.bind_speed_to(<function>)
    t.bind_direction_to(<function>)

> Show current settings
    t.show_settings()
> Switch tracks (if multiple tracks are provided via the tracks parameter)
    t.set_track(<track_nr>)
> Turn track on if an enable pin is used
    t.on()
> Turn track off if an enable pin is used
    t.off()
```