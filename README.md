# Systolic-Array MLP Accelerator on Zynq-7020

[![checks](https://github.com/h23yonsei/systolic-mlp-accelerator-zynq/actions/workflows/checks.yml/badge.svg)](https://github.com/h23yonsei/systolic-mlp-accelerator-zynq/actions/workflows/checks.yml)

A neural-network accelerator in SystemVerilog for the Zynq-7020: a 16×16 systolic array runs a
four-layer int8 MLP that recognizes spoken digits (Google Speech Commands). It is the last of three
projects for EEE4473 Embedded System Lab at Yonsei University, Spring 2026. All three were built
jointly with Heewon Lee, with the work divided evenly.

- **Bit-exact in simulation:** for all 16 test clips, the output equals that of the course's NumPy
  reference byte for byte. The run takes 36,414 clock cycles, 0.36 ms at 100 MHz.
- **100 MHz:** the routed design meets timing with +0.331 ns of setup slack. It uses 31,457 LUTs
  (59%), 64 DSPs (29%) and 64 block RAMs (46%).
- **Run on a board in the course:** the submitted version predicted the same 16 digits as the
  reference. The bitstream built here has not been on a board yet.

## Projects

1. [FP32 Multiplier](01-fp32-multiplier): combinational IEEE 754 single-precision multiplier
2. [8×8 Systolic Array](02-systolic-array-8x8): weight-stationary array for matrix products
3. [MLP Accelerator](03-mlp-accelerator): RTL, testbench, block design, ARM application

## How it works

```text
     ┌───────────────────────────────────────────────────────────┐
     │     block RAM, 256 KB: weights, inputs, layer outputs     │
     └────┬──────────────────────────────────────────▲───────────┘
          │ 16×16 input tile + weight tile           │ next layer's input
          ▼                                          │
      sequencer ───► skewer ───► PE array ───► post-processor
      layer and      diagonal    16×16 PEs,    ReLU, scale, round,
      tile loops     feed        32-bit sums   saturate to int8

      after layer 4: interrupt ───► ARM core reads the result over AXI4-Lite
```

- **Output-stationary.** Inputs and weights shift through the array, while every processing element
  (PE) accumulates one output element in place. Long sums need no extra partial-sum memory.
- **Tiling.** All matrices stay in on-chip block RAM as 16×16 tiles. In layer 1 (128×768 weights),
  the PEs accumulate over 48 tile pairs for each output tile.

## Results

- **LUTs limit the array size.** Vivado built all 256 PE multipliers from LUTs, and at synthesis the
  PE array takes 29,201 of the 35,331 LUTs. The DSPs are the post-processor's 32×32 multipliers.
- **The array averages 23% of its peak,** because the sequencer loads, skews and computes one tile
  pair after the other.

The [reports](reports) are from Vivado 2022.1 for the `xc7z020clg484-1`.

## Running it

```bash
pip install -r requirements.txt
python tools/run_sims.py                                   # all checks, output in build/sim/

vivado -mode batch -nojournal -source tools/build_hw.tcl   # XSA with bitstream, reports: build/hw/
xsct tools/build_sw.tcl build/hw/mlp_accelerator.xsa       # ARM application: build/vitis/
```

The checks need Python 3. They use Vivado 2022.1 if it is on the PATH or given with
`--vivado DIR`, otherwise Icarus Verilog 12 and Verilator 5, as on GitHub. The builds need Vivado
and Vitis 2022.1. Next steps: [on the board](03-mlp-accelerator/README.md#on-the-board).

## Credits and license

The course provided the two test matrices of project 2 and these parts of project 3:

- the int8 weights, the test spectrograms and the NumPy reference with its scale factors
- the block RAM image and its generator, the block design, the button pins and the ARM application
- `mlp_axi_wrapper.v`, and a skeleton of `mlp_top.sv` with its `bram_tdp` memory and the table of
  layer sizes and addresses that `sequencer.sv` uses

The rest of project 3's RTL and its testbench were written for the project. The original work is
under the [MIT License](LICENSE). `03-mlp-accelerator/sw/` keeps Xilinx's license, and the
course-provided materials remain the course's.
