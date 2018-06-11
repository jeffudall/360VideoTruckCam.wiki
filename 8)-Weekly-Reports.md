## Week 1 - Sunday, April 8, 2018

### Matt Fleetwood
- <b>Past week:</b> 
1. Began design for object detection classifier.
2. Tested algorithms for video_splice and stitcher APIs.
3. Wrote video_splice and stitcher programs. 
- <b>This week:</b>  
1. Tested video_splice program with 3 cameras.
2. Tested corner detection program with 4 cameras.
3. Began modifying video_splice program to incorporate 4 cameras. 

### Bruce Griffin
- <b>Past week:</b>   Researched video stitching and opencv features, discussed final demonstration ideas, got 4 cameras streaming in opencv
- <b>This week:</b>  Tested video stitching program, attempted to stitch more than 2 cameras unsuccessfully, tested different warping techniques and observed effect on stitching

### Jeffrey Udall 
- <b>Past week:</b> Added Weekly Reports page, Block Diagrams page, and Display Diagrams to Wiki and updated the Project Requirements and Home pages. Updated schedule file in MS Project.     
- <b>This week:</b> Meetup with team and Dan to plan out Spring term 

### James Witcher
- <b>Past week:</b>  Researched different methods to measure the kink angle came up with several possibilities. 
- <b>This week:</b> Spoke with group about possibilities, we decided to order 3 different sensors and measure performance.


***
## Week 2 - Sunday, April 15, 2018

### Matt Fleetwood
- <b>Past week:</b>
1. Tested video_splice program with 3 cameras.
2. Tested corner detection program with 4 cameras.
3. Began modifying video_splice program to incorporate 4 cameras.    
- <b>This week:</b>  
1. Integrated 6 cameras using the video_splice program.
2. Created algorithm for training the blind-spot detector. 
3. Tested warping program for 3 cameras. 

### Bruce Griffin
- <b>Past week:</b> Tested video stitching program, attempted to stitch more than 2 cameras unsuccessfully, tested different warping techniques and observed effect on stitching
- <b>This week:</b> Continued trying to stitch more than 2 cameras, started testing splicing method as an alternative, explored different warping techniques with splice method

### Jeffrey Udall 
- <b>Past week:</b> Met with team on Thursday. Researched truck models. Photographed truck toy model for static cab VS trailer comparison. Ordered toy truck from Amazon for $30.  
- <b>This week:</b> Made static trailer VS cab images and added page to wiki showing options

### James Witcher
- <b>Past week:</b> Team meeting Thursday. Gyro sensor tested. This is our worst performer.   
- <b>This week:</b> Potentiometer tested. Wrong sensor, I have logarithmic potentiometer. Need a linear encoder to measure angle properly.


***
## Week 3 - Sunday, April 22, 2018

### Matt Fleetwood
- <b>Past week:
1. Integrated 6 cameras using the video_splice program.
2. Created algorithm for training the blind-spot detector. 
3. Tested warping program for 3 cameras. </b>   
- <b>This week:
1. Helped develop the overlay program for handling the kink angle.
2. Began creation of the training set and target for the blind-spot object detection classifier.
3. Started developing a program to improve the frame rate. </b>

### Bruce Griffin
- <b>Past week:</b> Continued trying to stitch more than 2 cameras, started testing splicing method as an alternative, explored different warping techniques with splice method
- <b>This week:</b> Added 2 more cameras (6 total) to the system and placed video streams on a single palette, wrote code to rotate a stream for initial layout, wrote code to manipulate individual streams as truck turns, discussed options for model

### Jeffrey Udall 
- <b>Past week:</b> Research smaller cameras for model truck or small cardboard model
- <b>This week:</b> Work on beta version of poster. 

### James Witcher
- <b>Past week:</b> Tested the linear encoder and realized that I had ordered the wrong type (Logarithmic vs. Linear) The correct encoder is on order.
- <b>This week:</b> Will begin testing these encoders to determine which is more feasible (rotary or linear Pot.)


*** 
## Week 4 - Sunday, April 29, 2018

### Matt Fleetwood
- <b>Past week:
1. Helped develop the overlay program for handling the kink angle.
2. Began creation of the training set and target for the blind-spot object detection classifier.
3. Started developing a program to improve the frame rate. </b> 
- <b>This week:
1. Created test program for pickling the structure that stores the position data for cameras.
2. Created test program for mapping the kink angle sensor values onto a range of rotational values.
3. Tested the pickling and mapping programs. </b>

### Bruce Griffin
- <b>Past week:</b> Added 2 more cameras (6 total) to the system and placed video streams on a single palette, wrote code to rotate a stream for initial layout, wrote code to manipulate individual streams as truck turns, discussed options for model
- <b>This week:</b> Found out that as a camera turns a black frame stays in its place, wrote code to make video streams transparent to compensate for this

