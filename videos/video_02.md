# Video 2 — Parts & Architecture

**Title:** *The 2 500 € Qubit Nobody Asked For*
**Link:** https://youtu.be/fFQSsPR6AU4

## Summary

Everything ordered so far has arrived. This video opens the boxes, then lays the parts for the experiment out on paper and draws how they connect. The green LED pumps the diamond, two lenses and a longpass filter pass the red fluorescence on to the photodetector, the ADF4351 generates microwaves near 2.87 GHz, and the Basys3 FPGA does the timing. The next step is to make the green LED blink.

The price in the title covers everything ordered so far, including some basic tools and a fire extinguisher. It does not cover the oscilloscope and the bench power supply, which we already had, or the missing microwave parts.

![Parts map: how the components connect](video_02_parts_map.jpg)

## New parts introduced

These are the relevant parts that were ordered, not a final bill of materials. The choice of LED is still open and will be decided by tests.

**Experiment**

- Diamond: Adamas Nanotechnologies MDNV700850um50mg (NV ensemble, 700–850 μm, 50 mg)
- FPGA board: Digilent Basys 3 (410-183)
- Microwave synthesizer: Analog Devices EVAL-ADF4351EB1Z
- Green LEDs, two candidates: Cree XLamp XE-G (XEGAGR-H2-0000-000-000000T6001) and Lumileds LUXEON Rubix (L1RX-GRN1000000000)
- LED driver: IRLZ44NPBF MOSFETs and TE RR03 3 W resistors (1.0–4.3 Ω)
- LED cooling: Würth 40906110254040 and ATS-54450W-C1-R0 heatsinks, 3M 8805 thermal tape
- Photodetector: Thorlabs DET36A2
- Optics: Thorlabs FELH0600 longpass filter and two ACL2520U-B aspheric condenser lenses
- Light shielding: Thorlabs BKF12 black aluminium foil

**Testing, tools, and safety**

- Thorlabs BNC cables, T3285 BNC T pieces, and FTK01 terminator kit
- Weller WE1010 soldering station, solder, flux, rosin, and desoldering pump
- Extech MN35 multimeter, caliper, screwdriver and tool kits, helping hand
- Breadboard, jumper wires, banana leads, and resistor, capacitor, and LED kits
- ESD mat, wrist strap, and Antistat 070-0017F earth-bonding plug
- Gloria KS 2 ST fire extinguisher (2 kg CO2)

## References

[1] [How to Use ADF4351: Examples, Pinouts, and Specs](https://docs.cirkitdesigner.com/component/5986ff25-5398-4619-bcec-24bb492c671b/adf4351)

[2] [An experimental CW signal generator based on the ADF4351](https://www.mariohellmich.de/projects/sig-gen/sig-gen.html)

[3] Unsalan and Bora Tar. Digital System Design with FPGA: Implementation Using Verilog, VHDL, and SystemVerilog, Second Edition. McGraw-Hill Education, 2026.

[4] Darrin M. Hanna and Richard E. Haskell. Digital Design Using Digilent FPGA Boards: VHDL / Vivado Edition. Amazon Digital Services LLC, 2025.

[5] Kurt Wick. Applied Digital Logic Exercises Using FPGAs. Morgan & Claypool Publishers, 2017.
