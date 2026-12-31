# Verified 50.0 MHz Unified SoC Archive (`archive_final_50mhz_pqc_verified`)

- **Target Board / Device:** Digilent Basys 3 (`xc7a35tcpg236-1`)
- **Design:** Dual-Issue FGMT RV32IM + `Zicsr` + `Sv32` MMU + 4-PE Multi-Standard PQC SoC (ML-KEM / Kyber, ML-DSA / Dilithium, FN-DSA / Falcon-512)
- **Single Unified Checkpoint:** `v5_routed.dcp` (ALL 4 bitstreams below are identical hardware netlist/placement/routing, differing ONLY in BRAM `INIT_*` firmware contents!)
- **Top-Level Used:** `scripts/fpga_verified_top.v` (NOTE: legacy `rtl/fpga_top.v` was NOT overwritten; `fpga_verified_top.v` drives a 15-bit LED vector zero-extended at `led[15]`)
- **Tool Version:** Vivado v2026.1 (64-bit, Build 6511674)

---

## 1. Real Basys 3 Silicon Results (Single `v5_routed.dcp` @ `50.0 MHz`, `COM4 @ 115200`)

| Bitstream | Firmware | Result | Raw UART Log |
|---|---|---|---|
| `pqc_probe_50_v5.bit` | PQC Silicon Diagnostic Probe | **7/7 PASS (`256/256` on all checks)** — `ECHO_BEFORE_FLUSH`, `ECHO_AFTER_FLUSH`, `ECHO_BOTH_B`, `KYB_PWM_RAW`, `KYB_PWM_FLUSH`, `ZERO_x_ONE_PWM`, `TWO_x_THREE_PWM` | `pqc_probe_50_v5_uart.log` |
| `pqc_selftest_50_v5.bit` | NIST PQC Self-Test + 2-Hart FGMT A/B | **ALL 9/9 NIST VECTORS BIT-EXACT + `CT: PASS` + `2.25x` Speedup + `CHECKSUM MATCH: PASS`** (`pqc=0x00000a7f`, `hash=0x92211832`) | `pqc_selftest_50_v5_uart.log` |
| `r3_perf_50_v5.bit` | CoreMark 1.0 (`PERFORMANCE`, 2×2000 iter) | **`191.694`** / **`3.834 CM/MHz`** / `agg_IPC=1.080` / `Total ticks=1,043,331,426` / CRCs `0xe714/0x1fd7/0x8e3a/0x4983` | `r3_perf_50_v5_uart.log` |
| `r3_val_50_v5.bit` | CoreMark 1.0 (`VALIDATION`, 2×2000 iter) | **`191.573`** / **`3.831 CM/MHz`** / `agg_IPC=1.080` / `Total ticks=1,043,986,046` / CRCs `0xe3c1/0x0747/0x8d84/0x0cac` | `r3_val_50_v5_uart.log` |

### Exact PQC Cycle Counts (`pqc_selftest_50_v5_uart.log`)
- **ML-KEM / Kyber-256 (`q=3329`, `N=256`):** `KYB_NTT 256/256`, `KYB_RT 256/256`, `KYB_PWM 256/256` | `NTT=262 (zero=262) INTT=331 PWM=72 | CT: PASS`
- **ML-DSA / Dilithium-256 (`q=8380417`, `N=256`):** `DIL_NTT_A 256/256`, `DIL_NTT_B 256/256`, `DIL_MUL 256/256` | `NTT=299 (zero=299) INTT=368 PWM=72 | CT: PASS`
- **FN-DSA / Falcon-512 (`q=12289`, `N=512`):** `FAL_NTT_A 512/512`, `FAL_NTT_B 512/512`, `FAL_MUL 512/512` | `NTT=624 (zero=624) INTT=757 PWM=136 | CT: PASS`
- **2-Hart FGMT A/B:** `PQC-Only=13,504`, `Compute-Only=10,856`, `Mode A (1T)=24,360`, `Mode B (2T)=10,819`, `Cycles Saved=13,541`, **`Speedup=2.25x`**

*(Note: Banner inside `pqc_probe` firmware prints `(25 MHz)` as a hardcoded string — the hardware clock is `50.0 MHz` from `v5_routed.dcp`.)*

---

## 2. Implementation Metrics (`reports_verified_50_v5/`)

- **Timing (`timing.rpt`, `50.0 MHz`, `20.0 ns` period):**
  - `WNS = +0.293 ns` | `TNS = 0.000 ns` (`0 / 30,976` failing endpoints)
  - `WHS = +0.049 ns` | `THS = 0.000 ns` (`0 / 30,976` failing endpoints)
  - `WPWS = +3.000 ns` (`sys_clk_pin`), `+8.750 ns` (`clk_50_unbuf`) | `0 / 8,694` failing endpoints
