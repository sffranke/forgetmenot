# ForgetMeNot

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

The Pico restarts and attempts to connect to your Wi-Fi network.

The Wi-Fi credentials are stored on the Pico and used to connect
to the Internet automatically on subsequent startups.

> [!NOTE]
> The setup hotspot is an open Wi-Fi network. Only enter your
> Wi-Fi credentials in a trusted environment.

## Hardware

### Current version – Raspberry Pi Pico W / Pico 2 W

- Raspberry Pi Pico W or Pico 2 W
- Mini barrel organ or mechanical music box
- DC motor, 60 rpm or faster
- Motor shaft connector
- Alternatively, a [music box with an integrated motor](https://www.ebay.de/itm/315267461015)
- DRV8833 1.5 A dual-channel DC motor driver board
- 10 kOhm trimmer potentiometer
- Play push button
- Debug push button
- Micro-USB breakout board
- 5 V USB power supply

### Legacy version – Raspberry Pi Pico without Wi-Fi

The original version uses a Raspberry Pi Pico without built-in Wi-Fi.

Additional components required:

- ESP8266-01 Wi-Fi module
- AMS1117 3.3 V voltage regulator module

## Wiring diagram

<img src="assets/forgetmenot_Steckplatine.png" width="600">

## Software

| File | Supported hardware |
|---|---|
| `main.py` | Original Pico with ESP8266 |
| `main_w.py` | Pico W / Pico 2 W with built-in Wi-Fi |

The current version no longer requires the ESP8266 module,
the AMS1117 voltage regulator or the UART connections GP0/GP1.

## GPIO pin assignments – Pico W

| Function | GPIO | Physical pin |
|---|---|---:|
| Motor driver AIN1 | GP14 | 19 |
| Motor driver AIN2 | GP15 | 20 |
| Play button | GP17 | 22 |
| Debug button | GP22 | 29 |
| Potentiometer wiper | GP26 / ADC0 | 31 |
| Potentiometer GND | AGND | 33 |
| Potentiometer supply | 3V3 OUT | 36 |

## Motor speed adjustment

A 10 kOhm trimmer potentiometer allows the motor speed to be adjusted
while the music box is playing.

- PWM frequency: 20 Hz
- PWM duty cycle: 5–15%
- Playback duration: 20 seconds

> [!WARNING]
> Never apply 5 V to the ADC input.
> The potentiometer must be connected to 3.3 V and GND.

## Debug mode

A normally open push button is connected between GP22 (Pin 29)
and GND (Pin 28).

Each button press toggles between TEST and NORMAL mode.

| Mode | IRC commands |
|---|---|
| NORMAL | `play` / `stop` |
| TEST | `dontplay` / `dontstop` |

The last active mode is stored in `debug.mode`.
The default mode is TEST.

Holding down the debug button during power-up forces TEST mode.

Switching modes does not require a restart and takes effect
after the current playback has finished.

## Onboard LED status indicator

| LED behaviour | Operating status |
|---|---|
| Slow blinking | Wi-Fi/IRC offline, connecting or setup mode |
| Steady light | NORMAL mode, connected and ready to play |
| Double blinking | TEST/DEBUG mode, connected and ready to play |
| Fast blinking | Motor running in either mode |
| Off | Program stopped or no power |

The LED is controlled exclusively by the main program,
never by the motor timer callback.

## Connection monitoring

- Automatic Wi-Fi and IRC reconnection
- IRC connection verification
- Motor shutdown when a connection loss is detected
- Automatic motor shutdown after 20 seconds

A music box can only start playing when an active IRC connection
has been verified.

## Security

Wi-Fi credentials are stored in an encrypted credential vault.
The encryption key is derived from the Pico's unique device ID.

Without a secure element, this approach does not provide complete
protection against attackers with physical access to the device.

## ForgetMeNot in action

<img src="assets/Bildschirmfoto vom 2024-12-07 14-01-23.png" width="400">

[![Watch ForgetMeNot in action](https://img.youtube.com/vi/lZYdA2yhgEA/maxresdefault.jpg)](https://www.youtube.com/watch?v=lZYdA2yhgEA)

## Possible future improvements

- A high-score system that rewards those who think of you more often,
  for example with longer playback.
- An optional audible notification when the device is ready.
- Encrypted IRC communication using TLS.
- Authentication of sibling devices.
- A password-protected Wi-Fi setup hotspot.
