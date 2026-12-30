# feeder-der-study

How much PV and EV charging can the IEEE 33-bus feeder take over a full day?

## Stage 1: feeder rebuild (finished)
- Built in pandapower from a published table (Parasher, 2013, arXiv:1403.4702).
- Minimum voltage 0.9131 pu at bus 18, losses 202.68 kW.
- Largest voltage difference from `case33bw()`: 0.00001 pu.
- One input differs: X of line 11-12 is 0.1298 ohm in the table and 0.1238 ohm in `case33bw()`.

![Voltage profile](figures/stage1_voltage.png)
