The IR sensor class converts voltage from the ir sensor into distance (cm).

Most IR sensors become inaccurate when measuring distances outside of their intended range. By default, the code fixes this by returning a value of 0 when the distance lies 4.5 cm, or 25 if above 25cm.

Constants in the code may need to be tweaked if a different sensor [other than this Sharp 4-30cm sensor](https://www.pololu.com/file/0J713/GP2Y0A41SK0F.pdf) is used. Ask Charlie for equation help if necessary.

**Important instructions:**
Make sure to take measurements continuously by calling the takeMeasurement() method periodically. This is way more accurate than taking on-the-fly measurements, and is basically mandatory.

Be sure to pass the channel of the IR sensor as an argument when the sensor is created, e.g. IrSensor outputSensor = new IrSensor(2);

**About the sensor code:**
The IR sensor code uses three manually calculated variables to convert the sensor's output voltage into a useable distance. Defaults are shown in the code comments, and the default values are meant to be used with the [Sharp 4-30cm sensor](https://www.pololu.com/file/0J713/GP2Y0A41SK0F.pdf) when measuring the distance to white objects.

Voltage is converted into distance using the following formula:
Distance = ((1/ ((Output/1000 + irXValue)/irSlopeValue) ) + irConstant

Sensor output is in milivolts. irConstant is a rough guess "tweaker" value that tweaks the equation's result to be more accurate.

Code outputs the IR_MAX_DISTANCE constant if the IR sensor is missing or unplugged.