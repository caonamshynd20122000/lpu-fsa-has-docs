# LPU x FSA v2 — Hardware Architecture Specification (HAS) Progress Tracker

- **RTL Baseline**: Commit `78f3987` (*FSA v2 Stage 1+2 + 512b GEMV*, before `3118f67`)
- **Highest Rule**: Every module diagram (except `PE.sv`) is freshly redrawn from scratch in the exact `fsa_pe_architecture.svg` aesthetic (1660×960, Strict 4-Layer SVG, `#1d4ed8` / `#0f172a` / `#047857`, FF clock notches, MUX trapezoids, exact RTL wire names & arrows, `9/9` automated audit PASS + `0` overlaps) with full 8-section Vietnamese HAS documentation.
- **Progress**: **`39 / 39`** files completed (`100.0%` — Outer: `12/12`, Inner Core: `27/27` | `[v]` = Done, `[-]` = Pending)
- **Web Portal**: [index.html](index.html) | [TRM Overview](LPU_FSA_Technical_Reference_Manual.html)

---

## Part 1 — Outer-Core FSA Island (`LPU/fpga/rtl/`: 12 RTL Files)

| Status | # | Hierarchy | RTL File | Submodules Inside File | HAS Page & SVG |
|:---:|---:|---|---|---|---|
| `[v]` | 01 | L1-A1 | `axi4_cdc_32.sv` | axi4_cdc_32, cdc32_async_fifo (x5) | [HTML](has/outer/axi4_cdc_32_architecture.html) · [SVG](has/outer/axi4_cdc_32_architecture.svg) |
| `[v]` | 02 | L1-A2 | `axi_sys_demux.sv` | axi_sys_demux (1->4 MMIO Router) | [HTML](has/outer/axi_sys_demux_architecture.html) · [SVG](has/outer/axi_sys_demux_architecture.svg) |
| `[v]` | 03 | L1-A3 | `axi4_cdc_128.sv` | axi4_cdc_128, cdc128_async_fifo (x5) | [HTML](has/outer/axi4_cdc_128_architecture.html) · [SVG](has/outer/axi4_cdc_128_architecture.svg) |
| `[v]` | 04 | L1-A4 | `axi4_arb2_128.sv` | axi4_arb2_128 (Quota Arbiter) | [HTML](has/outer/axi4_arb2_128_architecture.html) · [SVG](has/outer/axi4_arb2_128_architecture.svg) |
| `[v]` | 05 | L1-A5 | `fsa_uram_scratch.sv` | fsa_uram_scratch (1.0 MiB, 32xURAM288), fsa_sram_uram_demux | [HTML](has/outer/fsa_uram_scratch_architecture.html) · [SVG](has/outer/fsa_uram_scratch_architecture.svg) |
| `[v]` | 06 | L1-B1 | `fsa_ktile_sequencer.sv` | fsa_ktile_sequencer (GEMM K-Tile & M-Trim) | [HTML](has/outer/fsa_ktile_sequencer_architecture.html) · [SVG](has/outer/fsa_ktile_sequencer_architecture.svg) |
| `[v]` | 07 | L1-B2 | `fsa_attn_sequencer.sv` | fsa_attn_sequencer (1-Tile & 2-Tile FA2) | [HTML](has/outer/fsa_attn_sequencer_architecture.html) · [SVG](has/outer/fsa_attn_sequencer_architecture.svg) |
| `[v]` | 08 | L1-D1 | `fsa_wide_dma.sv` | fsa_wide_dma, fsa_ch_demux64 (x8), fsa_mux2to1_128 (x4), fsa_sram_bridge | [HTML](has/outer/fsa_wide_dma_architecture.html) · [SVG](has/outer/fsa_wide_dma_architecture.svg) |
| `[v]` | 09 | L1-D2 | `fsa_store_stream_tap.sv` | fsa_store_stream_tap (32 KB BRAM Write-Intercept) | [HTML](has/outer/fsa_store_stream_tap_architecture.html) · [SVG](has/outer/fsa_store_stream_tap_architecture.svg) |
| `[v]` | 10 | L1-D3 | `fsa_epilogue_engine.sv` | fsa_epilogue_engine, fsa_fp32_fma (x4), fsa_fp32_i32_cast (x4), GELU LUT | [HTML](has/outer/fsa_epilogue_engine_architecture.html) · [SVG](has/outer/fsa_epilogue_engine_architecture.svg) |
| `[v]` | 11 | L1-E1 | `fsa_gemv_engine.sv` | fsa_gemv_engine (512b DDR4 + 64-MAC/cyc + DBUF) | [HTML](has/outer/fsa_gemv_engine_architecture.html) · [SVG](has/outer/fsa_gemv_engine_architecture.svg) |
| `[v]` | 12 | L1-E2 | `fsa_uram_wcache.sv` | fsa_uram_wcache (27.0 MiB, 864xURAM288, 1x512b) | [HTML](has/outer/fsa_uram_wcache_architecture.html) · [SVG](has/outer/fsa_uram_wcache_architecture.svg) |

