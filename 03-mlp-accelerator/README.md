# MLP Accelerator

Classifies the 16 audio clips stored in its block RAM as spoken digits from one to nine. The
[main README](../README.md) explains the architecture and shows the results.

```text
Input (16×768) → W1 (128×768) → W2 (128×128) → W3 (128×128) → W4 (16×128) → Output (16×16)
```

Columns 0–8 of the output are the scores of the nine digits. [`tb_mlp_top`](tb/tb_mlp_top.sv) runs
all four layers and compares the 256 output bytes and the 16 predictions with the NumPy reference.
Accuracy is not measured, because the true labels of the clips were not published. The test covers
neither the AXI bus nor the ARM application.

## On the board

1. Build the application for the committed bitstream (`mlp_accelerator.xsa`) with
   `xsct tools/build_sw.tcl`, or build both as the main README shows.
2. Program the board, run `mlp_app.elf` from the Vitis IDE and open a UART terminal at 115200 baud.
3. Press S2 to start a run. The application prints the 16 predictions. S1 resets the accelerator.

The button pins in `constraints/` are those of the lab's board, an RPS-Z7020-TK. The buttons have no
synchronizer or debouncer, and S2 no edge detector: the run repeats while it is held.
