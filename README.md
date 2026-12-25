# Task 01 - Specify Logic

**Program:** VLSI Design Internship, Swynex Technologies (Curriculum V2, project-based learning)
**Project:** Digital controller (simulated)
**Data:** All inputs are synthetic practice data. No credentials, personal data or real systems are used.

## 1. Objective
Specify the logic of a small digital controller by writing its truth table and its clock/reset assumptions, then validate the result with at least three test cases.

## 2. Folder contents

| File | Purpose |
|---|---|
| `Task01_Specify_Logic_Report.pdf` | Full report: assumptions, truth table, validation, limitations |
| `truth_table.csv` | Final 16-row truth table (required deliverable) |
| `practice-data-original.csv` | Original input, kept unchanged |
| `working-output.csv` | Working copy with computed output and MATCH/MISMATCH per row |
| `validation-template-filled.csv` | Validation cases T01 to T03 (expected, observed, pass/fail, evidence) |
| `test_log.txt` | Evidence log from the Python check |
| `verilog/digital_controller.v` | Verilog-2001 design |
| `verilog/tb_digital_controller.v` | Self-checking testbench |
| `verilog/sim_log.txt`, `verilog/*.vcd` | Simulation log and waveform (evidence) |
| `rtl/*.sv` | Same design and testbench in SystemVerilog |

## 3. Inputs and fields
`practice-data.csv` has 16 records and 6 fields: `case_id` (text, e.g. T01), `reset`, `enable`, `input_a`, `input_b` (each 0 or 1) and `expected_output` (0 or 1). The 16 rows cover every combination of the four inputs.

## 4. Assumptions
- Single clock; inputs are sampled on the rising edge.
- Reset is **active-high** and **synchronous**.
- Reset has **priority** over enable, input_a and input_b.
- The output is registered and updates on the clock edge after the inputs are sampled.
- Every input must be exactly 0 or 1. A blank (missing) value or any other value is invalid and is never silently replaced.
- The dataset has no clock column, so each row is treated as the value sampled at one rising edge.

## 5. Derived logic
In the 16 practice cases, the expected output is 1 only for case T08, where reset is 0 and enable, input_a and input_b are all 1. In every other case the expected output is 0, including all cases with reset set to 1. The logic is therefore: the output is high only when reset is low and enable, input_a and input_b are all high. As an equation: `output = (NOT reset) AND enable AND input_a AND input_b`. Reset overrides all other inputs. The full 16-row table is in `truth_table.csv`.

## 6. Workflow (original to output)
1. Keep `practice-data-original.csv` untouched.
2. Save a working copy and document the assumptions.
3. Derive the equation from the expected_output column.
4. Compute all 16 rows and compare with expected_output (`working-output.csv`).
5. Run validation cases T01 to T03 and record expected versus observed.
6. Write the RTL and testbench, simulate, and save the logs and waveform.

## 7. Validation results
Three validation cases were run, and each one passed. T01 (normal input 0,1,1,1) was expected to give output 1 and gave 1. T02 (missing input, with input_b blank or `x`) was expected to be flagged as invalid, with `x` in hardware and never silently replaced by 0, and it behaved that way. T03 (constraint violation) was expected to be rejected or resolved by the documented priority: input_a=2 was flagged invalid in the Python check, and enable=1 with reset=1 gave output 0 in the Verilog testbench because reset wins. In addition, all 16 practice rows matched expected_output in the Python check (`test_log.txt`), and the Verilog simulation ran 19 checks with 0 errors (`verilog/sim_log.txt`).

## 8. How to reproduce
Requires Icarus Verilog (or any Verilog simulator) and optionally GTKWave.

```
cd verilog
iverilog -o sim digital_controller.v tb_digital_controller.v
vvp sim
gtkwave tb_digital_controller.vcd
```

For the SystemVerilog version, run `iverilog -g2012 -o sim digital_controller.sv tb_digital_controller.sv` inside `rtl/`.

## 9. Tools
Python 3 (csv module), Icarus Verilog, GTKWave, a spreadsheet viewer.

## 10. Limitations
- The dataset has no timing information, so synchronous reset and the registered output are assumptions, not verified from data.
- Validation uses a software model and RTL simulation only. There is no synthesis, timing analysis or hardware test.
- `practice-data-original.csv` was transcribed from a screenshot; compare it with the originally supplied file.
- A 1-bit signal in hardware cannot hold a value such as 2, so the "invalid value" test applies to the CSV/Python check, and the Verilog test uses a reset/enable conflict instead.
- The T03 case differs between the Python check and the Verilog testbench; both are documented above.

