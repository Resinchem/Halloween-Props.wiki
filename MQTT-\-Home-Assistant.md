### MQTT

If MQTT is configured in the Credentials.h file and enabled in the Settings.h file, 

The values ```MQTT_TOPIC_SUB``` and ```MQTT_TOPIC_PUB``` will be substituted with the topics you define in the settings file.  See the Settings and Credentials page for more information on defining your own MQTT topics.  The commands are available for both build models, except that the "goblin_head" build permits individual LED/eye control, while the "skull_head" build only has a single control for both LEDs/eyes as one.

Note that when using MQTT control, it is likely that you will also want to disable the autoMotion setting.  While this is technically not required, if you change something like eye color or head position via MQTT and motion is detected, the autoMotion routine will run and reset any changes you have made via MQTT.  For these reasons, if you wish to control the props via automation and MQTT, it is recommended that you disable autoMotion in the settings or via MQTT.

*Command Topics* - issued TO the the controller to control the prop (applicable to both build versions)
 TOPIC | PAYLOAD | NOTES
 --------|----------|-------
 ```MQTT_TOPIC_SUB/automotion```|ON or OFF|Enables or disables motion activation
 ```MQTT_TOPIC_SUB/autoblink```|ON or OFF|Enables or disables auto-blinking (automotion must be on for this to be enabled)
 ```MQTT_TOPIC_SUB/movehead```|0-180|Move head to provided position, in degrees
 ```MQTT_TOPIC_SUB/eyecolor```|named color|Set both LEDs/eyes to one of the named colors
 ```MQTT_TOPIC_SUB/audiovol```|0-30|Set the audio volume for the DFPlayer Mini
 ```MQTT_TOPIC_SUB/playsound```|1-n|Play the track number "n" from the microSD card in the DFPlayer
 ```MQTT_TOPIC_SUB/blink```|0-2000|Blink both eyes.  The payload indicates how long, in milliseconds, the eyes are "closed" (LEDs off)

In addition to the above commands, the goblin_head build has independent eye control.  So in addition to using the /blink or /eyecolor to control both eyes, the following individual eye control topics are available for use:
 
**goblin_head**
 TOPIC | PAYLOAD | NOTES
 --------|----------|-------
```MQTT_TOPIC_SUB/eyecolor-left```|named color|Set the left LED/eye to one of the named colors
```MQTT_TOPIC_SUB/eyecolor-right```|named color|Set the right LED/eye to one of the named colors
```MQTT_TOPIC_SUB/blink-left```|0-2000|Blink left eye.  The payload indicates how long, in milliseconds, the eye is "closed" (LED off)
```MQTT_TOPIC_SUB/blink-right```|0-2000|Blink right eye.  The payload indicates how long, in milliseconds, the eye is "closed" (LED off)


*State Topics* - sent FROM the controller to MQTT broker.  State topics may not stay in sync with actual values if autoMotion is enabled.
TOPIC | PAYLOAD | NOTES
-------|----------|-----
```MQTT_TOPIC_PUB/mqtt```|```connected```|Published upon boot connection to MQTT.  Generally used for troubleshooting
```MQTT_TOPIC_PUB/eyecolor```|named color|Current color of the eyes
```MQTT_TOPIC_PUB/blinkdur```|0-2000|Current blink duration setting
```MQTT_TOPIC_PUB/headpos```|0-180|Current position of the head (in degrees)
```MQTT_TOPIC_PUB/audiovol```|0-30|Current audio volume level
```MQTT_TOPIC_PUB/audiotrack```|1-n|Current loaded audio track

In addition to the above commands, the goblin_head build has these additional topics

**goblin_head** 
TOPIC | PAYLOAD | NOTES
-------|----------|-----
```MQTT_TOPIC_PUB/eyecolor-left```|named color|Current color of the left eye
```MQTT_TOPIC_PUB/eyecolor-right```|named color|Current color of the right eye

### Home Assistant
You can use the MQTT commands above in Home Assistant to have your prop react to the state of other sensors or events, instead of the on-board motion sensor.  As mentioned above, if this is your plan, you will probably want to disable the on-board motion action by setting autoMotion to false in the Settings.h file.

For example, to have the prop turn it's head, turn the eyes red, and play an audio effect when a door opens, you might create an automation that looks like:

```
automation:
  - alias: Welcome Home
    trigger:
	  platform: state
	  entity_id: sensor.laundry_door
	  from: off
	  to: on
	action:
	  # Move the head to the 160 degree position
	  - service: mqtt.publish
	    topic: cmnd/goblinhead/movehead
		payload: 160
	  # Set both eyes to red
	  - service: mqtt.publish
	    topic: cmnd/goblinhead/eyecolor
		payload: "red"
	  # Play the second .mp3 file on the DFPlayer microSD card
	  - service: mqtt.publish
	    topic: cmdn/goblinhead/playsound
		payload: 2
```

Many, many other possibilities exist.  Use a prop as an alarm clock. Use it for notifications and to make announcements. Make a Christmas version with Santa and have it play holiday music, etc.