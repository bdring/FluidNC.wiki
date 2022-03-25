This group controls optional things that happen startup

 - <a name="must_home">**must_home:**</a>
   - Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean)
   - Default: true
   - Details: This controls whether you are required to home at startup or not. You will get an homing alarm at startup if this value is true. This prevents motion until you home the machine or clear the alarm.
 - <a name="deactivate_parking">**deactivate_parking:**</a>
   - Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean)
   - Default: true
   - Details: Turns off the parking feature.
 - <a name="check_limits">**check_limits**</a>
   - Type: [Boolean](https://github.com/bdring/FluidNC/wiki/FluidNC-Config-File-Overview#user-content-boolean) 
   - Default: false
   - Details: If true this will report if any limit switches are active at startup. 




```yaml
start:
  must_home: true
  deactivate_parking: false
  check_limits: false
```