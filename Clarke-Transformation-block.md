# Clarke Transformation Block

## Description
This block performs a Power Invariant Clarke Transformation (also known as [Power Invariant Alpha-beta transformation](http://en.wikipedia.org/wiki/Alpha%E2%80%93beta_transformation#Power_invariant_transformation)) to a vector in ABC coordinates, outputting the corresponding vector in alpha beta coordinates

##Parameters and ports

### Parameters
No parameters.

###Inputs
- _x_a_: Component 'a' of the vector in abc coordinates to be transformed.
- _x_b_: Component 'b' of the vector in abc coordinates to be transformed.
- _x_c_: Component 'c' of the vector in abc coordinates to be transformed.

###Outputs
- _x_alpha_: Component alpha of the transformed vector in alpha beta coordinates.
- _x_beta_: Component beta of the transformed vector in alpha beta coordinates.

## Examples

### [Example 1](https://github.com/NSEE/BLDC-Simulador/blob/master/Examples/Clarke_Park_Transformations_blocks/transformations.slx)
This example demonstrates how to use the Clarke and Park transformations and their inverses. The simulation compares the behavior of the standard electrical model of the BLDC with the dq electrical model (using the correct transformations for comparison)

##Additional Information