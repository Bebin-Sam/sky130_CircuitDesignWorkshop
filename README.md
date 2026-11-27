# sky130_CircuitDesignWorkshop

Lab work for the VSD course "CMOS Circuit Design and SPICE Simulations using Sky130". All simulations are done in ngspice using the SkyWater 130nm (Sky130) models.

Lab files are from https://github.com/kunalg123/sky130CircuitDesignWorkshop

## Day 1
NMOS drain current vs drain-source voltage (Id vs Vds) for a long channel device (W = 5um, L = 2um).

![Netlist](day1/day1_idvds_netlist.png)

![Id vs Vds](day1/day1_idvds_plot.png)

Vgs is swept from 0 to 1.8V in steps of 0.2V. The current rises linearly at low Vds and then saturates. Peak drain current at Vgs = Vds = 1.8V is about 377uA.

## Day 2
Id vs Vds and Id vs Vgs for a short channel device (W = 0.39um, L = 0.15um). Effect of velocity saturation and extraction of the threshold voltage.

### Id vs Vds

![Netlist](day2/day2_idvds_netlist.png)

![Id vs Vds](day2/day2_idvds_plot.png)

Peak drain current at Vgs = Vds = 1.8V is about 197uA. The W/L ratio is almost the same as the Day 1 device (2.6 vs 2.5), but the current is much lower because of velocity saturation in the short channel. The curves also saturate at a lower Vds.

### Id vs Vgs

![Netlist](day2/day2_idvgs_netlist.png)

![Id vs Vgs](day2/day2_idvgs_plot.png)

Vgs is swept from 0 to 1.8V with Vds fixed at 1.8V. The current starts to flow at about 0.6V and then rises almost linearly, which is the velocity saturation behaviour. Extending the straight part of the curve down to Id = 0 gives a threshold voltage of about 0.8V.

## Day 3
CMOS inverter voltage transfer characteristic (VTC), switching threshold and transient analysis for rise and fall delay.

### Voltage transfer characteristic

![Netlist](day3/day3_vtc_netlist.png)

![VTC](day3/day3_vtc_plot.png)

PMOS W = 0.84um, NMOS W = 0.36um, L = 0.15um for both (Wp/Wn = 2.33). Vin is swept from 0 to 1.8V. The output stays at 1.8V for low inputs and drops sharply to 0V around the middle. The switching threshold Vm (where Vout = Vin) is about 0.88V, close to Vdd/2.

### Transient analysis

![Netlist](day3/day3_tran_netlist.png)

![Transient](day3/day3_tran_plot.png)

Same inverter with a 50fF load, driven by a 0 to 1.8V pulse (period 4ns). Delays are measured between the 0.9V (50%) points of the input and output. The second plot is zoomed in around 0.9V.

Rise delay (input falling, output rising) is about 0.35ns. Fall delay (input rising, output falling) is about 0.31ns. The PMOS is made wider than the NMOS so the two delays come out close to each other.

## Day 4
Noise margin of the CMOS inverter.

![Netlist](day4/day4_noisemargin_netlist.png)

![VTC](day4/day4_noisemargin_plot.png)

PMOS W = 1um, NMOS W = 0.36um, L = 0.15um. The two points clicked on the VTC are where the slope is about -1.

- VIL = 0.724V, VOH = 1.759V
- VIH = 0.98V, VOL = 0.105V
- NMH = VOH - VIH = 0.779V
- NML = VIL - VOL = 0.619V

## Day 5
Inverter behaviour under supply voltage variation and device size variation.

### Supply voltage variation

![Netlist](day5/day5_supplyvariation_netlist.png)

![Supply variation](day5/day5_supplyvariation_plot.png)

Vdd is reduced from 1.8V to 0.8V in steps of 0.2V using a dowhile loop, and the VTC is plotted for each value (dc1 = 1.8V ... dc6 = 0.8V). The inverter still switches cleanly even at 0.8V, and the switching point moves to lower input voltages as Vdd goes down.

For the 1.8V curve, the two clicked points are (0.729, 1.75) and (1.046, 0.045), which gives a gain of about 1.70 / 0.32 = 5.4 between them.

### Device variation

![Netlist](day5/day5_devicevariation_netlist.png)

![Device variation](day5/day5_devicevariation_plot.png)

PMOS W = 7um, NMOS W = 0.42um (Wp/Wn = 16.7). With a much stronger PMOS the VTC shifts to the right and the switching threshold Vm moves up to about 0.99V, compared to 0.88V for the Day 3 inverter (Wp/Wn = 2.33). The output still swings fully from 1.8V to 0V, so the inverter stays robust even with a large change in device size.
