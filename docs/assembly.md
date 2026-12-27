[← Back](../README.en.md) · [🇪🇸 Español](montaje.md) · **🇬🇧 English**

# 🔩 Building the Scho Ka Mesh

For the V1.0, which is still untested. If you would rather see it in 3D with your parts, use the [guided build](https://sqtactical.github.io/mesh-configurator/?board=schoka&lang=en).

> [!CAUTION]
> **Always connect the antenna before powering the node.** Transmitting without it can destroy the radio.

Build from the lowest parts to the tallest, all on the top side. **The bottom side must stay smooth:** the battery goes there.

## 1. Small parts

1. The two 1206 divider resistors: the 1 MΩ one on the 1004 footprint and the 680 kΩ one on 6803. Two 1 MΩ resistors also work.
2. The reset button.
3. If you are fitting a GPS, the AO3400 MOSFET (Q1) and the 10 kΩ resistor (103).
4. With an E22 or E22P, capacitor C1, if you are fitting it. **It is a tantalum capacitor: the stripe marks the positive side**, which goes to the 5 V pad.

## 2. Radio supply

Solder the regulator, set it if it is adjustable, and configure the jumpers:

| Radio | Regulator | Jumpers |
|---|---|---|
| E22, E22P | 5 V 3 A boost or HW-085 | None |
| E22, E22P | Mini buck-boost or TPS63020, at **5 V** | Close JP2 ("Buck-boost = 5V") |
| E28, full power | Mini buck-boost or TPS63020, at **3.3 V** | "E28 switch" on "Buck-boost". **Don't close JP2** |
| E28, low power | None | "E28 switch" on "ProMicro" |
| HT-RA62, E80 | None | None |

> [!WARNING]
> **The TPS63020 goes upside down**, with its components facing the board and the flat side on top. Its footprint has an error, and the right way up it is wired wrong. Solder the corner pads along the edge.

> [!WARNING]
> **Measure the regulator output before soldering the radio.** The E28 runs at 3.3 V: 5 V can destroy it.

## 3. Radio

Solder it on its footprint with an iron, a hot plate or hot air. The footprints overlap, so only one fits. Check the orientation first with the [3D build](https://sqtactical.github.io/mesh-configurator/?board=schoka&lang=en).

With an E22 or E22P, bridge the centre pad of the "E22 switch" to the side for your model:

- **E22P-868 and E22-170**
- **E22-400, E22P-433 and E22-900**

## 4. Pro Micro

1. Insert the two 13-pin strips and place the Pro Micro on top, without soldering it, to keep everything straight. The USB-C goes towards the side drawn on the silkscreen.
2. Solder the headers to the board. **The tips must not stick out underneath**: they could pierce the battery. Trim them flush.
3. Take the Pro Micro off and remove the black plastic spacers, without scratching the board.
4. Put it back, sitting against the board, solder it and trim the excess.

> [!TIP]
> **Want it removable?** Fit female headers over the soldered pins and solder the Pro Micro on top. Check first that the tin closes: the socket adds height.

## 5. GPS, BME280 and switch

1. **GPS:** solder it by its 5 pins.
2. **BME280:** solder it by its 4 pins (VIN, GND, SCL and SDA), in the same order as the silkscreen.
3. **Switch:** solder it at the edge.

Trim flush anything that sticks out on the bottom side.

## 6. Tin

1. Drill the hole for the antenna and clean out the shavings well: they are metal and can cause a short.
2. Fit the SMA bulkhead connector.
3. Insulate the bottom, for example with Kapton tape.

## 7. Battery

1. Leave the switch off and check with a multimeter that there are no shorts between the supply and GND.
2. Cover the bottom side with an insulator, such as Kapton tape, so that no solder joint touches the battery.
3. Check the polarity and solder the battery leads, with its BMS, to **B+** and **B−**.
4. Lay the battery flat at the bottom, with the board on top.

> [!WARNING]
> **Don't press or bend the battery when closing the tin.** A crushed or pierced LiPo can catch fire.

## 8. Antennas and first power-on

1. Join the radio to the SMA connector with the pigtail and screw on the antenna. If you have a GPS, bring its antenna out too.
2. Power on and check in the app that the node connects and reads the battery correctly.

No firmware yet? [Here is how to flash it](../README.en.md#-firmware). Did it work? [Tell us](https://github.com/sqtactical/Scho-Ka-Mesh/issues), so we can mark it as tested.
