### Parking Feature

Parking is a feature that is associated with the [safety door](https://github.com/bdring/FluidNC/wiki/Control#safety_door_pin) pin or the SafetyDoor realtime command (0x84). If you enable parking, the machine will move to a safe location on a specified axis. It is typically the Z axis. The parameters are currently in [config.h](https://github.com/bdring/FluidNC/blob/main/FluidNC/src/Config.h), so use must recompile if you change them. Below is the sequence.

- Motion decelerates to a stop
- It does an initial pullout of **PARKING_PULLOUT_INCREMENT** mm from the work at a rate of **PARKING_PULLOUT_RATE** mm/sec
- The spindle is turned off.
- It waits for the spindle to stop
- It then moves to **PARKING_TARGET**, in machine space at a rate of **PARKING_RATE**

Use the cycle start or resume command to return to motion.

- It moves to **PARKING_PULLOUT_INCREMENT** mm above the work.
- The spindle is turned on.
- It waits for the spin up
- It moves to the location before when the original parking motion started. It resumes the job.

#### Deactivating the parking feature

You can use the deactivate_parking config item to deactivate this feature

#### Overriding the parking feature

The **M56** command can be used to toggle the feature. Use **M56 P0** to disable the feature and **M56 P1** to enable it.