Welcome to the 360VideoTruckCam wiki!

Our project is to make a 360 degree birds-eye view camera setup for a semi truck that will take into account the angle between the truck and cab ("kink angle") when updating the image in real time. 

Our project is for the PSU ECE Capstone program and the initial proposal can be found here:  
[**PSU Capstone Project - 360 Camera for Daimler truck**](http://web.cecs.pdx.edu/~faustm/capstone/projectdescriptions/2018/d4071724-9478-408e-97fa-e454f1c24ba0/Capstone.pdf)

Our project changed quite a bit from the first proposal. After meeting with Daimler we decided to choose between three projects (below) We choose to do the first project **360 view for articulated vehicle**.

## Proposals for CV Project:
### 360 view for articulated vehicle
* Link to video
* Basic chassis 
* Implementation target and cameras can be chosen by students
### Object classifier in ADTF for Blindspot evaluation
* Identify if object of relevance is in blindspot area on truck
* Target limited to test logging PC
### Stereo vs. Mono camera performance evaluation
### Trailer length and kink-angle estimation using reward facing cameras
* Utilize 2 cameras mounted to the main tractor to estimate the length of the trailer and current kink angle using computer vision techniques


## Product Design Document

Our current up-to date product design document can be read [here](https://docs.google.com/document/d/10L4rCyoqqRNUjBkVbTGQeE_ivlDIU7ulO60c5zavH9I/edit?usp=sharing). While there have been 360-bird's eye view cameras for cars and trucks for sometime now, the problem of using the data from the kink angle of the truck to update the video in real time is the innovation we are hoping to achieve with this project. 

Here is a high-level flow chart of our system:
![high level flow chart](https://raw.githubusercontent.com/jeffudall/360VideoTruckCam/master/Images/high_level_flow_chart.png)

This is what the final output would look like:
![output display](https://github.com/jeffudall/360VideoTruckCam/blob/master/Images/display_output.JPG?raw=true)

We will also have to take into account the kink angle of the truck as it turns:
![truck angles](https://github.com/jeffudall/360VideoTruckCam/blob/master/Images/truck_angles.png?raw=true)
