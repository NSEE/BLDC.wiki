# BLDC (block commutation) block

## Description
Simulates the behavior of a BLDC with [block-commutation](https://www.youtube.com/watch?v=Xlc6Y6wo9is).

## Parameters and ports

### Parameters
- _Inércia do sistema motor+carga_: Inertia of the motor+load system. [Kg.m^2]
- _Resistência por fase_: Individual phase resistance. [Ohm]
- _Indutância por fase_: Individual phase inductance. [Henry]
- _Número de pólos_: Number of poles of the motor.
- _Constante de torque_: The motor's [Torque constant](http://en.wikipedia.org/wiki/Motor_constants#Motor_constant). [N.m/A]
- _Constante de força eletromotriz_: The motor's [Back-emf constant](http://en.wikipedia.org/wiki/Motor_constants). [V.s]
- _Constante de atrito viscoso_: Viscous friction constant.

### Inputs
- _V_: Voltage to be applied at each phase when it is commutated, e.g. for a 12V motor, this should be 12,0 for full-speed rotation.
- _Tl_: Load torque applied on the shaft of the motor. [N.m]

### Outputs
- _Theta_m_: Angular position of the rotor [radians]

- _w_m_: Angular velocity of the rotor [radians/second]

- _internal_: Vector of other internal variables of the simulator:
  - _Correntes_: Vector [3x1] of the currents in all phases:
    - _i_a_: Current in phase a. [A]
    - _i_b_: Current in phase b. [A]
    - _i_c_: Current in phase c. [A]
  - _Torques_: Vector [3x1] of the torques created by all phases:
    - _T_a_: Torque due to phase a. [N.m]
    - _T_b_: Torque due to phase b. [N.m]
    - _T_c_: Torque due to phase c. [N.m]
  - _FCEM_: Vector [3x1] of the back-emfs in all phases:
    - _e_a_: Back-emf in phase a. [V]
    - _e_b_: Back-emf in phase b. [V]
    - _e_c_: Back-emf in phase c. [V]
  - _Torque Total_: Total torque, due to all phases together (_T_a_ + _T_b_ + _T_c_). [N.m]
  - _Hall_: Vector [3x1] of the measurement of each hall sensor.
    - hall1: active between 300 and 120 degrees
    - hall2: active between 60 and 240 degrees
    - hall3: active between 180 and 360 degrees


## Examples

### [Example 1](https://github.com/JulianoLagana/BLDC/blob/master/Examples/BLDC%20(block%20commutation)%20block/BLDC_block_commutation1.slx)
This example demonstrates how to correctly display all of the BLDC's outputs.

## Additional information