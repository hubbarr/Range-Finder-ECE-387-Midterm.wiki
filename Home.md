# Welcome to the Ultrasonic-Range-Finder wiki!

The chip that will be discussed in this project is the HC-SR04 Ultrasonic Range Finder Chip and it will be interfaced with a Raspberry Pi. I will provide links at the end to both Raspberry Pi and Arduino material relating to this chip. 

<p align="center">
<img  src="https://github.com/hubbarr/Range-Finder-ECE-387-Midterm/blob/master/HCSR04.png">
</p>

## A few fun facts about Ultrasonic waves before we dive into the chip itself and its applications: 

* Ultrasonic waves are sound waves that are inaudible to the human ear but can be detected by electronic equipment.
* Ultrasonic waves refer to waves over 20,000 Hz. 
* Ultrasonic sound waves are used by some animals for communication and navigation. 
* Ultrasonic waves are used in every day life, more than most would realize. 

<p align="center">
<img  src="https://github.com/hubbarr/Range-Finder-ECE-387-Midterm/blob/master/echo.jpg">
</p>


## How a ultrasonic range finder works:  

* An Ultrasonic Range finder chip works by taking common principles of physics and applying them with electronic components. 
* The rangefinder chip is comprised of a speaker, a microphone and other small circuitry needed for the chip to work. 
* In order for the chip to detect an object it must first transmit ultrasonic sound waves, it does this when it receives a trigger from the controller. 
* This particular chip waits for a 10 μs signal before it transmits 
* Once the trigger is received the chip emits 8 bursts of ultrasonic waves and the controller starts a timer. 

<p align="center">
<img  src="https://github.com/hubbarr/Range-Finder-ECE-387-Midterm/blob/master/timing.png">
</p>

* The receiver (microphone) listens for any waves that may have been reflected back.
* If any waves are detected the controller stops the timer and the time is recorded.
* Knowing the speed of sound through certain objects allows us to use a formula to determine how far away the detected object is. 
* Speed = distance / time
* We know the speed of sound, we have recorded our time so by simply multiplying the speed by the time and dividing by 2 we have calculated how far away an object is. (NOTE: We divide by 2 because the distance calculated is the total distance the wave traveled, so we must divide by 2 to find out how far away the object is one way.) 
* In this particular case we are using the speed of sound through air but we can adapt this sensor to many different mediums by using the known speed of sound through that medium. 

## How to wire the Ultrasonic Range Finder Sensor
* The HC-SR04 has four pins which need to be wired in order for the chip to work. (Different sensors have different pin configurations, refer to data sheets for wiring directions.)
* The four pins are VCC (power), Ground, Trigger and Echo.
* The VCC pin and the ground pin can be wired directly to the ground and 5V supply on your Arduino or Raspberry Pi. 
* The trigger pin can be wired directly to a digital pin on your Arduino or Raspberry Pi. 
* The Echo pin requires a little more setup.
  * The Echo Pin on the chip needs to be wired in series with a 330 ohm resistor into a digital pin. 
  * The Echo Pin must also be wired in series with a 440 ohm resistor to ground to limit current through the chip reducing electronic noise. 

A picture of the wiring diagram is below:

<p align="center">
<img  src="https://github.com/hubbarr/Range-Finder-ECE-387-Midterm/blob/master/schematic.fzz">
</p>

## Projects with Ultrasonic Range Finder

The HC-SR04 Chip applications are endless, it can be used for almost any project. It can be used on vehicles for object collision, can be used on systems to detect if someone is in front of your system or it can be used simply as a range finder. 

The wiring of the chip is the same for every application but the coding is a little bit different depending upon your desired application. The GPIO library for raspberry Pi is quite useful in these projects and so is the python library of MatplotLib. 

(Note: MatplotLib does not come pre-loaded on Raspberry Pi's so it will need to be downloaded from the command line. There is a special command that needs to be used so that pip does not try and cache the entire file before installing it causing a memory error. Use $ pip --no-cache-dir install matplotlib )

I have coded several projects to try and cover the scopes of application for this chip. 

The first project is just the simple application of the chip as a range finder. 

### Range Finder Demo:
https://www.youtube.com/watch?v=raDYY_9vzSQ 

The chip is determine the range of certain objects and displaying that range on screen. The range can be displayed in either metric or standard, it is really just a preference choice. 

The second project is the chip being used to determine if there is motion and if there is to send a signal for the system to do something. 

### Motion Detector Demo:
https://www.youtube.com/watch?v=2MHRqKVW_LY

This project turns on an LED when motion is detected within a designated range, while motion is being detected the light will stay on plus an additional amount of time after motion is detected to ensure the light does not shutoff prematurely. 

The third project is a combination of range finding mixed with recording and displaying that data to create an image of the sensors surrounding. 

### Sonar System Demo:
https://www.youtube.com/watch?v=v7ucU7Vo-sE

This project uses a servo motor (a stepper motor can be used as well with some code modifications) to capture data from a certain area and then plot this data to create an image. (Yes Batman did it first!)

The codes for all these projects can be found in the code section of this project. 

## How to get the Chip and other information
* You can purchase the chip at the following link. 
  * https://www.sparkfun.com/products/13959
* The data sheet for this chip can be found at the following link. 
  * https://www.mouser.com/ds/2/813/HCSR04-1022824.pdf
* Other projects using Arduino's can be found here
  * https://create.arduino.cc/projecthub/projects/tags/ultrasonic








