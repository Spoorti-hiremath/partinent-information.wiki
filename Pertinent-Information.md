# pertinent information

## Need statement 4: sand art making robot

### Requirement of the project:

Need statement 4 states that we make a robot which enables us to make art with the help of sand. 
The subsequent paragraphs in this document contain all the idea which hold a potential in making this project a success story.
The research on this topic helped in uncovering certain robots which have already been designed. These existing robots have been a success but also come with certain limitations which we hope to combat while developing and putting together our final product.
Here are collections of few robots whose working and mechanism will clearly play a major role in helping us to design our robot.

## 1.	Ivan Miranda’s 3D printing sand art robot.
Ivan Miranda “hyperactive YouTuber and creator” from Spain has successfully invented a robot which is able to perform the task of making sand art and printing messages on sand
 ![maxresdefault](https://user-images.githubusercontent.com/42493794/45912184-03bf0b80-be3b-11e8-8ebe-db48b2e59724.jpg) 
Figure 1 : The finished work of Miranad's robot.

The robot itself an invention of Miranda’s is structurally a 3D printing machine which works by rolling across the beach and making a series of dashes in the sand. A mechanical unit  supported by what appears to be a conveyer belt (refer image 2) slides across the main metal bar and when it gets to the spot where it needs to draw, a "pointer" or "stick" drops down and makes a stripe in the sand. The rail itself moves too, covering both X and Y axes. Art is made by the line-making module as a flipper moves down, digging into the sand, creating line after line, column after column. This way it builds up the letters of a pre-supplied message. Now this pre supplied message is fed into the system with the help of computer.

![download](https://user-images.githubusercontent.com/42493794/45912228-792adc00-be3b-11e8-8aa1-4cc510ce9352.jpg)

Figure 2 : A closer look at the mechanical part of the robot.
 
Figure 3 : A sketch explaining the working of a conveyer belt.

 However it does have some limitations as it takes a lot of time in completing its said task. The engineer himself mentions it in his video blog and even you can observe the sun changing its colours throughout the video. Another one of the limitations involved is that it can do its work only on a beach with low tides and ample of free space.[1]
We hope in making a machine which completes its task in a given stipulated time and does efficiently without any errors.

## 2.	 The beachbot

![download 1](https://user-images.githubusercontent.com/42493794/45912335-497cd380-be3d-11e8-911f-1046fa31f3d7.jpg)

Figure 4 : Picture of the beachbot.

The robotic turtle is named as "Beachbot" and was developed by a team from ETH Zurich and the Zurich division of Disney Research, a network of labs responsibility for some really fun projects in the past years. .Beachbot draws on the sand by controlling the pressure it puts on a rake attached to its body: that's the easy part anyway. The real challenge was figuring out how to translate pictures into data the robot can understand, so the team developed algorithms that can turn images into trajectories Beachbot can follow. It's not perfect yet, as they still have to manually tweak the results when working on a particularly big artwork, but they're hoping to make it 100 percent automated in the future.
Now, in order for the machine to know where it should draw, the researchers place four poles around a 10 meter x 10 meter area, at most. Beachbot uses the laser scanner on its onboard computer (which is also equipped with Wi-Fi and an inertial measurement unit) to detect those poles and recognize the area as its canvas. It then navigates the canvas with precision using that same laser and IMU. 


### The Project
The BeachBot is an autonomous robot that can create large scale sand art. The robot will be deployed at a public beach to amaze beachgoers who pass by. Not only the final picture is important, the whole drawing process will provide an exceptional, magical show.
The BeachBot is not just a lifeless, mechanical being; it is a friendly looking creature with a soul.
Technical Concept
The BeachBot is 60 cm in length and 40 cm in both width and height. To provide maximal mobility and enough robustness a 3 wheel arrangement with differential drive back wheels and a steered wheel in the front is used.
The BeachBot carves pictures into sand with a rake consisting of seven individual movable elements actuated by servo motors. They are attached at the tail of the robot. This solution leads to great visibility of the drawn lines and to a large variety in line width, from minimal 5 cm up to the width of the robot.
To be able to draw precisely the BeachBot needs accurate localization. The concept consists of an laser scanner mounted on the robot plus reflective poles, marking the border of the drawing field. (Therefore the laser can create an active map of its surrounding.)
To withstand the rough condition on the beach, the robot must be completely sealed from sand. An aluminum shell and sealing lips make sure no sand enters the interior of the BeachBot.
Smart software is used to transform images into sand art as well as to control the robot's movement to ensure a spectacular drawing process.

### Testing, Prototyping, CAD Process
To come up with the final technical concept a lot of prototyping and testing needed to be done. The very first task was to set up a testing environment, which suited our needs. A mini test beach with 3 cubic meters of sand was set up.
To test different wheel arrangements and robot weights the “motorized prototype” was built.
To come up with an optimal mechanical solution for the drawing tool a lot of prototypes were build. (e.g. early rake prototype)
A turtle-shaped robot that uses a retractable rake and a bevy of onboard sensors to draw elaborate lines and designs on sandy surfaces. Robots are evolving rapidly - and now, they've finally drawn a line in the sand. Literally. 



### Functions
As a prototype, the Beachbot still has a few bugs that need to be worked out, but its creators at the Disney Research labs say that it will soon be able to execute enormous designs that stretch across an entire beach.
For now, Beachbot can only create designs within a 10 x 10-meter square area, which needs to be marked by four poles with reflective material on them. With its onboard laser scanner, Beachbot will detect the poles and use them to determine the borders of its drawing area.
Because it's retractable, Beachbot's rake can create multiple lines, not just one continuous line. It can also be extended tine by tine to create lines of varying thickness, from 5 cm to 40 cm in width.
Beachbot's cute turtle design also serves a functional purpose: It's completely sealed to stop any sand from getting into its inner workings.
In addition to Beachbot itself, the team had to come up with software that could take an image and transform it into a motion path that Beachbot could execute.TheBeachbot's creations show almost no trace of the robot's three wheels alongside its rake patterns.
The Beachbot can create rake of multiple lines.[2]

![download 2](https://user-images.githubusercontent.com/42493794/45912416-809fb480-be3e-11e8-8f9d-21309c85154a.jpg)

Figure 5 : The finished work of Beachbot.


## 3.Robot Zen Garden
 
Figure 6 : Picture of robot in process of doing the art.
 
Figure 7 : The outlook of 4 cable sand drawing robot.

The robot is zen garden is a cable driven sand water. It is a drawing machine that can run all day without any kind of user intervention. This model was prepared by David Bynoe in 2014 which was his second invention in any of the science centre

### Working:

It works on a full CNC controller and it runs like a mill. It has a fancy kinematic module that will basically calculate the length of the string on the fly several thousand times a minute and then roll up.
It is a full open loop which just runs off steppers and the controller is running off a BeagleBone black.
It is running of a full desktop computer Mini ITX which has a size of a bread box.
The motors used here are blow loose which are kind of cheap and cheerful.
The entire machine run on machine aluminium and run on pulleys that are custom machined as well. All the motor brackets are made with a Calgary protospacer and also a 1800 pound CNC mill which makes the machine work more nicely ever.[3]
 
Figure 8 : The pulleys
 
Figure 9 : The pulleys.



 
Figure 10 : The model before construction.


 
Figure 11 : the testing of machines’ and motors.
 
Figure 12 : The thread writing machine.

## 4. Sisyphus the kinetic art table:

In this robotic device, the basic principle involves  a magnet  which controls the steel ball and draws patterns in the sand.
 
Figure 13 : A design being formed.
But how does this actually work 

Technically the device is almost an upside down 3-d printer with no z axis.

Under the table is a two motored robot (“The sibot”) that moves a magnet which draws a steel ball through the sand. The motors can be controlled by the system raspberry pi or Arduino uno.

A micro controller which plays a set of path files.
 
Figure 14 : A component of the bot.

By studying the above photograph we know that the  motion controller  pioneer shapiro has rigged up the underside of the table  with a clever propeller like  mechanical arm which is a part of the sisbot.

Expands and contracts along its axis. By  rotating,, it can gain a full 360 sweep beneath the tables surface. Unseen magnets embedded within the arm ,on either side of the center poece ,control the balls motion once the patterns are designed ,the programming and the ptepper motors take care of the rest.
 
Figure 15 : The arm working on peice.

The above module also works in a similar fashion but instead of a ball the process of designing is done by a automated pointer.

 
Figure 16 : The inside of the microprocessor.

We can also design using our mobile devices and an app can be made to run this process just as shown in the.
 
Figure 17 : The app.
 
Figure 18 : The base of the machine.

This is the base from which the ball will be controlled.[4]

### The components of the robot

Each of the above mentioned robots have theses five components common in them which constitute of both the mechanical and electronic parts. The components are
•	Manipulator: it refers to all the joints and links that a bot possesses which will be helpful in bringing about movements.

•	Endeffector: a manipulator is connected to the endeffector and helps in performing  simple work like picking up things and simple hand movement.

•	The locomotion device: the name clearly states that this components is required to cause motion , and to achieve this the robot is driven by motor helping in locomotion of the robot.

•	The controller: this is one of the most important parts of the bot as it is required for computing any action to be carried out basically saying it is kind of like the command centre of the whole robot.

•	The sensors: with relevance to our project we found the need of sensors to be of the utmost importance as the bot will be required to make sand art sometimes even under unfavourable conditions for this it should be able to detect the amount of sand available and detect its surrounding to move about and effectively master the art of making beautiful drawings with sand.

•	Besides these five components there are many other important components that a robot will have which hold relevance in making of our project like actuators, stepper motors, electro active polymers, elastic nanotubes etc.



## References
1	Ivan Miranda’s robot: https://www.youtube.com/watch?v=7T1esQgRwrM and : Ivan Miranda ,   IvanMirana.com , https://www.ivanmiranda.com/about-1/

2	Beachbot :https://youtu.be/eBRrQBPtdak and Lydia Ramsay , (15th January  2015),  Popular Science , https://www.popsci.com/disney-designs-robot-draw-pictures-sand

3	The zen robot : https://www.youtube.com/watch?v=Ge4H4Uw630o,
https://www.youtube.com/watch?time_continue=138&v=hrsDBdnj5E8,
https://www.youtube.com/watch?time_continue=18&v=sjXsluK5dYg  and 
David Bynoe, (6th December 2013), dbynoe.blogpost, http://dbynoe.blogspot.com/

4	 Sisphyus the kinetic art table : https://www.youtube.com/watch?v=Ztax9,           https://www.youtube.com/watch?v=6EsdNEcogSYlCE-Mk, https://vimeo.com/129724542, Al Williams, (6th May 2017), Hackaday , https://hackaday.com/2017/05/16/zen-and-the-art-of-arduino/  and S.A.Rogers  (5th august 2015), Waeburbanist, https://weburbanist.com/2015/06/08/drawing-machines-13-rivetingly-creative-art-making-robots/




