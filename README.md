Serialiser/Deserialiser (SerDes) interfaces are essential for high-speed data 
transfer in modern systems. As data rates increase, impairments such as 
inter-symbol interference (ISI) and jitter can degrade signal integrity and 
increase bit error rates. Adaptive equalisation, used in the digital signal 
processing of SerDes receivers, helps mitigate these issues by compensating for 
channel distortion, particularly in defence radar systems. This work details the 
design and implementation of a digital SerDes architecture. A behavioral model 
was created in MATLAB/Simulink to assess convergence, ISI suppression, and 
bit error rate (BER) performance. The architecture was realized in synthesizable 
RTL Verilog and validated through simulation in Xilinx Vivado. Functional 
testing of the integrated design was performed on a Digilent Nexys A7-100T 
FPGA, using the Analog Discovery 2 for real-time signal analysis. The design 
underwent a full RTL-to-GDS-II process with Cadence, achieving a validated 
layout with confirmed timing, power, and area metrics. This implementation 
showcases a comprehensive SerDes design methodology, providing a 
foundation for adaptive equalisation in high-speed defence communications.
