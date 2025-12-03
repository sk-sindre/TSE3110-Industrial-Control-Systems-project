Mock project for the course TSE3110 Industrial Control Systems fall 2025
Uses a raspberry pi connected to 4 buttons to imitate 3 alarms, one of the buttons is used to turn the alarm system on and off.
The GUI utilized multithreading to communicate with raspberry pi, update GUI, and log information in a CSV file. 
The raspberrypi program uses 1 extra thread (in addition to its main thread) for the button that turns the alarm system on and off.

Project was mostly made to learn about multithreading.