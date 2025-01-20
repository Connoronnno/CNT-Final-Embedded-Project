# Project Proposal - ColorBox


*Abstract*
---
The final product should be a device allows the user to sense the closest match within a set of colors and play the color as a preset tone through a piezoelectric buzzer. The colors will be measured using an XYZ color sensor to improve the accuracy and color range of the device, which conforms to the CIE XYZ color space instead of RGB.

*Hardware* 
---
I intend to use the [STM32G031](https://www.st.com/en/microcontrollers-microprocessors/stm32g031k8.html) that is used on the Nucleo devboard for easier tranfer from prototype to pcb. I don't require much in the way of IO and features, at least one PWM channel to control the buzzer, maybe another 3 to control an RGB LED, and one I2C channel to read from the sensor. 

The color sensor I will most likely use is the [TCS34303](https://www.digikey.ca/en/products/detail/ams-osram-usa-inc/TCS34303-OLGA8-LF-T-RDP/7428283) ambient light and xyz color sensor. It uses I2C as an interface which I am familiar with and the datasheet is detailed and clear. As an added bonus, the sensor can also read wavelengths in the IR range, which I could use to measure other invisible light without expanding the circuit. I will most likely not be using that feature, however.

It would be helpful to have an RGB LED to debug what colors the device thinks it is reading. The [ASMB-MTB1-0B3A2](https://www.digikey.ca/en/products/detail/broadcom-limited/ASMB-MTB1-0B3A2/13636444?s=N4IgTCBcDaIIIGUCyAhAtEgKigjGgDCgMxwQC6AvkA) LED is a PWM controlled LED not unlike the one used on our 1250/2250 microcontroller board.

For the buzzer I'll use a PS12 series externally driven piezoelectric buzzer from TDK, [like this one](https://www.digikey.ca/en/products/detail/tdk-corporation/PS1240P02BT/935924). Looking at some references online, it looks like I'll have to test the range of frequencies for the buzzer when I get it.

I will most likely be powering the board by battery. Due to the different voltage requirements for piezoelectric buzzers and the fact that I'll be testing different buzzers to see which  one fits, the voltage of the battery will have to be determined in prototyping.

One or more buttons to wake the device and program the note ranges, whether through cycling through scales or selecting individual notes, would be useful.

*Research*
---

Some concepts to research:
 - Most piezoelectric buzzer datasheets I have come across give frequency ranges higher than the pitch ranges for normal music. Some research and experimentation is required regarding lowering the buzzer's lowest frequency. Drawing from available schematics for driving piezoelectric buzzers would be helpful in prototyping and design.

 - The datasheet for the xyz color sensor is reasonably clear on how to read the data, but further research will be required in order to determine whether relating the continuous xyz values to continuous rgb values would be more useful than just defining and matching a preset collection of xyz colors, which would be considerably easier. Either way, something has to be displayed on the RGB LED.
   
 - The datasheet also has an "integration value" that seems to dictate how long the sensors run. Looking into what that value actually does in more depth, and finding the right value for my application are both worth looking into.

 - IAR was made to look like a more robust alternative to segger, but what features it provides and whether or not the features would be necessary for this project is worth looking into.
   
 - If lowering the frequency requires using higher voltages in the piezoelectric buzzer, then a higher voltage battery might be needed. Considerations with actively lighting a surface for more accurate color reading would be factored into the battery life.

 - Testing the prototype for color range and accuracy could be helpful. 

*Software Considerations*
---

The STM32CUBE I2C and PWM Libraries can be used to create driver libraries to eaily interface with the sensor and the piezoelectric buzzer. The main program will need to handle the color to tone mapping.

*Proof of Concept*
---

The recommended development board for the STM32, the [Nucleo G031K8](https://www.st.com/en/evaluation-tools/nucleo-g031k8.html), is well documented and would make for easier transfer to the final schematic after proof of life. The [Fermion Tristimulus Color Sensor](https://www.digikey.ca/en/products/detail/dfrobot/SEN0403/14322629?s=N4IgTCBcDaIGYFMBOBbAlgewHYAIAuSaAznmigK4A25RIAugL5A) is the likely option for prototyping with the sensor itself. The power and piezoelectric buzzer driving circuit would be built on a breadboard, connected with the rest of the components.

*Stretch Goals*
---

Directly corellating the wavelength of light related to the colors might not be musically pleasing, but it would still be interesting to hear. 

Making use of the IR readings for additional ranges of tones might also be interesting, but isn't strictly necessary for the functionality of the board.

Programming a larger set of scales or sets of tones would be nice.

**Final Build**
---

The final build will be compact, small enough to be held, so it can be pointed at different colored objects at a given time. The size of the buzzer and battery will be the biggest consideration in the final shape of the board. The sensor will be pre-ordered with JLC PCB long before they recieve the schematic, all the other components should be available. The pcb will make use of all of the design resources provided for each section of the device and use the breadboard prototype as reference for layout and other design choices.

**Schedule**
---

Week 1-2

 - Design prototype circuit
 - Purchase components for prototype circuit
   
Week 3-4

 - Research and select programming toolchain.
 - Assemble prototype
 - Begin software development

Week 5-6

 - Complete software for the prototype
 - Verify proof of concept
 - Begin schematic design
 - Consign sensor with JLC PCB

Week 7-9

 - Complete the design, ideally ship it
 - Refine the software as needed

Week 10
 - Aim to at least ship the design by this point

On arrival, assemble and verify the pcb, program any extra features, attempt to fix any issues with the board.

Submit project for checkoff.
