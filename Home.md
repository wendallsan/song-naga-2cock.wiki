# 2Cock will be ported to the Raspberry Pi Pico!  

The project does not use DSP, and can be implemented on the less expensive Pico instead of the Daisy Seed.  

How to use Pico:  

Pico comes bundled with VSC, similar to the Arduino 2.0 IDE.  Search for the installer and install it, then launch it from the start menu via "Pico - Visual Studio Code".  

Once launched, open the blink.c file in the blink folder.  Here it is for reference (this one is modified to enable USB serial monitor):  

```
/**
 * Copyright (c) 2020 Raspberry Pi (Trading) Ltd.
 *
 * SPDX-License-Identifier: BSD-3-Clause
 */

#include <stdio.h>
#include "pico/stdlib.h"

int main()
{
#ifndef PICO_DEFAULT_LED_PIN
#warning blink example requires a board with a regular LED
#else
    stdio_init_all();

    const uint LED_PIN = PICO_DEFAULT_LED_PIN;
    gpio_init(LED_PIN);
    gpio_set_dir(LED_PIN, GPIO_OUT);
    while (true)
    {
        gpio_put(LED_PIN, 1);
        printf("ON\n");
        sleep_ms(500);
        gpio_put(LED_PIN, 0);
        printf("OFF\n");
        sleep_ms(2500);
    }
#endif
}

```  

To enable the USB serial monitor (very handy!), you must also edit the CMakeListst.txt file in the same folder as the blink.c file.  This allows the stdio lib to use USB and not to use UART:  

```
add_executable(blink
        blink.c
        )

# pull in common dependencies
target_link_libraries(blink pico_stdlib)

# create map/bin/hex file etc.
pico_add_extra_outputs(blink)

pico_enable_stdio_usb(blink 1)
pico_enable_stdio_uart(blink 0)


# add url via pico_set_program_url
example_auto_set_url(blink)

```  

To build the project, go to the "Build" view and expand the blink project there, then click the "build" icon on the right of the sub-item in that folder: 

![image](https://github.com/wendallsan/song-naga-2cock/assets/1865305/70f00d30-ae8d-407a-8188-c713e2257c88)
  
Once it is built, there will be a .uf2 file in the pico-examples/build/blink directory.  Mount the Pic by holding down the button on it while plugging it into the laptop, it will mount as a device.  Copy the .uf2 file onto the device, it will unmount automatically and begin running the program.  

To use the Serial Monitor, open it in VSC, set the Baud Rate to 57600, and hit the refresh button in the port selection menu, a COM port will appear.  Click the "Start Monitoring" button.  

Next Steps:  

- [i2c interface with MCP4725 DAC](https://github.com/gavinlyonsrepo/MCP4725_PICO)
- [envelope generator](https://m0xpd.blogspot.com/2017/02/signal-processing-on-arduino.html)  
- triggers, gates, and CV inputs 

/// day 2  

struggled with i2c stuff on the Pico, hopped IDE's from Pico VSC to Arduino 2.0, and generally got nowhere.  

/// day 3  

breakthrough with i2c got the MCP4725 working (the sine output demo is now functioning).  Moved project to a breadboard to connect controls.  discovered that the Pico only has 3 analog inputs, so we'll need to set up a mux, and maybe 2 for the final project.  breadboard version currently runs the DAC (sine wave demo) and has 3 pots connected to the 3 analog inputs (pins 31=ADC0, 32=ADC1, 34=ADC2), and a spst switch on pin 29.  

Pico and I2C:  

Pico's pins are fixed by default based on the function being used.  The `Wire` pins are 6=SDA and 7=SCL.  Pico has 2 i2c interfaces, Wire and Wire1.  

Spent some time in KiCAD schematic replacing the Daisy Seed with a Pico-- I think it's set up properly, but want to check about the '3V3_A/3V3_D' pins, as the Daisy seed has 2 3V3 pins and the Pico only has 1.  

Next steps: [set up a mux](https://playground.arduino.cc/Learning/4051/) so I can handle more than 3 inputs, set up a second DAC and test chaining i2c devices to get 2 env outputs at once, implement envelope delay functionality for the 2nd envelope.    

days 4 and 5 - battled the mux setup process, finally have it working.  Realized I need to add opamps to the circuit to step down +/-10V to 3.3V.  Here is how Mutable Instruments does it:  

![image](https://github.com/wendallsan/song-naga-2cock/assets/1865305/482349f1-9778-4eaa-88ea-bbb9fbc8618d)

Scanning my schematics for this project, I see:  

![image](https://github.com/wendallsan/song-naga-2cock/assets/1865305/e013f89c-819f-4b9e-b592-e48c8c72df5a)    
![image](https://github.com/wendallsan/song-naga-2cock/assets/1865305/c839792f-afe5-4e67-8591-1cdfd8fad5e3)
  

