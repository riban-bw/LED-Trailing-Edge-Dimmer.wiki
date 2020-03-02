This page describes the design decisions made for pin selection and configuration.

Note: Microcontrollers have pins that act as digital input and / or output. Hobbyists commonly refer to these as GPIO (general purpose input output) but more accurately should be referred to as GPI (general purpose interface) pins.

The ESP8266 has 11 general purpose interface pins (GPI) available. (Other GPI pins are used for other purposes such as accessing FLASH memory.) The WEMOS device presents only these available GPI pins:

| WEMOS | ESP8266 | Notes |
| ----- | ------- | ----- |
|   D0  | GPI16 | Hardware 10K pulldown (Boot mode selection) |
|   D1  | GPI5  | I2C Clock |
|   D2  | GPI4  | I2C Data |
|   D3  | GPI0  | Hardware 10K pullup |
|   D4  | GPI2  | LED Hardware (Boot mode selection) |
|   D5  | GPI14 | |
|   D6  | GPI12 | |
|   D7  | GPI13 | |
|   D8  | GPI15 | Hardware 10K pulldown |
|   TX  | GPI1  | Serial Tx |
|   RX  | GPI3  | Serial Rx |

Some of these pins have special purpose, configuring device mode during power up and hence ESP8266 development boards like the WEMOS add extra components to condition these pins. This means they cannot be used freely without consideration to:

- The condition of the pin at power up or reset
- How the built in conditioning circuit affects product behaviour

Furthermore, GPI16 (D0 on WEMOS) behaves different to the other pins internally hence requires special consideration.

Most GPI pins on the ESP8266 may be configured as outputs, inputs or pull-up inputs. A pull-up input is an input connected to supply voltage via a high value resistor. This results in the input reading high unless an external actor is applied, e.g. a switch connected to ground / 0V. This method of input detection is generally the most appropriate, consuming least energy and being less susceptible to noise.

D0 (GPI16) Cannot be configured with internal pull-up resistor. It has a configurable pull-down resistor.

D3 (GPI0) has a 10K resistor connected between the pin and supply voltage acting as a strong pull-up resistor. This pin is used during power on to configure the start-up mode and should not be held low at power on or during reset for normal operation. D3 should therefore be used as an active low (normally high) input (or an output or not used).

D4 (GPI2) has a 10K resistor connected between the pin and supply voltage acting as a strong pull-up resistor. This pin is used during power on to configure the start-up mode and should not be held low at power on or during reset for normal operation. D4 should therefore be used as an active low (normally high) input (or an output or not used). D4 has a (blue) LED connected (active low), hence my be used as an output to indicate state.

D8 (GPI15) has a 10K resistor connected between the pin and ground (0V) acting as a strong pull-down resistor. This pin is used during power on to configure the start-up mode and should not be held high at power on or during reset for normal operation. D8 should therefore be used as an active high (normally low) input (or an output or not used).

I designed the dimmer to use the minimum quantity of components so that size and manufacture complexity / effort is minimised. Using internal pull-up / pull-down resistors to bias inputs is used throughout, hence the following design decisions were made:

I2C interface is implemented within the ESP8266 on pins D1 & D2 hence these were used for this purpose.

Rotary encoders need to detect signal change with minimum noise and slew (time taken for voltage level to change influencing latency of signal detection). This is best achieved by using normally high, active low input signals hence GPI inputs without special requirements were used for rotary encoder detection. Encoders require two pins each (clock and data) and the design allows for two encoders, hence 4 GPI pins. D3, D5, D6 & D7 were chosen.

Push buttons switches (built into rotary encoders) would ideally be configured normally high, active low. 

TX & RX form the serial interface used during development for debug. It is possible to remove debug signals for production and use these pins as GPI but I tried to avoid this to allow ongoing development without complex conditions. (On other projects I have allowed toggle of debug output with associated change in normal operation resulting from loss of these two pins. I did not do that here.) TX (GPI1) and RX (GPI3) are therefore left as serial interface.

D4 may be used as an active low GPI but has the (rather bright blue) LED connected. Each time the signal is taken low the LED lights. This is undesirable. The illumination may be interpreted as having special meaning where it actually just indicates a switch being operated. There is advantage to provide a visual indication of state, e.g. when the device is not operating normally, hence I used D4 as an output specifically to drive the LED as a status indicator.

The only remaining GPI pins are D0 (which has to be used active high unless external resistor is added) and D8. Given the earlier design decision to avoid external components I decided to configure both push button switches to operate active high, i.e. apply supply voltage to trigger input. D0 can be configured with internal weak pull-down and D8 has external strong pull-down resistor on the board.

When physically positioning the rotary encoders on the panel I found they sat slightly wider apart than the width of a WEMOS Mini device hence built the prototype device with the WEMOS located between the encoders. I then tried to use the GPI pins on the corresponding side of the WEMOS as the encoder. I used D6, D7 & D8 from the left side of the WEMOS Mini for encoder 1. I used D0, D3 & D5 for encoder 2. (Only D3 is actually on the right side but other design constraints described above dictated use of these pins.)

The controller requires accurate timing for detection of zero crossover (input) and control of SSR (output) hence I avoided interfacing with any GPI that have external conditioning. I chose the GPI arbitrary from the remaining pins, requiring one input and two outputs with just three unused, unconditioned pins.

For test purpose, a button was added to the controller, configured to toggle all lights on / off. D3 has pull-up resistor so makes sense to use for this button.