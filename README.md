# Hardware DFM Toolkit: KiCad DRC Rules, Anti-Substitution BOM & Tolerance Cost Matrices

Open-source DFM design rules, turnkey BOM governance templates, and empirical cost/metrology reference tables for mechanical engineers (ME), electronics engineers (EE), and hardware supply-chain teams scaling from EVT/DVT prototypes to production.

Maintained by the DFM & metrology engineering desk at **[Grecure Direct Manufacturing](https://grecure.com)** (Shanghai–Suzhou corridor specialist plant network · independent pre-shipment ZEISS CMM / 3D AOI / X-Ray QC).

## Included Engineering Files in This Repository
- [`kicad/grecure-vippo-bga-class3.kicad_dru`](./kicad/grecure-vippo-bga-class3.kicad_dru) — Drop-in KiCad 7/8/9 Custom Design Rules enforcing IPC-6012 Class 3 annular rings, bottom-up `BGA_FINE_PITCH` (`0.090 mm`) region overrides, net-independent `physical_clearance` via-in-pad solder-wicking warnings, drill hole-to-hole wall-blowout spacing, and `3.0 mm` SMT depaneling rail keepout warnings.
- [`bom/turnkey-pcba-anti-substitution-bom.csv`](./bom/turnkey-pcba-anti-substitution-bom.csv) — Production turnkey BOM template locking exact MPNs, franchised distributor channels, pre-approved Tier-1 passive alternates, and strict written-signoff substitution gates.

---

## 1. CNC Dimensional Tolerance & Surface Roughness (`Ra`) Cost Multiplier Matrix

Benchmarked across 100-piece prismatic `AL6061-T6` and `SUS316L` production lots (nominal feature dimensions `30–120 mm`).

| Tolerance Class | Metric Band | Imperial Band | Relative Cost Multiplier | Required Machining & Metrology Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **ISO 2768-m (Medium)** | `±0.30 mm` | `±0.012 in` | **1.00× (Baseline)** | Standard high-feed 3/5-axis rough + finish; AQL digital caliper & height gauge |
| **ISO 2768-f (Fine)** | `±0.15 mm` | `±0.006 in` | **1.15× – 1.25×** | Dedicated finishing endmill + in-machine spindle probe; sample CMM audit |
| **Precision Structural** | `±0.020 mm` | `±0.0008 in` | **1.40× – 1.65×** | Stress-relief semi-finish allowance + tool wear offset; critical-datum ZEISS CMM |
| **Bearing Fit (ISO H7)** | `±0.010 mm` | `±0.0004 in` | **1.85× – 2.30×** | Precision boring/reaming in 20 °C climate shop; Go/No-Go plug gauge + CMM |
| **Ultra-Precision** | `±0.005 mm` | `±0.0002 in` | **2.60× – 3.80×** | Jig grinding / Wire EDM / diamond turning + 100% serialized ZEISS CMM report |

- **Roughness & EMC Finishing Rules**:
  - `Ra 3.2 μm` (`1.00×`) -> optimal before `#120–#180` glass bead blasting (blasting normalizes aluminum to `Ra 1.8–2.6 μm`, making `Ra 0.8 μm` [`1.35×–1.55×`] wasted cost on blasted cosmetic walls).
  - Sulfuric Type II anodizing (`8–18 μm`) is an electrical insulator (`> 10⁹ Ω`) and shrinks internal bores by `12–15 μm` (`40–50 μm` on Type III hardcoat). For RoHS 3 RF/EMI grounding (`< 0.8–5.0 mΩ/in²`), specify **SurTec 650 (`MIL-DTL-5541 Type II Class 3`)** or selective masked pads.

Full tables: **[CNC Tolerance & Roughness Multipliers (PB-CNC-02)](https://grecure.com/engineering/cnc-tolerance-iso2768-cost-multipliers)** · **[Anodizing vs. SurTec 650 EMC & Bore Growth Matrix (PB-FIN-06)](https://grecure.com/engineering/anodizing-vs-surtec-650-conductivity-salt-spray-matrix)**

---

## 2. Injection Mold Steel Selection (`Al 7075` / `P20` / `NAK80` / `S136` / `H13`) & Break-Even

Amortized total unit cost on `80–150 mm` thermoplastic housings typically crosses from 5-axis CNC / urethane vacuum casting into bridge injection tooling at **250 – 450 cumulative units**:

| Cavity Steel Grade | Hardness | Guaranteed Shot Life | NRE Multiplier | Optimal Resin & Program Fit |
| :--- | :--- | :--- | :--- | :--- |
| **AL7075-T6 / QC-10** | `150 HB` | `500 – 5,000` | **0.60× – 0.75×** | Fast 10–14d DVT bridge runs in unfilled ABS, PP, PC+ABS |
| **P20 (`1.2311`)** | `28–32 HRC` | `50,000 – 150,000` | **1.00× (Baseline)** | 18–22d T1 industrial housings (ABS, PC+ABS, POM); 100% buyer-owned title |
| **NAK80 (`Ni-Al-Cu`)** | `37–41 HRC` | `200,000 – 300,000` | **1.18× – 1.30×** | High-cosmetic SPI A2 / fine VDI housings with zero heat-treat distortion |
| **S136 (`1.2083`)** | `48–52 HRC` | `300,000 – 500,000+` | **1.35× – 1.55×** | Optical mirror SPI A1 (PC/PMMA), medical & corrosive UL94 V-0 FR resins |
| **H13 (`1.2344`)** | `48–52 HRC` | `500,000 – 1,000,000+` | **1.40× – 1.65×** | Abrasive glass-filled `PA66-GF30`, `PBT-GF30`, `PEEK` & high-volume series |

Full table: **[Injection Mold Steel Life & CNC Break-Even Matrix (PB-MLD-04)](https://grecure.com/engineering/injection-mold-steel-p20-nak80-h13-break-even)**

---

## 3. HPDC Die Casting IP67 Porosity, Turnkey PCBA (`IPC Class 3`) & ISTA-3A ESD Foam

- **Pressure-Tight HPDC Aluminum (`ADC12 / A380`)**: Rapid die-wall solidification forms a `0.30–0.60 mm` dense chill skin. Hold post-cast CNC machining stock on IP67 O-ring/gasket flanges to **`0.20–0.35 mm` (`<= 0.40 mm` max cut)** so cutters never breach internal shrinkage pores; pair `ASTM E505 Level 1–2` vacuum HPDC or post-CNC `MIL-STD-276A` vacuum impregnation + `100%` dry differential pressure-decay testing (`+50 kPa`, `<= 15 Pa` drop / 10s). Reference: **[Die Casting ASTM E505 Porosity & IP67 Guide (PB-CST-05)](https://grecure.com/engineering/die-casting-porosity-astm-e505-ip67-cnc-guide)**
- **Turnkey SMT / PCBA (`IPC-A-610 Class 2 vs. Class 3`)**: Upgrading critical industrial/medical boards to **IPC Class 3** adds **`1.22×–1.38×`** to PCB/SMT conversion cost (BOM unchanged) while enforcing unbroken `IPC-6012` annular rings (`>= 50 μm` external), `<= 25%` SMD overhang, `IPC-4761 Type VII` VIPPO on `<= 0.5 mm` pitch BGAs, and `<= 15%–20%` X-ray void limits. Reference: **[IPC Class 2 vs. Class 3 PCBA & Box-Build Matrix (PB-EMS-07)](https://grecure.com/engineering/pcba-ipc-class-2-vs-class-3-xray-box-build)**
- **3D-STEP ESD Foam & ISTA 3A Parcel Drop (`< 50–65 G` across 17 drops incl. `910 mm / 36 in` 2× drop)**: Specify permanent carbon-loaded closed-cell **ESD XLPE (`10⁶–10⁹ Ω` per `IEC 61340-5-1`)** instead of humidity-dependent pink surfactant foam (`35 kg/m³` for `0.1–0.8 kg` devices; `45 kg/m³` for `0.8–3.5 kg`; `65 kg/m³` for `3.5–12.0 kg`), with `+5 mm` zero-contact relief pockets around protruding SMA/BNC connectors. Reference: **[3D STEP ESD Foam & ISTA 3A Guide (PB-PKG-03)](https://grecure.com/engineering/3d-step-esd-foam-ista-3a-guide)**
- **B2B Sourcing Governance**: Compare 8 contractual dimensions (margin transparency, Tier-2 subcontracting ban, independent ZEISS CMM/AOI pre-balance QC gates, and 50/50 payment milestones): **[Direct-Contract + Independent QC vs. Marketplaces vs. Brokers (PB-GOV-01)](https://grecure.com/engineering/direct-contract-vs-marketplace-vs-trading)**

## License
MIT (KiCad DRC & BOM templates) / CC BY 4.0 (Engineering reference tables) — [Grecure Direct Manufacturing](https://grecure.com/engineering).
