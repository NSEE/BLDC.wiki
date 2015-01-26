# PWM Block

## Description
This block generates a [pulse-width modulated signal](http://en.wikipedia.org/wiki/Pulse-width_modulation).

##Parameters and ports

### Parameters
`PWM Frequency`: Determines the frequency of the PWM signal in Hertz.

###Inputs
`Duty_Cycle`: Numerical value which varies from 0 to 1 and determines the percentage of time that the PWM signal will be at 1, e.g. Duty_Cycle at 0.3 means that the PWM signal will have value 1 30% percent of the time and value 0 70% of the time.

###Outputs
`PWM`: The PWM signal.

## Examples

##Additional Information
The user is responsible for specifying a sensible step size. The best results were obtained with the use of a variable step solver with zero-crossing detection turned on.