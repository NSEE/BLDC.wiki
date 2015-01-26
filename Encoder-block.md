# Encoder block

## Description
Simulates the output of a parameterized [quadrature encoder](http://en.wikipedia.org/wiki/Rotary_encoder#Incremental_rotary_encoder) based on the true angular position of a system.
## Parameters and ports

### Parameters
_Número de pulsos por revolução_: Determines the number of pulses per rotation (ppr) this encoder will have, e.g., setting this at 30 means that for each complete revolution (each 360 degrees) of the measured system the output signal will have 30 pulses.
 
### Inputs
_Theta_: The angular position of what is being measured, e.g., if this block is to simulate the behavior of an encoder measuring the angular position of a motor, then this signal is the motor's true angular position.

### Outputs
_Theta_amostrado_: The angular position that an encoder would output if it was coupled to the system in question.

## Examples


## Additional information
