This presentation details a signal-processing project that designs and evaluates a **first-order Linear Time-Invariant (LTI) digital low-pass filter** to smooth noisy Internet of Things (IoT) temperature sensor data for smart HVAC systems.

The presentation covers the following core phases:

Raw Signal Analysis & Transformations:** Examines discrete-time indoor temperature logs containing high-frequency "jitter," and demonstrates basic signal operations including time shifting, time reversal, and amplitude scaling (converting Celsius to Fahrenheit).
LTI Filter Design & Properties:** Defines the recursive smoothing filter using a first-order difference equation and derives its impulse response. It mathematically proves that the filter is causal, linear, and bounded-input bounded-output (BIBO) stable.
Mathematical Verification:** Validates the system's behavior through step-by-step manual convolution, Z-transform derivation, and pole-zero analysis with its Region of Convergence (ROC), confirming both stability and invertibility.
Results & Impact:** Demonstrates that filtering effectively attenuates rapid sensor fluctuations, producing a clean temperature trend that prevents erratic HVAC cycling and improves smart-room energy efficiency.
