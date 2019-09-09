First of all my native languege is German so please excuse any grammar or spelling mistakes ;)
Also this is my first post on Github. Correct me if I formatted something wrong.
With that out of the way let's start with the actual explanation. 

# Getting Started
So my goal was to make those awesome 3D-printer timelapses where the printbed seems to stay still and the object is growing out of nothing. Because my webcam is worse than a security camera I wanted to use my Sony a6300.
Sadly I couldn't get my cmaera to work with gphoto2. So I had do work around that.

Here's an image of my working setup:

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/setup.jpg)

# Step one - BACKUP YOUR FILES
Trust me. In my process of trying to get the setup running I've somehow managed to destroy some important files on my Raspberry Pi. As I'm not very familiar with coding stuff I had to setup my whole Octoprint again...
You have been warned. Lets go on.

# Step two - Hardware
In order to let the pi trigger the shutter of my camera I came up with the following solution:
I've ordered a 8€ remote for my Sony camera. [Here's](https://smile.amazon.de/gp/product/B074FX7MFV/ref=ppx_yo_dt_b_asin_image_o03_s00?ie=UTF8&psc=1) a link to the one I've ordered.
Just make sure the remote works with your type of camera.
I dind't want to destroy the remote because I want to be able to use it for other photography projects too. Thats why I've soldered a little female pin to the microchip inside the remote and made it flush with the casing.

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/IMG_5374.JPG)

By shorting the two pins the remote thinks you#ve pressed the shutter button and sends a signal to your camera.
To short those two pins I've attached a relay to my raspberry Pi. 
Connect the signal wire of your relay to GPIO 2, the + wire to a +5V pin on the Pi and the - wire to ground.

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/gpio-numbers-pi2.png)

The "output" of the relay than connects to the remote.

The finished wiring should look something like this:

![](https://github.com/aaron-gitschi/Octolapse-setup/blob/master/images/wiring.JPG)

# Step three - Code

_If you've never done anything kind of programming on a pi don't worry, me neither. Itry to explain it as understandable as possible._

## Connect to your Pi via SSH
To connect to your pi from your PC I suggest you download [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)












Obviously the most important thing for this to work is Octolapse. So make sure you've got the latest version installed. Mine is _Octolapse 0.3.4_

Next you have to configure a few things in Octolapse.
## Camera Profile
