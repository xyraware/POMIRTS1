# Motor speed control in a cyclic PLC task

This B&R Automation Studio coursework models two motors in C. The cyclic task applies a PI speed controller to one model and a feedforward command to the second. Open `Lab1_v1.apj` in a compatible Automation Studio installation to inspect the project.

## Trace the calculation

- `Logical/Program/Main.c` configures the model for a 0.01 s time step, requests a 70 rpm pulse during cycles 500–1000 and converts rpm to rad/s.
- `Logical/Libraries/Library/FB_Integrator.c` updates the stored integral at each call.
- `FB_Regulator.c` combines proportional and integral terms and limits the command magnitude to 24. At saturation it adjusts the integrator output, while the integrator keeps a separate state. Verify recovery from saturation before claiming anti-windup performance.
- `FB_Motor.c` advances the motor model.

The project contains vendor-specific headers and configuration. No hardware run, commissioning result or measured settling time is documented here.
