# Encoder (HALL) block

## Description
This block (m-function) implements the algorithm that estimates the BLDC angular position based on its HALL sensor's measurements.

## Parameters and ports

### Parameters
This block has no parameters.

### Inputs
_halls_: [3x1] array containing the measurements of each hall sensor, i.e., [hall1 ; hall2 ; hall3].

- Hall1: active between 300 and 120 degrees
- Hall2: active between 60 and 240 degrees
- Hall3: active between 180 and 360 degrees

### Outputs
_theta_: Angular position of the BLDC in [electrical degrees](http://encyclopedia2.thefreedictionary.com/electrical+degree) (capped between 0 and 360 degrees, e.g., 700 degrees would actually be 340 degrees).

_direction_: Signal that has the value '1' if the BLDC is rotating in the clockwise direction and '0' if it is rotating in the counterclockwise direction.

## Examples
 
### [Example 1](https://github.com/JulianoLagana/BLDC/blob/master/Examples/Encoder(HALL)_block/encoder_hall_block1.slx)
The BLDC's rotor (the BLDC block is not actually in this model, but its output is being simulated by a Sine wave generator) describes a sinusoidal trajectory, and the encoder estimates its position based on the hall measurements. To compare between the real and the estimated angular position it is necessary to cap the real one between 0 and 360 degrees. 

### [Example 2](https://github.com/JulianoLagana/BLDC/blob/master/Examples/Encoder(HALL)_block/encoder_hall_block2.slx)
The BLDC's rotor describes an arbitrary trajectory and the encoder estimates its position based on the hall measurements. To compare between the real and the estimated angular position it is necessary to convert the BLDC's _Theta_m_ output from mechanical radians to electrical degrees and cap it between 0 and 360.

## Additional information