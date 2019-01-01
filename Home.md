## 1. Animation tester
### List of animations 
Clicking the play button when the mouse hovers over a list item will play the animation. Clicking the copy button will copy the animation name to clipboard.

### Group buttons
Groups are based on repetitive parts of the animation name. Clicking a button will filter the animation list, clicking the button again will clear the filter.


## 2. Remote Control
Hovering the mouse over the camera view will reveal the keyboard keys in an overlay (default view only).

### Keyboard
* W - Forward
* A - Left
* S - Right
* D - Back
* Q - Head up
* E - Head down
* R - Lift up
* F - Lift down
* ALT - Slower movement (in combination with motor key)
* SHIFT - Faster movement (in combination with motor key)


### Game controller
Any [HTML compatible controller](http://html5gamepad.com/) should work. Tested with wired X360 controller.

* Left stick - Horizontal axis moves robot left or right
* Left stick - Vertical axis moves robot forward (up) or backward (down)
* Right stick - Horizontal axis moves lift up (left) or down (right)
* Right stick - Vertical axis moves head up or down
* Lower triggers (left and right) - Slower movement (in combination with stick)
* Upper triggers (left and right) - Faster movement (in combination with stick)


## 3. Camera viewer

### Full screen
Top right button in the camera view toggles between full screen and default.

### Status info
Left of top right button is the status info toggle, turning annotations on or off (default: on). Displayed are:

* Position X,Y,Z (pose)
* Quaternion 0, 1, 2, 3
* Angle Z (direction, degrees)
* Accelerometer X,Y,Z
* Gyroscope X,Y,Z
* Head angle (degrees)
* Lift height (mm)
* Left wheel (mm/s)
* Right wheel (mm/s)
* Proximity sensor (mm)


## 4. Event Monitor
Mentioned attributes named as they appear in the Vector SDK API docs: https://developer.anki.com/vector/docs/api.html

### Supported States
* robot.status.is_picked_up
* robot.status.is_being_held
* robot.status.is_cliff_detected
* robot.status.is_on_charger
* robot.status.is_charging
* robot.status.is_button_pressed
* robot.status.is_carrying_block
* robot.status.is_falling
* robot.status.is_docking_to_marker
* robot.status.is_in_calm_power_mode
* robot.status.is_pathing
* robot.touch.last_sensor_reading.is_being_touched

### Supported Events
* Events.object_appeared
* Events.object_disappeared
* Events.object_moved
* Events.object_stopped_moving
* Events.object_tapped
* Events.object_up_axis_changed