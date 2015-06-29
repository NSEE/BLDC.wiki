# Coulomb Friction Block

## Description
This block outputs the friction in a given motor according to the [Coulomb model of friction](http://mech.subwiki.org/wiki/Coulomb_model_of_friction) ([Source 2](https://en.wikipedia.org/wiki/Coulomb_damping)). The implementation of this block is based in [this Matlab example](http://www.mathworks.com/help/simulink/examples/friction-model-with-hard-stops.html).

##Parameters and ports

### Parameters
- _Torque máximo de atrito estático_: Determines the maximum torque that static friction may assume. [N.m]
- _Torque de atrito dinâmico_: Determines the value of the dynamic friction. [N.m]

###Inputs
- _T_r_: The net torque applied to the rotor (Electromagnetic torque minus load torque. [N.m]
- _w_state_: This port should be connected to the 'State Port' of the integrator which outputs the motor's angular velocity, to resolve algebraic loops.
- _w_: Angular velocity of the motor's rotor. [rad/s]

###Outputs
- _T_at_: Friction torque. [N.m]
- _to_reset_: This port should be connected to the 'reset'of the integrator which outputs the motor's angular velocity.

###Additional information
- The simulation must use a variable-step solver for the correct operation of this block. Attempting to use a fixed-step solver will generate an error.