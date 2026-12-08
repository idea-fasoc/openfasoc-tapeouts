# SkyWater 130 nm All-Digital Bang-Bang PLL (`pll_top_wrapper_230929.gds`) — Post-GDS Silicon Bring-Up Guide (300 K & 4.2 K)

> [!IMPORTANT]
> **Mandatory Cold-Startup Rule (Post-GDS Validated)**: On cold reset (`RSTB: 0 → VPWR`), the digital loop filter initializes to `FCW_IC = 180` (`intg = 11,520`), driving the internal 3-stage ring oscillator to **3.68 GHz** at 300 K (`1.80 V` TT), which lies above the **~2.25 GHz** RC passband ceiling of the `0.5·VDD`-biased AC-coupled clock buffers (`ro_output_buffer_ms`). As a result, `CLKOUT_P` (`1.80 V` DC) and `CLKOUT_N` (`0 V` DC) appear **completely silent after reset**, and the controller clock (`SYSCLK`) is starved. Always execute the **33-Clock SPI Open-Loop Sanity Check (Step 4)** followed by the **Two-Word SPI Pre-Slew Kickstart Sequence (Step 5)** to bring the PLL into closed-loop phase lock.

---

## 1. Top-Level View

### 1.1 System Overview & Architecture

`pll_top_wrapper_230929.gds` (`734.19 µm × 300.00 µm`) is a standalone SkyWater 130 nm (`sky130A`) mixed-signal all-digital phase-locked loop (ADPLL) fabricated on the NIST Nanofab Accelerator / Google Open MPW-7 shuttle. All behavioral benchmarks and waveforms in this guide are extracted directly from full-flat post-GDS transistor-level SPICE simulations (`pll_top_wrapper_gds.spice`) across room-temperature corners (`300 K TT 27 °C`, `SS 85 °C`, `FF -40 °C`) and cryogenic liquid-helium (`4.2 K / -269 °C`) BSIM4 models calibrated against the NIST cryogenic Sky130 device measurement dataset (`doi:10.18434/mds2-2997`).

```mermaid
flowchart LR
    subgraph PADS_IN["Inputs & Static Straps (VPWR Domain)"]
        SPI["33-Clock SPI\nSCLK, SDI, LATCH, RSTB"]
        REF["CLKREF\nPad S4 & Pico-Pad U1"]
        CFG["CKSEL[1:0], SYSCLK_SEL[1:0]\nUB_FCW, UB_INTG"]
    end

    subgraph CORE["PLL Core (VPWR Domain: 1.80 V @ 300 K | 2.35 V @ 4.2 K)"]
        PFD["pfd_core_0\n2-DFF Bang-Bang PFD\n(pfd_simple_0: QU, QD -> PDN, PDP)"]
        DIV["progdiv_0\nTSPC ÷2 (CLK1G) + DFF ÷4/8/16\nCKSEL Mux (÷2/8/16/32)\n& SYSCLK_SEL Mux"]
        CON["dpll_con_2_0\n32b SPI Latch + 16b PI Loop Filter\n+ 7b 1-Bit SDM + 9b Row/Col Decoder"]
        DAC["dldo_256x_dskim_0\n9-Bit Current-DAC\n(32×16 Array = 512 PMOS, W/L=0.42/1.0)"]
        RING["ro_simple_ring_0\n3× scs130hd_inv_16 Ring\n+ Always-On Bleed PMOS (2.0/0.15)"]
        BUF0["ro_output_buffer_ms_0\nStage-1 AC Buffer (VPWR)\n4× MIM (19.6 fF) + 0.5·VPWR Bias"]
        BUF2["ro_output_buffer_ms_2\nLock-Mon AC Buffer (VPWR)\n19.6 fF + 5.1 kOhm High-Pass"]
    end

    subgraph OUT_DOM["Isolated Output Buffer Domain (VPWR_OUT: 1.80 V @ 300 K | 2.55 V @ 4.2 K)"]
        BUF1["ro_output_buffer_ms_1\nStage-2 Non-Inverting AC Buffer\n-> CLKOUT_P (Pad N8 & U2)"]
        BUFN["ro_output_buffer_ms_inv_0\nStage-2 Inverting AC Buffer\n-> CLKOUT_N (Pad N7 & U3)"]
    end

    SPI --> CON
    REF --> PFD
    CFG --> DIV
    CFG --> CON
    PFD -- "bb_dn (PDN)" --> CON
    PFD -- "PDP" --> BUF2
    BUF2 --> PDN_PAD["PDN_MON\n(Pad N9)"]
    DIV -- "CLKFB_BUF" --> PFD
    DIV -- "SYSCLK" --> CON
    CON -- "row[31:0], col[15:0]\n(9-bit FCW[8:0])" --> DAC
    DAC -- "VCTRL (IOUT)" --> RING
    RING -- "CKO (f_CKI)" --> BUF0
    BUF0 -- "CLKIN" --> DIV
    BUF0 -- "CLKIN" --> BUF1
    BUF0 -- "CLKIN" --> BUFN
```

#### Key Sub-Block Signal Chain Physics
1. **`dpll_con_2_0` (Digital Controller & 32-Bit SPI Subordinate)**: Synthesized in `sky130_fd_sc_hd` (`pfet_01v8_hvt` + `nfet_01v8`). Implements a 32-bit shift register (`sreg_r[31:0]`), a 32-bit configuration latch (`sreg_latched_r[31:0]`), an unsigned 16-bit (`10.6` fixed-point) proportional-integral (`KP`, `KI`) bang-bang loop filter (`intg`, `fcw_full`), a 7-bit first-order 1-bit Delta-Sigma Modulator (`u_sdm`, controlled by `SB`), and a combinational 9-bit thermometer/matrix decoder (`row[31:0]`, `col[15:0]`).
2. **`dldo_256x_dskim_0` (9-Bit Current-Mode DAC)**: 16×16 array of dual-branch unit cells (`512` `pfet_01v8` current sources, `W = 0.42 µm, L = 1.00 µm`) summing current into the internal ring supply rail `VCTRL` (`IOUT`).
3. **`ro_simple_ring_0` (Current-Starved 3-Stage Ring DCO)**: Three `scs130hd_inv_16` inverters powered directly by `VCTRL`, shunted by an always-on `pfet_01v8` minimum-frequency bleed device (`W = 2.0 µm, L = 0.15 µm` gate tied to `VGND`), guaranteeing oscillation down to `FCW = 0` (`VCTRL = 1.222 V`, `f_CKI = 1,174.8 MHz` at 300 K TT).
4. **Two-Stage Cascaded AC-Coupled High-Speed Buffers (`ro_output_buffer_ms`)**:
   - **Stage 1 (`ro_output_buffer_ms_0`, `VPWR` domain)** couples the `[0, VCTRL]` ring waveform `CKO` through `4 ×` parallel `1.40 × 1.405 µm` MIM capacitors (`C_AC ≈ 19.6 fF`) into a `0.5·VPWR` polysilicon resistor divider (`R_up = R_dn ≈ 10.2 kΩ`, `R_eq ≈ 5.1 kΩ`, high-pass corner `τ ≈ 100–112 ps`), driving `scs130ms_clkbuf_1 → clkbuf_8 → 2× clkbuf_16` (`nfet_01v8_lvt` + `pfet_01v8`) to produce internal rail-to-rail `CLKIN`.
   - **Stage 2 (`ro_output_buffer_ms_1` and `ro_output_buffer_ms_inv_0`, isolated `VPWR_OUT` domain)** AC-couples `CLKIN` a second time onto `0.5·VPWR_OUT` to drive differential `50 fF`-capable output pads `CLKOUT_P` (non-inverting) and `CLKOUT_N` (inverting).
   - **Lock Monitor (`ro_output_buffer_ms_2`, `VPWR` domain)** passes the internal PFD `PDP` node through an identical `19.6 fF + 5.1 kΩ` AC-coupled buffer to `PDN_MON`, turning steady DC PFD states into `VPWR` (`1.80 V` / `2.35 V`) and emitting **negative-going rail-to-rail edge pulses (`~1.0 ns` wide)** whenever the bang-bang PFD reverses phase polarity.
5. **`pfd_core_0` (`progdiv_0` + `pfd_simple_0`)**: Divides `CLKIN` via a dynamic TSPC divide-by-2 stage (`tspc_0` → `CLK1G`) followed by three static D-flip-flop stages (`÷4, ÷8, ÷16` of `CLK1G` → overall `÷2, ÷8, ÷16, ÷32` selected by `CKSEL[1:0]`), feeding a classic 2-DFF + NAND reset phase-frequency detector (`pfd_simple_0`) whose `PDN` output drives `dpll_con_2_0.bb_dn`.

### 1.2 Extracted Full-Chip GDS Device Inventory

Extracted directly from `pll_top_wrapper_230929.gds` via Magic VLSI (`sky130A`, `ext2spice lvs`, `cthresh 0.01 fF`):