---

## Part 2 — Inner-Core `AXI4FSA` (`LPU/hdl/verilog/fsa/`: 26 Core Logic Files + `CMP[0..31]`)

### 2A. Top-Level Wrapper & Frontend / Synchronization (L1–L3)

| Status | # | Hierarchy | RTL File | Role & Submodules | HAS Page & SVG |
|:---:|---:|---|---|---|---|
| `[v]` | 13 | L1-C1 | `AXI4FSA.sv` | Top-level AXI4-Lite/MMIO wrapper integrating Frontend, DMA, FSA & 8x PerfCnt | [HTML](has/core/axi4fsa_architecture.html) · [SVG](has/core/axi4fsa_architecture.svg) |
| `[v]` | 14 | L2-C1.1 | `Decoder.sv` | 96-bit Matrix, 128-bit DMA & 32-bit Fence instruction decoder | [HTML](has/core/decoder_architecture.html) · [SVG](has/core/decoder_architecture.svg) |
| `[v]` | 15 | L3 | `InstructionMerger.sv` | 32-bit AXI4 raw word packer (3w) -> 96-bit MatrixInstruction | [HTML](has/core/instruction_merger_architecture.html) · [SVG](has/core/instruction_merger_architecture.svg) |
| `[v]` | 16 | L3 | `InstructionMerger_1.sv` | 32-bit AXI4 raw word packer (4w) -> 128-bit DMAInstruction | [HTML](has/core/instruction_merger_1_architecture.html) · [SVG](has/core/instruction_merger_1_architecture.svg) |
| `[v]` | 17 | L2-C1.1 | `Semaphores.sv` | 32-entry 3-bit hardware acquire/release scoreboard (3x Acq + 3x Rel) | [HTML](has/core/semaphores_architecture.html) · [SVG](has/core/semaphores_architecture.svg) |

### 2B. Core DMA Subsystem (L2–L3)

| Status | # | Hierarchy | RTL File | Role & Submodules | HAS Page & SVG |
|:---:|---:|---|---|---|---|
| `[v]` | 18 | L2-C1.2 | `DMA.sv` | Top-level 8-channel 64-bit AXI4 DMA (Partitioner + LoadQ x8 + StoreQ x8) | [HTML](has/core/dma_architecture.html) · [SVG](has/core/dma_architecture.svg) |
| `[v]` | 19 | L3 | `RequestPartitioner.sv` | 2D tile address/stride splitter across 8 parallel DMA channels | [HTML](has/core/request_partitioner_architecture.html) · [SVG](has/core/request_partitioner_architecture.svg) |
| `[v]` | 20 | L3 | `LoadQueue.sv` | Per-channel AXI4 read engine -> ScratchPadSRAM narrowWrite (x8) | [HTML](has/core/load_queue_architecture.html) · [SVG](has/core/load_queue_architecture.svg) |
| `[v]` | 21 | L3 | `StoreQueue.sv` | Per-channel AccumulationSRAM narrowRead -> AXI4 write engine (x8) | [HTML](has/core/store_queue_architecture.html) · [SVG](has/core/store_queue_architecture.svg) |

### 2C. FSA Compute Datapath, Control & On-Core SRAM (L2–L3)

