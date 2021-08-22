# FluidNC Homing
This is a working document to plan the [FluidNC](https://github.com/bdring/Grbl_Esp32/wiki/FluidNC---About) YAML format and firmware.

# FluidNC limit switch and homing setup

## Note: FluidNC homing is currently under redesign. Much of this page needs to be rewritten

### Overview

The setup of the limit switches in FluidNC is very flexible. This allows it  to be both feature rich and allow for very low input pin count. It supports basic axes as well as ganged axes with squaring. In the yaml file you can define switches at axes level or at the ganged motor level. This allows up to 4 independent switch inputs for min and max on a ganged axes or as low as 1 input for both ends of of a standard or ganged axes.

### Yaml keys 

There are 3 keys. They are placed under an **endstops:** key that is under the axis letter, gang0 or gang1 key. These specify the input pin used by the switch.

- **limit_neg** This is the pin used for the limit switch in the negative direction of travel 
- **limit_pos** This is the pin used for the limit switch in the negative direction of travel 
- **limit_all** This is used for all switch at that level
- **hard_limits** This is used to apply hard limits to to all the switches under the endstops key. Hard limits force an alarm mode, with all motion stopped when a limit switch is touched. It is a rapid uncontrolled stop that will lose position. You should rehome the machine after a hard limit alarm.
- **soft_limits** This is put under axis letter key, not the endstops key. Soft limits check gcode and jogging commands to see if they would exceed the axis end points. If prevents the move and enters an alarm mode.  This event does not lose position and you do not need to rehome after clearing the alarm



### Restrictions

If you specify pins at the axis letter level you cannot specify the same pin at the gang level. A **limit_neg** pin at the axis level means all negative switches shall use that. 

If you specify a **limit_all** pin, you cannot specify a **limit_neg** or a **limit_pos** pin. 

### Testing

You can view the real time switch status in a test mode by sending $limits. You will see status like below. Send ! to exit this mode and return to normal control mode.

```
$limits
Homing Axes: xyz
Limit  Axes: xyz
PosLimitPins NegLimitPins
xy           x
```

  

### Examples

#### Single motor axes

- One switch on the homed direction side

```yaml
x:
  endstops:
    limit_neg: gpio:2
```

- Switches at both ends on the same input
```yaml
x:
  endstops:
    limit_all: gpio:2
```
- Separate inputs for the positive and negative ends
```yaml
x:
  endstops:
    limit_neg: gpio:2
    limit_pos: gpio:2
```

#### Ganged Motor axes

 - 2 switches on the same input at the homed direction end of each side.
```yaml
x:
  endstops:
    limit_neg: gpio:2
```
 - Switches at all 4 ends on the same input
```yaml
x:
  endstops:
    limit_all: gpio:2
```
 - 2 independent switches on the homed end of each side
```yaml
x:
  gang0:
    endstops:
      limit_neg: gpio:2
  gang1:
    endstops:
      limit_neg: gpio:3
```
 - 4 independent switches 
```yaml
x:
  gang0:
    endstops:
      limit_neg: gpio:2
      limit_pos: gpio:3
  gang1:
    endstops:
      limit_neg: gpio:4
      limit_pos: gpio:5
```

 - One side with an all switch and the other with pos, neg or both

```yaml
x:
  gang0:
    endstops:
      limit_all: gpio:2
  gang1:
    endstops:
      limit_neg: gpio:4
      limit_pos: gpio:5
```

### Additional Homing options

- **cycle** The axes home in a series of cycles numbered 1 through 6 when $H is sent. The cycle key is used to add an axis to a cycle number. Number 0 is used to disable homing for that axis via $H. You can still home the axis with $H<axis>, like $HX.
- **mpos** After homing the location of the limit switch is set to this value. If you are homing in the negative direction, have a pull off of 2.000 mm and you want your location after homing to be 0.00, set mpos to -2.000. The switch will be at -2.00 and the machine will be at 0.000 (due to the +2.000 pull off).
- **feed_rate** This is the speed the machine moves to accurately set the switch location. It is typically slower the the seek_rate.
- **seek_rate** This is the speed the machine moves to find the switch. This is typically faster than the feed_rate.
- **debounce_ms** This is the time in milliseconds between moves in the homing cycles. This gives the machine a little time to let the machine dynamics settle.
- **pulloff** This is the distance the motor moves away from the switch after touching it. When using dual motors and dual switches, you can use different values if the switches are not perfectly parallel.
- **seek_scaler** When the machine is doing its initial move to find the switch it will move a maximum distance of the the max_travel for the axis multiplied by this value. This extra bit helps insure the switch is fully activated.
- **feed_scaler** During the feed portion of homing, the maximum distance travel will be the pull off distance plus multiplied by this value.


```yaml
x:   
    homing:
        positive_direction: true
        mpos: 10.000
        feed_rate: 100.000
        seek_rate: 200.000
        debounce_ms: 500
        pulloff: 1.000
        seek_scaler: 1.100
        feed_scaler: 1.100
```


## Single Motor Axis

- **Description:** A common single motor axis.
- **Justification:** Most machines have at least one of these axes.
- **Squaring:** N/A
- **Switch offset compensation:** N/A
- **YAML Format:** 
  
- **Proposal by BJD:** Switch and pulloff are defined under motors. The endstops level will be eliminated. The gangX key word will be changed to motorX.
  
  - **Homing Type Detection:** Only motor0 has a motor defined.
    - **Machine requirements:**  At least one switch.
    - **Switch Inputs:** The motor0 switch inputs. motor1 switches are ignored.
    - **Pulloff:** The value under motor0 is used. motor1 will have a default value and that will be ignored. 
    - **Squaring Compensation:** N/A
    - **Examples for testing**:
  
  ```yaml
    # Single Motor Axis
    x:
    
      homing: # (no endstops or pulloffs)
    
     motor0:
        limit_neg: NO_PIN
        limit_pos: gpio.17:low:pu
        limit_all: NO_PIN
        hard_limits: false
        pulloff: 1.00
        stepstick:
          step: gpio.12
          direction: gpio.14
     
    motor1:
        limit_neg: NO_PIN
        limit_pos: gpio.NO_PIN
        limit_all: NO_PIN
        hard_limits: false
        pulloff: 1.00
        stepstick:
          step: gpio.12
          direction: gpio.14
    
  ```
  
  




## Dual Motor Dual Switch Single Pin Axis

- **Description:** There is a homing switch for each motor, but they are wired in series or parallel to to a single input pin.
- **Justification:** This uses the fewest input pins. The majority of known existing Grbl_ESP32 machines with dual motor axes use this style.
- **Squaring:** This is done via the standard 3 touch method in Grbl_ESP32.
- **Switch offset compensation:** This is needed for machines where the switches are not square. With this method, it could be done in the regular homing because each side does independent final touch and pulloff
- **YAML Format:** 
  - **Proposal by BJD:** Switch and pulloff are defined under motors. 

    - **Homing Type Detection:** If motor0 and motor1 have motors. If only motor1 has switch inputs.
    - **Machine Requirements:** Must have switches on both motors, but wired to to switch inputs on one motor.
    - **Switch Inputs:** One switch input. 
    - **Pulloff:** The pulloff for each motor uses it own pulloff. If you want a common pulloff define the same pulloff values. 
    - **Squaring Compensation:** Yes, always used, but may be the same.
    - **Examples for testing**:

    ```yaml
    # Dual Motor Dual Switch Single Pin Axis
    y:
    steps_per_mm: 800
    max_rate: 2000
    acceleration: 25
    max_travel: 300
    homing:
      cycle: 2
      mpos: 10
      positive_direction: false
      feed_rate: 50.000
      seek_rate: 200.000
      debounce_ms: 500
    
    motor0:
      limit_neg: gpio.4:low:pu
      hard_limits: false  
      pulloff: 1.00
      stepstick:
        direction: gpio.15
        step: gpio.26
    motor1:
      stepstick:
        direction: gpio.33
        step: gpio.27
    ```

    

## Dual Motor Dual Switch Input Axis (Stress Free)

- **Description:** There is a homing switch for each motor. They are wired to independent inputs.
- **Justification:** This is required for stress free homing.
- **Squaring:** Both motors move at the same time during all cycles. If the machine starts out square, it never gets pushed out of square.
- **Switch offset compensation:** This is needed for machines where the switches are not square. This method cannot be done with the current code. A post home move or changes to the stepper engine are needed.
- **YAML Format:** 
  - **Proposal by BJD:** Switch and pulloff are defined under motors. 

    - **Homing Type Detection:** If motor0 and motor1 have motors and motor0 and motor1 have switch inputs

    - **Machine Requirements:** Each motor must have switches. They must be wired to switch inputs defined for that motor.

    - **Switch Inputs:** Minimum of 1 per motor

    - **Pulloff:** The pulloff for each motor uses it own pulloff. If you want a common pulloff define the same pulloff values. 

    - **Squaring Compensation:** Yes, always used, but may be the same, resulting in no compensation

    - **Examples for testing**:

      ```yaml
      y:
          steps_per_mm: 800
          max_rate: 5000
          acceleration: 100
          max_travel: 300
      
          homing:
            cycle: 1
            mpos: 150
            positive_direction: false
            feed_rate: 100.000
            seek_rate: 200.000
            debounce_ms: 500
          
          motor0:
            limit_neg: NO_PIN
            limit_pos: gpio.4:low:pu
            limit_all: NO_PIN
            hard_limits: false
            pulloff: 1.00
            stepstick:
              step: gpio.26
              direction: gpio.15
      
          motor1:
            limit_neg: NO_PIN
            limit_pos: gpio.16:low:pu
            limit_all: NO_PIN
            hard_limits: false
            pulloff: 1.25
            stepstick:
              step: gpio.27
              direction: gpio.33
              
      ```

