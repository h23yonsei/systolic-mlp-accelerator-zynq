# 8×8 Systolic Array

A weight-stationary systolic array for matrix multiplication in SystemVerilog. Each of the 64
processing elements (PEs) keeps one weight. Data and weights are signed 8-bit, sums 18-bit.

```text
             win_in[0]  win_in[1]         win_in[7]     weights move down
                 |          |                 |
din_in[0] ->  [PE00] -> [PE01] -> ... ->  [PE07]
din_in[1] ->  [PE10] -> [PE11] -> ... ->  [PE17]        data moves right
   ...          ...        ...               ...
din_in[7] ->  [PE70] -> [PE71] -> ... ->  [PE77]
                 |          |                 |
             acc_out[0] acc_out[1]  ...   acc_out[7]    partial sums move down
```

1. The weights enter from the top, one array row per clock, last row first. `save_weight` is raised
   with the final row; PE (i, j) then latches `weight[j][i]` and keeps it until the next reset.
2. The inputs enter from the left, row i delayed by i clocks.
3. Column j outputs Σᵢ `input[i][c]` · `weight[j][i]` for c = 0…7 on consecutive clocks, the first
   one 7 + j clocks after row 0 samples its first input.

The [testbench](tb/tb_systolic_array_8x8.sv) multiplies the two matrices in `vectors/` and checks
all 64 outputs, each on its clock. All of them match. Only one sum would overflow 18 bits, eight
products of (−128) × (−128), and the test does not include it.
