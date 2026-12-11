# 1×4 Microstrip Patch Antenna Array — 2.45 GHz (Ansys HFSS)

A four-element linear array of inset-fed rectangular patches on FR-4, designed and simulated in Ansys HFSS for the 2.4 GHz ISM band (Wi-Fi, Bluetooth, IoT). Built as a wireless-communication course project.

<p align="center">
  <img src="images/hfss_model_3d.png" width="70%" alt="HFSS model of the 1x4 array inside the radiation box">
</p>

## Design

| Parameter | Symbol | Value |
|---|---|---|
| Target frequency | f₀ | 2.45 GHz |
| Substrate | — | FR-4 epoxy, εr = 4.4, tan δ = 0.02 |
| Substrate height | h | 1.6 mm |
| Patch length (resonant) | Lp | 27 mm |
| Patch width | Wp | 45 mm |
| Inset depth / gap | x₀ / g | 6.5 mm / 1.5 mm |
| 50 Ω feed width | Wf | 3.04 mm |
| Element spacing (centre to centre) | d | 60 mm (≈ 0.49 λ₀) |
| Board size | — | 67.5 × 244 mm |
| Conductor | — | Copper (finite conductivity), 17 µm |

Each patch is fed by its own 50 Ω inset microstrip line that runs to the board edge. The four lines terminate on a single wave port with four terminals (HFSS *Driven Terminal* solution), so the array can be excited element by element or all together.

<p align="center">
  <img src="images/layout_top.png" width="28%" alt="Top copper layout">
  &nbsp;&nbsp;
  <img src="images/element_closeup.png" width="30%" alt="Inset-fed patch element">
</p>

## Simulation setup

- Ansys Electronics Desktop / HFSS 2018.2, Driven Terminal
- Adaptive solution at 2.45 GHz, ΔS = 0.02
- Interpolating sweep 2–3 GHz, 451 points
- Air box with radiation boundary, ≈ λ₀/2 clearance

## Results (current model)

| Metric | Result |
|---|---|
| Resonant frequency | 2.518 GHz |
| Minimum S₁₁ (terminal 1) | −19.28 dB |
| Peak realized gain | 3.3 dBi (terminal 1 excited only, see below) |

<p align="center">
  <img src="images/s11.png" width="48%" alt="S11 of terminal 1">
  <img src="images/gain_3d.jpg" width="48%" alt="3D gain pattern">
</p>

## Known limitations and next steps

These came out of a review of the saved project and are the next items to fix:

1. **Only element 1 is excited in the far-field results.** In *HFSS → Fields → Edit Sources*, terminal 1 is 1 V and terminals 2–4 are 0 V. The 3.3 dBi gain is therefore one patch radiating with three passive neighbours, not the array. Setting all four terminals to 1 V / 0° gives the true array pattern and gain. This is a post-processing setting, so no re-solve is needed.
2. **Resonance is 68 MHz high.** Lengthening Lp moves it down; a parametric sweep of Lp from 27.4 to 28.2 mm in 0.1 mm steps should bracket 2.45 GHz. Re-check the inset depth after retuning.
3. **S-parameters show terminal 1 only.** Report St(1,1) to St(4,4), the coupling terms St(1,2), St(2,3), and the active reflection with all ports driven.
4. **Adaptive passes are capped at 6.** Raise the maximum to 10–15 and confirm ΔS converges.
5. **No feed network yet.** A 1-to-4 corporate divider (T-junctions with 70.7 Ω quarter-wave transformers) would turn this into a single-connector antenna for fabrication.
6. **Patches use a 60 mm pitch on 61 mm substrate tiles**, so board margins are 8 mm at one end and 11 mm at the other. Tie both duplicates to the same variable.

## Repository contents

```
hfss/project_array.aedt          HFSS project (results folder not included; re-solve after opening)
fabrication/top_layer_mm.dxf     Top copper + board outline, millimetres
docs/report.pdf                  Course report
docs/presentation.pptx           Course presentation
images/                          Figures used above
```

`top_layer_mm.dxf` is the exported layout with the HFSS air-box outline and a duplicate board outline removed, and the drawing units set to millimetres. The bottom layer is a solid ground plane over the whole board.

## Author

**Hussein Al-Saadi** — Communications Engineering
GitHub: [@Alsaadi-Hussein](https://github.com/Alsaadi-Hussein)

## License

Copyright © 2026 Hussein Al-Saadi. All rights reserved. Shared for viewing as part of a portfolio; see [LICENSE](LICENSE).