| Category | Sky130 Primitive / Element | Extracted Count | Circuit Role in `pll_top_wrapper_gds` |
| :--- | :--- | ---: | :--- |
| **MOSFETs (`12,907` total)** | `sky130_fd_pr__pfet_01v8_hvt` | `5,914` | `scs130hd` digital controller, DLDO cell logic, 3× `inv_16` DCO ring PMOS |
| | `sky130_fd_pr__nfet_01v8` | `5,465` | `scs130hd` digital logic, PFD, `tspc_0`, DCO ring NMOS |
| | `sky130_fd_pr__pfet_01v8` | `826` | `512` DLDO DAC (`0.42/1.0 µm`) + `1` ring bleed (`2.0/0.15 µm`) + `scs130ms` buffer PMOS |
| | `sky130_fd_pr__special_nfet_01v8` | `414` | Standard-cell latch/flip-flop transmission-gate NMOS |
| | `sky130_fd_pr__nfet_01v8_lvt` | `288` | High-speed `scs130ms` clock buffer (`ro_output_buffer_ms*`) NMOS |
| **MIM Capacitors (`416` total)** | `sky130_fd_pr__cap_mim_m3_1` (`2.0 × 2.0 µm`) | `400` | `4 × decap_20x20` (`200` on `VPWR`, `200` on `VPWR_OUT`, `~3.72 pF` total) |
| | `sky130_fd_pr__cap_mim_m3_1` (`1.40 × 1.405 µm`) | `16` | `4` per `ro_output_buffer_ms*` (`C_AC ≈ 19.6 fF` per buffer stage) |
| **Polysilicon Resistors (`38`)** | `sky130_fd_pr__res_high_po` (`W=1.0, L=6.83 µm`) | `32` | `8` per `ro_output_buffer_ms*` forming `0.5·VDD` bias (`R_eq ≈ 5.1 kΩ`) |
| | `sky130_fd_pr__res_generic_po` | `6` | Tie-cell (`scs130hd_conb_1`) isolation jumpers (`~5.1 Ω`) |
| **ESD Clamps (`52` diodes)** | `sky130_fd_pr__diode_pw2nd_05v5` / `pd2nw_05v5` | `28` / `24` | `12 × ESC_cell` pad ESD clamps (`1.32 × 10^12 pm^2` = `1.32 µm^2` per diode) |
| **Layout Parasitic `C`** | Extracted interconnect & substrate `C` (`>0.01 fF`) | `23,778` | **`15.126 pF`** total extracted layout parasitic capacitance |

### 1.3 Physical Layout, 2×9 Perimeter Probe Map & Internal RF Pico-Probe Pads

![Annotated GDS Floorplan and Probe Pad Coordinates](figures/pll_gds_pad_map.png)

All coordinates are referenced to the lower-left GDS origin `(0.0, 0.0) µm` of the `734.19 × 300.00 µm` macro boundary. Perimeter pads (`S1..S9`, `N1..N9`) are `40 × 40 µm` `met5` openings on an `~80 µm` pitch; internal `u-test` pico-probe pads (`U1..U3`) are `15 × 15 µm` `met5` openings routed straight to the high-speed clock nets.

#### South Perimeter Row (`S1 → S9`, West to East, `40 × 40 µm` `met5`)

| Pad ID | Signal Name | Center `(X, Y)` (µm) | Category | Domain | Description & Lab Wiring |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **S1** | `VGND` | `(47.2, 49.1)` | Power | Ground | Primary ground return (Kelvin-tie with **N5**) |
| **S2** | `UB_INTG` | `(126.8, 48.5)` | Config | `VPWR` | `1`: Bypass `bb_dn` flip-flop in integral path (`0` = default registered) |
| **S3** | `UB_FCW` | `(203.7, 47.4)` | Config | `VPWR` | `1`: Bypass `bb_dn` flip-flop in proportional path (reduces loop latency by 1 `SYSCLK`) |
| **S4** | `CLKREF` | `(285.5, 44.7)` | Clock In | `VPWR` | CMOS reference clock input (`0` to `VPWR` swing; see Step 2 table) |
| **S5** | `VPWR` | `(368.3, 45.2)` | Power | `VPWR` | Core supply (`1.80 V` @ 300 K; **`2.35 V`** @ 4.2 K split-rail or `2.45 V` unified) |
| **S6** | `SYSCLK_SEL1` | `(445.8, 46.7)` | Config | `VPWR` | Controller `SYSCLK` mux MSB (**strap HIGH = `VPWR`** for nominal `SYSCLK_SEL=10`) |
| **S7** | `SYSCLK_SEL0` | `(530.1, 46.5)` | Config | `VPWR` | Controller `SYSCLK` mux LSB (**strap LOW = `0 V`** for nominal `SYSCLK_SEL=10`) |
| **S8** | `CKSEL1` | `(608.0, 48.2)` | Config | `VPWR` | Feedback divider select MSB (`0` for `÷8`; `1` for `÷16` or `÷32`) |
| **S9** | `CKSEL0` | `(688.7, 47.5)` | Config | `VPWR` | Feedback divider select LSB (`1` for `÷8` or `÷32`; `0` for `÷16`) |

#### North Perimeter Row (`N1 → N9`, West to East, `40 × 40 µm` `met5`)

| Pad ID | Signal Name | Center `(X, Y)` (µm) | Category | Domain | Description & Lab Wiring |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **N1** | `LATCH` | `(47.5, 246.8)` | SPI In | `VPWR` | Active-high SPI latch enable (**sampled synchronously on 33rd `posedge SCLK`!**) |
| **N2** | `RSTB` | `(127.2, 247.8)` | Reset In | `VPWR` | Asynchronous active-low reset (`0 V` = reset to `FCW=180`; `VPWR` = active) |
| **N3** | `SCLK` | `(209.1, 247.0)` | SPI In | `VPWR` | SPI shift & latch clock (`≤ 50 MHz` recommended in lab; `≤ 333 MHz` post-GDS HVT max) |
| **N4** | `SDI` | `(288.7, 245.4)` | SPI In | `VPWR` | SPI serial data input (32 bits shifted MSB-first `bit[31] → bit[0]`) |
| **N5** | `VGND` | `(363.0, 246.7)` | Power | Ground | Output-buffer & north ground return (tie low-inductance to **S1**) |
| **N6** | `VPWR_OUT` | `(446.8, 245.1)` | Power | `VPWR_OUT` | Isolated output-buffer supply (`1.80 V` @ 300 K; **`2.55 V`** @ 4.2 K split-rail) |
| **N7** | `CLKOUT_N` | `(525.1, 247.5)` | RF Out | `VPWR_OUT` | Inverting buffered DCO output (use `≥ 10:1` active RF probe, **NOT** direct DC `50 Ω`!) |
| **N8** | `CLKOUT_P` | `(607.4, 248.3)` | RF Out | `VPWR_OUT` | Non-inverting buffered DCO output (use `≥ 10:1` active RF probe or AC-block + attenuator) |
| **N9** | `PDN_MON` | `(688.4, 246.8)` | Diag Out | `VPWR` | AC-coupled PFD phase-flip monitor (`VPWR` DC idle; negative `0 V` pulses when locked) |

#### Internal `15 × 15 µm` `met5` RF Pico-Probe Pads (`U1 → U3`)

| Pad ID | Net Name | Center `(X, Y)` (µm) | Size (µm) | Purpose |
| :---: | :--- | :---: | :---: | :--- |
| **U1** | `CLKREF` | `(342.2, 84.8)` | `15 × 15` | Direct low-capacitance pico-probe tap at `pfd_core_0.CLKREF` input |
| **U2** | `CLKOUT_P` | `(543.2, 101.4)` | `15 × 15` | Direct differential RF pico-probe tap (`30 µm` pitch below **U3** for GSGSG/GSSG probes) |
| **U3** | `CLKOUT_N` | `(543.2, 131.4)` | `15 × 15` | Direct differential RF pico-probe tap (`30 µm` pitch above **U2**) |

---

## 2. Ordered List of Silicon Bring-Up Actions (300 K & 4.2 K Lab Checklist)

Follow Steps **1 through 6** strictly in sequence.

### Step 1 — ESD Protection, Probe Loading & Dual-SMU Power Setup

> [!CAUTION]
> **Do NOT terminate `CLKOUT_P`, `CLKOUT_N`, or `PDN_MON` directly into DC-coupled `50 Ω` instrument inputs!** The output stage of `ro_output_buffer_ms` consists of two parallel standard-cell clock drivers (`2 × scs130ms_clkbuf_16`), not a `50 Ω` current-mode line driver. A direct `50 Ω` load divides the `1.80–2.55 V` CMOS swing down below `0.35 Vpp` and draws excessive dynamic current. Use a **high-impedance active RF probe (`≥ 500 Ω` / `10:1`, `C_tip ≤ 50–100 fF`)** or an **external DC block + `450 Ω` series resistive divider (`10:1` into `50 Ω`)**.

1. **ESD & Grounding**: Connect both `VGND` pads (**S1** and **N5**) together to instrument common ground before powering any SMU or AWG channel. All `11` digital/clock inputs (`LATCH, RSTB, SCLK, SDI, UB_INTG, UB_FCW, CLKREF, SYSCLK_SEL[1:0], CKSEL[1:0]`) have `ESC_cell` dual-diode clamps referenced to **`VPWR`** — **never** drive any logic or clock input above `VPWR + 0.30 V` (including during power-up/down!).
2. **Isolated `VPWR_OUT` Clamp Topology**: In `pll_top_wrapper_230929.gds`, `ESC_cell_4` on `VPWR_OUT` (**N6**) has its top rail `ESC_cell_4/VHI` left unconnected (floating local clamp node) rather than tied to `VPWR`. Therefore, **`VPWR_OUT` can safely be biased higher than `VPWR`** (such as the `2.35 V / 2.55 V` 4.2 K split-rail setting) with zero forward-biased ESD diode current into `VPWR`.
3. **Configure Dual-Channel SMU Rails & Current Compliance**:

| Operating Regime | `VPWR` (Pad S5) | `VPWR_OUT` (Pad N6) | SMU Compliance (`VPWR` / `VPWR_OUT`) | Post-GDS Expected Active Current (`I_VPWR` / `I_VPWR_OUT`) |
| :--- | :---: | :---: | :---: | :---: |
| **Room Temperature (300 K)** | **`1.80 V`** | **`1.80 V`** | `15 mA` / `15 mA` | `1.5–2.6 mA` / `1.9–2.6 mA` (`0.19 mA` when muted) |
| **Cryogenic 4.2 K (Recommended Split-Rail)** | **`2.35 V`** | **`2.55 V`** | `20 mA` / `20 mA` | `2.1–2.6 mA` / `2.5–2.6 mA` (`0.15–0.30 mA` when muted) |
| **Cryogenic 4.2 K (Verified Single-Rail)** | **`2.45 V`** | **`2.45 V`** | `20 mA` / `20 mA` | `2.66 mA` / `2.58 mA` (`12.82 mW` locked @ `141.25 MHz ÷8 → 1,129.6 MHz`, `-0.034%`) |

#### Why 4.2 K Requires `2.35 V / 2.55 V` (NIST-Calibrated Two-Stage AC-Coupled Buffer Physics)

![Sky130 4.2 K BSIM4 Validation Against NIST Cryogenic Dataset](figures/nist_4k_model_validation.png)

- In NIST `mds2-2997` 4.2 K silicon measurements (above), `pfet_01v8` threshold voltage freezes out to **`|V_TH,p(4.2 K)| ≈ 0.96 V`** (and `pfet_01v8_hvt` to `~1.12 V`), whereas `nfet_01v8_lvt` in the `scs130ms` clock buffers rises only to **`V_TH,n,lvt(4.2 K) ≈ 0.56 V`**.
- Because `ro_output_buffer_ms` self-biases its AC-coupled input `CKI_AC` at **`0.5 · VDD`**, at `VDD = 1.80 V` the quiescent gate-to-source bias on the first inverter's PMOS is `|V_GS,p| = 0.90 V < 0.96 V` (subthreshold!). The strong `nfet_01v8_lvt` pulls `scs130ms_clkbuf_1_0` internal node low, pinning `buf1_x` high and completely muting `CLKIN` and `CLKOUT_P/N` at `1.80–2.05 V`.
- **Stage 1 (`ro_output_buffer_ms_0` on `VPWR`)** wakes internal `CLKIN` and `CLKFB` once `VPWR ≥ 2.18–2.25 V`, but its 6-inverter chain introduces rise/fall skew (`~78–84%` duty cycle). Re-centering that skewed waveform across **Stage 2 (`ro_output_buffer_ms_1` / `ro_output_buffer_ms_inv_0` on `VPWR_OUT`)** requires restoring the `~0.27 V` mid-rail PMOS overdrive (`0.5 · VPWR_OUT - |V_TH,p|`), achieved cleanly at **`VPWR = 2.35 V, VPWR_OUT = 2.55 V`** (`922.8–1,233.1 MHz` full-swing differential passband, `2.56 / 2.13 Vpp`). *(Note: Uncalibrated raw CoolCAD models substitute LVT PMOS `|V_TH| ≈ 0.62 V` for `pfet_01v8`, optimistically predicting `1.80 V` operation at `1.87–2.33 GHz`; if your die wakes `CLKOUT_P` below `2.0 V` at 4.2 K, reduce `VPWR` accordingly during Step 4).*

---

### Step 2 — Static Control Pin Straps & Reference Clock Selection

Set all static CMOS control straps (`0 V` or `VPWR`) **before** releasing `RSTB`:

#### Divider Ratio Truth Table (`CKSEL[1:0]`, Pads S8 & S9)

| `CKSEL1` (S8) | `CKSEL0` (S9) | Feedback Division `N` | Closed-Loop Status | Recommended `SYSCLK_SEL[1:0]` | Notes |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `0` | `1` | **`÷8` (Default)** | **Fixed-Tail SPICE-Verified (300 K & 4.2 K)** | **`10`** (`S6=VPWR, S7=0`) | 4 verified 300 K locks (`200/220 MHz`, `SB=0/1`, `UB_FCW=1`) & 7 verified 4.2 K locks |
| `1` | `0` | **`÷16`** | **Fixed-Tail SPICE-Verified (4.2 K); Sim-Window-Limited (300 K\*)** | **`10`** (or `00` for `2×` `SYSCLK`) | Verified `-0.077%` (`UB=00`) & `+0.156%` (`UB_FCW=1`) at 4.2 K; \*300 K (`+0.53%`, 0 slips) 150 ns window-limited |
| `1` | `1` | **`÷32`** | **Fixed-Tail SPICE-Verified (4.2 K); Sim-Window-Limited (300 K\*)** | **`10`** (or `00` for `2×` `SYSCLK`) | Verified `+0.168%` at 4.2 K (`33.5 MHz`); \*300 K (`+0.082%` OUT / `-0.462%` FB, 0 slips) 150 ns window-limited |
| `0` | `0` | `÷2` | **Erratum B (Do Not Use for CL)** | `10` mandatory (`00` floating!) | Violates `dpll_con_2` HVT subtractor setup & `tspc_0` duty limit |

#### Controller Clock Mux (`SYSCLK_SEL[1:0]`, Pads S6 & S7) & Loop-Latency Bypass Straps (`UB_FCW`, `UB_INTG`)

| Pin(s) | Setting | Hardware Function | Bring-Up Recommendation |
| :--- | :---: | :--- | :--- |
| `SYSCLK_SEL[1:0]` | **`10`** (or `01`) | Clocks `dpll_con_2` from inverted feedback clock `~CLKFB` (`f_DCO / N`) | **Recommended universal strap (`S6 = VPWR, S7 = 0 V`)** across all divider modes |
| `SYSCLK_SEL[1:0]` | `00` | Selects half-divider tap (`f_DCO / (N/2)`) via `mux4_1_2` | Usable only for `CKSEL ∈ {01, 10, 11}`; **BROKEN when `CKSEL = 00`** (`mux4_1_2.A0` is floating in GDS!) |
| `SYSCLK_SEL[1:0]` | `11` | Ties `dpll_con_2` clock input to `VGND` (halts PI accumulator & SDM) | Diagnostic freeze mode only (`DM=1` integer open-loop works; PI & SDM halted) |
| `UB_FCW` (Pad S3) | `0` or **`1`** | `0`: Registered `bb_dn_d` in proportional (`KP`) path; `1`: Direct unbuffered `bb_dn` | Either `0` (default) or `1` (removes 1 `SYSCLK` proportional loop delay, tightening bang-bang limit cycle) |
| `UB_INTG` (Pad S2) | **`0`** (or `1`) | `0`: Registered `bb_dn_d` in integral (`KI`) path; `1`: Direct unbuffered `bb_dn` | Strap **`0 V`** nominally (or `1` alongside `UB_FCW=1` when `SYSCLK_SEL=10` provides clean half-cycle setup) |

> [!WARNING]
> **Silicon Erratum B (`CKSEL = 00` Divide-by-2 Closed-Loop Timing & Floating Mux Input)**:
> 1. In `progdiv_0`, pin `A0` of `scs130hd_mux4_1_2` is physically unconnected in the GDS layout (`m2_79560_24123# **FLOATING`), so `CKSEL=00` + `SYSCLK_SEL=00` leaves `dpll_con_2.clk` dead.
> 2. Even with `SYSCLK_SEL=10`, `CKSEL=00` clocks the `scs130hd` HVT digital controller `dpll_con_2` at `f_DCO / 2` (`600–800 MHz`, `T_SYSCLK = 1.25–1.67 ns`), violating the 15-bit ripple-carry subtractor (`intg ± kp`, `intg ± ki`) setup time and starving `progdiv_0.tspc_0` (`CLK1G`), which requires `≥ 220 ps` `CLKIN` low-pulse width as the AC-coupled buffer duty cycle stretches above `75–85%`. Always use **`CKSEL ∈ {01 (÷8), 10 (÷16), 11 (÷32)}`** for closed-loop operation.

#### Recommended Reference Clock (`CLKREF`) Selection Table

Choose `f_REF` so that `f_TARGET = N · f_REF` lands comfortably inside the active full-swing differential buffer passband:

| Temperature & Corner | Supply (`VPWR` / `VPWR_OUT`) | Active Full-Swing Output Passband | Sweet-Spot `f_OUT` (`FCW_lock`) | `÷8` (`CKSEL=01`) `f_REF` | `÷16` (`CKSEL=10`) `f_REF` | `÷32` (`CKSEL=11`) `f_REF` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **300 K Nominal (`TT 27 °C`)** | `1.80 V / 1.80 V` | `1,175.6 – 2,068.6 MHz` (`FCW 0..32`) | **`1,600.0 MHz`** (`FCW ≈ 13.8`) | **`200.0 MHz`** (`180–220 MHz`) | **`100.0 MHz`** | **`50.0 MHz`** |
| **300 K Slow/Hot (`SS 85 °C`)** | `1.80 V / 1.80 V` | `832.7 – 1,730.0 MHz` (`FCW 0..64`) | **`1,280.0 MHz`** (`FCW ≈ 24`) | **`160.0 MHz`** | `80.0 MHz` | `40.0 MHz` |
| **300 K Fast/Cold (`FF -40 °C`)** | `1.80 V / 1.80 V` | `1,646.5 – 2,357.1 MHz` (`FCW 0..16`) | **`1,900.0 MHz`** (`FCW ≈ 5.5`) | **`237.5 MHz`** | `118.75 MHz` | `59.375 MHz` |
| **4.2 K Cryo (NIST-Calibrated)** | **`2.35 V / 2.55 V`** | **`922.8 – 1,233.1 MHz`** (`FCW 0..8`) | **`1,072.0 MHz`** (`FCW ≈ 3.8`) | **`134.0 MHz`** (`125–145 MHz`) | **`67.0 MHz`** | **`33.5 MHz`** |
| **4.2 K Cryo (Raw CoolCAD Bound)** | `1.80 V / 1.80 V` | `1,869.3 – 2,327.2 MHz` (`FCW 0..8`) | `2,100.0 MHz` (`FCW ≈ 3.8`) | `262.5 MHz` | `131.25 MHz` | `65.625 MHz` |

