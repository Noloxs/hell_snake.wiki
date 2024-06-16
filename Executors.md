An executor is the different implementations for how to trigger the macros in-game.
On this page you will be able to find the different settings and configuration needed to use the different executors

# pynpyt

# pyautogui

# xdotool

# Arduino passthrough
This executor takes advantage of the Arduino Leonardos ability to emulate a keyboard, by sending it the stratagem commands over serial and having it convert it into keyboard input.

## Hardware setup
To setup prepare an Arduino for use with Hell Snake you, you first need a Arduino Leonardo or similar Arduino compatible board with the __ATmega32u4__ chip on it.

Then install the Arduino sketch found here: [arduino_passthrough.ino](https://github.com/Noloxs/hell_snake/blob/main/arduino_passthrough/arduino_passthrough.ino) using the [Arduino IDE](https://www.arduino.cc/en/software)