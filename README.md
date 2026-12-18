# SWYNEX Task 03 — Testbench Simulation

A Verilog-based digital controller validation project prepared for the SWYNEX VLSI Design Internship Task 03.

## Design under test

The DUT is a combinational digital controller with four 1-bit inputs and one 1-bit output.

```verilog
assign output_y = (~reset) & enable & input_a & input_b;
```

The output is HIGH only when `reset=0`, `enable=1`, `input_a=1`, and `input_b=1`.

## Files

- `digital_controller.v` — synthesizable combinational RTL module.
- `tb_digital_controller.v` — testbench with 16 supplied practice-data cases and two clearly labelled synthetic checks.
- `README.md` — project overview and simulation instructions.

## Validation

The testbench contains 18 checks:
- T01–T16: supplied practice-data cases, compared against their expected output bits.
- T17: synthetic unknown-input (`X`) check.
- T18: synthetic high-impedance (`Z`) check.

The reported Vivado simulation result was 18 PASS and 0 FAIL. The two synthetic checks are not part of the supplied CSV. Verilog `X` and `Z` are simulation states, not physical voltage levels.

## Run in Xilinx Vivado

1. Add `digital_controller.v` under **Design Sources**.
2. Add `tb_digital_controller.v` under **Simulation Sources**.
3. Set `tb_digital_controller` as the simulation top.
4. Select **Run Behavioral Simulation**.
5. Review the Tcl Console for PASS/FAIL messages and the final summary.

## Assumptions and limitations

- The DUT implements the Boolean expression shown above.
- T17 and T18 are synthetic four-state simulation checks.
- No physical FPGA board testing is claimed.

## Tools

- Verilog HDL
- Xilinx Vivado behavioral simulator
