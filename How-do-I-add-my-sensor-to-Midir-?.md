First, you need to know if your sensor module use direct analogic value or I2C, UART, etc. connection.
Referr to the constructor page and try to get information about how does it work.

For example, we will add a **BMP180** Barometric Pressure/Temperature/Altitude Sensor bought on [Adafruit](https://www.arduino.cc/en/Main/Software "Adafruit BMP180") to Midir.

### Connection

According to the BMP180 Adafruit page, this board is 5V compliant - a 3.3V regulator and a i2c level shifter circuit is included so you can use this sensor safely with 5V logic and power.   
Connect the VIN pin to the 5V voltage pin, GND to ground, SCL to I2C Clock and SDA to I2C Data as below :

![BMP108 Fz Schema](http://img4.hostingpics.net/pics/266166Image012.png "BMP108 Fz Schema")

### Library

Download the Adafruit BMP085/BMP180 Arduino library and example code for temperature, pressure and altitude calculation [**Here**](https://github.com/adafruit/Adafruit-BMP085-Library "Adafruit BMP085/BMP180 Library") (Click on **Download ZIP**).   
Unzip it and move it on your computer.   
First, we will test our sensor apart, so load the example sketch (**.ino** file).  
Then install the library :

![Importing Arduino Library](http://www.codevista.net/wp-content/uploads/2015/08/Importing-Arduino-Library.png "Importing Arduino Library")

And choose the .zip file just opened.

Now connect the Arduino and upload the code on it. You should have something like this  : 

You should have precision temperature, pressure and altitude data in the Serial Monitor