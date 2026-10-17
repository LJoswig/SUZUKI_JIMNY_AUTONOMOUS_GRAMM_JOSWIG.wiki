# **To-Do-Now**
* x Meeting to recap presentation, week goal, + 
* x Test drive out of the base (road segmentation, RC, steering loose cable connections)
* x prepare presentation at 15.10.26
* x Jelco video call at 14.10.26 (read report, prepare questions)
* x seal cables in roof
* 3D print to make antennas on roof in 45 degree angle -> look at orangecube docu first if this is actually the case
* x look into what is done with camera + first camera integration with ssh check camera captures data
* jetson, battery and transformer mounting
* improve brake actuator so that cable routing is more defined + cable mounting is more reliable
* Loose connection steering + clip for steering wheel wires with test drive
* Troubleshooting clarify: USB0<->USB1 Code<->sudo dmsg -w, CSV file, Terminal Notes, Board LED/Number communication (Lisa) 
* Keep up with/Update Project Timeline wiki: diary, weekly plan, adjust project goals (Lisa&Caro)
* Organised repo with acutal important/working code, add .ino Code
* Push Jelco’s code from the Jetson to our GitHub repository

***

# **Project Goals**
* GitHub repo ⊇ organised source code, wiki documentation, wiring diagram, reults, future work
* Reliable RC Control ⊇ hardware and software fixes
* Hardware concept ⊇ dust protection, vibration damping
* Camera Integration ⊇ data capture
* Perception ⊇ road detection using 2-stage concept (object detection + segmentation), centerline extraction

(2-stage concept object detection + segmentation -> visualise with coloured overly), centerline extraction
* Actuator reaction ⊇ on perception data input, integration control system                              
* Navigation ⊇ global localization, concept
=> Autonomous Driving

* Restore existing system ⊇ hardware fixes, cable management, system setup, reliable RC control
* Integrate camera-based perception into control system ⊇ image processing, road detection, basic obstacle detection, perception data output, corresponding actuator reactions
* Develop autonomous navigation ⊇ GPS-based localization, waypoint navigation, global path planning, local path planning
* Improve hardware and safety ⊇ dust protection, independent emergency braking system
* Create GitHub repository ⊇ source code, Wiki documentation, wiring diagram, results, future work

# **Project Roadmap**
Weekly @Friday

Week 14-20/09/26
* Review technical documentation
* Start GitHub repository and wiring diagram
* Repair wiring and hardware
* Set up system, SSH and ROS2 nodes
* Establish reliable RC control
* Define project goals

Week 21-27/09/26
*Troubleshooting RC control

Week 28/09-04/10/26
* Re-establish and familiarize with RC control
* Vibration and dust-proofing concept
* Integration of Vibration and dust-proofing

Week 05-11/10/26
* Mount and connect camera
* evaluate existing image processing and road detection
* select processing hardware
* Concept for perception-control architecture
* Define image-processing output for vehicle control (msg definition)

Week 12-18/10/26
* film roads while driving manually/rc-controlled 
* Implement camera nodes and data output
* Implement road detection
* Test road detection with live camera data (without acutuation access)

Week 19-25/10/26
* Integrate perception output into vehicle control
* Generate autonomous steering, throttle and braking commands from perception data
* Test autonomous road following at low speed on a simple dirt road
* (Evaluate rover restoration for testing)

Week 26/10-01/11/26
* First draft for navigation architecture
* Evaluate map options for global path planning
* choose path planning algorithm -> what is there from autopilot?
* draft sensor integration

Week 02-08/11/26
* Implementation of path planning
* Debugging and Troubleshooting

Week 09-15/11/26
* Final system testing

Week 16-20/11/26
* Finalize GitHub repository ⊇ code, documentation, results, future work


# **Diary**

Week 14-20/09 Overview System Architecture
* Cable plan and understand hardware
* repair cabling
* understand software
* establish ssh connection
* Software from Herelink RC up until ROS-Nodes established (Herelink -> Cubepilot -> Jetson)
* Witnessed brake initialization problems

Week 21-27/09 Electronics Debugging
* investigate Arduino messages, reflash all of them after suspicious messages (different baud rate)
* used Arduino IDE with Serial Monitor to test steering and brake independently of the rest of the system -> steering reacts to RC input 
* Understand brake initialization problems -> try to not touch brake during homing, otherwise restart braking system
* Understood warmup behavior of car (rpm goes up to 2000-3000 for some seconds during first engine start of the car, let it calm down with brakes active)
* Ruled out Problems to AxelBrake its CAN Communication 
* Checked individual hardware components for functionality (arduinos and CAN Modules), understood PCB layouts for better interpretation of LED behaviour
* Used Logic Analyzer to directly read CAN messages -> Sterfboard is in Emergency because there is no heartbeat from AxelBrake

Week 28/09-04/10 RC Control Victory
* Used small test scripts to check individual functions of arduino and CAN Module on AxelBrake -> found out CAN Module is broken in a sense where it received messages but could not send them 
* Changed CAN Module which resulted in RC controllable car
* Documentation of Troubleshooting up to this point
* repaired brake + understood it further -> future todo maybe change motor adapter to an excenter or something else
* made box for electronics on left side incl. vibration proofing

Week 05-11/10 
* reliable RC control, understood steering troubleshooting, made steering more reliable/stable, understood brake troubleshooting
* finished mount for cable box
* Vehicle Operation + Troubleshooting wiki
* Vibration damping concept + emergency button mount 
* Practice RC control
* fixed 420 Steering Target Degree error
* setup jetson git

Week 12-18/10

Week 19-25/10

Week 26/10-1/11

Week 02-08/11

Week 09-15/11

Week 16-22/11