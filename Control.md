# Control

This section is used for control inputs. These are typically used with switches.

### Initial State

The all control inputs must be in the non active state at turn on. This is to prevent you from using a machine with a stuck switch. The active state can be changed using the [high/low attributes](https://github.com/bdring/FluidNC/wiki/FluidNC-Setting-Up-I-O-Pins#input-pin-attributes).

### Grbl Control Pin

The first 4 pins shown below are the same as standard Grbl (v1.1) pins. They trigger the same actions as realtime characters [as defined here](https://github.com/gnea/grbl/wiki/Grbl-v1.1-Commands#grbl-v11-realtime-commands). 

### Macro Pins

**macro0** through **macro3** These switches will activate the [macro configured in this section](https://github.com/bdring/FluidNC/wiki/Macros).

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

