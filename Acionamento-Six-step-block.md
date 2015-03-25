# BLDC (block commutation) block

## Description
Implements the algorithm for [block-commutation](https://www.youtube.com/watch?v=Xlc6Y6wo9is) (also known as six-step commutation) of the BLDC.

## Parameters and ports

### Parameters
- _Número de pólos do motor_: Number of poles of the motor.

### Inputs
- _V_: Voltage to be applied at each phase when it is commutated, e.g. for a 12V motor, this should be 12,0 for full-speed rotation.
- _theta_m_: Angular position of the rotor. [radians]

### Outputs
- Va: Voltage to be applied to the motor's phase 'a'. [V]
- Vb: Voltage to be applied to the motor's phase 'b'. [V]
- Vc: Voltage to be applied to the motor's phase 'c'. [V]
- Hall: 3x1 vector with the logical values of each hall sensor.
  - hall1: active between 300 and 120 degrees
  - hall2: active between 60 and 240 degrees
  - hall3: active between 180 and 360 degrees


## Examples

### [Example 1](https://github.com/NSEE/BLDC/blob/master/Examples/Acionamento_six_step%20block/acionamento_six_step1.slx)
This example demonstrates how to correctly commutate a BLDC using this block and display all the internal variables.

## Additional information