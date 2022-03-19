# Control

This section is used for control inputs. These are typically used with switches.

 - <a name="safety_door_pin">**safety_door_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details:
 - <a name="reset_pin">**reset_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details:
 - <a name="feed_hold_pin">**feed_hold_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details:
 - <a name="cycle_start_pin">**cycle_start_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details:
 - <a name="macro0_pin">**macro0_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details: This will activate macro0 [configured in this section](https://github.com/bdring/FluidNC/wiki/Macros).
 - <a name="macro1_pin">**macro1_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details: This will activate macro1 [configured in this section](https://github.com/bdring/FluidNC/wiki/Macros).
 - <a name="macro2_pin">**macro2_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details: This will activate macro2 [configured in this section](https://github.com/bdring/FluidNC/wiki/Macros).
 - <a name="macro3_pin">**macro3_pin:**</a>
    - Type: [Pin](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#pin) (input)
    - Range: gpio
    - Default: NO_PIN
    - Details: This will activate macro2 [configured in this section](https://github.com/bdring/FluidNC/wiki/Macros).

### Initial State

The all control inputs must be in the non active state at turn on. This is to prevent you from using a machine with a stuck switch. The active state can be changed using the [high/low attributes](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes).

### Grbl Control Pins

The first 4 pins shown below are the same as standard Grbl (v1.1) pins. They trigger the same actions as realtime characters [as defined here](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#grbl-v11-realtime-commands). 


### Reporting

The status of the pins are available in the via the '?' status command.

Example

```yaml
control:
  safety_door_pin: NO_PIN
  reset_pin: NO_PIN
  feed_hold_pin: NO_PIN
  cycle_start_pin: NO_PIN
  macro0_pin: NO_PIN
  macro1_pin: NO_PIN
  macro2_pin: NO_PIN
  macro3_pin: NO_PIN
```

