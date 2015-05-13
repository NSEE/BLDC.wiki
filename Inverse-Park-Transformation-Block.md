# Inverse Park Transformation Block

## Description
This block performs the inverse of a Park Transformation to a vector in dq coordinates, outputting the corresponding vector in alpha-beta coordinates

##Parameters and ports

### Parameters
No parameters.

###Inputs
- _x_d_: Component d of the vector in dq coordinates to be transformed.
- _x_q_: Component q of the vector in dq coordinates to be transformed.
- _theta_e_: Electrical rotor angle.

###Outputs
- _x_alpha_: Component alpha of the transformed vector in alpha-beta coordinates.
- _x_beta_: Component beta of the transformed vector in alpha-beta coordinates.

## Examples

### [Example 1](https://github.com/NSEE/BLDC-Simulador/blob/master/Examples/Clarke_Park_Transformations_blocks/transformations.slx)
This example demonstrates how to use the Clarke and Park transformations and their inverses. The simulation compares the behavior of the standard electrical model of the BLDC with the dq electrical model (using the correct transformations for comparison)

##Additional Information
Some sources cite the "Inverse Park transformation" as the operation that transforms a vector in dq coordinates directly to abc coordinates. [Wikipedia](http://en.wikipedia.org/wiki/Dqo_transformation#Comparison_with_other_transforms), for example.