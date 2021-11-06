EYE PIC

As built in the blog article [Halloween Props with Moving Head and Sound](https://resinchemtech.blogspot.com/2021/10/halloween-props-with-moving-head-and.html), the LED eyes use two common cathode RGB LEDs.  This allows up to seven different colors (eight, including "black" -- which is the same as OFF) by combining the red, green and blue LEDs.

The application will accept the following values for color when used to set or change the LED eye color of the prop:

#### Valid Color Names
(all values **must** be entered as all lower case)

* red
* green
* blue
* yellow (red and green LEDs)
* magenta (red and blue LEDS)
* cyan (green and blue LEDs)
* white (red, green and blue LEDs)
* black (all LEDs off)

*Examples*
(You would use these in the Settings.h file):

```eye_color_idle = "blue";```
```eye_color_active = "magenta";```

Note that the "blink" functionality, if enabled, automatically uses "black" as the alternate blink color when a blink occurs. Currently you cannot have the eyes "blink" using two colors, like "red" and "green" without modifying the .ino file.  This feature may be added in the future.