---

### Step 3 — Cold Reset (`RSTB: 0 → VPWR`) & Pre-SPI Dead-Lock Quiescent Check

1. Keep `CLKREF = 0 V`, `SCLK = 0 V`, `SDI = 0 V`, `LATCH = 0 V`.
2. Hold `RSTB = 0 V` for `≥ 100 ns`, then drive `RSTB → VPWR` (`1.80 V` at 300 K; `2.35 V` at 4.2 K).
3. **Verify Expected Pre-SPI Quiescent Signature (Silicon Erratum A)**:
   - On `negedge RSTB`, asynchronous preset flip-flops (`scs130hd_dfstp_1` on `intg` bits `13, 11, 10, 8`) initialize `intg = fcw_full = 11,520 = 180 × 64` (`FCW_IC = 180`), `DM = 0`, `SB = 1`, `KI_IC = 2`, `KP_IC = 64`.
   - At **300 K TT (`1.80 V`)**, `FCW = 180` sets `VCTRL = 1.576 V` and drives the internal 3-stage ring to **`f_CKI = 3,682.9 MHz`**, well above the `~2.25 GHz` passband ceiling of `ro_output_buffer_ms_0`.
   - Consequently, **before SPI Word 1 is sent**, you MUST observe:
     * `CLKOUT_P` = steady **`VPWR_OUT` DC** (`0 MHz`, `0 Vpp` AC).
     * `CLKOUT_N` = steady **`0 V` DC** (`0 MHz`, `0 Vpp` AC).
     * `PDN_MON` = steady **`VPWR` DC**.
     * **SMU Currents**: `I_VPWR ≈ 1.37–1.40 mA` (`2.47–2.52 mW`, proving the internal ring is oscillating at `3.68 GHz`!) while **`I_VPWR_OUT ≈ 0.19 mA`** (`0.35 mW` static `10.2 kΩ + 10.2 kΩ` bias-resistor bleed across the two Stage-2 output buffers, confirming zero AC toggling!). At **4.2 K (`2.35 V / 2.55 V`)**, `I_VPWR ≈ 1.8–2.1 mA` and `I_VPWR_OUT ≈ 0.22 mA`.

> [!NOTE]
> **Why Zero-SPI Uniform Supply Ramping Cannot Recover Cold Reset (Erratum A Proof)**: Post-GDS SPICE sweeps across `VPWR = 1.28 V .. 1.98 V` (300 K) and `1.80 V .. 2.55 V` (4.2 K) proved that lowering `VPWR` to slow `f_CKI(FCW=180)` below `2.25 GHz` simultaneously collapses the AC-coupled buffer's mid-rail gate overdrive (`0.5·VPWR - |V_TH,p|`), keeping `CLKIN` muted at every voltage! SPI Word 1 (`DM = 1`) is therefore **100% required** on silicon to wake the clock buffer tree.

---

### Step 4 — 33-Clock SPI Open-Loop DCO Sanity Check (`DM = 1`)

#### Exact 33-Clock Synchronous-`LATCH` SPI Protocol

Unlike conventional SPI peripherals where `CS_N`/`LATCH` is an asynchronous strobe, `dpll_con_2` samples `LATCH` **synchronously on `posedge SCLK`** while simultaneously shifting `sreg_r`:

```verilog
always @(posedge sclk or negedge rstb) begin
    if (~rstb) begin
        sreg_latched_r <= 32'h4000_8020; // DM=0, SB=1, KI=2, KP=64
        sreg_r         <= 32'h0000_0000;
    end else begin
        if (latch) sreg_latched_r <= sreg_r; // Sampled on 33rd posedge SCLK!
        sreg_r <= {sreg_r[30:0], sdi};       // Shifted on Clocks #1..#32
    end
end
```

1. **Clocks `#1` to `#32` (`LATCH = 0`)**: Present `bit[31]` down to `bit[0]` (MSB-first) on `SDI` before each `posedge SCLK`. After the 32nd `posedge SCLK`, `sreg_r[31:0]` holds the complete 32-bit word.
2. **Clock `#33` (`LATCH = 1`)**: Drive `LATCH = 1` **after** the 32nd `posedge SCLK` (e.g., on the 32nd `negedge SCLK`), issue a **33rd `posedge SCLK`** to copy `sreg_r → sreg_latched_r`, and return `LATCH = 0` after the 33rd `negedge SCLK`. *(Note: if sending back-to-back frames, the 33rd clock also shifts `SDI` into `sreg_r[0]`, which is cleanly pushed out by the next 32 clocks!)*
3. **`SCLK` Frequency Limit**: Use **`f_SCLK ≤ 10–50 MHz`** in the lab (`T_SCLK ≥ 20–100 ns`). Post-GDS SPICE verified `100%` bit-exact shifting up to `333 MHz` (`t_bit = 3.0 ns`) across `4.2 K (-269 °C)` and `300 K SS 85 °C`, whereas `1.33 GHz` (`t_bit = 0.75 ns`) violates `scs130hd_dfrtp_1` HVT setup/hold at `4.2 K` and `SS 85 °C`.

#### 32-Bit Register Bitfield Map

| Mode (`bit[31]`) | `bit[31]` (`DM`) | `bit[30]` (`SB`) | `bits[29:15]` (`15 bits`) | `bits[14:6]` (`9 bits`) | `bits[5:0]` (`6 bits`) |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **Open-Loop DCO (`DM = 1`)** | `1` | `1`: Integer FCW<br>`0`: 1-bit SDM on `fcw[0]` | `KI[15:1]` (`KI = 2 × val`; **still updates `intg` in background!**) | **`FCW[8:0]`** (`0..511` direct DAC code) | **`FRAC[5:0]`** (`0..63` sub-LSB SDM input when `SB=0`) |
| **Closed-Loop PI (`DM = 0`)** | `0` | `1`: Integer PI (`64` intg units = 1 LSB)<br>`0`: **1-bit SDM dither enabled** | **`KI[15:1]`** (even integer `KI ∈ [0..65534]`, step = `KI / 64` FCW LSB/cycle) | **`KP[15:7]`** (upper bits of `KP[15:1]`) | **`KP[6:1]`** (even integer `KP ∈ [0..65534]`, jump = `KP / 64` FCW LSB) |

> [!TIP]
> **Crucial Background Integrator Property in `DM = 1`**: While `DM = 1` multiplexes `sreg_latched_r[15:0]` directly onto the DCO (`FCW[8:0]`), the 16-bit integrator `intg` **continues accumulating `intg <= intg ± KI` on every `posedge SYSCLK`** according to `bb_dn`! Step 5 exploits this exact hardware behavior to deterministically pre-slew `intg` from `FCW_IC = 180` (`11,520`) down into the `[0..32]` active passband before switching `DM: 1 → 0`.

#### Ready-to-Run Python / MCU 33-Clock SPI Driver & Kickstart Helper

```python
import time

def encode_openloop_word(fcw: int, sb: int = 1, frac6: int = 0, ki_slew: int = 0) -> int:
    """Encode 32-bit DM=1 open-loop DCO command (ki_slew must be even 0..65534)."""
    assert 0 <= fcw <= 511 and 0 <= frac6 <= 63 and 0 <= ki_slew <= 65534
    return (1 << 31) | ((sb & 1) << 30) | ((ki_slew >> 1) << 15) | ((fcw & 0x1FF) << 6) | (frac6 & 0x3F)

def encode_closedloop_word(kp: int = 64, ki: int = 4, sb: int = 0) -> int:
    """Encode 32-bit DM=0 closed-loop PI command (kp, ki are even 16-bit integers; 64 = 1.0 FCW LSB)."""
    assert 0 <= kp <= 65534 and 0 <= ki <= 65534
    return (0 << 31) | ((sb & 1) << 30) | ((ki >> 1) << 15) | (kp >> 1)

def spi_write_33clk(word32: int, set_sclk, set_sdi, set_latch, half_period_s: float = 5e-7) -> None:
    """Bit-bang exact 33-clock dpll_con_2 frame (MSB-first, LATCH=1 on 33rd posedge SCLK)."""
    set_latch(0)
    set_sclk(0)
    # Clocks 1..32: shift 32 bits MSB-first into sreg_r[31:0]
    for bit_idx in range(31, -1, -1):
        set_sdi((word32 >> bit_idx) & 1)
        time.sleep(half_period_s)
        set_sclk(1)
        time.sleep(half_period_s)
        set_sclk(0)
    # Clock 33: assert LATCH=1 and pulse 33rd posedge SCLK to update sreg_latched_r
    set_sdi(0)
    set_latch(1)
    time.sleep(half_period_s)
    set_sclk(1)   # <-- sreg_latched_r <= sreg_r occurs on this rising edge!
    time.sleep(half_period_s)
    set_sclk(0)
    time.sleep(half_period_s)
    set_latch(0)
```

