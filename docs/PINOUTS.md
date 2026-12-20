# Connector and STM32 pinout — Rev A

All mappings are taken from the final schematic netlist and matched against the final PCB pad assignments. The leading slash is part of the KiCad net name. Entries named unconnected-... are intentional no-connect pins. Confirm physical pin numbering and orientation in KiCad before connecting hardware. Signal directions depend on verified firmware and device interfaces.

## Power and communication connectors

| Reference | Function | Pin-to-net mapping |
|---|---|---|
| J1 | XT60 BATTERY | 1: /VBAT_IN; 2: /GND |
| J2 | EXT 12V TERMINAL | 1: /VEXT_IN; 2: /GND |
| J3 | RBF ARMING | 1: /SYS_EN; 2: /GND |
| J4 | USB-C PI5-A | A1: /GND; A4: /PIA_VBUS; A5: /CC1_A; A6: unconnected-(J4-D+-PadA6); A7: unconnected-(J4-D--PadA7); A8: unconnected-(J4-SBU1-PadA8); A9: /PIA_VBUS; A12: /GND; B1: /GND; B4: /PIA_VBUS; B5: /CC2_A; B6: unconnected-(J4-D+-PadB6); B7: unconnected-(J4-D--PadB7); B8: unconnected-(J4-SBU2-PadB8); B9: /PIA_VBUS; B12: /GND; S1: /GND |
| J5 | USB-C PI5-B | A1: /GND; A4: /PIB_VBUS; A5: /CC1_B; A6: unconnected-(J5-D+-PadA6); A7: unconnected-(J5-D--PadA7); A8: unconnected-(J5-SBU1-PadA8); A9: /PIB_VBUS; A12: /GND; B1: /GND; B4: /PIB_VBUS; B5: /CC2_B; B6: unconnected-(J5-D+-PadB6); B7: unconnected-(J5-D--PadB7); B8: unconnected-(J5-SBU2-PadB8); B9: /PIB_VBUS; B12: /GND; S1: /GND |
| J6 | GSM 4V0 TERMINAL | 1: /4V0; 2: /GND |
| J7 | USB-A 5V #1 | 1: /VBUS_J7; 2: /DCP_J7; 3: /DCP_J7; 4: /GND; 5: /GND |
| J8 | USB-A 5V #2 | 1: /VBUS_J8; 2: /DCP_J8; 3: /DCP_J8; 4: /GND; 5: /GND |
| J9 | USB-A 5V #3 | 1: /VBUS_J9; 2: /DCP_J9; 3: /DCP_J9; 4: /GND; 5: /GND |
| J10 | USB-A 5V #4 | 1: /VBUS_J10; 2: /DCP_J10; 3: /DCP_J10; 4: /GND; 5: /GND |
| J11 | HEATER TERMINAL | 1: /VBUS_SW; 2: /GND |
| J13 | 5V OUT TERMINAL | 1: /5V_TERM; 2: /GND |
| J14 | 3V3 OUT TERMINAL | 1: /3V3_TERM; 2: /GND |
| J15 | BATT NTC | 1: /ADC_NTC; 2: /GND |
| J16 | PI5-A LINK | 1: /GND; 2: /PIA_TX; 3: /PIA_RX; 4: /PIA_SHDN; 5: /PIA_HB; 6: /GND |
| J17 | PI5-B LINK | 1: /GND; 2: /PIB_TX; 3: /PIB_RX; 4: /PIB_SHDN; 5: /PIB_HB; 6: /GND |
| J18 | TELEMETRY | 1: /3V3_AON; 2: /TEL_TX; 3: /TEL_RX; 4: /GND |
| J20 | DC JACK 5.5x2.1 | 1: /VEXT_IN; 2: /GND |

USB-C ports J4/J5 are power outputs with CC advertisement; USB data pins are intentionally open. USB-A D+/D− are passive charging identification connections, not a USB data link. J20 is not approved for use.

## Sensor and RF headers

