Welcome to the PiVAR wiki!

This page is for the benefit of potential collaborators.

The PiVAR is a project to bring simple VR to the Raspberry Pi. The aim is to produce a software environment(s) (the first one will be built on the Raspbian kernel) for developers to experiment with VR using limited hardware resources. 
I ultimately hope to provide a Raspbian image which boots to a split screen (Adafruit 5" HDMI backpack without touch), with the camera feed as background, and an alpha channel based 3d GUI. I also want the gyroscope drivers to run with the image so that the whole thing can be built from standard parts available through Adafruit, Pi-Hut etc: the headset must work 'out of the box' if loaded with the RaspianVAR image.

I will also be developing a case (on Blender) to house the finished VR headset for wearing. This project could be the basis of several profitable start-ups, for anyone interested. (I will ultimately place the final image, along with the hardware details, into the public domain for developers and those who wish to do-it-themselves.)

My first task is as follows:

I need to replace the EEDID file for one which will instruct the pi to draw one screen of 400 x 480 twice i.e. pixel 1,1 repeated at 401,1 etc, and to set the screen size, x-windows and aspect ratio accordingly...
The screen, as already stated, is an Adafruit 5" HDMI (product and documents at: https://www.adafruit.com/product/2232).

Please feel free to comment, and even more free to be helpful...