#### Precomputed Open-Loop Sanity-Check Hex Table & Expected Post-GDS Readings

Send these single-word `DM = 1` commands (`KI = 0`, `SB = 1`) with `CLKREF = 0 V` and verify `I_VPWR_OUT` jumps from `~0.19 mA` to **`2.0–2.5 mA`** as `CLKOUT_P/N` wake up:

| Target `FCW` | 32-Bit SPI Hex (`KI=0, SB=1`) | 300 K TT (`1.80 V`) `f_CLKOUT_P` | 300 K SS 85 °C (`1.80 V`) `f_CLKOUT_P` | 300 K FF -40 °C (`1.80 V`) `f_CLKOUT_P` | 4.2 K NIST (`2.35 / 2.55 V`) `f_CLKOUT_P` | 300 K TT `I_VPWR` / `I_VPWR_OUT` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`0`** | **`0xC0000000`** | **`1,175.6 MHz`** (`1.91 Vpp`) | `832.7 MHz` | `1,646.5 MHz` | **`922.8 MHz`** (`2.55 Vpp`) | `1.49 mA` / `1.73 mA` |
| **`8`** | **`0xC0000200`** | **`1,436.3 MHz`** (`1.91 Vpp`) | `~985 MHz` | `~2,010 MHz` | **`1,233.1 MHz`** (`2.54 Vpp`) | `1.78 mA` / `2.07 mA` |
| **`16`** | **`0xC0000400`** | **`1,670.0 MHz`** (`1.91 Vpp`) | `1,133.6 MHz` | `2,357.1 MHz` | Muted (`f_CKI = 1,521 MHz`) | `2.02 mA` / `2.33 mA` |
| **`24`** | **`0xC0000600`** | **`1,871.0 MHz`** (`1.90 Vpp`) | `~1,255 MHz` | Muted (`>2.36 GHz`) | Muted | `2.23 mA` / `2.49 mA` |
| **`32`** | **`0xC0000800`** | **`2,068.6 MHz`** (`1.88 Vpp`) | `1,373.0 MHz` | Muted | Muted (`f_CKI = 2,017 MHz`) | `2.36 mA` / `1.94 mA` |
| **`44`** | **`0xC0000B00`** | **Muted (`0 MHz`)** (`f_CKI = 2.29 GHz`) | `~1,510 MHz` | Muted | Muted | `2.60 mA` / `0.63 mA` |
| **`180` (Reset)** | **`0xC0002D00`** | **Muted (`0 MHz`)** (`f_CKI = 3.68 GHz`) | Muted (`2.40 GHz`) | Muted (`5.22 GHz`) | Muted (`~3.7 GHz`) | `1.40 mA` / `0.19 mA` |

---

### Step 5 — Closed-Loop Startup-Locking Sequence (Two-Word SPI Pre-Slew Kickstart)

> [!IMPORTANT]
> **Why Simple 1-Word `DM=1 → DM=0` Without Pre-Slew Fails**: If you wake the DCO in `DM=1` with `KI=0` (`0xC0000400`) and then immediately send `DM=0` (`0x00010028`), `fcw_full` switches back to `intg`, which is **still sitting at `180 × 64 = 11,520` (`FCW = 180`)**, instantly re-muting `CLKIN` and re-freezing `SYSCLK` on the very next cycle! You MUST let `intg` slew from `180` down into the `[0..32]` passband (or let it slew cleanly via controlled `KI` in `DM=1`, OR in hardware lab bring-up use an ultra-safe small `KI` / live `CLKREF` capture!).

#### Wait-Time & Modulo-512 Arithmetic for Bench vs. Fast Automated FPGA/MCU Host

In `dpll_con_2`, `intg` is an **unsigned 16-bit register without saturation** (`FCW_int = intg[14:6]`, wrapping modulo `512` every `512 × 64 = 32,768` counts, or `65,536` across full 16-bit `intg[15:0]`). There are **two ways** to execute the 2-Word Kickstart depending on your SPI host speed:

##### Procedure 5A — Deterministic Timed 2-Word Kickstart (FPGA / High-Speed MCU / ATE Host, Exact Post-GDS SPICE Proven)
1. **Pulse `RSTB` low (`0 V → VPWR`)** while holding **`CLKREF = 0 V`** (gated off).
   - Because `CLKREF = 0 V` never clocks `QU`, the first rising edges of `CLKFB_BUF` after Word 1 clock `QD = 1`, forcing **`bb_dn = PDN = 1`** (`100%` deterministic downward slewing: `intg <= intg - KI_slew`).
2. **Send SPI Word 1 (`DM = 1, SB = 1, KI = KI_slew, FCW = FCW_kick`)**:
   - Wakes `CLKIN` and `SYSCLK` immediately at `f_OUT(FCW_kick)` (`T_SYSCLK = N / f_OUT(FCW_kick)`).
   - On every `SYSCLK` rising edge during the pause + Word 2 shift (`Δt_active = t_spi2_latch - t_spi1_latch`), `intg` decrements by `KI_slew / 64` FCW LSBs. Size `Δt_active` so:
     $$\Delta t_{\text{active}} \approx \frac{180 - \text{FCW}_{\text{target}}}{KI_{\text{slew}} / 64} \cdot T_{\text{SYSCLK}}$$
3. **Enable `CLKREF`** (`200 MHz` @ 300 K `÷8`; `134 MHz` @ 4.2 K `÷8`) right before latching Word 2 (`1–4 ns` lead, or during the final clocks of Word 2).
4. **Latch SPI Word 2 (`DM = 0, SB = 0, KI = KI_lock, KP = KP_lock`)** on its 33rd `posedge SCLK`:
   - `intg` is already at `FCW ≈ 4..20` inside the active passband; the bang-bang PI + 1-bit SDM loop immediately locks phase and frequency onto `N · f_REF` within `50–180 ns`!

