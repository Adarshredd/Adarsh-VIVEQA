# Adarsh-VIVEQA
A structured collection of FPGA Design and Verification coursework, including Verilog HDL designs, testbenches, simulations, assignments, and technical notes developed during VIVEQA training.


## Start here: 4-bit up/down counter

The [Verilog design](day_08/codes/updn_ctr.v) implements synchronous reset, parallel load, and up/down counting. Its [testbench](day_08/tb/updn_ctr_tb.v) drives reset, changes the count direction, and loads a value.

With Icarus Verilog installed, run these commands from the repository root:

```sh
iverilog -g2012 -s updn_ctr_tb -o updn_ctr_sim day_08/codes/updn_ctr.v day_08/tb/updn_ctr_tb.v
vvp updn_ctr_sim
```

The current testbench runs silently: it does not print a pass/fail result or generate a waveform. A useful next verification step is to add checks for rollover in both directions and confirm that reset takes priority over load.
