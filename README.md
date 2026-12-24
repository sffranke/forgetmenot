## How ForgetMeNot works

ForgetMeNot is a small interactive toy that brings people closer together.
At the touch of a button, a Raspberry Pi Pico W activates a mechanical
music box.

Each toy has at least one sibling device. When powered on, it connects
to an IRC channel. When someone presses the play button, the music box
starts playing and sends a message to the IRC channel.

The sibling devices, which can be located anywhere in the world,
receive the message and start playing too.

**Whenever your music box starts playing, you know that someone is
thinking of you at that very moment. :heart:**

## Wi-Fi setup

When started for the first time, or when the previously configured
Wi-Fi network is repeatedly unavailable, the device creates its own
Wi-Fi hotspot.

1. Connect to the Wi-Fi hotspot `vergissmeinnicht`.
2. Open [http://192.168.4.1](http://192.168.4.1) in your browser.
3. Enter your Wi-Fi network name (SSID) and password.
4. Save your settings.

The Pico restarts and automatically connects to your Wi-Fi network.

The Wi-Fi credentials are stored on the Pico and used to connect
to the Internet automatically on subsequent startups.

> [!NOTE]
> The setup hotspot is an open Wi-Fi network. Only enter your
> Wi-Fi credentials in a trusted environment.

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

-- new: push button for switching modes, potentiometer for controling motor speed  
main_w.py is for the Pi Pico with Wi-Fi onboard. Pins stay the same.  

Hardware: Motor controlled via an external motor driver connected to GP14/GP15; play button connected to GP17.
The ESP-01S module and UART connections GP0/GP1 are no longer required.

10 kOhm trimmer potentiometer:  
End terminals connected to 3V3 (Pin 36) and GND (Pin 33), wiper connected to GP26/ADC0 (Pin 31).
Never apply 5 V to the ADC input.
Motor speed can be adjusted while playing; PWM frequency remains at 20 Hz.

Debug push button connected between GP22 (Pin 29) and GND (Pin 28), using a normally open contact.
Each debounced button press toggles between TEST and NORMAL mode. The last active mode is stored in debug.mode; the default is TEST.
Holding the button down during power-up forces TEST mode. Mode switching does not require a restart and takes effect after
the current playback has finished.

Onboard LED:  
  Slow blinking = Wi-Fi/IRC offline, connecting or setup mode  
  Steady light = NORMAL mode, connected to IRC and ready to play  
  Double blinking = TEST/DEBUG mode, connected to IRC and ready to play, without controlling other devices  
  Fast blinking = Motor running (in both modes)  
  Off = Program stopped / no power  

The LED is controlled exclusively by the main program, never by the motor timer callback.

A music box can only play when an active IRC connection is established.

Security note:  
The Wi-Fi credential vault encryption key is derived from the Pico's unique device ID (UID).  
The file does not contain plaintext credentials. However, without a secure element, this approach does not provide complete protection
against attackers with physical access to the Pico.  
