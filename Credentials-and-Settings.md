## Settings and Credentials

These two files (Settings.h and Credentials.h) must be updated to match your environment prior to uploading the sketch to your ESP8266 board.  Nearly all user-configurable options are available here, so there shoud be no need to modify the main .ino file unless you wish to substantially change the functionity or designed a controller with different features.  These are provided as separate files so that future updates to the primary .ino file do not overwrite these options and require re-entry on each new version.  **Note however that it is possible that updated settings and credential files may be released when new features are released, forcing you to overwrite your current files.**  For this reason, it is recommended that you make backup copies of these two files outside of your sketch folder once you have updated them.  You will then have a record of the settings should they need to be reapplied on a future update.

### Credentials.h
This file holds your login information and other settings that are unique to your environment and that you will want to keep private.  They are generally self-explanatory, but are describe here anyway:
 DEFINE VALUE | DESCRIPTION
 -------------------|---------
 ```SID "your_wifi_SSID"```| The SSID of your Wifi
 ```PW "your_wifi_password"```| Your WiFi password
 ```MQTTUSERNAME "your_mqtt_user"```|User name for MQTT broker - **Optional** (see Settings)
 ```MQTTPWD "your_mqtt_password"```|Password for MQTT broker - **Optional** (see Settings)
 ```MQTTPORT 1883```|Port of MQTT broker - **Optional** (see Settings)
 ```AP_SSID "goblin_ap"```|Optional hotspot to broadcast (see Settings)
 ```AP_PWD "12345678"```|Password for optional hotspot (see Settings)

Since MQTT is optional, if you do not have an MQTT broker or do not plan on using automation to control the prop, just leave the MQTT values as the defaults and the MQTT settings will be ignored.  It is recommended to leave these settings and not delete them from the file.

### Settings.h
These are settings and options you may wish to update for your install.  They are listed in a summary table here, but described in more detail below.  The only difference between the Goblin and Skull versions they are the pin definitions.  You should only need to change these if your controller build is different.
SETTING/Example | Valid Values/Purpose
-----------|-------------
```PIN DEFINTIONS```| You should only need to change these if your build uses different pins
```WIFIMODE 2``` |0=AP mode only, 1=Wifi only, 2=both
```SERIAL_DEBUG 0```|0 = Disable (must be disabled if using RX/TX pins), 1 = enable
```MQTTMODE 1```| 0 or 1 - enable/disable MQTT
```MQTTCLIENT 'goblinhead```|MQTT Client name - must be unique on your network
```MQTT_TOPIC_SUB "cmnd/goblinhead"```|Default topic controller listens on
```MQTT_TOPIC_PUB "stat/goblinhead"```|Default topic controller publishes to
```OTA_HOSTNAME "goblinOTA"```|Hostname broadcast for OTA updates
```ota_flag = true;```|Enable or disable over-the-air updates
```ota_boot_time_window = 2500;```|Time (ms) to initialize OTA on boot
```ota_time_window = 20000;```|Window (ms) to start an OTA update
```head_pos = 90;```|Default head position (degrees) set on boot
```step_delay = 50```|Delay, in milliseconds, between step moves during servo rotation
```eye_color_idle = "blue"```|Default eye color on boot and when no motion detected
```audioVolume = 25"```|Audio volume 0-30
```autoMotion = true```|Enables or disables (false) motion detector activation
```  - ```|**The following settings are only applicable if autoMotion is enabled (true)**
```motion_reset_time = 15000```|Time to delay between motion events, in milliseconds
```head_reset_time = 2000```|Time to hold head before resetting, in milliseconds
```eye_color_active = "red"```|Default eye color when active (motion detected)
```autoBlink = true```|Blink eyes at random interval between min and max values
```blink_time_max = 10000```|Max time between blinks when no motion, in millisecs
```blink_time_min = 3000```|Min time between blinks when no motion, in millisecs

**Detailed settings descriptions**

