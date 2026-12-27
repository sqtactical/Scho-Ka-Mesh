<div align="center">

**🇪🇸 Español** · [🇬🇧 English](README.en.md)

# 🍫 Scho Ka Mesh

**Un nodo Meshtastic dentro de una lata de chocolate.**<br>
Placa redonda de 85 mm para latas de Scho-Ka-Kola, con la batería en el fondo.

![Estado](https://img.shields.io/badge/V1.0-por%20testear-d29922)
![Meshtastic](https://img.shields.io/badge/Meshtastic-nRF52840-67ea94)

<img src="docs/hero.png" alt="Scho Ka Mesh por arriba, con radio E22P, GPS, BME280 y Pro Micro, y por abajo, con la batería LiPo plana" width="100%">

### [🧩 Móntala en 3D, paso a paso](https://sqtactical.github.io/mesh-configurator/?board=schoka)

Elige radio, regulador y extras, y te da la lista de la compra y el montaje guiado.

[Pedirla](#-pedir-la-placa) · [La lata](#-la-lata-y-las-antenas) · [Radios](#-elige-la-radio) · [Alimentación](#-elige-la-alimentación-de-la-radio) · [Materiales](#-lista-de-materiales) · [Firmware](#-firmware) · [Montaje](docs/montaje.md)

</div>

## ✨ Qué tiene

- 🍫 **Cabe en una lata de Scho-Ka-Kola**, con una LiPo plana debajo de la placa.
- 📻 **Cinco radios a elegir**, de 433 MHz a 2,4 GHz y hasta 1 W.
- 📍 **GPS opcional**, que el firmware apaga para ahorrar batería.
- 🌡️ **BME280 opcional:** temperatura, humedad y presión.
- 🔋 **Lee la batería** con un divisor de tensión en la placa.
- 🔘 **Interruptor de encendido** y botón de reset.

## 🛒 Pedir la placa

| Versión | Estado | Gerbers |
|---|---|---|
| **V1.0** | 🚧 Por testear | [Descargar](V1.0/Scho_Ka_mesh_v1.0.zip) |

> [!IMPORTANT]
> **La V1.0 todavía no se ha probado.** Pide pocas unidades. Si la montas, [cuéntanos qué tal](https://github.com/sqtactical/Scho-Ka-Mesh/issues), a ser posible con una foto.

## 📡 La lata y las antenas

La lata es de metal y **bloquea la radio**: las antenas tienen que ir por fuera.

- **LoRa:** haz un agujero en la lata, pon un conector SMA pasamuros y únelo a la radio con un latiguillo U.FL/IPEX a SMA.
- **GPS:** saca también su antena, o no recibirá satélites.
- **Aislamiento:** ni la placa ni la batería pueden tocar el metal.

> [!CAUTION]
> **No enciendas nunca el nodo sin la antena puesta**: puedes quemar la radio.

## 📻 Elige la radio

<img src="docs/radios.png" alt="La Scho Ka Mesh con cada radio: E22/E22P, HT-RA62, E80 y E28" width="100%">

| Radio | Banda | Alimentación | Comprar |
|---|---|---|---|
| **E22P** | 433 / 868 / 915 MHz, con filtros | Regulador a **5 V** | [Enlace](https://es.aliexpress.com/item/1005010297548005.html) |
| **E22** | Sub-GHz, más bandas, sin filtros | Regulador a **5 V** | [Enlace](https://es.aliexpress.com/item/1005009741346732.html) |
| **HT-RA62** | Sub-GHz, bajo consumo | Del Pro Micro, sin regulador | [Enlace](https://es.aliexpress.com/item/1005008363549136.html) |
| **E80** | Sub-GHz y 2,4 GHz | Del Pro Micro, sin regulador | [Enlace](https://es.aliexpress.com/item/1005009119868850.html) |
| **E28** | 2,4 GHz | Del Pro Micro, con menos potencia, o buck-boost a **3,3 V** | [Enlace](https://es.aliexpress.com/item/1005010288386483.html) |

## 🔋 Elige la alimentación de la radio

Sólo para E22, E22P y E28. Las demás radios no llevan regulador.

<img src="docs/reguladores.png" alt="Los cuatro reguladores montados: mini buck-boost, boost de 5 V 3 A, HW-085 y TPS63020 boca abajo" width="100%">

| Regulador | E22 / E22P (5 V) | E28 (3,3 V) | Comprar |
|---|:---:|:---:|---|
| **Mini buck-boost** | ✅ | ✅ | [Enlace](https://es.aliexpress.com/item/1005011637436564.html) |
| **TPS63020** | ✅ | ✅ | [Enlace](https://es.aliexpress.com/item/1005008099216597.html) |
| **Boost 5 V 3 A** | ✅ | ❌ | [Enlace](https://es.aliexpress.com/item/1005008051438437.html) |
| **HW-085 (MT3608)** | ✅ | ❌ | [Enlace](https://es.aliexpress.com/item/1005007013856492.html) |

> [!WARNING]
> **El TPS63020 se monta boca abajo**, con los componentes mirando a la placa. Su huella tiene un fallo y del derecho queda mal conectado.

> [!WARNING]
> **Mide la salida del regulador antes de soldar la radio.** El E28 va a 3,3 V: con 5 V puedes quemarlo.

## 📦 Lista de materiales

El [configurador](https://sqtactical.github.io/mesh-configurator/?board=schoka) te da sólo lo que necesita tu combinación. Los enlaces no son de afiliado.

| Pieza | Cant. | Comprar | Notas |
|---|:---:|---|---|
| Pro Micro nRF52840 | 1 | [Enlace](https://es.aliexpress.com/item/1005007383375306.html) | **Evita el de PCB roja**: da bastantes problemas |
| Radio | 1 | [Ver tabla](#-elige-la-radio) | Con su regulador, si lo necesita |
| Latiguillo U.FL/IPEX a SMA y antena de tu banda | 1 | | Imprescindibles |
| Batería LiPo plana 1S | 1 | | Tiene que caber en el fondo de la lata |
| BMS 1S | 1 | [Enlace](https://es.aliexpress.com/item/1005008217119006.html) | Si la batería no lleva protección |
| Interruptor | 1 | [Enlace](https://es.aliexpress.com/item/1005006143122311.html) | |
| Resistencias 1206 | 2 | [Enlace](https://es.aliexpress.com/item/1005002991902748.html) | 1 MΩ + 680 kΩ, o 2 × 1 MΩ. Miden la batería |
| Pulsador de reset | 1 | [Enlace](https://es.aliexpress.com/item/4001125532910.html) | |

<details>
<summary><b>Opcionales</b></summary>
<br>

| Pieza | Comprar | Para qué |
|---|---|---|
| Condensador de tántalo, 100 µF, 10 V, caja B | [Enlace](https://es.aliexpress.com/item/1005005601758490.html) | C1. Recomendable con E22 y E22P. Tiene polaridad |
| GPS ATGM336H | [Enlace](https://es.aliexpress.com/item/1005009691244562.html) | |
| MOSFET AO3400 y resistencia 1206 de 10 kΩ | | Encienden el GPS: sin ellos no funciona |
| BME280 | [Enlace](https://es.aliexpress.com/item/1005002963592665.html) | Temperatura, humedad y presión |
| Tiras de pines hembra | | Pro Micro en zócalo. Suma altura dentro de la lata |

</details>

## 💾 Firmware

| Radio | Firmware |
|---|---|
| E22, E22P, HT-RA62 | El oficial: elige **NRF52 Pro-micro DIY** en el [instalador de Meshtastic](https://flasher.meshtastic.org) |
| E28 | [El modificado de la Albatastic Compact](https://github.com/sqtactical/Albatastic_Node/blob/main/Compact%202.4Ghz/2.4%20-%20firmware-nrf52_promicro_diy_tcxo-2.7.25.dffda4a.uf2), que usa los mismos pines. El oficial no sirve |

1. Conecta el Pro Micro por USB.
2. Pulsa dos veces seguidas el botón de reset. Aparecerá como una unidad USB.
3. Arrastra el fichero `.uf2` a esa unidad.

## 🔩 Montaje

1. 🧩 **[Montaje guiado en 3D](https://sqtactical.github.io/mesh-configurator/?board=schoka)**, adaptado a tus piezas.
2. 📖 **[Guía escrita](docs/montaje.md)**, para seguirla sin conexión o imprimirla.

## 📋 Historial de cambios

**🚧 V1.0 · por testear**
- Primera versión: E22/E22P, HT-RA62, E80 y E28, cuatro reguladores, GPS, BME280 e interruptor.

---

<sub>Se ofrece sin ninguna garantía. Cumplir la normativa de radio de tu país (banda, potencia y ciclo de trabajo) es responsabilidad tuya. Las imágenes 3D son del configurador y usan modelos simplificados. Proyecto independiente, sin relación con Scho-Ka-Kola, Meshtastic ni los fabricantes de los módulos.</sub>
