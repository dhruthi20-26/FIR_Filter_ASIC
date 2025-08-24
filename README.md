# ASIC Implementation of 3rd‑Order Moving Average FIR Filter

This repository documents a full ASIC‑flow exercise for a 3rd‑order Moving Average FIR filter: from RTL to simulation to synthesis and layout.

## ✨ Summary
- **RTL:** Verilog implementation of 3rd‑order moving‑average FIR (4 taps) with simple testbench.
- **Simulation:** Xilinx Vivado for RTL sim; MATLAB used to generate quantized test vectors.
- **Synthesis:** Cadence Genus — area/power/timing reports captured.
- **Physical Design:** Cadence Innovus — floorplan, placement, CTS, routing and signoff checks.
- **Report:** See `docs/Report.pdf` for methodology, results, and references.

## 🧰 Tools
- Xilinx Vivado 2021.2, MATLAB (vector generation)
- Cadence Genus (synthesis), Cadence Innovus (P&R)

## 📁 Structure
```
FIR_Filter_ASIC/
├─ src/                # RTL + TB (add your .v files here)
├─ tb/                 # testbench assets (MATLAB vectors, etc.)
├─ scripts/            # synthesis / P&R scripts (if any)
├─ reports/            # area/power/timing
└─ docs/
   └─ Report.pdf
```

## 📝 How to Reproduce (suggested)
1. **Simulate RTL (Vivado/ModelSim):** Compile `src/` and `tb/` files → run behavioral sim.
2. **Vector generation (MATLAB):** Use the provided MATLAB script in `tb/` to create fixed‑point input (e.g., 16‑bit).
3. **Synthesize (Genus):** Use `.tcl` to read RTL, set clocks/IO constraints, and `compile`.
4. **P&R (Innovus):** Import netlist and constraints → floorplan → place → CTS → route → signoff.
5. **Collect results:** Save area/power/timing into `reports/`.

> Tip: Keep RTL modular (DFF wrappers, multiplies, adders) to make CDC/STA easier later.

## 📚 References
See the full project report for literature survey, equations, and detailed results.
