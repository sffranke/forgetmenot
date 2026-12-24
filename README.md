# forgetmenot

It is a toy that does something at the touch of a button, in this case a Raspberry Pi Pico plays a mini organ, a music box.

The toy has at least 1 sibling toy.  When started, it connects to an IRC channel. When the play button is pressed, the music box plays and passes this status on to the IRC channel. The sibling toys, which can be located anywhere in the world, recognizes the status and also play in response.  You know that someone is thinking of you at that moment :-)  

When starting for the first time, or if the previous WiFi is no longer available, the toy opens a ‘Pico’ hotspot. You connect to the hotspot 192.168.4.1 and enter your WiFi access data. This data is used to connect to the Internet on subsequent starts.

Hardware:
- Mini barrel organ  
- motor shaft connector  
- Motor 60 rpm or faster  
- OR organ with motor https://www.ebay.de/itm/315267461015  
- or Mini barrel organ with motor (difficult to find)  
- Pi Pico  
- or Pi Pico W  
- ESP8266-01 Wi-Fi Module (not necessary if using a Pi Pico W)  
- DRV8833 1.5A 2-channel DC motor drive board  
- AMS1117 3.3V power supply module  
- Micro USB Buchse zu DIP Adapterplatine  

In this Documentaion I use old Pi Picos without built in WiFi just because I have some of them left.  
The code is for the Pi Pico without built in WiFi, it needs some changes if you use the Pi Pico with built in WiFi (Pico W)!

<img src="assets/forgetmenot_Steckplatine.png" width="400">

<img src="assets/Bildschirmfoto vom 2024-12-07 14-01-23.png" width="400">

[![Watch forgetmenot in action](https://img.youtube.com/vi/lZYdA2yhgEA/maxresdefault.jpg)](https://www.youtube.com/watch?v=lZYdA2yhgEA)  

Possible future improvements:
- A Highscore System, those who think of you more often will be rewarded by playing longer, for example.
- Play a beep when ready
- Implement a visual play using LED, for example  

-- new
main_w.py is for the Pi Pico with Wi-Fi onboard. Pins stay the same.  

Onboard LED:  
  Slow blinking = Wi-Fi/IRC offline, connecting or setup mode  
  Steady light = NORMAL mode, connected to IRC and ready to play  
  Double blinking = TEST mode, connected to IRC and ready to play. Not starting the other remote devices.  
  Fast blinking = Motor running (in both modes)  
  Off = Program stopped / no power  
