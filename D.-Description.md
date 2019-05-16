**Part 1:**

The first part of my final project was the Arduino code for the heart rate sensor. For more in depth information about how the MAXREFDES117# heart-rate and pulse-oximetry monitor board works you can visit my [midterm project GitHub page](https://github.com/hallan2/ECE387-MidtermProject). I changed the code from my midterm to include the LEDs and removed the LCD screen.

In the circuit there are four different colored LEDs: red, yellow, green, and blue. Each of these colors corresponds to one of the [heart rate zones](https://www.sundried.com/blogs/training/115918533-heart-rate-training).

* Red = Maximum

* Yellow = Hard

* Green = Moderate

* Blue = Light

In the corresponding Arduino code I added "if" statements for each of the LEDs. I based the constraints of the "if" statements off of the typical readings from the heart rate sensor as well as average ranges I found online. Each heart rate zone has a range of values for a person's typical heart rate. My ranges were as follows:

* Maximum = >200 BPM

* Hard = 105 - 200 BPM

* Moderate = 85-105 BPM

* Light = <85 BMP

Based on these values if the heart rate value calculated is in a certain range the corresponding LED will turn on.
![](https://user-images.githubusercontent.com/47231937/57831667-cae5f500-7783-11e9-8e81-e9c3115ddeda.png)
Circuit with heart rate sensor and LEDs

**Part 2:**

For the second part I created an IOS application to go with the heart rate sensor. As I mentioned in the introduction I was unable to get the bluetooth connection working so the app is mostly stand alone. However, the colors of each heart rate zone on the app do match up with the LEDs from the first part.

To code the app I used Xcode. I had a little experience with it from the app prerequisite assignment but I used a lot of objects I was new with. To create each view I used labels and buttons and connected the buttons to different views. By making the connections the app would know which view to show when the button was tapped. The basic flow of the app is Start -> Pick Zone -> Back to main menu. 

The purpose of the app was just to show people what the characteristics each heart rate zone are as well as what heart rate they should be aiming for. I used the same heart rate ranges in the app as I did for the Arduino code.

![](https://user-images.githubusercontent.com/47231937/57831811-244e2400-7784-11e9-99ec-cd72f3aabd9d.png)
Xcode playground

![](https://user-images.githubusercontent.com/47231937/57831819-287a4180-7784-11e9-91a4-2a4191fda231.png)
View Controllers for each part of the app