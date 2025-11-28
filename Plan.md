# CORDIC
## Input/Output
- In: 16-bit fixed-point Angle theta, in terms of pi, restricted to quadrant 1

> 00.0000.0000.0000.00  ***********************
> 1 bit sign, 1 bit int, 14-bit fractional  // changed to include sign bit, so input matches residual angle z format to make computation easier
- In: 1-bit code for Sin, Cos
- Out: Value for operation(angle)
## Given Constants
- Increment angle phi LUT for all phi_i = (arctan(1/2^i) for 0<=i<8) // changed from 16 precision because 16 is lowk overkill for our case, and decimal to binary converters shit themselves when dealing with values smaller than ~.01
- k = product of all cos(phi_i) for 0<=i<8
> k is the scaling factor used in final multiplication applied to x_f and y_f
- pi?
## State Machine
### Initial values & first state:
- x_0: 1
- y_0: 0
- z_0 (residual angle between arctan(y_i/x_i) and input theta): theta
- find x_1 = x_0 - (y_0 >> 1)
- find y_1 = y_0 + (x_0 >> 1)
- find z_1 = z_0 + phi_0
### Next (recursive) state
- must check sign of (theta - z_i)
> if +, x_i+1 = x_i - (y_i >> 1), y_i+1 = y_i + (x_i >> 1), z_i+1 = z_i + phi_i

> if -, x_i+1 = x_i + (y_i >> 1), y_i+1 = y_i - (x_i >> 1), z_i+1 = z_i - phi_i
## FFT
- 