| Regime & Mode | `f_REF` → `f_TARGET` | Word 1 Hex (`DM=1` Pre-Slew) | Active `DM=1` Duration `Δt_active` | Word 2 Hex (`DM=0` PI Lock) | Standardized Fixed-Tail `f_OUT` (`Err`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **300 K TT `÷8` (`SB=0` SDM)** | `200 MHz → 1,600 MHz` | **`0xC08C0400`** (`FCW=16, KI=560`) | **`114.6 ns`** (`~23.9` `SYSCLK`s) | **`0x00010028`** (`SB=0, KI=4, KP=80`) | **`1,599.17 MHz` (`-0.052%`)** |
| **300 K TT `÷8` (`220 MHz`)** | `220 MHz → 1,760 MHz` | **`0xC0800500`** (`FCW=20, KI=512`) | **`104.8 ns`** (`~23.2` `SYSCLK`s) | **`0x00020020`** (`SB=0, KI=8, KP=64`) | **`1,760.22 MHz` (`+0.012%`)** |
| **300 K TT `÷8` (`UB_FCW=1`)** | `200 MHz → 1,600 MHz` | **`0xC07D8400`** (`FCW=16, KI=502`) | **`114.6 ns`** (`~23.9` `SYSCLK`s) | **`0x40020020`** (`SB=1, KI=8, KP=64`) | **`1,598.65 MHz` (`-0.085%`)** |
| **300 K TT `÷8` (`SB=1` Int)** | `200 MHz → 1,600 MHz` | **`0xC08B8400`** (`FCW=16, KI=558`) | **`114.6 ns`** (`~23.9` `SYSCLK`s) | **`0x40020028`** (`SB=1, KI=8, KP=80`) | **`1,596.45 MHz` (`-0.222%`)** |
| **4.2 K NIST `÷8` (`2.35/2.55V`, `SB=0`)** | `134 MHz → 1,072 MHz` | **`0xC0600100`** (`FCW=4, KI=384`) | **`234.5 ns`** (`~29.3` `SYSCLK`s) | **`0x00010020`** (`SB=0, KI=4, KP=64`) | **`1,071.25 MHz` (`-0.070%`)** |
| **4.2 K NIST `÷8` (`2.35/2.55V`, `SB=1`)** | `134 MHz → 1,072 MHz` | **`0xC0600100`** (`FCW=4, KI=384`) | **`234.5 ns`** (`~29.3` `SYSCLK`s) | **`0x40010020`** (`SB=1, KI=4, KP=64`) | **`1,073.79 MHz` (`+0.167%`)** |
| **4.2 K NIST `÷8` (`2.45V` Unified)** | `141.25 MHz → 1,130 MHz` | **`0xC0800080`** (`FCW=2, KI=512`) | **`219.5 ns`** (`~22.1` `SYSCLK`s) | **`0x00020018`** (`SB=0, KI=8, KP=48`) | **`1,129.61 MHz` (`-0.034%`)** |
| **4.2 K NIST `÷16` (`CKSEL=10`)** | `67 MHz → 1,072 MHz` | **`0xC0800100`** (`FCW=4, KI=512`) | **`359.5 ns`** (`~22.4` `SYSCLK`s) | **`0x00010020`** (`SB=0, KI=4, KP=64`) | **`1,071.18 MHz` (`-0.077%`)** |
| **4.2 K NIST `÷32` (`CKSEL=11`)** | `33.5 MHz → 1,072 MHz` | **`0xC0800100`** (`FCW=4, KI=512`) | **`362.7 ns`** (`~22.6` `2×` cycles) | **`0x00018020`** (`SB=0, KI=6, KP=64`) | **`1,073.80 MHz` (`+0.168%`)** |
| **4.2 K CoolCAD `÷8` (`1.80V`)** | `262.5 MHz → 2,100 MHz` | **`0xC0600100`** (`FCW=4, KI=384`) | **`120.3 ns`** (`~29.5` `SYSCLK`s) | **`0x00018014`** (`SB=0, KI=6, KP=40`) | **`2,100.76 MHz` (`+0.036%`)** |

##### Procedure 5B — Continuous 66-Clock GPIO/DMA Burst for MCU / USB-Dongle Hosts
If your lab SPI host has millisecond software overhead between separate API calls (which would let `intg` wrap modulo-512 asynchronously during an uncontrolled inter-word pause), pack Word 1 (`33` clocks) and Word 2 (`33` clocks) back-to-back (`N_pad = 0`) into a **single continuous 66-clock hardware DMA / PIO pattern buffer**:
1. **Hold `CLKREF = 0 V`** (gated off) and pulse `RSTB` (`0 V → VPWR`) so the first `CLKFB_BUF` rising edges after Word 1 deterministically latch `bb_dn = 1`.
2. **Stream the 66-clock burst (`Word 1` + `Word 2`) at `f_SCLK = 10.0 MHz` (`T_bit = 100 ns`)**:
   - **300 K TT (`÷8`, `200 MHz → 1,600 MHz`)**: Word 1 = **`0xC0040400`** (`DM=1, SB=1, FCW_kick=16, KI_slew=16` = `0.25` FCW LSB/`SYSCLK`) followed immediately by Word 2 = **`0x00010028`** (`DM=0, SB=0, KI=4, KP=80`). Across the `33 × 100 ns = 3.30 µs` Word 2 shift (`~687` `SYSCLK` edges at `208.7 MHz`), `intg` slews downward by `687 × 0.25 ≈ 171.8` LSBs (`180 → 8.2`), landing squarely inside the `[0..32]` active passband at the exact 66th `posedge SCLK` (`LATCH = 1`).
   - **4.2 K NIST (`÷8`, `134 MHz → 1,072 MHz`)**: Word 1 = **`0xC0060100`** (`DM=1, SB=1, FCW_kick=4, KI_slew=24` = `0.375` FCW LSB/`SYSCLK`) followed immediately by Word 2 = **`0x00010020`** (`DM=0, SB=0, KI=4, KP=64`) at `f_SCLK = 9.0 MHz` (`T_bit = 111 ns`, `3.67 µs` = `~494` `SYSCLK` edges × `0.375` = `185` LSBs → `FCW ≈ 3..5`, or `f_SCLK = 9.5 MHz` → `175` LSBs → `FCW ≈ 5`).
3. **Un-gate `CLKREF`** synchronously with (or within `< 20 ns` of) the 66th `posedge SCLK` so the closed-loop PI + 1-bit SDM controller immediately acquires phase lock without underflowing past `FCW = 0`.

---

### Step 6 — Lock Verification & Troubleshooting Matrix

#### Positive Lock Verification Checklist
1. **Differential RF Outputs (`CLKOUT_P` / `CLKOUT_N`, Pads N8/N7 or U2/U3)**:
   - Frequency counter / spectrum analyzer reads **exact `N × f_REF`** (`1,600.0 MHz` for `200.0 MHz × 8` at 300 K; `1,072.0 MHz` for `134.0 MHz × 8` at 4.2 K) and **tracks live `±2–5%` steps on `f_REF` 1-for-1**!
   - High-impedance oscilloscope shows `180°` complementary waveforms (`~1.90 Vpp` at 300 K `1.80 V`; `2.15–2.57 Vpp` at 4.2 K `2.35/2.55 V`), with bang-bang limit-cycle RMS period jitter `σ_T ≈ 10–19 ps` (300 K `SB=0`) and `~31–38 ps` (4.2 K).
2. **Lock Monitor Pad (`PDN_MON`, Pad N9)**:
   - Because `PDN_MON` is driven through the AC-coupled `ro_output_buffer_ms_2` (`19.6 fF + 5.1 kΩ`), **locked operation produces recurring negative-going rail-to-rail pulses (`VPWR → 0 V → VPWR`, `~1 ns` width)** every `15–120 ns` as the bang-bang PI loop flips `bb_dn` across zero phase error.
   - **Unlocked / Railed / Dead-Locked operation leaves `PDN_MON` completely flat at `VPWR` DC** (`0` pulses), because `PDP` never toggles!

#### Silicon Erratum C — Out-of-Range `CLKREF` Unsigned Modulo-512 Integrator Wrap-Around
If `N · f_REF` lies **below `f_min(FCW=0)`** (e.g., `f_REF = 90 MHz × 8 = 720 MHz < 1,175.6 MHz` at 300 K, or `75 MHz × 8 = 600 MHz < 922.8 MHz` at 4.2 K) or **above the buffer cutoff**, `bb_dn` stays permanently stuck at `1` (or `0`). Because `intg` is an **unsigned 16-bit counter without saturation**, `FCW` slews down past `0` and **wraps modulo-512 to `FCW = 511`** (`f_CKI = 4.49 GHz`), immediately exceeding the AC-coupled buffer passband ceiling, muting `CLKIN`/`SYSCLK`, and freezing the PLL in a silent or wrong-frequency state with `PDN_MON` flat at `VPWR` DC!

#### Complete Lab Troubleshooting Matrix

| Observed Lab Symptom | Physical Root Cause in `pll_top_wrapper_gds` | Immediate Corrective Action |
| :--- | :--- | :--- |
| `CLKOUT_P = VPWR_OUT` DC, `CLKOUT_N = 0 V` DC, `I_VPWR ≈ 1.4 mA`, `I_VPWR_OUT ≈ 0.19 mA` right after `RSTB` | **Normal Cold-Reset Dead-Lock (Erratum A)**: `FCW_IC = 180` (`3.68 GHz`) exceeds `~2.25 GHz` AC buffer cutoff | Proceed to Step 4 (`0xC0000400`) or Step 5 (2-Word SPI Kickstart) |
| Still `0 Vpp` on `CLKOUT_P` after sending `0xC0000400` at 300 K | Missing **33rd `posedge SCLK` while `LATCH = 1`**, or `RSTB` still low | Scope `SCLK` + `LATCH` against Figure 2(b): `LATCH` must be HIGH *during* a rising edge of `SCLK` after all 32 data bits! |
| At **4.2 K (`1.80–2.10 V`)**, `I_VPWR ≈ 0.6–1.4 mA` changes with SPI, but `CLKOUT_P/N` stay flat DC | **4.2 K Threshold Asymmetry**: `pfet_01v8` `|V_TH| ≈ 0.96 V` mutes `0.5·VDD` AC buffer below `2.18 V` (Stage 1) / `2.35 V` (Stage 2) | Raise `VPWR` to **`2.35 V`** and `VPWR_OUT` to **`2.55 V`** (Step 1), then re-test `FCW = 0` (`0xC0000000`) and `FCW = 4` (`0xC0000100`) |
| `CLKOUT_P` wakes up after Word 1 (`DM=1`), then **immediately dies (`0 MHz`)** when Word 2 (`DM=0`) is sent | `intg` was still `> 40` (300 K) or `> 12` (4.2 K) when `DM` switched to `0`, or wrapped modulo-512 (`0 → 511`) during an uncalibrated pause | Check `Δt_active` & `KI_slew` (Procedure 5A/5B), and verify `CLKREF = 0 V` during pre-slew so `bb_dn = 1` |
| `CLKOUT_P` toggles after Word 2, but `f_OUT` does **not** track small `±2 MHz` tweaks on `CLKREF` and `PDN_MON` is flat DC | Target `N · f_REF` is outside passband, OR `SYSCLK_SEL = 11` (halted), OR `CKSEL = 00` (`÷2` Erratum B) | Use `CKSEL = 01` (`÷8`), `SYSCLK_SEL = 10`, set `f_REF = 200 MHz` (300 K) or `134 MHz` (4.2 K), pulse `RSTB`, and re-run Step 5 |
| `CLKOUT_P` amplitude reads `< 0.35 Vpp` instead of `~1.9–2.5 Vpp` | Direct DC `50 Ω` oscilloscope/analyzer load collapsing `2× scs130ms_clkbuf_16` CMOS output | Switch to `≥ 10:1` active high-Z RF probe or insert DC block + `450 Ω` series resistor (`10:1` into `50 Ω`) |

---

## 3. Rendered Post-GDS SPICE Waveforms of Expected Silicon Behaviour

### 3.1 33-Clock SPI Frame & Full Cold-Reset-to-Lock Kickstart Timeline

![33-Clock SPI Protocol and Post-GDS Two-Word Kickstart Waveforms](figures/bringup_spi_and_kickstart_waveforms.png)

- **Panels (a–b)** show the exact 33-clock SPI Word 1 stimulus (`0xC08C0400`) and the mandatory **33rd `posedge SCLK` with `LATCH = 1`** that transfers `sreg_r → sreg_latched_r`.
- **Panels (c–e)** show the full-chip post-GDS transient response at `300 K TT, 1.80 V, ÷8, f_REF = 200 MHz`:
  1. **`0 – 34.2 ns`**: Cold reset at `FCW_IC = 180` (`VCTRL = 1.576 V`, `f_CLKOUT_P = 0 MHz` muted).
  2. **`34.2 – 115.6 ns`**: Word 1 latches `DM = 1, FCW = 16, KI = 560`; `CLKOUT_P` immediately wakes at `1.67 GHz` (`VCTRL = 1.294 V`) while `intg` slews downward in the background (`CLKREF = 0, bb_dn = 1`).
  3. **`115.6 – 148.8 ns`**: Word 2 (`0x00010028`: `DM = 0, SB = 0, KI = 4, KP = 80`) shifts in and `CLKREF = 200 MHz` turns on.
  4. **`148.8 – 368.8 ns`**: Closed-loop PI + 1-bit SDM settles cleanly onto **`1,599.17 MHz` (`-0.052%` fixed-`150.0 ns`-tail error, `-0.041%` full-limit-cycle error, `0` cycle slips)**, with `bb_dn` toggling `4` times across zero phase error and `PDN_MON` firing crisp negative-going edge pulses on every polarity reversal.

### 3.2 Open-Loop DCO & Two-Stage AC-Coupled Buffer Passband (300 K vs. 4.2 K)

![Post-GDS Open-Loop DCO Characterization Across 300 K Corners and 4.2 K Models](figures/dco_openloop_rt_vs_cryo4k.png)

- **Panel (a)** contrasts the monotonic internal ring frequency `f_CKI` (`1.17 → 4.49 GHz` at 300 K TT; `1.65 → 6.25 GHz` at FF -40 °C; `0.83 → 2.88 GHz` at SS 85 °C) against the sharp **~2.25 GHz AC-coupled buffer passband cliff**, directly visualizing why `FCW_IC = 180` (`3.68 GHz`) mutes `CLKOUT_P`.
- **Panel (b)** zooms into the linear low-`FCW` active operating window (`K_DCO = 29.8 MHz/LSB` @ 300 K TT, `38.8 MHz/LSB` @ 4.2 K NIST `2.35/2.55 V`, `57.2 MHz/LSB` @ 4.2 K CoolCAD `1.80 V`).
- **Panel (c)** plots the two-stage 4.2 K supply wake-up curve (`Stage 1 CLKIN` waking at `VPWR ≥ 2.18 V` and `Stage 2 CLKOUT_P` reaching full `2.5+ Vpp` swing at `2.35 V / 2.55 V` split-rail or `≥ 2.45 V` single-rail).
- **Panels (d–f)** report `VCTRL(FCW)`, output duty cycle stretching toward the RC high-pass limit, and `P_core` vs. `P_out` (highlighting the unmistakable drop of `P_out` to `0.35 mW` static bleed above buffer cutoff).

### 3.3 Room-Temperature (300 K) Closed-Loop Startup-Locking & Mod-512 Wrap Diagnostic

![300 K Post-GDS Closed-Loop Startup-Locking Waveforms](figures/pll_closedloop_lock_300k.png)

- **Panels (a–b)** demonstrate the **4 strict standardized-`150.0 ns`-tail verified 300 K locks** (`[t_stop - 150.0 ns, t_stop]`, zero per-run window selection): `220 MHz → 1,760.22 MHz (+0.012%)`, `200 MHz → 1,599.17 MHz (-0.052% SB=0)`, `200 MHz → 1,598.65 MHz (-0.085% UB_FCW=1)`, and `200 MHz → 1,596.45 MHz (-0.222% SB=1` integer step `< 0.35%` gate). *(Seven additional operable 300 K active bang-bang phase-tracking runs — `180 MHz SB=0`, `÷32 50 MHz`, `SS 85 °C 160 MHz`, `÷16 100 MHz`, `200 MHz UB=11`, `1.80 → 1.76 V` live supply ramp, and `FF -40 °C 237.5 MHz` — exhibit active `bb_dn` toggling and `1.89–1.92 Vpp` differential output swing, and are tabulated separately in Section 3.5B as finite-`150.0 ns`-simulation-window-limited bang-bang runs without being overclaimed as `<0.25%` fixed-tail passes).*
- **Panel (c)** shows a steady-state nanosecond oscilloscope zoom (`220 → 1,760.2 MHz`: `CLKOUT_P` vs. `CLKOUT_N` `180°` differential `1.91 Vpp`, phase-aligned `CLKREF` & `CLKFB`, and a live `bb_dn` transition triggering the negative-going `PDN_MON` pulse at `t ≈ 352.7 ns`).
- **Panel (d)** contrasts locked `200 MHz` operation against an out-of-range `90 MHz` reference (`target 720 MHz < f_min = 1,175.6 MHz`), capturing the unsigned 16-bit integrator underflowing `FCW: 16 → 0 → 511` (`VCTRL` jumping to `1.70 V` at `t ≈ 298 ns`) and `PDN_MON` going flat DC.

