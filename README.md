<h1 align="center">Daniel Duanliang Wang</h1>

<p align="center">
Mixed-signal IC design · B.S. EE, NYCU 2026
</p>

<br>

I'm interested in how to split the work between analog circuits and digital logic, and in digital techniques that correct analog non-idealities.

### Analog

**Bandgap reference with a custom error amplifier**<br>
<sub>24 ppm/°C from −40 to 120 °C across five corners · 84 dB folded-cascode op-amp · TSRI 0.18 µm</sub>

### Digital

**Motion vector difference matching accelerator** · [code](https://github.com/danielwang890/iclab-2025/tree/main/MVDM)<br>
<sub>RTL to GDSII · multiplier-free 6-tap FIR, Hadamard SATD · 4.8 ns gate-level, 11.6 ns post-layout</sub>

**Transformer attention accelerator** · [code](https://github.com/danielwang890/transformer-attention-accelerator)<br>
<sub>5-stage, 8-multiplier array shared by four matrix products · 5.0 ns, 4.80 mm²</sub>

**16-bit RISC CPU** · [code](https://github.com/danielwang890/iclab-2025/tree/main/RISC_CPU)<br>
<sub>instruction and data caches in one SRAM, refilled over AXI4 bursts</sub>

**128-point NTT across three clock domains** · [code](https://github.com/danielwang890/iclab-2025/tree/main/NTT)<br>
<sub>Montgomery butterfly · handshake and async-FIFO crossings · JasperGold CDC</sub>

**FP32 CNN inference engine** · [code](https://github.com/danielwang890/iclab-2025/tree/main/CNN)<br>
<sub>convolution to softmax on one shared set of floating-point units</sub>

**SystemVerilog verification testbench** · [code](https://github.com/danielwang890/iclab-2025/tree/main/SV_Testbench)<br>
<sub>golden model · 26 SVA assertions · 100% functional coverage</sub>

**tANS entropy encoder** · [code](https://github.com/danielwang890/tans-encoder)<br>
<sub>ASIC rebuild of two published FPGA encoders, 2× throughput up to 32 symbols · Python models and table generators</sub>

<br>

<p align="center"><sub>Virtuoso · Spectre · HSPICE · Verilog / SystemVerilog · Design Compiler · PrimeTime · Innovus · JasperGold · Python</sub></p>
