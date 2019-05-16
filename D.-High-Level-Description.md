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
