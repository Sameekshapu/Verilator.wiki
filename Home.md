Welcome to the Verilator wiki!!

## What is Verilator?
VErilator is a open source tool which converts verilog(hardware description language) to a cycle-accurate behavioral model in C++ or System C.  


## How does Verilator works? 
1. Accepts Verilog or SystemVerilog
2. Performs lint code-quality checks
3. Compiles into multithreaded C++, or SystemC
4. Creates XML to front-end your own tools.

Verilator is invoked with parameters similar to GCC or Synopsys's VCS.

It "Verilates" the specified Verilog or SystemVerilog code by reading it, performing lint checks, and optionally inserting assertion checks and coverage-analysis points. 



It outputs single- or multithreaded .cpp and .h files, the "Verilated" code.
 ##
Performance Comparision of Verilator with other simulators

Verilator does not directly translate Verilog HDL to C++ or SystemC. Rather, Verilator compiles your code into a much faster optimized and optionally thread-partitioned model, which is in turn wrapped inside a C++/SystemC module. 

The results are a compiled Verilog model that executes even on a single-thread over 10x faster than standalone SystemC, and on a single thread is about 100 times faster than interpreted Verilog simulators.

Verilator has typically similar or better performance versus the closed-source Verilog simulators (e.g., Carbon Design Systems Carbonator, Modelsim/Questa, Cadence Incisive/NC-Verilog, Synopsys VCS, VTOC, and Pragmatic CVer/CVC), but, Verilator is open-sourced, so you can spend on computes rather than licenses. Thus, Verilator gives you the best simulation cycles/dollar.

## Where Verilators are used ?

* Wide industry and academic deployment
* Out-of-the-box support from Arm and RISC-V vendor IP

Note:
 	
Community Driven & Openly Licensed

Guided by the CHIPS Alliance and Linux Foundation








![image](https://github.com/Sameekshapu/Verilator/assets/109358747/2260b038-b8cf-4037-ae0d-a536e6622a73)


## Verilator example with detailed steps

## Steps to be followed for running SV design code and Testbench in Verilator

# Step 1
 
SV design code and testbench code is written in Verilator

Simple addition is taken as an example

![Screenshot from 2024-01-11 11-44-46](https://github.com/Sameekshapu/Verilator/assets/109358747/29de13c6-f209-42d1-918f-15b0d60d91a2)

![Screenshot from 2024-01-11 11-45-04](https://github.com/Sameekshapu/Verilator/assets/109358747/c5d4114d-1a6d-4470-b51e-0cf0a5c33a96)

# Step 2

To run the above testbench follow the two below commands

Command 1:
