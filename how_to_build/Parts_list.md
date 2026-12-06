# Bill of materials for the ESP32 remote PC power button

This solderless build uses an Ethernet-connected Olimex board to press a desktop PC's power button remotely. The relay contacts connect in parallel with the case button, so either can operate the PC. The adapter is designed for a case with a separate two-pin `POWER SW` plug.

The table lists the quantities purchased from TME (polish electronic online shop). The last column explains how each part is used, including items bought in packs.

| TME part number | Component | Quantity ordered | Use in this build |
| `ESP32-EVB-EA-IND` | Olimex ESP32 development board with Ethernet and two relays | 1 board | Relay REL1 briefly closes its normally open contacts to simulate a button press. |
| `USBA-BMIC/020WH` | Goobay USB-A to Micro-B data cable, 2 m | 1 cable | Connects the board to a PC for programming or to a separate USB charger during operation. |
| `U/UTP5-CCA-015BK` | Goobay Cat 5e Ethernet patch cable, RJ45, 1.5 m | 1 cable | Connects the board to the router. |
| `VEL-WJW011` | Velleman male-to-female jumper wires, 22 AWG, 15 cm | 1 pack of 10 | Two jumpers provide the male and female ends for the removable power-button adapter. |
| `PKT0001CK` | Simech stranded copper twin cable, 2 × 0.35 mm² | 1 roll (5 m) | Connects the adapter to the relay. Short offcuts are used in the bench tester. |
| `222-413` | WAGO three-port lever connector | 6 | Two for the adapter, one per power-switch conductor. Four for the bench tester. |
| `BH-321-2A` | Wired holder for two AA cells | 2 | One powers the bench tester. One is a spare. |
| `BAT-LR6/V` | Varta AA alkaline cell, 1.5 V | 4 | Two cells power the tester. Two are spares. |
| `CF1/4W-220R` | SR Passives 220 Ω carbon-film resistor, 0.25 W | 100 | Two are used for testing, one to limit charging current and one to discharge the capacitor between tests. |
| `ECEA1EKS220` | Panasonic 22 µF, 25 V radial electrolytic capacitor | 2 | One holds a measurable voltage after a brief relay closure. One is a spare. |
| `FIX-JSS-11.5` | Self-adhesive PCB standoff, 11.5 mm | 10 | Supports the controller board. Check the fit before sticking the bases in place. |
| `CV-100B` | Black cable tie, 100 × 2.5 mm | 100 | Secures the cable and provides strain relief for the adapter. |

The build also uses an existing 5 V / 1 A USB-A charger and a multimeter. The charger keeps the controller online while the PC is off. The AA-powered tester is used on the bench with the motherboard disconnected. In the installed build, only the relay's voltage-free COM and NO contacts connect across the power switch.