### 3.4 Cryogenic 4.2 K Closed-Loop Startup-Locking & 300 K vs. 4.2 K Benchmark Summary

![4.2 K Post-GDS Closed-Loop Startup-Locking Waveforms](figures/pll_closedloop_lock_cryo4k.png)

- **Panels (a–b)** verify all **10 standardized-fixed-tail 4.2 K (`-269 °C`) closed-loop phase locks** (`[t_stop - 300.0 ns, t_stop]` across all 9 NIST-calibrated 4.2 K modes and `[t_stop - 150.0 ns, t_stop]` on Raw CoolCAD `1.80 V`, `|freq_err| ≤ 0.168% < 0.25%` and `|fb_err| ≤ 0.239% < 0.25%`): **`÷8` (`134 → 1,072 MHz` across `SB=0` `-0.070%`, `SB=1` `+0.167%`, `UB=11` `-0.040%`, and `1.80 → 2.35/2.55 V` Supply-Ramp + 2-Word SPI `+0.058%`)**, **`÷8` (`140 → 1,120 MHz` `UB_FCW=1` `+0.112%`)**, **Unified Single-Rail `2.45 V` `÷8` (`141.25 → 1,130 MHz` `-0.034%`)**, **`÷16` (`67 → 1,072 MHz` `UB=00` `-0.077%` & `UB_FCW=1` `+0.156%`)**, **`÷32` (`33.5 → 1,072 MHz` `+0.168%`)**, and **Raw CoolCAD `1.80 V` (`262.5 → 2,100 MHz` `UB_FCW=1` `+0.036%`)**, alongside the `75 MHz` unlocked modulo-512 wrap diagnostic.
- **Panel (c)** zooms into 4.2 K steady-state differential `CLKOUT_P/N` (`2.53 / 2.10 Vpp` @ `140 → 1,121.3 MHz`), phase-locked `140.0 MHz` `CLKREF`/`CLKFB`, and `PDN_MON` pulsing `2.47 Vpp` on the `bb_dn` phase flip at `t ≈ 932.5 ns`.
- **Panel (d)** summarizes steady-state `P_core + P_out` power dissipation and bang-bang limit-cycle RMS period jitter across standardized-tail verified 300 K and 4.2 K operating points.

### 3.5 Post-GDS Closed-Loop SPICE Benchmark Tables (Standardized Fixed-Tail Policy)

#### 3.5A — Strict Standardized-Tail Verified Closed-Loop Locks (`14` Total: `4` @ 300 K `150.0 ns` Tail + `10` @ 4.2 K `300.0 / 150.0 ns` Tail)

All 14 runs complete `t_end == t_stop` with zero per-run window cherry-picking, active rail-to-rail `bb_dn` phase-tracking limit cycles (`3–14` edges), negative-going `PDN_MON` lock pulses (`1.89–2.54 Vpp`), and `|freq_err| < 0.25%` (`< 0.35%` for un-dithered integer `SB=1` at 300 K where `1 FCW LSB ≈ 1.9%`):

