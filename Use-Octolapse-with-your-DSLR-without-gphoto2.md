First of all my native language is German so please excuse any grammar or spelling mistakes ;)
Also, this is my first post on Github. Correct me if I formatted something wrong.
With that out of the way let's start with the actual explanation. 

# Getting Started
So my goal was to make those awesome 3D-printer time-lapses where the printbed seems to stay still and the object is growing out of nothing. Because my webcam is worse than a security camera I wanted to use my Sony a6300.
Sadly I couldn't get my camera to work with gphoto2. So I had to do work around that.

Here's an image of my working setup:

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/setup.jpg)

# Step one - BACKUP YOUR FILES
Trust me. In my process of trying to get the setup running, I've somehow managed to destroy some important files on my Raspberry Pi. As I'm not very familiar with coding stuff I had to set up my whole Octoprint again...
You have been warned. Let's go on.

# Step two - Hardware
To let the pi trigger the shutter of my camera I came up with the following solution:
I've ordered an 8€ remote for my Sony camera. [Here's](https://smile.amazon.de/gp/product/B074FX7MFV/ref=ppx_yo_dt_b_asin_image_o03_s00?ie=UTF8&psc=1) a link to the one I've ordered.
Just make sure the remote works with your type of camera.
I didn't want to destroy the remote because I want to be able to use it in other photography projects too. That's why I've soldered a little female pin to the microchip inside the remote and made it flush with the casing.

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/IMG_5374.JPG)

By shorting the two pins the remote thinks you've pressed the shutter button and sends a signal to your camera.
To short those two pins I've attached a relay to my raspberry Pi. 
Connect the signal wire of your relay to GPIO 2, the + wire to a +5V pin on the Pi and the - wire to ground.

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/gpio-numbers-pi2.png)

The "output" of the relay then connects to the remote.

The finished wiring should look something like this:

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/wiring.JPG)

# Step three - Create the trigger code

_If you've never done any kind of programming on a pi don't worry, me neither. I'll try to explain it as understandable as possible.

## Connect to your Pi via SSH
To connect to your Pi from your PC I suggest you download [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

Enter your Pi's IP address and port number. It's the same IP you use to connect to Octoprint in your browser.
Mine looks like this:

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/putty.png)

Now login to the Pi. The default username is "pi" and password "raspberry"

Enter the following command to get into your scripts directory:
`cd /home/pi/scripts`

To create the script type:
`nano relayscript.py`

**Note: you can name your file whatever you want. Just make sure it has no spaces in it and you can remember it.**

Next, copy and paste the following code into the terminal (you can right-click to paste stuff)

```
#!/usr/bin/env python

import time

import RPi.GPIO as GPIO


GPIO.setmode(GPIO.BCM)
GPIO.setup(2, GPIO.OUT)
GPIO.output(2, GPIO.LOW)

time.sleep(0.5)

GPIO.output(2, GPIO.HIGH)
GPIO.cleanup()

time.sleep(0.5)
```

Make sure to copy the first line of code (#!/usr/bin/env python). I don't know why but it's important...
The first time.sleep command is the time your remote button is pressed. You can finetune this delay if it's too short.
The second time.sleep command is the amount of time the printer waits after taking the picture. Increase the time if you get blurry images.

Now save the file by pressing ctrl + O and then enter.
Press Ctrl + X to close the file.

The last step is to make the script executable so octoprint can start it. Copy and paste this command:

`chmod +x relayscript.py`

To see if everything works type the following command and press enter:

`/home/pi/scripts/relayscript.py`

The camera should now take a picture. (Remember to activate the remote function on your camera)

You can now close Putty and move on to step four.

# Step four - Configure Octolapse

Make sure you've got the latest version of Octolapse installed. Mine is _Octolapse 0.3.4_

## Camera Profile

Once installed go to settings > Octolapse > Camera
Click on "Add Profile..."

Now give the profile a name and change the Camera Typ to External Camera - Script

For Snapshot Acquire Script enter the following path: 
`/home/pi/scripts/relayscript.py`

This tells the Pi to execute the script we've made earlier.

Now save the profile.

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/camera%20profile.png)

## Printer Profile

Go to settings > Octolapse > Printer
Click on "Add Profile..." and select your slicer type. Then you just have to copy and paste your slicer settings in there.

## additionally change render settings

If you have an additional webcam plugged into your Pi and don't want to render a video with that do the following:
Go to settings > Octolapse > Rendering
Click on "Add Profile..."
Name the Profile whatever you want.
Uncheck "Timelapse Generation" and click save.

# That's it! You can now start shooting awesome time-lapses!
If you have any questions just ask them and I will try to help you.
**Good Luck!**