| Status | # | Hierarchy | RTL File | Role & Submodules | HAS Page & SVG |
|:---:|---:|---|---|---|---|
| `[v]` | 22 | L2-C1.3 | `FSA.sv` | Compute datapath top (Controller, Delayers, SA, Accumulator, SRAMs) | [HTML](has/core/fsa_core_architecture.html) · [SVG](has/core/fsa_core_architecture.svg) |
| `[v]` | 23 | L3-1 | `MatrixEngineController.sv` | Dispatches 17 MxFunc ops across 8 MatrixControlFSM + Arbiter8_Semaphore | [HTML](has/core/matrix_engine_controller_architecture.html) · [SVG](has/core/matrix_engine_controller_architecture.svg) |
| `[v]` | 24 | L3-1 | `MatrixControlFSM.sv` | Per-slot wavefront generator emitting 13-bit PECtrl & schedules (x8) | [HTML](has/core/matrix_control_fsm_architecture.html) · [SVG](has/core/matrix_control_fsm_architecture.svg) |
| `[v]` | 25 | L3-2 | `InputDelayer.sv` | 32-lane INT8 triangular skew buffer (inputDelayer A + wInputDelayer W) | [HTML](has/core/input_delayer_architecture.html) · [SVG](has/core/input_delayer_architecture.svg) |
| `[v]` | 26 | L3-2 | `InputDelayer_2.sv` | 32-lane INT32 triangular skew/deskew engine inside OutputDelayer | [HTML](has/core/input_delayer_2_architecture.html) · [SVG](has/core/input_delayer_2_architecture.svg) |
| `[v]` | 27 | L3-2 | `OutputDelayer.sv` | 32-lane INT32 bottom-of-array deskew wrapper (rev_in=1, rev_out=1) | [HTML](has/core/output_delayer_architecture.html) · [SVG](has/core/output_delayer_architecture.svg) |
| `[v]` | 28 | L3-3 | `ScratchPadSRAM.sv` | 8 KB (256x32B) 4-bank x 4-subbank SRAM (splitHalfRead, 2 fullRead + 8 narrowWrite) | [HTML](has/core/scratchpad_sram_architecture.html) · [SVG](has/core/scratchpad_sram_architecture.svg) |
| `[v]` | 29 | L3-4 | `AccumulationSRAM.sv` | 16 KB 2-bank x 16-subbank INT32 Accumulator SRAM | [HTML](has/core/accumulation_sram_architecture.html) · [SVG](has/core/accumulation_sram_architecture.svg) |

### 2D. Systolic Array, PE, Top CMP & Accumulator Leaf Units (L3 / Leaf)

| Status | # | Hierarchy | RTL File | Role & Submodules | HAS Page & SVG |
|:---:|---:|---|---|---|---|
| `[v]` | 30 | L3-5 | `SystolicArray.sv` | 32x32 bidirectional array (1,024x PE + 32x CMP, pipe_no_reset grid) | [HTML](has/core/systolic_array_architecture.html) · [SVG](has/core/systolic_array_architecture.svg) |
| `[v]` | 31 | Leaf | `PE.sv` | Processing Element (shadow weight swap, 2-way vertical, 13-bit PECtrl, x1,024) | [HTML](has/core/fsa_pe_architecture.html) · [SVG](has/core/fsa_pe_architecture.svg) |
| `[v]` | 32 | Leaf | `Int8MacUnit.sv` | PE arithmetic wrapper connecting PE operands & opcodes to Int8MacCoreBB | [HTML](has/core/int8_mac_unit_architecture.html) · [SVG](has/core/int8_mac_unit_architecture.svg) |
| `[v]` | 33 | Leaf | `Int8MacCoreBB.sv` | DSP48E2 INT8 MAC + 1-cycle in-PE INT8 EXP2 blackbox core | [HTML](has/core/int8_mac_core_bb_architecture.html) · [SVG](has/core/int8_mac_core_bb_architecture.svg) |
| `[v]` | 34 | Leaf | `CMP.sv` (`CMP..CMP_31`) | Top-of-array 32-lane row-max tracker & oldMax-newMax emitter (CMP..CMP_31, x32) | [HTML](has/core/cmp_architecture.html) · [SVG](has/core/cmp_architecture.svg) |
| `[v]` | 35 | Leaf | `Int32CmpUnit.sv` | Signed INT32 comparator & 2's complement subtractor primitive inside CMP | [HTML](has/core/int32_cmp_unit_architecture.html) · [SVG](has/core/int32_cmp_unit_architecture.svg) |
| `[v]` | 36 | L3-6 | `Accumulator.sv` | 32-column online FlashAttention-2 rescale, LSE norm & AccSRAM RMW controller | [HTML](has/core/accumulator_architecture.html) · [SVG](has/core/accumulator_architecture.svg) |
| `[v]` | 37 | Leaf | `Int32AccUnit.sv` | Per-column accumulator wrapper combining Int32AccCoreBB + RecipRom4096x25 (x32) | [HTML](has/core/int32_acc_unit_architecture.html) · [SVG](has/core/int32_acc_unit_architecture.svg) |
| `[v]` | 38 | Leaf | `Int32AccCoreBB.sv` | 2-stage 4-parallel-DSP48E2 scale multiplier + 0-adder PWL 2^x | [HTML](has/core/int32_acc_core_bb_architecture.html) · [SVG](has/core/int32_acc_core_bb_architecture.svg) |
| `[v]` | 39 | Leaf | `RecipRom4096x25.sv` | 2-cycle pipelined 4096x25-bit BRAM reciprocal LUT for LSE normalization | [HTML](has/core/recip_rom_4096x25_architecture.html) · [SVG](has/core/recip_rom_4096x25_architecture.svg) |

---

*Auto-updated & pushed to `gh-pages` as each verified HAS batch completes.*
