<div align="center">

[🇪🇸 Español](README.md) · **🇬🇧 English**

# 🍫 Scho Ka Mesh

**A Meshtastic node inside a chocolate tin.**<br>
An 85 mm round board for Scho-Ka-Kola tins, with the battery at the bottom.

![Status](https://img.shields.io/badge/V1.0-untested-d29922)
![Meshtastic](https://img.shields.io/badge/Meshtastic-nRF52840-67ea94)

<img src="docs/hero.png" alt="Scho Ka Mesh: top side with E22P radio, GPS, BME280 and Pro Micro, and bottom side with the flat LiPo battery" width="100%">

### [🧩 Build it in 3D, step by step](https://sqtactical.github.io/mesh-configurator/?board=schoka&lang=en)

Pick a radio, a regulator and extras, and get the shopping list and a guided build.

[Order it](#-order-the-board) · [The tin](#-the-tin-and-the-antennas) · [Radios](#-choose-the-radio) · [Power](#-choose-the-radio-supply) · [Parts](#-bill-of-materials) · [Firmware](#-firmware) · [Assembly](docs/assembly.md)

</div>

## ✨ What it offers

- 🍫 **Fits in a Scho-Ka-Kola tin**, with a flat LiPo under the board.
- 📻 **Five radios to choose from**, from 433 MHz to 2.4 GHz and up to 1 W.
- 📍 **Optional GPS**, which the firmware switches off to save battery.
- 🌡️ **Optional BME280:** temperature, humidity and pressure.
- 🔋 **Reads the battery** through a voltage divider on the board.
- 🔘 **Power switch** and reset button.

## 🛒 Order the board

| Version | Status | Gerbers |
|---|---|---|
| **V1.0** | 🚧 Untested | [Download](V1.0/Scho_Ka_mesh_v1.0.zip) |

> [!IMPORTANT]
> **The V1.0 has not been tested yet.** Order just a few. If you build it, [tell us how it went](https://github.com/sqtactical/Scho-Ka-Mesh/issues), with a photo if you can.

## 📡 The tin and the antennas

The tin is metal and **blocks the radio**: the antennas must be on the outside.

- **LoRa:** drill a hole in the tin, fit an SMA bulkhead connector and join it to the radio with a U.FL/IPEX to SMA pigtail.
- **GPS:** bring its antenna out too, or it won't receive any satellites.
- **Insulation:** neither the board nor the battery may touch the metal.

> [!CAUTION]
> **Never power the node without the antenna connected**: you can destroy the radio.

## 📻 Choose the radio

<img src="docs/radios.png" alt="The Scho Ka Mesh with each radio: E22/E22P, HT-RA62, E80 and E28" width="100%">

| Radio | Band | Power | Buy |
|---|---|---|---|
| **E22P** | 433 / 868 / 915 MHz, with filters | Regulator at **5 V** | [Link](https://es.aliexpress.com/item/1005010297548005.html) |
| **E22** | Sub-GHz, more bands, no filters | Regulator at **5 V** | [Link](https://es.aliexpress.com/item/1005009741346732.html) |
| **HT-RA62** | Sub-GHz, low power | From the Pro Micro, no regulator | [Link](https://es.aliexpress.com/item/1005008363549136.html) |
| **E80** | Sub-GHz and 2.4 GHz | From the Pro Micro, no regulator | [Link](https://es.aliexpress.com/item/1005009119868850.html) |
| **E28** | 2.4 GHz | From the Pro Micro, with less power, or a buck-boost at **3.3 V** | [Link](https://es.aliexpress.com/item/1005010288386483.html) |

## 🔋 Choose the radio supply

Only for the E22, E22P and E28. The other radios need no regulator.

<img src="docs/reguladores.png" alt="The four regulators fitted: mini buck-boost, 5 V 3 A boost, HW-085 and upside-down TPS63020" width="100%">

| Regulator | E22 / E22P (5 V) | E28 (3.3 V) | Buy |
|---|:---:|:---:|---|
| **Mini buck-boost** | ✅ | ✅ | [Link](https://es.aliexpress.com/item/1005011637436564.html) |
| **TPS63020** | ✅ | ✅ | [Link](https://es.aliexpress.com/item/1005008099216597.html) |
| **5 V 3 A boost** | ✅ | ❌ | [Link](https://es.aliexpress.com/item/1005008051438437.html) |
| **HW-085 (MT3608)** | ✅ | ❌ | [Link](https://es.aliexpress.com/item/1005007013856492.html) |

> [!WARNING]
> **The TPS63020 goes upside down**, with its components facing the board. Its footprint has an error, and the right way up it is wired wrong.

> [!WARNING]
> **Measure the regulator output before soldering the radio.** The E28 runs at 3.3 V: 5 V can destroy it.

## 📦 Bill of materials

The [configurator](https://sqtactical.github.io/mesh-configurator/?board=schoka&lang=en) lists only what your combination needs. Links are not affiliate links.

| Part | Qty | Buy | Notes |
|---|:---:|---|---|
| nRF52840 Pro Micro | 1 | [Link](https://es.aliexpress.com/item/1005007383375306.html) | **Avoid the red PCB one**: it causes quite a few problems |
| Radio | 1 | [See table](#-choose-the-radio) | With its regulator, if it needs one |
| U.FL/IPEX to SMA pigtail and antenna for your band | 1 | | Essential |
| Flat 1S LiPo battery | 1 | | It must fit at the bottom of the tin |
| 1S BMS | 1 | [Link](https://es.aliexpress.com/item/1005008217119006.html) | If the battery has no protection |
| Switch | 1 | [Link](https://es.aliexpress.com/item/1005006143122311.html) | |
| 1206 resistors | 2 | [Link](https://es.aliexpress.com/item/1005002991902748.html) | 1 MΩ + 680 kΩ, or 2 × 1 MΩ. They measure the battery |
| Reset button | 1 | [Link](https://es.aliexpress.com/item/4001125532910.html) | |

<details>
<summary><b>Optional</b></summary>
<br>

| Part | Buy | What for |
|---|---|---|
| Tantalum capacitor, 100 µF, 10 V, case B | [Link](https://es.aliexpress.com/item/1005005601758490.html) | C1. Recommended with the E22 and E22P. Polarized |
| ATGM336H GPS | [Link](https://es.aliexpress.com/item/1005009691244562.html) | |
| AO3400 MOSFET and 10 kΩ 1206 resistor | | They power the GPS: it doesn't work without them |
| BME280 | [Link](https://es.aliexpress.com/item/1005002963592665.html) | Temperature, humidity and pressure |
| Female pin headers | | Socketed Pro Micro. Adds height inside the tin |

</details>

## 💾 Firmware

| Radio | Firmware |
|---|---|
| E22, E22P, HT-RA62 | The official one: choose **NRF52 Pro-micro DIY** in the [Meshtastic flasher](https://flasher.meshtastic.org) |
| E28 | [The modified one from the Albatastic Compact](https://github.com/sqtactical/Albatastic_Node/blob/main/Compact%202.4Ghz/2.4%20-%20firmware-nrf52_promicro_diy_tcxo-2.7.25.dffda4a.uf2), which uses the same pins. The official one doesn't work |

1. Connect the Pro Micro over USB.
2. Double-press the reset button. It will show up as a USB drive.
3. Drag the `.uf2` file onto that drive.

## 🔩 Assembly

1. 🧩 **[Guided 3D build](https://sqtactical.github.io/mesh-configurator/?board=schoka&lang=en)**, adapted to your parts.
2. 📖 **[Written guide](docs/assembly.md)**, to follow offline or print.

## 📋 Changelog

**🚧 V1.0 · untested**
- First version: E22/E22P, HT-RA62, E80 and E28, four regulators, GPS, BME280 and power switch.

---

<sub>Provided without any warranty. Complying with your country's radio regulations (band, power and duty cycle) is your responsibility. The 3D images come from the configurator and use simplified models. Independent project, not affiliated with Scho-Ka-Kola, Meshtastic or the module manufacturers.</sub>