- **Routing (`route_status.rpt`):** `24,290 / 24,290` routable nets fully routed, **`0` routing errors**
- **Utilization (`util.rpt`):**
  - Slice LUTs: `16,495 / 20,800` (`79.30%`) — Logic: `15,099`, LUTRAM: `1,396`, SRL: `0`
  - Slice Registers (FFs): `7,129 / 41,600` (`17.14%`), Latches: `0`
  - Slices: `4,979 / 8,150` (`61.09%`)
  - Block RAM (`RAMB36E1`): `42 / 50` (`84.00%`)
  - DSP (`DSP48E1`): `16 / 90` (`17.78%`) — 8 ALU + 8 PQC (all `AREG=BREG=MREG=PREG=0`)
- **Power (`power.rpt`):**
  - Total On-Chip: `0.318 W` (Dynamic `0.244 W`, Static `0.074 W`, Junction `26.6 C`)
  - **Honest Disclosure:** **`Confidence Level: Low`** (vectorless estimate — no SAIF/VCD switching activity file).

---

## 3. Root Causes Found & Honest Technical Notes

1. **Real RTL Bug Fixed (`ECHO_BEFORE_FLUSH` & `ECHO_BOTH_B` `0/256`):**
   - `rtl/data_path.v`: moved `pqc_trigger_t0/t1` and `wfi_sleep_t0/t1` transitions outside `if (state == RUNNING)` (still inside `state != HALTED`) so PQC/WFI triggers arriving during `BLOCKED_ICACHE`/`BLOCKED_DCACHE` are not dropped.
   - `rtl/hazard_issue_unit.v`: updated `pqc_stall_slot0/1` to `(pqc_op != 3'b011) && pqc_busy` so `NTT.LD`, `NTT.ST`, and `NTT.RUN` all stall while `pqc_busy`.
   - Verified in RTL sim (`pqc_probe_exact.hex` flipped `0/256 → 256/256`) and on Basys 3 silicon (`256/256`).

2. **Bottom-Row Physical Silicon Workaround (This Basys 3 Board):**
   - Across 5 earlier builds (`25 MHz`, `v1`, `v2`, `v4`, `final`), whichever PE placed reducer logic in the bottom rows (`SLICE_Y<=1` / bottom-left `X0Y0`) failed `192/256` on silicon even after timing closed.
   - Specifically, moving ONLY `u_pe2`'s 2 DSP48E1s off `X1Y0/Y1` to `X1Y4/Y5` (`final_50_routed.dcp`) did NOT fix `u_pe2` (`0x00f2dee2 → 0x00f2dee6`) because **349** of `u_pe2`'s slice cells (`134` at `Y<=1`, including `prod_sub_s2[0..7]` at `SLICE_X15Y0/Y1`) remained in the bottom rows.
   - In `v5_routed.dcp` (`scripts/eco_v5_move_pe2.tcl`), locking `u_pe0`, `u_pe1`, `u_pe3`, and the CPU while constraining ALL of `u_pe2` via `pblock_pe2` (`SLICE_X20Y25:SLICE_X65Y149 DSP48_X1Y16:DSP48_X1Y29`) immediately flipped `pqc_probe` from `192/256 → 256/256` and `pqc_selftest` to **ALL 9/9 BIT-EXACT PASS** while preserving CoreMark **`191.694` / `191.573`**.
   - **PE Slice Y Ranges & DSP Locations (`pqc_dsp_check.rpt`):**
     - `u_pe0`: `Y=12..45` (`SLICE_Y<=1 = 0`), `DSP48_X1Y12/13`
     - `u_pe1`: `Y=12..44` (`SLICE_Y<=1 = 0`), `DSP48_X0Y10/11`
     - `u_pe2`: `Y=17..48` (`SLICE_Y<=1 = 0`), `DSP48_X1Y10/11`
     - `u_pe3`: `Y=2..30` (`SLICE_Y<=1 = 0`), `DSP48_X0Y4/5`
   - **Rebuild Guidance:** For any future full rebuild on this Basys 3 board, constrain `CPU/PQC` away from bottom rows (e.g., `SLICE_Y >= 10` and `DSP48_Y >= 4`).

3. **`(* use_dsp = "no" *)` Attribute Note in `rtl/pqc_mod_reduce.v`:**
   - The `(* use_dsp = "no", keep = "true" *)` attribute placed on the `wire prod_comb` inside `rtl/pqc_mod_reduce.v` was ignored by Vivado 2026.1 (requires a module-level attribute or `-max_dsp`), so `v5_routed.dcp` retains 8 PQC `DSP48E1`s (`16/90` total). The header comment inside `pqc_mod_reduce.v` mentioning `ZERO DSP48E1` applies only to Stages 2a/2b (shift-add Barrett), not Stage 1 `a * b`. (Left untouched to avoid modifying RTL after silicon sign-off.)

4. **Prior Archives Preserved Untouched:**
   - `archive_baseline_run1/`, `archive_runs23/`, `archive_final_50mhz/`, `riscv_pqc_soc_v2_backup_pre50opt/`.
