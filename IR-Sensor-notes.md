The IR sensor code uses three manually calculated variables to convert the sensor's output voltage into a useable distance. By default, these values are 12.8528, 0.007545, and-3.92 (irSlopeValue, irXValue, and irConstant, respectively). These values are meant to be used with the [Sharp 4-30cm sensor](https://www.pololu.com/file/0J713/GP2Y0A41SK0F.pdf) when measuring distance to white objects.

Voltage is converted into distance using the following formula:
Distance = ((1/ ((Output/1000 + irXValue)/irSlopeValue) ) + irConstant

Sensor output is in milivolts. irConstant is a "tweaker" value that tweaks the equation's result to be more accurate.

The IR sensor becomes inaccurate when it measures distances outside of its intended range. To fix this, the code returns a value of 0 when the distance lies outside this range. By default, the min (irMinDistance) and max (irMaxDistance) is set to 4.5 and 35.