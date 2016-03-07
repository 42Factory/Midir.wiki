## Install the Arduino IDE

To edit an Arduino sketch, you will need the Arduino IDE available at this address : [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software "Arduino IDE Download")
Download and install it.

If it's your first time manipulating Arduino systems, we recommand you to follow these **Getting started** steps on the [Arduino Official Website](https://www.arduino.cc/en/Main/Software "Arduino Getting started")

## Import libraries

Midir use differents libraries. Libraries are some kind of ready-to-use snippet code which in our case allow us many methods to read our sensor instead of develop it ourselves.

So to edit the Midir code, you will need to download and add these libraries to your Arduino IDE : 

1. Click on **Download ZIP** button on the main page at [https://github.com/42Factory/Midir](https://github.com/42Factory/Midir)
2. Open the .zip and unzip it on your computer
3. Move all the folder present in Midir-master/libraries/ to the Arduino IDE libraries folder (_Documents/Arduino/librairies/_ by default)

Now that libraries are imported, open the **midir.ino** file with Arduino IDE and start coding.

## Compile

Now connect the Arduino Mega 2560 to your computer via USB.
In the menu, select **Arduino/Genuino Mega or Mega 2560** in **Tools** > **Type of card** to indicate to the compiler which Aduino board system you will compil on
In **Tools** > **Port** select the port COM where your Arduino Mega is connected

![Select Arduino COM port](http://img11.hostingpics.net/pics/916054Image002.png)

Now click on the Right Arrow in the top left corner of the IDE to compile and send the program on the Arduino board.

![Compile Program](http://img11.hostingpics.net/pics/393464Image003.png)

Wait a few seconds and you should have this in the bottom console if the compilation succeeded :

![Compilation succeeded](http://img11.hostingpics.net/pics/656713Image005.png)

Well done ! You can now edit the program and [**add your sensor to Midir**](https://github.com/42Factory/Midir/wiki/How-do-I-edit-the-program-on-the-Arduino-%3F) !