*```WIFI MODE```*
The controller can broadcast a local hotspot in addition to, or instead of, connecting to your WiFi Network.  The hotspot broadcast will be the ```AP_SSID``` you defined in the Credentials.h file.  It is recommended to set this option to 2 (and enable autoMotion) if you wish the prop to operate in standalone mode without a WiFi connection.  

*```MQTTMODE```*
This enables or disables MQTT functionality.  MQTT is **optional** and not required for the prop to operate in autoMotion mode.  Obviously, it needs to be set to 1 for the prop to be controllable via automation (like Home Assistant).  Set to 0 if you do not have an MQTT broker or do not want to control via MQTT and leave the MQTT values in the Credentials.h file as the defaults.

*```MQTTCLIENT```*
If enabling MQTT, each client on your network must have a unique name.  This can be any string value you wish, as long as no other MQTT clients use that name.

*```MQTT_TOPIC_SUB```*
This is the topic that the controller will subscribe to (/#) and generally the topic you will use when issuing commands to the controller (e.g. eye color, move head).  It can be any valid MQTT topic and can be a simple or compound topic.  For example, you could use a simple topic such as "```goblinhead```" or compound such as "```cmnd/skullhead```" depending on how you wish to use or group your MQTT topics.  Do not include a leading or trailing slash (/) in the topic.  Commands issued to this topic should **not** have the retained flag set (```retain=false```), or ghost commands may occur upon reboot of the broker or controller.

*```MQTT_TOPIC_PUB```*
This is the topic that the controller will report states and statuses (currently it only reports connection status upon controller boot).  The topic follows the same naming rules as the ```MQTT_TOPIC_SUB```.  However, these topics will be sent with the retained flag set to true (```retain=true```), as the states need to be maintained between restarts and not expire, resulting in an unkown state.

*```OTA_HOSTNAME```
This is the name that will be broadcast via mDNS for use as a port in the Arduino IDE for performing over-the-air updates.  It should be unique among all your Arduino devices that support OTA updates.  See the wiki topic on [OTA updates](https://github.com/Resinchem/Halloween-Props/wiki/OTA-Updates) for more details on performing OTA updates.

*```ota_flag```*
This enables or disables the ability to upload new code via over-the-air updates.  If set to ```false``` updates must be performed via USB.

*```ota_boot_time_window```* (milliseconds)
For the board to begin broadcasting via mDNS for OTA updates, the OTA process much be initialized for a short time on boot up.  If too short, the board may not show up as a port in the IDE.  Too long and it just delays the boot time.  I've found about 2.5 seconds (2500 ms) is the sweet spot.  If your board does not show up as a port in the IDE, you may need to tweak this time.

*```ota_time_window```* (milliseconds)
When the board is placed into OTA mode for uploading (see [OTA updating](https://github.com/Resinchem/Halloween-Props/wiki/OTA-Updates) for how to do this), it enters a blocking mode.  If an upload does not begin in this window, the OTA process is exited and the controller returns to normal operation.  However, since it is a blocking process, allowing too long of a window may result in the ESP8266 watchdog times causing a reboot of the board.  I've found that 20 seconds (20000 ms) is a safe window to avoid reboots.  But this does mean that you must have the code verified and ready to go as soon as the board is put into OTA update mode.  You can experiment with this value, but if you notice the board rebooting before an OTA starts, trying shortening this window.

*```head_pos```* (degrees)
This is the initial position that the head will be set to upon boot.  Normally, you will want this to be the midpoint of the servo range (e.g. 90 for a 180-degree servo), but isn't a requirement.  If you want the head to begin at one end of its range or another, enter either 0 or the max setting of the servo (like 180).  The valid values are 0 to the max setting of the servo.

*```step_delay```* (milliseconds)
To avoid whipping the head from a start to end position, the servo moves in 5 degree increments.  This delay indicates how long to delay between those steps.  In effect, it controls the speed of rotation whenever the head moves.  A lower number will result in a faster rotation speed.  If the head appears "jerky" when moving, shorten the delay time.  If the servo moves so fast that momentum causes the head to tumble off the mount, increase this delay to slow the rotation speed.  This setting applies to ALL motion, whether via autoMotion or via MQTT commands.


*```eye_color_idle```*
This is the default color that the LEDs (eyes) will be set to upon boot.  In addition, if autoMotion is enabled, it is the eye color that the LEDs will return to after the auto-motion process completes and no motion is detected.  See the wiki [LED named colors](https://github.com/Resinchem/Halloween-Props/wiki/LED-Named-Colors) for valid string values.

*```audioVolume```*
This will set the default volume level of the DFPlayer for outputting .mp3 files.  Valid values are 0-30.  If you specify a value outside of this range, it will be corrected to either 0 or 30.

*```autoMotion```*
When enabled, the prop will automatically react when motion is detected by:
* Rotating the head to the left or right (between 'head_pos' and either max_rotate value when direction is left, or between 'head_pos' and min_rotate when direction is right).  In addition, the LED eye color will change 
* Changing LED/eye color from the idle to active color
* Playing the first .mp3 track found on the microSD card of the DFPlayer Mini
* The head will then return to the default 'head_pos' and the LED/eye color will reset to the idle color
If you are planning on using automation/MQTT to control the prop, you will likely want to disable autoMotion, as the autoMotion process will overwrite any changes you make via MQTT the next time motion is detected.  When autoMotion is disabled (false), the onboard motion detector is basically ignored and no automated processes will occur.

** The following settings are only applicable if autoMotion is enabled (true) **

*```motion_reset_time```*
This is the amount of time that must pass between autoMotion activations.  By default, the motion sensor will detect motion approximately 2 seconds after the previous motion ends.  This can result in the next motion event firing before the first action has even completed, resulting in a situation where the head is just jerking back and forth... like when a large number of trick-or-treaters are passing by the motion sensor.  This value sets a minimum time (in milliseconds) between 'activations' of the autoMotion routine.  For example, setting to 12000 (12 seconds) means that a motion event/activation will not occur any sooner than 12 seconds after the previous event began.  

*```head_reset_time```*
This is the time the head will pause, in milliseconds, after motion-activated rotation before returning to the starting position.  You may wish to adjust this to match the time it takes your audio to play.  **Do not set this to a large value or it may cause an ESP8266 watchdog reset** This value should be no greater than 5000 (5 seconds).  If your controller is randomly rebooting during the motion process, you may need to shorten this time.

*```eye_color_active```*
This is the color the LEDs/eyes will change to upon detected motion.  See the wiki [LED named colors](https://github.com/Resinchem/Halloween-Props/wiki/LED-Named-Colors) for valid string values.

*```rotation_dir```*
Indicates whether the head should turn to the right (0) or to the left (1) when motion is detected.  Works with the min_rotate and max_rotate values below.

*```min_rotate```* 
When the rotation_dir is set to 0 (right), the head will rotate to the right between the default head_pos and this value.  For example, if the head_pos is 90 and this value is 30, the head will move to from the 90 degree position to the 30 degree position, then returning to the 90 degree position upon motion detection.  Valid values are 0 to head_pos.

*```max_rotate```*
When the head direction is set to 1 (left), the head will rotate to the left between the default head_pos and this value.  For example, if the head_pos is 90 and this value is 150, the head will move from the 90 degree position to the 150 degree position, then return to the 90 degree position upon motion detection. Valid values are from head_pos to 180.

*```autoBlink```*
When enabled (true), the LEDs/eyes will blink at a random interval of time between the blink_time_min and blink_time_max values.  For example, if blink_time_min is 3000 (3 seconds) and blink_time_max is 10000 (10 seconds), the eyes will blink at a random time between 3 and 10 seconds and repeat randomly while in an idle (non-motion) state.

*```blink_time_min```*
The minimum amount of time that can pass between eye blinks when autoBlink is enabled.

*```blink_time_max```*
The maximum amount of time that can pass between eye blinks when autoBlink is enabled.


