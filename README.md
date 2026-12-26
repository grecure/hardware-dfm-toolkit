# Hardware DFM Toolkit — CNC Coating Allowances, Multilayer PCB/PCBA Rules & BOM Standards

Maintained by [**Grecure Direct Manufacturing**](https://grecure.com) (`engineering@grecure.com`) — Direct-contract 3/5-axis CNC, 1–24L turnkey PCBA, precision injection molding, HPDC die casting, and 3D-STEP protective packaging across vetted East China specialist plants.

## Repository Contents

| Artifact Path | Engineering Format | Target Workflow |
| :--- | :--- | :--- |
| [`eda-rules/grecure-multilayer-ipc-class2.kicad_dru`](./eda-rules/grecure-multilayer-ipc-class2.kicad_dru) | KiCad 7 / 8 / 9 Custom Design Rules (`.kicad_dru`) | Drop into KiCad project directory (`Board Setup -> Design Rules -> Custom Rules`) for 1–12L IPC-A-610 Class 2/3 manufacturability checks |
| [`templates/grecure-turnkey-pcba-bom-template.csv`](./templates/grecure-turnkey-pcba-bom-template.csv) | Standardized Turnkey BOM (`.csv`) | Anti-counterfeit franchised MPN lock, approved passive alternates, and explicit `DNP` callout schema |
| `README.md` (This Document) | Quantitative Reference Tables | Pre-plating CNC bore compensation, BGA Via-in-Pad (VIPPO) thresholds, DIN 16742 draft & sheet-metal bend K-factor rules |

---

## 1. CNC Surface Finish Growth & Pre-Machining Allowance Table

> **Critical GD&T Rule ([`/hardware/cnc-machining`](https://grecure.com/hardware/cnc-machining))**: Always state on your 2D GD&T PDF whether tight tolerances (`H7`, `±0.01 mm`) apply **BEFORE** or **AFTER** surface treatment. By default under ISO/ASME commercial practice, final inspection applies **post-finish** unless specified otherwise.

| Surface Finish / Standard | Total Film Thickness (`μm`) | Net Dimensional Build-Up per Surface (`μm`) | Diameter Change on Internal Bore (`ΔØ`) | Recommended Masking / Pre-Machining Strategy for `H6/H7` Datums & Threads |
| :--- | :--- | :--- | :--- | :--- |
| **Chromate Conversion (SurTec 650 / Trivalent Alodine)**<br>MIL-DTL-5541 Type II | `0.25 – 1.0 μm` | Negligible (`< 0.5 μm`) | `< 0.001 mm` | Zero pre-compensation required; preserves electrical grounding & EMI continuity on AL6061 / ADC12 |
| **Type II Sulfuric Anodize (Clear / Matte Black)**<br>MIL-A-8625 Type II | `10 – 18 μm` | `+5 to +9 μm`<br>(~50% penetrates, ~50% builds outward) | Bore shrinks by `0.010 – 0.018 mm` | Over-bore `H7` holes by `+0.012 mm` pre-anodize, OR silicone-plug mask precision bearing bores & `≤ M3` tapped holes |
| **Type III Hardcoat Anodize**<br>MIL-A-8625 Type III | `25 – 50 μm` | `+12.5 to +25 μm`<br>(50% penetration / 50% outward growth) | Bore shrinks by `0.025 – 0.050 mm` | **Mandatory silicone plugging / masking** on `H7` dowel/bearing bores and fine threads, OR post-anodize honing |
| **Electroless Nickel Plating (Mid/High-Phosphorus)**<br>ASTM B733 | `8 – 25 μm` | `+8 to +25 μm`<br>(100% outward deposition, uniform in blind holes) | Bore shrinks by `0.016 – 0.050 mm` | Pre-machine internal bores oversize by `2 × plating thickness`; chase or mask class `6H` threads above `12 μm` build |
| **Powder Coating (RAL Fine Texture / Outdoor UV)**<br>ASTM D3359 | `50 – 90 μm` | `+50 to +90 μm` (`+0.05 – 0.09 mm`) | Bore shrinks by `0.10 – 0.18 mm` | Always specify **high-temp masking tape & silicone plugs** on mating faces, grounding pads, and all threaded holes |

---

## 2. Multilayer PCB & Turnkey SMT PCBA DFM Thresholds ([`/hardware/pcb-pcba`](https://grecure.com/hardware/pcb-pcba))

| Parameter | Standard Cost Baseline (1× Multiplier) | High-Density HDI Tier (1.25× – 1.6×) | Production Verification Gate |
| :--- | :--- | :--- | :--- |
| **Layer Count & Base Laminate** | 1–12 Layers · Shengyi S1000-2M / Isola 370HR (`Tg 170–180 °C`) | 14–24 Layers · HDI Any-Layer / Rogers RO4350B RF Hybrid | Microsection Coupon + IPC-4101 Cert |
| **Min. Trace Width / Spacing (`1 oz / 35 μm Cu`)** | `0.10 / 0.10 mm` (`4 / 4 mil`) | `0.075 / 0.075 mm` (`3 / 3 mil`) | Automated Optical Inspection (AOI) on Inner Layers |
| **Mechanical Through-Hole Via (Drill / Pad)** | `Ø0.20 mm` drill / `Ø0.45 mm` pad (`0.125 mm` annular ring) | `Ø0.15 mm` drill / `Ø0.35 mm` pad · Laser Microvia `Ø0.10 / 0.25 mm` | Flying Probe / E-Test 100% Netlist |
| **BGA Pitch & Via-in-Pad Strategy** | `≥ 0.65 mm` pitch: Dog-bone fanout with tented/plugged vias | `≤ 0.50 mm` pitch (`0.35–0.50 mm`): **Mandatory IPC-4761 Type VII VIPPO** (Resin-plugged & copper-capped) | 3D SPI + 3D AOI + **BGA X-Ray Voiding `< 15%`** |
| **Controlled Impedance Tolerance** | `±10%` (`50 Ω` single-ended / `90 Ω` USB / `100 Ω` Diff) | `±5%` TDR-verified with coupon report per production panel | TDR Impedance Test Report Archived |
| **SMT Panelization & Edge Clearance** | `≥ 3.0 mm` component-to-edge, OR add `5.0 mm` breakaway rails + `3×` global fiducials (`Ø1.0 mm` Cu / `Ø2.0 mm` mask opening) | Depaneling via CNC router tab / laser cut for MLCC crack prevention within `2.0 mm` of V-score | Strain-Safe Depaneling & First-Article FCT |

---

## 3. Injection Molding, Sheet Metal & ESD Packaging Quick Rules

- **Injection Molding ([`/hardware/injection-molding`](https://grecure.com/hardware/injection-molding))**: Keep rib root thickness `≤ 50–60%` of nominal wall to prevent opposite-side cosmetic sink marks. Apply `≥ 1.5°` draft for `VDI 3400 #24` texture and `≥ 2.5°` draft for `VDI #30`. Steel molds (`P20`, `NAK80`, `S136`, `H13`) are **100% buyer-owned**.
- **Sheet Metal Bending ([`/hardware/sheet-metal`](https://grecure.com/hardware/sheet-metal))**: Specify **`AL5052-H32`** instead of brittle `AL6061-T6` for 90° bent chassis (`R_in = 1.0 × t`). Keep holes and PEM® cutouts `≥ 2t + R` away from bend lines and flange height `≥ 4 × t`.
- **HPDC Die Casting ([`/hardware/die-casting`](https://grecure.com/hardware/die-casting))**: Restrict post-CNC machining stock on `ADC12 / A380` castings to `0.4 – 0.6 mm` max so tooling stays within the dense outer chill skin and preserves `IP67` pressure tightness.
- **3D-STEP ESD Foam Inserts ([`/packaging/esd-foam-eva-cases`](https://grecure.com/packaging/esd-foam-eva-cases))**: Maintain `≥ 10–12 mm` permanent dissipative XLPE (`10⁶–10⁹ Ω` per `IEC 61340-5-1`) wall thickness between adjacent cavities and `≥ 15 mm` perimeter cushion for `ISTA 3A` 17-drop compliance. Never use corrosive amine-outgassing pink poly foam near optical lenses or ENIG gold contacts.

---

## License

Released under the [MIT License](./LICENSE). Free to integrate into internal hardware team checklists, KiCad templates, and procurement SOPs.
