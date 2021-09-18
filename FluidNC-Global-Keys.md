# FluidNC Global Keys

These are keys (not group names) at the top level. Is does not matter where you put them. When output from the firmware they will not be grouped together.

- **board:** Put the name of your controller here like "6 Pack"
- **name:** A description of machine like "3 Axis Router"

- software_debounce_ms:
- laser_mode:
- arc_tolerance:
- junction_deviation:
- verbose_errors:
- **report_inches:** Boolean, set to true for inches and false for millimeters
- **homing_init_lock:** Boolean, determines if FluidNC comes up in an alarm state needed to be homed
- enable_parking_override_control:
- deactivate_parking_upon_init:
- check_limits_at_init:
- limits_two_switches_on_axis:
- disable_laser_during_hold:
- use_line_numbers:


Example
```yaml
board: ESP32 Dev Controller V4
name: ESP32 Dev Controller V4

software_debounce_ms: 0
laser_mode: false (this will be eliminated soon)
arc_tolerance: 0.002
junction_deviation: 0.010
verbose_errors: false
report_inches: false
homing_init_lock: true
enable_parking_override_control: false
deactivate_parking_upon_init: false
check_limits_at_init: true
limits_two_switches_on_axis: false
disable_laser_during_hold: true
use_line_numbers: false
```