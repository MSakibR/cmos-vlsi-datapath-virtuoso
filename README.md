# Cadence Virtuoso CMOS VLSI Library (`my_vlsi_240`)

Custom IC schematic and testbench library built in **Cadence Virtuoso (OpenAccess)** covering fundamental MOS/logic cells, arithmetic/mux blocks, a control unit, and DC/Maestro testbenches.

## Included Cells & Testbenches

- **Transistor & Gates:** `nmos_schematic`, `Inverter`, `nand_gate`, `nor_gate`, `xor`
- **Datapath & Control:** `full_adder`, `2-3_mux`, `Control_Unit`
- **Testbenches & Analysis:** `nmos_Testbench`, `inverter_Testbench`, `nand_gate_Testbench`, `nor_gate_Testbench` (including `maestro_1` and `maestro_main`), `xor_Testbench`, `Full_adder_Testbench`, `2-3_mux_Testbench`, `Control_Unit_Testbench`, and `dc_analysis`

## Repository Layout

- `my_vlsi_240/`: OpenAccess library (`.oalib`, `cdsinfo.tag`, `data.dm`, cell schematics/symbols, and Maestro states).
- `docs/`: Optional exported schematic, symbol, and waveform images.
- `exports/`: Optional netlist/SPICE exports.

## Usage Notes

- Reference `my_vlsi_240` in your `cds.lib` file before opening in Virtuoso.
- Lock files (`*.cdslck*`), backup schematics (`*.oa-`), and heavy run outputs are ignored via `.gitignore`.

## Local Setup & Push Commands

```bash
mkdir virtuoso-cmos-vlsi-240 && cd virtuoso-cmos-vlsi-240
unzip /path/to/my_vlsi_240.zip
git init
git branch -M main
# Add .gitignore and README.md
git add .
git commit -m "feat: add Cadence Virtuoso my_vlsi_240 library and testbenches"
git remote add origin https://github.com/<your-username>/virtuoso-cmos-vlsi-240.git
git push -u origin main
```
