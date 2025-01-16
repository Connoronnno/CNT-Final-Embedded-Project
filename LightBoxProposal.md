# Project Proposal - LightBox


*Abstract*
---
The final product should be a device allows the user to sense the closest match within a set of colors and play the color as a tone through a piezoelectric buzzer. The colors will be measured using an XYZ color sensor to improve the accuracy and color range of the device, which conforms to the CIE XYZ color space instead of RGB. The user should be able to hear tones directly related to the color's wavelength or optionally program the tone assigned to each color.

*Hardware* 
---
I intend to use the STM32G031 used on the Nucleo devboard for easier tranfer from prototype to pcb. I don't require much in the way of IO and features, at least one PWM channel to control the buzzer, maybe another 3 to control an RGB LED, and one I2C channel to read from the sensor. I will most likely be powering the board by battery.

The color sensor I will most likely use is the TCS34303 ambient light and xyz color sensor. It uses I2C as an interface which I am familiar with and the datasheet is detailed and clear. As an added bonus, the sensor can also read wavelengths in the IR range, which I could use to measure other invisible light without expanding the circuit. I will most likely not be using that feature, however.

It would be helpful to have an RGB LED to debug what colors the device thinks it is reading. The ASMB-MTB1-0B3A2 LED is a PWM controlled LED not unlike the one used on our 1250/2250 microcontroller board.

For the buzzer I'll use a PS12 series externally driven piezoelectric buzzer from TDK. Looking at piezo music references online I'll have to test the range of frequencies for the buzzer when I get it.
