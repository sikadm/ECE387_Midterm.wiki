Welcome to the ECE387_Midterm wiki!

This github repository has a few codes that are meant to be a great way to identify the unique ROM of your digital temperature sensors and demonstrate a few ways you can use the temperature information in an integrated circuit.

The first code, Multipletempsensors uses the search function to search for all the sensors. It determines how many are connected and what the ROM (or address) is. 

The second code, twoSensorCompare, requires you to manually enter the ROM/address of each sensor but will then use that information to refer to them as sensor 1 or sensor 2, so you don't have to be comparing the ROM/address each time it takes a temperature. For this code, it only checks the temperature every 5 seconds but this can be modified based on it's use. Additionally, it compares the two temperatures, and changes the light depending on the difference. As it is written, it is green if the two temperatures are within 5 degrees of each other, yellow if it is between 5 and 10 degrees, and red if there is a difference greater than 10 degrees. 

Additionally, there are two libraries I recommend checking out: DallasTemperature and OneWire. Both of these provide a few sample codes and many functions you can use to search sensors and manipulate data. 

Check out this awesome youtube video!
https://www.youtube.com/watch?v=9Xt8oru2i84
