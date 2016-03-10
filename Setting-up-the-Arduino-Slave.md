![](http://i.imgur.com/SIDj1NM.jpg)
# The following tutorial will walk you through preparing the Arduino Slave. 

### 1. Downloading & Installing the Arduino Software IDE

(If you already have the Arduino Software IDE installed, you may skip to step 2.)

1. Go to https://www.arduino.cc/en/Main/Software and download the appropriate Installer for your OS.
![](http://i.imgur.com/PU1Aphs.png)

2. Run the installer. Unless you are an advanced user, you should install the Arduino Software IDE with default settings.

3. Find and open the Arduino Software IDE to make sure it is working. The program should look like this:

![](http://i.imgur.com/nOERXbb.png)

4. You may exit out of the program for now. We will be returning to it soon.

***

### 2. Downloading & Preparing the Nanpy Firmware
(Alternatively, you may follow the instructions at Nanpy's Site: http://nanpy.github.io/#how-to-build-and-install)

1. Go to https://github.com/nanpy/nanpy-firmware and download the ZIP file.
![](http://i.imgur.com/EUEoWys.png)

2. Extract the nanpy-firmware-master.zip, and copy/cut the Nanpy folder.

3. Go to your Arduino Folder. If you downloaded the folder on Windows with default settings, then you can find the Arduino folder at C:\Users\ **yourUsername** \Documents\Arduino. If you do not already have a sketchbook folder, add one. Paste the Nanpy folder into the sketchbook folder.
![](http://i.imgur.com/5fmvyiL.png)

4. Inside the Nanpy folder locate the cfg.h (sometimes named cfg_defaults.h) file. This file contains all of the configuration setting for the Nanpy firmware. Open cfg.h with a text editor of your choice. On Windows, the default program is Notepad, though the picture below is in [Sublime Text](https://www.sublimetext.com/). Inside, you will find multiple Arduino Libraries all set to off (0). Change the 0 to a 1 (on) for the Servo & Wire Libraries. Save and close the file.
![](http://i.imgur.com/xSDGQwQ.png)

***

### 3. Upload the Nanpy Firmware to the Arduino

1. Open the Arduino Software IDE and traverse to File->Sketchbook->sketchbook->Nanpy
![](http://i.imgur.com/PYg3OF5.png)

2. Now if you haven't already, connect your arduino to your computer. In the Arduino Software IDE, go to Tools and make sure that the Board listed is the same as the Arduino Board you've connected. Then click on Port and select the port your Arduino is connected to. (If you only have one arduino connected, you should only have one option.)
![](http://i.imgur.com/ulAGWH1.png)

3. Finally, upload the code to the Arduino Board. Once it is uploaded, the Arduino is ready to be used as a slave for your raspberry pi.
![](http://i.imgur.com/IumXWEv.png)