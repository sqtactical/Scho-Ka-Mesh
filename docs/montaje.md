[← Volver](../README.md) · **🇪🇸 Español** · [🇬🇧 English](assembly.md)

# 🔩 Montaje de la Scho Ka Mesh

Para la V1.0, que todavía está por testear. Si prefieres verlo en 3D con tus piezas, usa el [montaje guiado](https://sqtactical.github.io/mesh-configurator/?board=schoka).

> [!CAUTION]
> **Conecta siempre la antena antes de encender el nodo.** Transmitir sin ella puede quemar la radio.

Se monta de lo más bajo a lo más alto, todo por la cara de arriba. **La cara de abajo tiene que quedar lisa:** ahí va la batería.

## 1. Piezas pequeñas

1. Las dos resistencias 1206 del divisor: la de 1 MΩ en la huella 1004 y la de 680 kΩ en la 6803. También valen dos de 1 MΩ.
2. El pulsador de reset.
3. Si vas a poner GPS, el MOSFET AO3400 (Q1) y la resistencia de 10 kΩ (103).
4. Con E22 o E22P, el condensador C1, si lo vas a poner. **Es de tántalo: la banda marca el positivo**, que va al pad de 5 V.

## 2. Alimentación de la radio

Suelda el regulador, ajústalo si es ajustable y configura los puentes:

| Radio | Regulador | Puentes |
|---|---|---|
| E22, E22P | Boost 5 V 3 A o HW-085 | Ninguno |
| E22, E22P | Mini buck-boost o TPS63020, a **5 V** | Cierra JP2 («Buck-boost = 5V») |
| E28, potencia máxima | Mini buck-boost o TPS63020, a **3,3 V** | «E28 switch» en «Buck-boost». **No cierres JP2** |
| E28, baja potencia | Ninguno | «E28 switch» en «ProMicro» |
| HT-RA62, E80 | Ninguno | Ninguno |

> [!WARNING]
> **El TPS63020 va boca abajo**, con los componentes mirando a la placa y la cara lisa hacia arriba. Su huella tiene un fallo y del derecho queda mal conectado. Suelda los pads de las esquinas por el borde.

> [!WARNING]
> **Mide la salida del regulador antes de soldar la radio.** El E28 va a 3,3 V: con 5 V puedes quemarlo.

## 3. Radio

Suéldala en su huella, con soldador, placa caliente o aire caliente. Las huellas se solapan, así que sólo cabe una. Comprueba antes la orientación con el [montaje en 3D](https://sqtactical.github.io/mesh-configurator/?board=schoka).

Con E22 o E22P, une en el «E22 switch» el pad central con el lado de tu modelo:

- **E22P-868 y E22-170**
- **E22-400, E22P-433 y E22-900**

## 4. Pro Micro

1. Mete las dos tiras de 13 pines y pon el Pro Micro encima, sin soldarlo, para que todo quede recto. El USB-C va hacia el lado que dibuja la serigrafía.
2. Suelda los pines a la placa. **Las puntas no pueden asomar por abajo**: podrían pinchar la batería. Córtalas a ras.
3. Retira el Pro Micro y quita los separadores de plástico negro, sin rayar la placa.
4. Vuelve a ponerlo, pegado a la placa, suéldalo y corta lo que sobre.

> [!TIP]
> **¿Lo quieres desmontable?** Encaja tiras hembra sobre los pines ya soldados y suelda el Pro Micro encima. Comprueba antes que la lata cierra: el zócalo suma altura.

## 5. GPS, BME280 e interruptor

1. **GPS:** suéldalo por sus 5 pines.
2. **BME280:** suéldalo por sus 4 pines (VIN, GND, SCL y SDA), en el mismo orden que la serigrafía.
3. **Interruptor:** suéldalo en el borde.

Corta a ras todo lo que asome por la cara de abajo.

## 6. Lata

1. Haz el agujero para la antena y limpia bien las virutas: son metálicas y pueden causar un corto.
2. Pon el conector SMA pasamuros.
3. Aísla el fondo, por ejemplo con cinta Kapton.

## 7. Batería

1. Deja el interruptor en apagado y comprueba con el multímetro que no hay cortos entre la alimentación y GND.
2. Cubre la cara de abajo con un aislante, como cinta Kapton, para que ninguna soldadura toque la batería.
3. Comprueba la polaridad y suelda los cables de la batería, con su BMS, a **B+** y **B−**.
4. Coloca la batería plana en el fondo, con la placa encima.

> [!WARNING]
> **No presiones ni dobles la batería al cerrar la lata.** Una LiPo aplastada o perforada puede arder.

## 8. Antenas y primer encendido

1. Une la radio al conector SMA con el latiguillo y enrosca la antena. Si llevas GPS, saca también la suya.
2. Enciende y comprueba en la app que el nodo conecta y que lee bien la batería.

¿Aún no tiene firmware? [Así se graba](../README.md#-firmware). ¿Ha funcionado? [Cuéntanoslo](https://github.com/sqtactical/Scho-Ka-Mesh/issues): así podremos marcarla como testeada.
