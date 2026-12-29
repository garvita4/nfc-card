# An NFC Card, Built on a PCB

## Overview

So this is an NFC card, except it's a PCB. It's the same size as your bank card, and if you tap it with your phone, it shows whatever you've saved on it.

I've also put an LED on it that's meant to light up just from your phone being close. No battery, nothing to charge.

![Finished NFC Card](images/card-final.png)


## Key Features

### Tap to Read

Just hold your phone to it. You can keep a link, your contact details or a short note on there. There's 888 bytes of space, which isn't much, but it's plenty for that.

### Built-in Antenna

Those loops going around the edge aren't decoration. That's the antenna, 5 turns of it, right in the copper.

### Battery-Free LED

The chip borrows a tiny bit of power from your phone and passes it to the LED. Don't expect it to be super bright.

## Schematic Design

![Schematic](images/schematic.png)

### NFC Chip

The NT3H2111 does pretty much all the work. The coil goes to `LA` and `LB`, `VSS` goes to ground, and the borrowed power comes out of `VOUT`. I didn't need the I²C, field detect or VCC pins, so they're just left alone.

### LED and Resistor

Power goes from `VOUT` to the LED, with a 220 Ω resistor in between so it doesn't draw too much.

### Capacitor

There's one 100 nF capacitor from `VOUT` to ground to keep the voltage from dipping.

## PCB Design

I made the schematic and layout in KiCad 10. It's a 2 layer board, 85.6 × 54 mm, black with white silkscreen, and all the parts are on the front. At 1.6 mm it's quite a bit thicker than a real card, so you'll notice it in your wallet.

![PCB Layout](images/pcb-layout.png)

If you open it up and see `LA` and `LB` on the same net, don't panic. The antenna is one long track from one to the other, so that's how it should be.


## Bill of Materials (BOM)

| Item | Qty | Supplier | Cost/item | Total Cost | Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NT3H2111W0FT1X NFC chip, SO-8 (U1) | 5 | LCSC | $0.95 | $4.750 | [Buy](https://www.lcsc.com/product-detail/C2654859.html) |
| 100nF 50V capacitor, 0805 (C1) | 5 | KTRON | $0.0088 | $0.044 | [Buy](https://www.ktron.in/product/100nf-50v-ceramic-capacitor-smd-0805/) |
| 220Ω resistor, 0805 (R1) | 5 | KTRON | $0.0030 | $0.015 | [Buy](https://www.ktron.in/product/resistor-220-ohms-5-1-8w-smd-0805/) |
| Red LED, 0805 (D1) | 5 | KTRON | $0.0062 | $0.031 | [Buy](https://www.ktron.in/product/smd-red-led-0805/) |
| PCB, 2 layer, 1.6 mm, HASL (incl. 18% GST) | 5 | Zbotic | $2.018 | $10.089 | [Quote](https://zbotic.in/pcb-manufacturing/) |
| Shipping | | | | Not quoted yet | |
| **Total (without shipping)** | | | | **$14.93** | |


## Tools & Technologies

- **PCB Design:** KiCad 10
- **NFC Chip:** NXP NT3H2111 (NTAG I²C plus)
- **Writing the Card:** NFC Tools or a similar app