### Jeffrey Udall 
- <b>Past week:</b> Put together beta version of poster. 
- <b>This week:</b> Make graphics overlay for truck. Look into making cardboard or PVC model.    

### James Witcher
- <b>Past week:</b> Linear pot is working out put is a numeric number 1-1024
- <b>This week:</b> This week I will investigate how to turn these values into degrees.


***
## Week 5 - Sunday, May 6, 2018

### Matt Fleetwood
- <b>Past week:
1. Created test program for pickling the structure that stores the position data for cameras.
2. Created test program for mapping the kink angle sensor values onto a range of rotational values.
3. Tested the pickling and mapping programs. </b> 
- <b>This week:
1. Tested an empirical measurement for increasing / decreasing FPS (following: https://www.pyimagesearch.com/2015/12/21/increasing-webcam-fps-with-python-and-opencv/). 
2. Started implementing threading in order to improve latency and FPS (following the link from 1. above).
3. Created test cases for improving latency and FPS for 1 - 6 cameras. </b>

### Bruce Griffin
- <b>Past week:</b> Found out that as a camera turns a black frame stays in its place, wrote code to make video streams transparent to compensate for this
- <b>This week:</b> Set up 6 cameras on two tables stacked, determined that a quick method to place video streams on palette needs to be solved, wrote code to use keyboard keys to move video on palette, purchased supplies for model and cut pvc to proper lengths

### Jeffrey Udall 
- <b>Past week:</b> Made beta graphics for truck overlay. Found issue with keeping cab fixed. Logged this issue here: https://github.com/jeffudall/360VideoTruckCam/wiki/Display:-Overlay-Truck-Image  
- <b>This week:</b> Finalize design of PVC model.  

### James Witcher
- <b>Past week:</b> Linear pot no longer works. I think it may have been damaged in my tool box. Will order a more robust version. Good thing I have not started the CAD drawing.
- <b>This week:</b> Began testing rotary encoder. Was not able to get values that made any sense. After some investigation I realized that I need a specific tool that will control the distance between rotor and the sensor.....But its $60... So there is that.


***
## Week 6 - Sunday, May 13, 2018

### Matt Fleetwood
- <b>Past week:</b> 
1. Tested an empirical measurement for increasing / decreasing FPS (following: https://www.pyimagesearch.com/2015/12/21/increasing-webcam-fps-with-python-and-opencv/). 
2. Started implementing threading in order to improve latency and FPS (following the link from 1. above).
3. Created test cases for improving latency and FPS for 1 - 6 cameras. </b>
- <b>This week:</b>  
1. Began finalizing the data and training sets for the Keras CNN model (following: https://keras.io/getting-started/functional-api-guide/).
2. Started testing the CNN model in Keras for 2 - 3 target classes (cars/trucks, bikes, no objects).
3. Discussed (with the team) the next draft for the poster, as well as the final demo.</b>

### Bruce Griffin
- <b>Past week:</b> Set up 6 cameras on two tables stacked, determined that a quick method to place video streams on palette needs to be solved, wrote code to use keyboard keys to move video on palette, purchased supplies for model and cut pvc to proper lengths
- <b>This week:</b> Built PVC model, tried to add 2 more cameras (8 total) to program but this causes a crash, 7 cameras seems to be the maximum

### Jeffrey Udall 
- <b>Past week:</b> Finalized design for PVC model. Purchased and assembled model.  
- <b>This week:</b> Work on first draft of poster.  

### James Witcher
- <b>Past week:</b> Bruce Jeff and I met at learned how to cut PVC pipe for about 3 hours and had awesome ramen!!!  
- <b>This week:</b> Will begin the 3D CAD work to integrate the Linear pot with our model truck for the demo.


***
## Week 7 - Sunday, May 20, 2018

### Matt Fleetwood
- <b>Past week:</b> 
1. Began finalizing the data and training sets for the Keras CNN model (following: https://keras.io/getting-started/functional-api-guide/).
2. Started testing the CNN model in Keras for 2 - 3 target classes (cars/trucks, bikes, no objects).
3. Discussed (with the team) the next draft for the poster, as well as the final demo.  </b>
- <b>This week:</b>  
1. Automated resizing images for the Keras CNN.
2. Started building the CNN model in Keras for 2 classes (three was too much because of the data).
3. Wrote blurbs for various work I've done on the project to be put onto the final poster.
4. Helped assemble the PVC model.
</b>

### Bruce Griffin
- <b>Past week:</b> Built PVC model, tried to add 2 more cameras (8 total) to program but this causes a crash, 7 cameras seems to be the maximum
- <b>This week:</b> Mounted cameras to model using usb extensions, determined final model length that can be covered by 7 cameras, determined camera position on model to provide continuous video coverage at max kink angle

### Jeffrey Udall 
- <b>Past week:</b> Worked on the first draft of the poster. Made the budget spreadsheet.   
- <b>This week:</b> Make second draft of poster. Export truck overlay graphics for use in display output.    

### James Witcher
- <b>Past week:</b> First pass of kink angle measurement solution finished. Sent images of drawings to team for consideration. Will place these images on git hub.  
- <b>This week:</b> Added the kink angle solution to Git Hub.....
https://github.com/jeffudall/360VideoTruckCam/wiki/Kink-Angle-Measurment


***
## Week 8 - Sunday, May 27, 2018

### Matt Fleetwood
- <b>Past week:
1. Automated resizing images for the Keras CNN.
2. Started building the CNN model in Keras for 2 classes (three was too much because of the data).
3. Wrote blurbs for various work I've done on the project to be put onto the final poster.
4. Helped assemble the PVC model.</b>   
- <b>This week:
1. Started implementing the binary label, data split, and img_to_array() methods to fix the Google image dataset issues.
2. Tested the new source code for stitching on the Hill images: https://github.com/jeffudall/360VideoTruckCam/blob/71bea83a7c15751adaf41920b939d757d66de294/Images/warped.PNG
3. Tested a small (32, 32, 3) dataset for truck, car, and road (32, 32, 3) images on the Keras CNN achieving 87% accuracy in 100 epochs.
4. Tested the CNN net for truck, car, and road (96, 96, 3) images achieving 93% accuracy in 100 epochs.
</b>   

### Bruce Griffin
- <b>Past week:</b> Mounted cameras to model using usb extensions, determined final model length that can be covered by 7 cameras, determined camera position on model to provide continuous video coverage at max kink angle
- <b>This week:</b> Cameras don't function properly on model, opencv keeps crashing when cameras are on model. When cameras are removed from model system operates fine. 

### Jeffrey Udall 
- <b>Past week:</b> Make advanced draft of poster.    
- <b>This week:</b> Talk to group about poster. Gather files/text/suggestions/edits. Impliment final poster. Turn in for printing on Tuesday. Help troubleshoot PVC model camera setup.  

### James Witcher
- <b>Past week:</b> 
- <b>This week:</b>> 


***
## Week 9 - Sunday, June 3, 2018

### Matt Fleetwood
- <b>Past week:
1. Started implementing the binary label, data split, and img_to_array() methods to fix the Google image dataset issues.
2. Tested the new source code for stitching on the Hill images: https://github.com/jeffudall/360VideoTruckCam/blob/71bea83a7c15751adaf41920b939d757d66de294/Images/warped.PNG
3. Tested a small (32, 32, 3) dataset for truck, car, and road (32, 32, 3) images on the Keras CNN achieving 87% accuracy in 100 epochs.
4. Tested the CNN net for truck, car, and road (96, 96, 3) images achieving 93% accuracy in 100 epochs.</b>   
- <b>This week:
1. Created a blindspot_detect() function to ultimately notify the driver if a truck or car is present.
2. Tested the blindspot_detect() function on car, truck, and road images.
3. Started writing a function to automate testing the blindspot_detect() function.
</b>     

### Bruce Griffin
- <b>Past week:</b> Came to the conclusion that the PVC model is generating static electricity which interferes with cables running across model. Made last minute decision to abandon model and mount cameras on tables to demonstrate system
- <b>This week:</b> Set up cameras on tables and a refrigerator and calibrated camera system. Overlayed truck image on the camera output. Created presentation gif of final system. 

### Jeffrey Udall 
- <b>Past week:</b> Finished final poster after multiple drafts and input from group members and advisor. Turned in final poster to Theresa in the ECE department for printing.   
- <b>This week:</b> Pick up poster from printer. Troubleshoot-camera setup on PVC model. Film testing of camera program demo. Make final gifs showing example of final program output. Export final truck angle images. Show poster and demo our project at the poster session on Friday, June 8.    

### James Witcher
- <b>Past week:</b>   
- <b>This week:</b> 


***
## Week 10 - Sunday, June 10, 2018

### Matt Fleetwood
- <b>Past week:
1. Created a blindspot_detect() function to ultimately notify the driver if a truck or car is present.
2. Tested the blindspot_detect() function on car, truck, and road images.
3. Started writing a function to automate testing the blindspot_detect() function.</b>   
- <b>This week:
1. Wrote and tested the blindspot_demo.py script.
2. Presented blindspot_demo program to Dan.
3. Presented posters for final presentation.
4. Updated GitHub README for links with final video results.
</b>      

### Bruce Griffin
- <b>Past week:</b> Finalized birds eye camera system, edited presentation gif. Completed capstone poster session.

### Jeffrey Udall 
- <b>Past week:</b> Practiced demonstration dialogue, smoothed out presentation gif, created finalized gif showing camera overlay distribution change when truck turns   

### James Witcher
- <b>Past week:</b>   


***   