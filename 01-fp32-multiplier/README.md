# FP32 Multiplier

A combinational IEEE 754 single-precision multiplier in Verilog
([`rtl/fp32_multiplier.v`](rtl/fp32_multiplier.v)).

- The 48-bit mantissa product is normalized and rounded to nearest, ties to even.
- NaN, infinity and overflow follow IEEE 754.
- Subnormals are not supported: a subnormal operand is read as zero, and a product that is below
  the normal range after rounding becomes a signed zero.

The [testbench](tb/tb_fp32_multiplier.sv) compares 3,542 products bit for bit (any NaN matches any
NaN) with a [reference model](reference/fp32_reference.py), which is itself checked against NumPy
for normal operands. All of them match. The operands are 42 hand-picked pairs and 3,500 random ones,
1,000 of them chosen so that most products underflow or overflow.
