# FGMT RV32IM + Multi-Standard PQC SoC (VVITU)

Public documentation and silicon-verified benchmark artifacts for the **EEMBC CoreMark Benchmark ID `13802`** submission.

- **Device Vendor / Organization:** Vasireddy Venkatadri International Technological University (VVITU), Guntur, Andhra Pradesh, India ([https://www.vvitu.ac.in/](https://www.vvitu.ac.in/))
- **Processor:** Custom synthesizable Dual-Issue FGMT RISC-V (`RV32IM` + `Zicsr` + M/S/U privilege modes + `Sv32` MMU) with an integrated 4-PE multi-standard Post-Quantum Cryptography (NTT/INTT/PWM) accelerator
- **Prototyping Platform:** Digilent Basys 3 (`xc7a35tcpg236-1`, AMD/Xilinx Artix-7 FPGA) @ **50.0 MHz**
- **Operating System:** Bare-metal (no OS)
- **Compiler:** GCC 13.4.0 (`-O3 -funroll-loops -falign-functions=8 -march=rv32im_zicsr -mabi=ilp32`)
- **Memory:** 128 KB unified dual-bank BRAM (`RAMB36E1`), stack allocation

## Documentation

- **Technical Datasheet (11 pages, Doc ID `VVIT-PQC-DS-001`, Rev 1.0):** [`docs/fgmt-rv32im-pqc-datasheet.pdf`](docs/fgmt-rv32im-pqc-datasheet.pdf)

## Verified Silicon Results (Unified Checkpoint `v5_routed.dcp` @ 50.0 MHz)

| Run | Mode / Workload | Score / Result | Raw Log |
|---|---|---|---|
| **CoreMark 1.0 (Performance)** | `2:FGMT`, 2×2000 iter, `STACK` | **191.694 CoreMark** (`3.834 CM/MHz`, `1,043,331,426` ticks) | [`logs/r3_perf_50_v5_uart.log`](logs/r3_perf_50_v5_uart.log) |
| **CoreMark 1.0 (Validation)** | `2:FGMT`, 2×2000 iter, `STACK` | **191.573 CoreMark** (`3.831 CM/MHz`, `1,043,986,046` ticks) | [`logs/r3_val_50_v5_uart.log`](logs/r3_val_50_v5_uart.log) |
| **PQC Self-Test & FGMT A/B** | ML-KEM (Kyber-256), ML-DSA (Dilithium-256), FN-DSA (Falcon-512) | **9/9 NIST vectors bit-exact**, `CT: PASS`, **2.25×** 2-hart speedup | [`logs/pqc_selftest_50_v5_uart.log`](logs/pqc_selftest_50_v5_uart.log) |

Full archive manifest and checksums: [`logs/MANIFEST.md`](logs/MANIFEST.md) · [`logs/SHA256SUMS.txt`](logs/SHA256SUMS.txt)

## Honest Scope Note

This repository hosts the public technical datasheet and raw FPGA verification logs referenced by EEMBC Benchmark ID `13802`. The hardware PQC coprocessor accelerates the core lattice polynomial kernels (**NTT, INTT, and pointwise multiplication**) across Kyber-256, Dilithium-256, and Falcon-512; full protocol wrappers (TRNG, SHA-3/SHAKE/Keccak, sampling) run in software above the accelerator.
