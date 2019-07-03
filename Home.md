This is a firmware for [GSM alarm project](https://github.com/FelisLynx/electronics_training_GSM_alarm_HW)

## Device operation
After you plug the battery HAL is initialised, and after 8 second delay device goes to STOP mode (with 50uA current consumption). This delay is required because in sleep modes SWD won't work and you'll need hardware reset instead of software reset, which may be tricky if you have STLink USB stick programmer.

Now the device is in "Idle" mode and won't react to PIR triggering. Pressing user button will cause EXTI interrupt and device will switch to "Armed" state after a short delay and rapid LED blinking animation. Now PIR sensor triggering will send SMS. So will USB +5V charger plugging or unplugging. To go back to "Idle" press user button, the LED will blink slowly to indicate Armed->Idle switching.

![State diagram](https://github.com/FelisLynx/electronics_training_GSM_alarm_FW/blob/master/images/State_diagram.jpg)

## Suggested homework
* All delays are created using HAL functions and not timers. Rewrite them using timers.
* Phone No is hardcoded. Create function to receive destination phone number as SMS and redefine preprogrammed one
* EXTRA POINTS: Store new destination phone No in flash instead of RAM, so it won't be lost when battery is unplugged