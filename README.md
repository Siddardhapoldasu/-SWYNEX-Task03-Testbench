# SWYNEX Task 03 — Testbench Simulation

A Verilog-based digital controller testbench and validation project prepared for the SWYNEX VLSI Design Internship Task 03.

## Objective

Simulate testbench cases and compare the design's observed output with expected output values.

## Design under test

The DUT is a combinational digital controller with four 1-bit inputs and one 1-bit output.

```verilog
assign output_y = (~reset) & enable & input_a & input_b;
```

The output is HIGH only when `reset=0`, `enable=1`, `input_a=1`, and `input_b=1`.

## Files

- `digital_controller.v` — synthesizable combinational RTL module used as the DUT.
- `tb_digital_controller.v` — testbench containing the supplied practice cases and two clearly labelled synthetic robustness checks.
- `README.md` — project setup, assumptions, and observed results.

## Validation

The testbench includes 18 checks:

| Test cases | Description | Data origin |
|---|---|---|
| T01–T16 | Compare DUT output with expected output values from practice data | Supplied practice data |
| T17 | Unknown input (`X`) check | Synthetic |
| T18 | High-impedance input (`Z`) check | Synthetic |

### Observed simulation result

The user-provided Vivado Tcl Console result was reported as:

- Total tests: 18
- PASS: 18
- FAIL: 0
- Overall result: PASS

The two additional cases are synthetic simulation robustness checks. The source CSV does not contain these records. Verilog `X` and `Z` are simulation states, not physical voltage levels. T18 is described as a high-impedance/invalid-input robustness check, not as a constraint explicitly defined by the supplied dataset.

## Run in Xilinx Vivado

1. Create or open a Vivado RTL project.
2. Add `digital_controller.v` under **Design Sources**.
3. Add `tb_digital_controller.v` under **Simulation Sources**.
4. Set `tb_digital_controller` as the simulation top.
5. Select **Run Behavioral Simulation**.
6. Review the Tcl Console for per-case PASS/FAIL messages and the final summary.
7. Add the relevant signals to the waveform window to inspect their transitions.

## Assumptions and limitations

- The DUT implements the Boolean expression shown above.
- The 16 supplied practice cases are represented as explicit test vectors in the testbench.
- T17 and T18 are synthetic cases used to observe Verilog four-state simulation behaviour.
- The testbench checks the DUT output against fixed expected-output bits for T01–T16; the two synthetic cases check for unknown output behaviour.
- No physical FPGA board testing is claimed.
- Screenshots of the user's Vivado Tcl Console and waveform should be added separately as visual evidence.

## Tools

- Verilog HDL
- Xilinx Vivado behavioral simulator
