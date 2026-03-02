Date: April 2025 - Present

### The University of New Mexico Small Satellite Group's LOBO-SAT

LOBO-SAT is UNM Small Satellite Group's first mission - a videography and telemetry CubeSat form-factor BalloonSat which is manifested for launch at the end of May (exact date TBD).

My role on this mission is both the project manager and also payload systems lead. I am currently working with the comms team to get the Sparkfun IMU icm-20948 to capture data and transmit it via a LoRa comms module. Additionally, I am investigating the capabilities of the Fisheye Arducam in comparison the the standard Picam for our mission needs. Simultaneously I have been harvesting funds for the group, managing orders, and compiling the BoM for the mission. I also lead meetings; assigning tasks for students based on what has been and needs to be done.


### Payload Technical Work

Below are snippets of my technical work on the Sparkfun IMU icm-20948 with a Raspberry pi zero 2 w. I have set up a virtual environment on the pi that I ssh into via windows powershell in order to develop and run my code. Data output is simply spat out on terminal. This is a very simple sample as it is just the start of the telemetry system development - receiving and testing data. The following technical samples are of the actual IMU code, the documentation I made for the current telemetry system, and also some images of the work. 

---
[IMU Code](https://github.com/1izard333/Technical-Sample/blob/main/LOBO-SAT/code/imuMain.py)

Telemetry System Documentation - [Mission Handbook (page 7)](https://github.com/1izard333/Technical-Sample/blob/main/LOBO-SAT/doc/LOBO_Sat_Mission_Handbook.pdf#page=7)
* This is the Small Satellite Group's living overleaf document for the mission. Please reference page 7, section 5.5 Telemetry. You may need to hit 'more pages' to get to the appropriate section. 

Images
* [Sparkfun IMU icm-20948 and Fisheye Arducam with a Raspberry Pi zero 2 w](https://github.com/1izard333/Technical-Sample/blob/main/LOBO-SAT/images/pi-imu-arducam.jpeg) 

* [Command Line output of IMU data](https://github.com/1izard333/Technical-Sample/blob/main/LOBO-SAT/images/imu-output.png)

* [Picam with Raspberry Pi zero 2 w](https://github.com/1izard333/Technical-Sample/blob/main/LOBO-SAT/images/pi-picam.jpeg)
