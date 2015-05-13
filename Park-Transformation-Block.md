# Clarke Transformation Block

## Description
This block performs a Park Transformation to a vector in ABC coordinates, outputting the corresponding vector in dq coordinates

##Parameters and ports

### Parameters
No parameters.

###Inputs
- _x_alpha_: Component 'alpha' of the vector in alpha beta coordinates to be transformed.
- _x_beta_: Component 'beta' of the vector in alpha beta coordinates to be transformed.
- _theta_e_: Electrical rotor angle.

###Outputs
- _x_d_: Component d of the transformed vector in dq coordinates.
- _x_q_: Component q of the transformed vector in dq coordinates.

## Examples

### [Example 1](https://github.com/NSEE/BLDC-Simulador/blob/master/Examples/Clarke_Park_Transformations_blocks/transformations.slx)
This example demonstrates how to use the Clarke and Park transformations and their inverses. The simulation compares the behavior of the standard electrical model of the BLDC with the dq electrical model (using the correct transformations for comparison)

##Additional Information
Some sources cite "Park transformation" as the operation that transforms a vector in abc coordinates directly to dq coordinates. [Wikipedia](http://en.wikipedia.org/wiki/Dqo_transformation#Comparison_with_other_transforms), for example.