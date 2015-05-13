# Inverse Clark Transformation Block

## Description
This block performs the inverse of a Power Invariant Clarke Transformation (also known as [Inverse Power Invariant Alpha-Beta transformation](http://en.wikipedia.org/wiki/Alpha%E2%80%93beta_transformation#Power_invariant_transformation)) to a vector in dq coordinates, outputting the corresponding vector in alpha beta coordinates.

##Parameters and ports

### Parameters
No parameters.

###Inputs
- _x_alpha_: Component 'alpha' of the vector in alpha beta coordinates to be transformed.
- _x_beta_: Component 'beta' of the vector in alpha beta coordinates to be transformed.

###Outputs
- _x_a_: Component a of the transformed vector in abc coordinates.
- _x_b_: Component b of the transformed vector in abc coordinates.
- _x_b_: Component c of the transformed vector in abc coordinates.

## Examples

### [Example 1](https://github.com/NSEE/BLDC-Simulador/blob/master/Examples/Clarke_Park_Transformations_blocks/transformations.slx)
This example demonstrates how to use the Clarke and Park transformations and their inverses. The simulation compares the behavior of the standard electrical model of the BLDC with the dq electrical model (using the correct transformations for comparison)

##Additional Information