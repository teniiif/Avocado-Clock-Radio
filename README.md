# Avocado Clock Radio
## Overview
This project was completed as a requirement for ECE 299 - Introduction to Electrical and Computer Engineering Design in groups of two. Our goal was to design and prototype a fruit-themed clock radio using a Raspberry Pi Pico microcontroller programmed in MicroPython.
The device displays the current time, lets users set alarms, tune into FM radio stations, control volume, and switch between 12-hour and 24-hour formats using an OLED display and dual rotary encoders.

To bring the project to life, we designed the circuit on a breadboard, created a custom PCB using KiCAD, and modelled a 3D avocado-shaped enclosure in SolidWorks.

## Features and Functionality
* Real-time clock display (12-hour and 24-hour modes)
* Set, snooze, and turn off alarms
* FM radio tuning and playback through a 2W 8Ω speaker
* Adjustable volume using rotary encoder controls
* OLED screen displaying menus, clock, and settings
* Simple user interface using two rotary encoders and one push button
* Custom enclosure inspired by an avocado

## Materials Used
* Raspberry Pi Pico
* OLED Display
* RDA5807M (FM Radio Module)
* LM386N-4 (Audio Amplifier)
* Rotary Encoders
* Push Button
* Speaker
* Capacitors, resistors, wires

## System Design
### Circuit Design
The full circuit was first built and tested on a breadboard before designing the PCB. 
<p align="center"><img width="405" height="342" alt="image" src="https://github.com/user-attachments/assets/bd8d87b9-7425-4911-b790-8f9d0d3b00e1" />
</p><p align="center">
  Breadboard Design
</p>
<p align="center"><img width="1218" height="642" alt="image" src="https://github.com/user-attachments/assets/e64c002d-cc37-46f4-b15f-5e515f372011" />
</p><p align="center">
  Schematic
</p>

### PCB Layout
We created and routed the PCB using KiCAD, making sure that the user-accessible components (encoders, button, display) were on the same side of the board for ease of use.
<p align="center"><img width="889" height="789" alt="image" src="https://github.com/user-attachments/assets/62d6bcaf-2d75-45bf-afb4-fd30bfa2150d" />

### Enclosure Design
The enclosure was designed to resemble an avocado, aligning with the “fruit-themed” design requirement. It consists of three main parts:
* Outer shell – holds and protects the electronics
* Front cover – includes openings for display and encoders
* Seed – decorative piece that snaps in the center
This was designed in SolidWorks using precise measurements from the PCB.
<p align="center"><img width="300" height="391" alt="image" src="https://github.com/user-attachments/assets/c36c930d-5dba-4882-8e13-688bc685f357" />
</p><p align="center">
  Assembled Enclosure
</p>
<p align="center"><img width="300" height="391" alt="image" src="https://github.com/user-attachments/assets/fe54a2cc-816e-450f-b587-d2d30587570a" />
</p><p align="center">
  Outer Enclosure
</p>
<p align="center"><img width="300" height="391" alt="image" src="https://github.com/user-attachments/assets/f2f88929-a060-447d-b28f-aecbe3aa9575" />
</p><p align="center">
  Front Cover
</p>
<p align="center"><img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/71f2995b-256d-4866-8a29-d6b710ebd3be" />
</p><p align="center">
  the "Seed"
</p>

## OLED Display
<p align="center"><img width="200" height="180" alt="image" src="https://github.com/user-attachments/assets/460ddc19-0080-432b-9348-6375c6402e11" />
<img width="200" height="180" alt="image" src="https://github.com/user-attachments/assets/35bbcd94-7d1c-4e2c-8479-5ae9ebfa2458" />
<p align="center"><img width="170" height="160" alt="image" src="https://github.com/user-attachments/assets/4f5d0d2b-0622-4a31-8da1-977c129a8ee4" />
<img width="170" height="160" alt="image" src="https://github.com/user-attachments/assets/aebc4e0a-ae56-4d20-b6dd-f4ed41b3b822" />



