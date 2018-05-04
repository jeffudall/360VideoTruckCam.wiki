When deciding on the display output we had to consider different standard video screen dimensions.

![image dimentions](https://raw.githubusercontent.com/jeffudall/360VideoTruckCam/master/Images/display/screen_sizes.jpg)

We then tried a few different standard video sizes and settled on a 480p 16:9 resolution (852x480) for each camera. This would give us coverage of the following frame sizes:

![iPad and 1080p](https://raw.githubusercontent.com/jeffudall/360VideoTruckCam/master/Images/display/iPad_VS_1080p.jpg)
**_Figure 2 - Each camera is 480p. The blue and purple are the overlapping areas where the orange and green boxes overlap the white boxes. The camera numbers indicate the position of the camera along the truck. The truck overlay image would cover the portion of the frame without video._**

Unfortunately when we were making the various graphical assets for the truck image overlay it quickly became apparent that the trailer would eventually go out of frame as soon as the turn exceeded around 40 degrees. 

![Truck angles](https://raw.githubusercontent.com/jeffudall/360VideoTruckCam/master/Images/display/truck-overlay_trailer_angles.gif)

This means we may need to revisit our decision to move the trailer rather than the truck when animating the turn of the truck. 