| Regime / Model | Supply (`VPWR` / `VPWR_OUT`) | Divider (`CKSEL`) & Mode | Fixed Tail (ns) | `f_REF` → `f_TARGET` (MHz) | Measured `f_OUT` (MHz) | `OUT` / `FB` Error | `bb_dn` Edges | `FCW` / `VCTRL` | Diff Swing (`P` / `N`) | `σ_T,rms` (ps) | Power `P_core + P_out` |
| :--- | :---: | :--- | :---: | :---: | ---: | :---: | :---: | :---: | :---: | ---: | :---: |
| **300 K TT 27 °C** | `1.80 / 1.80 V` | `÷8` (`01`), `SB=0` SDM | `150.0` | `220.0 → 1,760.0` | `1,760.22` | `+0.012%` / `-0.009%` | `8` | `19.61` / `1.307 V` | `1.91 / 1.87 Vpp` | `9.2` | `4.28 + 4.38 = 8.65 mW` |
| **300 K TT 27 °C** | `1.80 / 1.80 V` | `÷8` (`01`), `SB=0` SDM | `150.0` | `200.0 → 1,600.0` | `1,599.17` | `-0.052%` / `-0.078%` | `4` | `13.79` / `1.285 V` | `1.91 / 1.88 Vpp` | `12.1` | `3.74 + 4.10 = 7.83 mW` |
| **300 K TT 27 °C** | `1.80 / 1.80 V` | `÷8` (`01`), `UB_FCW=1, SB=1` | `150.0` | `200.0 → 1,600.0` | `1,598.65` | `-0.085%` / `-0.005%` | `4` | `13.78` / `1.285 V` | `1.91 / 1.88 Vpp` | `31.6` | `3.79 + 4.05 = 7.84 mW` |
| **300 K TT 27 °C** | `1.80 / 1.80 V` | `÷8` (`01`), `SB=1` Integer | `150.0` | `200.0 → 1,600.0` | `1,596.45` | `-0.222%` / `-0.261%` | `3` | `13.58` / `1.284 V` | `1.91 / 1.88 Vpp` | `13.2` | `3.68 + 4.09 = 7.77 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷8` (`01`), `SB=0` SDM | `300.0` | `134.0 → 1,072.0` | `1,071.25` | `-0.070%` / `-0.001%` | `7` | `3.72` / `1.461 V` | `2.58 / 2.16 Vpp` | `33.4` | `5.64 + 6.56 = 12.21 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷8` (`01`), `SB=1` Nom | `300.0` | `134.0 → 1,072.0` | `1,073.79` | `+0.167%` / `+0.239%` | `6` | `3.79` / `1.462 V` | `2.56 / 2.14 Vpp` | `34.1` | `5.64 + 6.57 = 12.22 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷8` (`01`), `UB=11, SB=1` | `300.0` | `134.0 → 1,072.0` | `1,071.57` | `-0.040%` / `-0.066%` | `8` | `3.71` / `1.461 V` | `2.57 / 2.14 Vpp` | `24.4` | `5.72 + 6.57 = 12.29 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷8` (`01`), `UB_FCW=1, SB=1` | `300.0` | `140.0 → 1,120.0` | `1,121.26` | `+0.112%` / `+0.179%` | `14` | `5.03` / `1.467 V` | `2.53 / 2.10 Vpp` | `29.0` | `5.99 + 6.70 = 12.69 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷8` Supply-Ramp + 2-Word SPI | `300.0` | `134.0 → 1,072.0` | `1,072.62` | `+0.058%` / `+0.072%` | `6` | `3.77` / `1.461 V` | `2.57 / 2.16 Vpp` | `33.5` | `5.68 + 6.57 = 12.26 mW` |
| **4.2 K NIST Cryo** | `2.45 / 2.45 V` | `÷8` (`01`), Unified Single-Rail | `300.0` | `141.25 → 1,130.0` | `1,129.61` | `-0.034%` / `-0.054%` | `4` | `2.45` / `1.474 V` | `2.55 / 2.25 Vpp` | `35.5` | `6.51 + 6.31 = 12.82 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷16` (`10`), `SYSCLK=10, UB=00` | `300.0` | `67.0 → 1,072.0` | `1,071.18` | `-0.077%` / `+0.103%` | `4` | `3.72` / `1.461 V` | `2.60 / 2.22 Vpp` | `39.7` | `4.88 + 6.54 = 11.42 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷16` (`10`), `SYSCLK=10, UB_FCW=1` | `300.0` | `67.0 → 1,072.0` | `1,073.67` | `+0.156%` / `-0.049%` | `6` | `3.77` / `1.462 V` | `2.55 / 2.13 Vpp` | `32.5` | `5.02 + 6.55 = 11.56 mW` |
| **4.2 K NIST Cryo** | `2.35 / 2.55 V` | `÷32` (`11`), `SYSCLK=00, UB_FCW=1` | `300.0` | `33.5 → 1,072.0` | `1,073.80` | `+0.168%` / `-0.159%` | `6` | `3.79` / `1.462 V` | `2.58 / 2.17 Vpp` | `32.3` | `4.93 + 6.57 = 11.50 mW` |
| **4.2 K CoolCAD Raw** | `1.80 / 1.80 V` | `÷8` (`01`), `UB_FCW=1` | `150.0` | `262.5 → 2,100.0` | `2,100.76` | `+0.036%` / `+0.052%` | `10` | `3.85` / `0.980 V` | `1.94 / 1.88 Vpp` | `16.4` | `6.61 + 6.27 = 12.88 mW` |

#### 3.5B — Finite-Simulation-Window-Limited Bang-Bang Tracking Runs (`sim_window_limited_bangbang` — Not Claimed as `<0.25%` Fixed-Tail Locks)

Because a single bang-bang limit cycle spans `~80–160 ns` while full-flat post-GDS BSIM4 transient runs are wall-clock bounded (`~320–495 ns` at 300 K), the following operable runs exhibit active rail-to-rail `bb_dn` toggling (`2–5` edges) and full `1.89–1.94 Vpp` differential output swing, but their fixed `150.0 ns` tail window averages over `~1.0–1.5` asymmetric bang-bang half-cycles:

| Run ID & Configuration | `f_REF` → `f_TARGET` | Fixed-`150 ns`-Tail `f_OUT` (`OUT` / `FB` Err) | `bb_dn` Edges / Tail Cycle Slips | Full-Limit-Cycle Error (Where `≥2` Rises in Tail) | Classification |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `cl_rt_tt_div8_180m_sb0` (`300 K TT ÷8`) | `180 → 1,440 MHz` | `1,436.34 MHz` (`-0.254%` / `-0.135%`) | `4` edges / `0` slips | **`+0.027%`** (`1,440.39 MHz`) | `sim_window_limited_bangbang` (`0.004%` over `0.25%` fixed-tail gate) |
| `cl_rt_tt_div32_50m` (`300 K TT ÷32, SYS=10`) | `50 → 1,600 MHz` | `1,601.30 MHz` (`+0.082%` / `-0.462%`) | `2` edges / `0` slips | `< 1` full limit cycle in `150 ns` (`7` ref cycles) | `sim_window_limited_bangbang` |
| `cl_rt_ss_85c_div8_160m` (`300 K SS 85 °C ÷8`) | `160 → 1,280 MHz` | `1,284.97 MHz` (`+0.388%` / `+0.448%`) | `2` edges / `0` slips | `< 1` full limit cycle in `150 ns` | `sim_window_limited_bangbang` |
| `cl_rt_tt_div16_100m` (`300 K TT ÷16`) | `100 → 1,600 MHz` | `1,608.51 MHz` (`+0.532%` / `+0.547%`) | `2` edges / `0` slips | `< 1` full limit cycle in `150 ns` | `sim_window_limited_bangbang` |
| `cl_rt_tt_div8_200m_ub11` (`300 K TT ÷8, UB=11`) | `200 → 1,600 MHz` | `1,591.08 MHz` (`-0.558%` / `-0.594%`) | `5` edges / `0` slips | `-0.612%` (wider `KP=96, UB=11` limit cycle) | `sim_window_limited_bangbang` |
| `cl_rt_tt_div8_200m_methodB_live_ramp` (`1.80→1.76 V`) | `200 → 1,600 MHz` | `1,611.17 MHz` (`+0.698%` / `+0.835%`) | `2` edges / `0` slips | Settling after `40 mV` live `VPWR` droop | `sim_window_limited_bangbang` |
| `cl_rt_ff_m40c_div8_237p5m` (`300 K FF -40 °C ÷8`) | `237.5 → 1,900 MHz` | `1,917.77 MHz` (`+0.935%` / `+1.030%`) | `4` edges / `1` slip | **`+0.013%`** (`1,900.24 MHz` post-capture) | `sim_window_limited_bangbang` |
| `cl_4k_coolcad_raw_1p80v_div8_262p5m` (`UB=00`) | `262.5 → 2,100 MHz` | `2,113.19 MHz` (`+0.628%` / `+0.612%`) | `3` edges / `0` slips | Un-damped `UB_FCW=0` companion (`UB_FCW=1` passes `+0.036%`) | `sim_window_limited_bangbang` |

#### 3.5C — Post-GDS Hardware-Limit & Out-of-Range Diagnostics (`hardware_limit_diagnostics`, `expected_locked = False`)

| Diagnostic Run(s) | Regime | Observed Post-GDS Behavior | Documented Silicon Erratum |
| :--- | :---: | :--- | :--- |
| `cl_rt_tt_div8_135m_methodB_zerospi`, `cl_rt_tt_div8_200m_methodB_zerospi_fastramp_diag`, `cl_4k_nist_zerospi_ramp_deadzone_diag`, `cl_4k_coolcad_raw_supplyramp_1word_div8_250m` | 300 K & 4.2 K | `FCW` remains stuck at `180..183`; `CLKOUT_P/N = 0 MHz` (`0 Vpp`) across uniform `VPWR` supply ramps without 2-word SPI (`DM=1`) wake-up | **Erratum A**: Reset `FCW_IC = 180` exceeds AC buffer cutoff; lowering `VPWR` collapses `0.5·VPWR - \|V_TH,p\|` simultaneously |
| `cl_rt_tt_div2_800m`, `_650m`, `_pi`, `_sys11`, `cl_4k_nist_div2_550m_sys10` | 300 K & 4.2 K | `CKSEL=00` (`÷2`, `SYSCLK_SEL=10`) either misses feedback edges (`537 MHz` vs `800 MHz`) or wraps `intg` (`180 → 4 → 508`) and mutes output | **Erratum B**: `f_DCO/2` (`550–800 MHz`) violates `dpll_con_2` HVT 15-bit subtractor setup & `tspc_0` `CLK1G` minimum low-pulse width (+ floating `mux4_1_2.A0` at `SYS=00`) |
| `cl_rt_tt_div8_90m_unlocked` (`90 MHz`), `cl_4k_nist_div8_75m_unlocked_diag` (`75 MHz`) | 300 K & 4.2 K | Target `N · f_REF < f_min(FCW=0)` drives `bb_dn = 1` continuously, underflowing unsigned `intg` modulo-512 (`16 → 0 → 511`); `PDN_MON` goes flat DC | **Erratum C**: Unsigned 16-bit integrator wraps modulo-512 when `N · f_REF` is outside active passband |
