# **Daily ToDos** 
* Troubleshooting doku (Lisa)
* Plan updaten (Caro)
* KiCAD klon (Lisa)
* Kabelplan fertig (Caro) 

* Vibration damping concept (Lisa&Caro)
* Practice RC control and become more comfortable (Lisa&Caro)
* ssh from Lisas Computer (Lisa&Caro)

***

# **Project Goals**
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

* Select camera and processing hardware
* Mount and connect camera
* Concept for perception-control architecture
* Define image-processing output for vehicle control

Week 28/09-04/10/26
* Implement road detection
* Implement camera nodes and data output
* Test road detection with live camera data
* Develop dust-protection concept

Week 05-11/10/26
* Integrate perception output into vehicle control
* Generate autonomous steering, throttle and braking commands from perception data
* Test autonomous control at low speed on a simple dirt road
* Evaluate rover restoration for testing

Week 12-18/10/26
* Buffer for previous tasks

Week 19-25/10/26
* First darft for navigation architecture
* Evaluate map options for global path planning

Week 26/10-01/11/26

Week 02-08/11/26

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

Week 05-11/10 

Week 12-18/10

Week 19-25/10

Week 26/10-1/11

Week 02-08/11

Week 09-15/11

Week 16-22/11