# SWYNEX Task 03 – Digital Controller Verification

A Verilog HDL project completed as part of the **SWYNEX VLSI Design Internship – Task 03**. The project implements a simple combinational digital controller and verifies its output using a testbench in Xilinx Vivado.

## Project Overview

The digital controller has four 1-bit inputs and one 1-bit output.

| Signal | Direction | Description |
|---|---|---|
| `reset` | Input | Active-high reset |
| `enable` | Input | Enables the output condition |
| `input_a` | Input | Data input A |
| `input_b` | Input | Data input B |
| `output_y` | Output | Controller output |

### Boolean Expression

```verilog
assign output_y = (~reset) & enable & input_a & input_b;
```

The output becomes HIGH only when reset is LOW and all three control/data inputs (`enable`, `input_a`, and `input_b`) are HIGH. In every other known binary input condition, the output is LOW.

## Repository Contents

| File | Purpose |
|---|---|
| `digital_controller.v` | RTL design (design under test) |
| `tb_digital_controller.v` | Verilog testbench |
| `README.md` | Project documentation |
| `.gitignore` | Ignores temporary simulator and project files |

## Testbench and Verification

The testbench applies **18 test cases** and compares the observed output against the expected result.

- **T01–T16:** Practice-data test vectors with fixed expected output values.
- **T17:** Synthetic unknown-input (`X`) simulation check.
- **T18:** Synthetic high-impedance (`Z`) simulation check.

The reported Vivado simulation result was:

| Metric | Result |
|---|---:|
| Total test cases | 18 |
| Passed | 18 |
| Failed | 0 |
| Overall status | PASS |

T17 and T18 are additional synthetic checks; they are not part of the supplied practice-data CSV. Verilog `X` and `Z` represent simulation logic states and should not be interpreted as physical voltage measurements.

## How to Run in Xilinx Vivado

1. Open Xilinx Vivado and create a new RTL project.
2. Add `digital_controller.v` to **Design Sources**.
3. Add `tb_digital_controller.v` to **Simulation Sources**.
4. Set `tb_digital_controller` as the simulation top module.
5. Select **Run Simulation → Run Behavioral Simulation**.
6. Check the Tcl Console for the individual PASS/FAIL messages and final validation summary.
7. Add `reset`, `enable`, `input_a`, `input_b`, and `output_y` to the waveform window to inspect signal behaviour.

## Tools and Technologies

- Verilog HDL
- Xilinx Vivado
- Behavioral simulation

## Scope and Limitations

- The design is a combinational RTL module.
- The testbench verifies the supplied practice cases and the two documented synthetic simulation cases.
- Verification is simulation-based; no physical FPGA board testing is claimed.

## Author

**Poldasu Govardhan Siddardha**