| Reference | Function | Pin-to-net mapping |
|---|---|---|
| P1 | 5V P1 | 1: /5V_P1; 2: /GND |
| P2 | 5V P2 | 1: /5V_P2; 2: /GND |
| P3 | 5V P3 | 1: /5V_P3; 2: /GND |
| P4 | 5V P4 | 1: /5V_P4; 2: /GND |
| P5 | 5V P5 | 1: /5V_P5; 2: /GND |
| P6 | 5V P6 | 1: /5V_P6; 2: /GND |
| P7 | 5V P7 | 1: /5V_P7; 2: /GND |
| P8 | 5V P8 | 1: /5V_P8; 2: /GND |
| P9 | 5V P9 | 1: /5V_P9; 2: /GND |
| P10 | 5V P10 | 1: /5V_P10; 2: /GND |
| P11 | 3V3 P11 | 1: /3V3_P11; 2: /GND |
| P12 | 3V3 P12 | 1: /3V3_P12; 2: /GND |
| P13 | 3V3 P13 | 1: /3V3_P13; 2: /GND |
| P14 | 3V3 P14 | 1: /3V3_P14; 2: /GND |
| P15 | 3V3 P15 | 1: /3V3_P15; 2: /GND |
| P16 | 3V3 P16 | 1: /3V3_P16; 2: /GND |
| P17 | 3V3 P17 | 1: /3V3_P17; 2: /GND |
| P18 | 3V3 P18 | 1: /3V3_P18; 2: /GND |
| P19 | 3V3 P19 | 1: /3V3_P19; 2: /GND |
| P20 | 3V3 P20 | 1: /3V3_P20; 2: /GND |
| P21 | 3V3_RF GPS | 1: /3V3_RF; 2: /GND |
| P22 | 3V3_RF LORA | 1: /3V3_RF; 2: /GND |

## J12 — SWD programming

| Pin | Net | Purpose |
|---|---|---|
| 1 | /3V3_AON | Target voltage reference (3.3 V) |
| 2 | /SWDIO | SWD data (U14 PA13, pin 24) |
| 3 | /GND | Ground |
| 4 | /SWCLK | SWD clock (U14 PA14, pin 25) |
| 5 | /GND | Ground |
| 6 | unconnected-(J12-Pin_6-Pad6) | NC |
| 7 | unconnected-(J12-Pin_7-Pad7) | NC; physical key compatibility must be checked |
| 8 | unconnected-(J12-Pin_8-Pad8) | NC |
| 9 | /GND | Ground detect |
| 10 | /NRST | Reset (U14 PF2/NRST, pin 6) |

## STM32 U14 — STM32G071KBT6

| Pin | Schematic pin function | Net |
|---|---|---|
| 1 | PB9_1 | /TEL_RX |
| 2 | PC14_2 | /LED_STAT |
| 3 | PC15_3 | /LED_FLT |
| 4 | VDD_4 | /3V3_AON |
| 5 | VSS_5 | /GND |
| 6 | PF2_6 | /NRST |
| 7 | PA0_7 | /ADC_VBUS |
| 8 | PA1_8 | /ADC_NTC |
| 9 | PA2_9 | /PIB_TX |
| 10 | PA3_10 | /PIB_RX |
| 11 | PA4_11 | /EN_PIA |
| 12 | PA5_12 | /EN_PIB |
| 13 | PA6_13 | /EN_5V |
| 14 | PA7_14 | /EN_3V3 |
| 15 | PB0_15 | /EN_4V0 |
| 16 | PB1_16 | /EN_HDR5 |
| 17 | PB2_17 | /EN_USB |
| 18 | PA8_18 | /EN_HTR |
| 19 | PA9/UCPD1_DBCC1_19 | /PIA_TX |
| 20 | PC6_20 | /PIA_SHDN |
| 21 | PA10/UCPD1_DBCC2_21 | /PIA_RX |
| 22 | PA11/PA9_22 | /PIA_HB |
| 23 | PA12/PA10_23 | /PIB_SHDN |
| 24 | PA13_24 | /SWDIO |
| 25 | PA14_25 | /SWCLK |
| 26 | PA15_26 | /PIB_HB |
| 27 | PB3_27 | /SYS_EN |
| 28 | PB4_28 | /INA_CRIT |
| 29 | PB5_29 | /INA_WARN |
| 30 | PB6_30 | /I2C_SCL |
| 31 | PB7_31 | /I2C_SDA |
| 32 | PB8_32 | /TEL_TX |

## Test points

| Reference | Function | Pin-to-net mapping |
|---|---|---|
| TP1 | VBUS | 1: /VBUS |
| TP2 | PIA_VBUS | 1: /PIA_VBUS |
| TP3 | PIB_VBUS | 1: /PIB_VBUS |
| TP4 | 5V_AUX | 1: /5V_AUX |
| TP5 | 3V3 | 1: /3V3 |
| TP6 | 4V0 | 1: /4V0 |
| TP7 | 3V3_RF | 1: /3V3_RF |
| TP8 | 3V3_AON | 1: /3V3_AON |
| TP9 | GND | 1: /GND |
| TP10 | GND | 1: /GND |

## Complete data

See [NET_CONNECTIONS.csv](NET_CONNECTIONS.csv) for all 719 unique pin assignments, [COMPONENTS.csv](COMPONENTS.csv) for all 264 placements, and [LIBRARIES.csv](LIBRARIES.csv) for the library inventory.
