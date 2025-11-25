# CORDIC
## Input/Output
- In: 16-bit fixed-point Angle theta, in terms of pi, restricted to quadrant 1
> 0.000.0000.0000.0000
> 1 bit int, 15-bit fractional
- In: Sin, Cos
- Out: Value for operation(angle)
## Given Constants
- Increment angle phi LUT for all phi_i = (arctan(1/2^i) for 0<=i<16)
- k = product of all cos(phi_i) for 0<=i<16
> k is the scaling factor used in final multiplication
- pi?
## State Machine
### Initial values & first state:
- x_0: 1
- y_0: 0
- z_0 (residual angle between arctan(y_i/x_i) and input theta): theta
- find z_1 = z_0 + phi_0
- find x_1
- find y_1

## FFT
- 