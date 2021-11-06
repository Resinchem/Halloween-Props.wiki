![Thumb_Goblin_vs_Skull](https://user-images.githubusercontent.com/55962781/140610895-798a27bd-9763-4cc0-a536-641145e69545.jpg)


This repository contains two similar but slightly different versions of the application.  There are two diffent versions of the controller with similar but slightly different features.

** The two versions of the code are not interchangeable.  Assure you are using the version that matches your controller build.

While most feature are the same, the "Goblin Head" build has independent eye control, meaning each eye color can be controlled separately and each eye can blink independently.  This comes at the expense of the Arduino serial monitor, as it was necessary to repurpose the onboard ESP8266 RX/TX pins.

The "Skull Head" version only allows the LED eyes to be controlled as a single entity (both eyes always the same color, the cannot blink independ), but keeps the ability to access the Arduino serial monitor via USB.

Otherwise, the feature set is indentical between the two builds.

For full details on the build, and the differences between the two versions, see the blog article [Halloween Props with Moving Head and Sound](https://resinchemtech.blogspot.com/2021/11/halloween-props-with-moving-head-and.html)

