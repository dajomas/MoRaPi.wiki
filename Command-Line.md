*** This is a placeholder, under construction ***

```text
usage: model_train.py [-h] [-f {set_speed,run_for,run_until,demo,program,script,interactive}] [--name NAME]
                      [--host HOST] [--port PORT] [--enable PIN_ENABLE] [--fwd PIN_FWD] [--rev PIN_REV]
                      [--track [TRACKS ...]] [--steps STEPS] [--ctime CTIME] [-s SENSOR_PINS] 
                      [-p POINT_PINS] [-v] [--speed SPEED] [--direction {-1,1}] [--duration DURATION] 
                      [--count COUNT] [--script SCRIPT] [--program [CMD_OPTIONS ...]] [--save FILE]

options:
  -h, --help            show this help message and exit
  -f/--f/--function {set_speed,run_for,run_until,demo,program,script,interactive}
                        Function to run (default: interactive)
  --name NAME           Name of the train (default: train)
  --host HOST           Name of the host that runs pigpiod (default: localhost)
  --port PORT           Port on which pigpio is listening (default: 8888)
  --enable PIN_ENABLE   GPIO number of the enable pin (default: None) (ignored if --track is used)
  --fwd PIN_FWD         GPIO number of the forward pin (default: 17) (ignored if --track is used)
  --rev PIN_REV         GPIO number of the backward pin (default: 18) (ignored if --track is used)
  --track [TRACKS ...]  Define track as <fwd-pin> <rev-pin> [<enable-pin>]
  --steps STEPS         Number of steps to go from MIN/MAX to MAX/MIN (default: 10)
  --ctime CTIME         Number of seconds to go from MIN/MAX to MAX/MIN (default: 5)
  -s/--s/--sensor SENSOR_PINS
                        GPIO number of a sensor, can be specified multiple times, for run_until at least one is 
                        required (default: [])     
  -p/--p/--point POINT_PINS
                        GPIO number of a point, can be specified multiple times (default: [])
  -v/--v/--verbose    increase verbosity, more v's is more output (default: 0)
  --speed SPEED         for set_speed, run_for and run_until (default: 1)
  --direction {-1,1}    -1 is backwards, 1 is forward, for set_speed, run_for and run_until (default: 1)
  --duration DURATION   duration in seconds, for run_for only (default: 10)
  --count COUNT         Number of time the sensor should be passed before triggering, for run_until only 
                        (default: 1)
  --script SCRIPT       scriptfile containing a command per line. (See explanation below)
  --program [CMD_OPTIONS ...]
                        run set_speed, run_for or run_until with options. (See explanation below)
  --save FILE           Save program steps to file (only use with program)

--script and --program command format:
    <ORDER> <COMMAND> <OPTION> [<OPTION> ...]
    Where:
        <ORDER>     Number to designate the order of execution,
                    execution will run from the lowest to the highest number
        <COMMAND>   One of the comands:
                        set_speed, run_for, run_until,
                        pause, wait_for_sensor,
                        point_state_0, point_state_1, point_toggle or
                        stop
        <OPTION>    Each command requires specific options:
                    set_speed:          <SPEED> <DIRECTION> <FORCE>
                    run_for:            <SPEED> <DIRECTION> <DURATION>
                    run_until:          <SPEED> <DIRECTION> <SENSOR> <COUNT>
                    pause:              <DURATION>
                    wait_for_sensor:    <SENSOR> <COUNT>
                    point_state_0:      <POINT>
                    point_state_1:      <POINT>
                    point_toggle:       <POINT>
                    stop:               no options
                    Where:
                        SPEED       a float value between 0 and 1
                        DIRECTION   -1,back,b,reverse,r (backwards),
                                    0,s,stop (stop) or
                                    1,f,forward (forward)
                        FORCE       True/False if False, gradually change speed
                        DURATION    number of seconds
                        SENSOR      sensor number as defined by the --sensor options.
                                    0-based so the first --sensor option is sensor 0
                        POINT       Point number as defined by the --point options.
                                    0-based so the first --point option is POINT 0
                        COUNT       Number of times the sensor should be triggered
```