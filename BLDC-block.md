# BLDC block

## Description
Simulates a brushless direct-current motor. 

## Parameters and ports

### Parameters

- _Inércia do sistema motor+carga_: Inertia of the motor+load system. [Kg.m^2]
- _Resistência por fase_: Individual phase resistance. [Ohm]
- _Indutância por fase_: Individual phase inductance (minus the mutual inductance, if significant). [Henry]
- _Número de pólos_: Number of poles of the motor.
- _Constante de torque_: The motor's [Torque constant](http://en.wikipedia.org/wiki/Motor_constants#Motor_constant). [N.m/A]
- _Constante de força eletromotriz_: The motor's [Back-emf constant](http://en.wikipedia.org/wiki/Motor_constants). [V.s]
- _Constante de atrito viscoso_: Viscous friction's constant.
- _Força máxima de atrito estático_: Determines the maximum static friction torque. [N.m] 
- _Força de atrito dinâmico_: Determines the value of the dynamic friction torque. [N.m]
- _Lookup table da back-emf fase a_: A nx2 matrix which specifies the desired back-emf shape for the a phase of the motor. The first column of the matrix represents the angle in degrees (must start at 0, be monotonically incresing and end at 360); the second column is the value 'fa' for that angle, in the equation: 'ea = fa(theta)\*Ke\*Wm/2', where 'ea' is the back-emf in phase a, 'Ke' is the motor's Back-emf constant and 'Wm' is the motor's angular velocity.
- _Lookup table da back-emf fase b_: A nx2 matrix which specifies the desired back-emf shape for the b phase of the motor. The first column of the matrix represents the angle in degrees (must start at 0, be monotonically incresing and end at 360); the second column is the value 'fb' for that angle, in the equation: 'eb = fb(theta)\*Ke\*Wm/2', where 'eb' is the back-emf in phase b, 'Ke' is the motor's Back-emf constant and 'Wm' is the motor's angular velocity.
- _Lookup table da back-emf fase c_: A nx2 matrix which specifies the desired back-emf shape for the c phase of the motor. The first column of the matrix represents the angle in degrees (must start at 0, be monotonically incresing and end at 360); the second column is the value 'fc' for that angle, in the equation: 'ec = fc(theta)\*Ke\*Wm/2', where 'ec' is the back-emf in phase c, 'Ke' is the motor's Back-emf constant and 'Wm' is the motor's angular velocity.

### Inputs
- _Vab_: Voltage between phases 'a' and 'b' of the motor. [Volts]
- _Vbc_: Voltage between phases 'b' and 'c' of the motor. [Volts]
- _Tl_: Load torque applied to the shaft of the motor. [N.m]

### Outputs
- _theta_m_: Angular position of the rotor [radians]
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
  - _Torque de atrito_: Friction torque acting on the rotor due to Coulomb friction [N.m]

## Examples

### [Example 1](https://github.com/JulianoLagana/BLDC/blob/master/Examples/BLDC%20block/BLDC1.slx)
This example demonstrates how to correctly display all of the BLDC's outputs.


## Additional information
- Since the addition of Coulomb's friction (commit [46dd6e](https://github.com/NSEE/BLDC-Simulador/commit/46dd6eaf93a5b4d6249e439ccb4e3f44d516005d)), this block does not support fixed-step solvers. If a fixed-step solver is chosen, undefined behavior may occur.

- The angle convention (where the rotor is located relative to the coils a, b and c when the angular position is zero) is implicitly defined by the back-emfs. If the default trapezoidal back-emf waveform is used (instead of a user-defined one), the angle convention is that when the angular position is zero, the rotor is perpendicular to the 'a' coil, with its south pole close to the 'b' coil).

- Example of a valid back-emf lookup table parameter: `backemfa = [linspace(0,360,200)' sin(linspace(0,360,200)')];`