# PiPhone bring-up test point map — Rev 0.20

All 56 test points are top-side (F.Cu) exposed SMD pads, assigned to the named board nets and
verified connected by the Phase 6 final DRC (**0 errors, 0 unconnected items**). Test point pads
are PCB features (no component fitted): the schematic symbols are excluded from BOM and position
files. Coordinates are board millimetres from the upper-left board origin (X right, Y down).

Note: TP30 is raw CM5 `USB_HOST_EN` request; gated `HOST_GATE_DRV` is probed at U3 pin3 / U35 pin1 / U2 pin6 / Q4 pin1 (not a separate TP).

| TP | Net | X (mm) | Y (mm) | Pad | Purpose |
|---|---|---:|---:|---:|---|
| TP1 | `BAT_PACK_P` | 39.50 | 63.50 | 1.0 mm | power/PD rail |
| TP2 | `BAT_PACK_N` | 37.50 | 97.00 | 1.0 mm | power/PD rail |
| TP3 | `VSYS` | 92.00 | 58.50 | 1.5 mm | power/PD rail |
| TP4 | `USB_VBUS` | 3.00 | 167.50 | 1.5 mm | power/PD rail |
| TP5 | `CHG_VBUS` | 15.00 | 84.50 | 1.5 mm | power/PD rail |
| TP6 | `/POWER/CHG_PMID` | 88.00 | 56.50 | 1.5 mm | power/PD rail |
| TP7 | `+5V_SYS` | 99.50 | 58.50 | 1.5 mm | power/PD rail |
| TP8 | `+3V3` | 59.00 | 39.50 | 1.5 mm | power/PD rail |
| TP9 | `CM5_3V3` | 62.00 | 29.00 | 1.5 mm | power/PD rail |
| TP10 | `3V3_PERIPH` | 94.00 | 34.50 | 1.5 mm | power/PD rail |
| TP11 | `3V3_CODEC` | 2.50 | 99.50 | 1.5 mm | power/PD rail |
| TP12 | `+1V8` | 6.50 | 95.50 | 1.5 mm | power/PD rail |
| TP13 | `VBAT_MODEM` | 100.50 | 61.50 | 1.5 mm | power/PD rail |
| TP14 | `MODEM_VIN` | 55.50 | 50.00 | 1.0 mm | power/PD rail |
| TP15 | `GND` | 2.50 | 172.50 | 1.5 mm | power/PD/status |
| TP16 | `GND` | 103.50 | 60.50 | 1.5 mm | power/PD/status |
| TP17 | `PWR_HOLD` | 32.50 | 16.50 | 1.0 mm | power/PD/status |
| TP18 | `PWR_BUTTON_N` | 13.50 | 10.00 | 1.5 mm | power/PD/status |
| TP19 | `PWR_EN` | 91.00 | 86.50 | 1.0 mm | power/PD/status |
| TP20 | `/POWER/LATCH_G` | 95.50 | 91.50 | 1.0 mm | power/PD/status |
| TP21 | `/POWER/HOLD_B` | 41.50 | 46.50 | 1.0 mm | power/PD/status |
| TP22 | `PD_ATTACH_N` | 53.00 | 41.00 | 1.5 mm | power/PD/status |
| TP23 | `PD_ALERT_N` | 17.50 | 61.00 | 1.5 mm | power/PD/status |
| TP24 | `PD_POWER_OK2_N` | 47.50 | 38.00 | 1.5 mm | power/PD/status |
| TP25 | `PD_POWER_OK3_N` | 20.50 | 60.00 | 1.5 mm | power/PD/status |
| TP26 | `CHG_STAT_N` | 47.00 | 41.50 | 1.0 mm | power/PD/status |
| TP27 | `FUEL_ALRT_N` | 55.50 | 45.50 | 1.0 mm | power/PD/status |
| TP28 | `TEMP_ALRT_N` | 33.50 | 62.50 | 1.0 mm | power/PD/status |
| TP29 | `USB_HOST_FAULT_N` | 51.50 | 35.00 | 1.5 mm | power/PD/status |
| TP30 | `USB_HOST_EN` | 37.00 | 36.00 | 1.5 mm | power/PD/status |
| TP31 | `/CM5/BOOT_N` | 115.50 | 99.50 | 1.5 mm | CM5/display/audio/USB control |
| TP32 | `/CM5/USB_OTG_ID` | 36.00 | 33.00 | 1.5 mm | CM5/display/audio/USB control |
| TP33 | `/CM5/VOL_UP_N` | 106.50 | 61.00 | 1.5 mm | CM5/display/audio/USB control |
| TP34 | `/CM5/VOL_DOWN_N` | 109.00 | 65.50 | 1.5 mm | CM5/display/audio/USB control |
| TP35 | `/CM5/MCP_INT` | 36.00 | 22.50 | 1.5 mm | CM5/display/audio/USB control |
| TP36 | `/CM5/BNO_INT` | 45.00 | 20.50 | 1.5 mm | CM5/display/audio/USB control |
| TP37 | `/CM5/BMP_INT` | 48.00 | 21.50 | 1.5 mm | CM5/display/audio/USB control |
| TP38 | `/CM5/VCNL_INT` | 48.00 | 12.50 | 1.5 mm | CM5/display/audio/USB control |
| TP39 | `/CM5/HAPTIC_EN` | 37.50 | 57.50 | 1.0 mm | CM5/display/audio/USB control |
| TP40 | `CM5_UART4_TX` | 59.50 | 20.00 | 1.5 mm | CM5/display/audio/USB control |
| TP41 | `CM5_UART4_RX` | 60.00 | 26.50 | 1.5 mm | CM5/display/audio/USB control |
| TP42 | `CODEC_RESET_N` | 13.00 | 7.00 | 1.5 mm | CM5/display/audio/USB control |
| TP43 | `SPK_EN` | 10.50 | 10.00 | 1.5 mm | CM5/display/audio/USB control |
| TP44 | `JACK_DETECT` | 19.00 | 22.50 | 1.5 mm | CM5/display/audio/USB control |
| TP45 | `USB_MUX_SEL` | 24.50 | 40.50 | 1.5 mm | CM5/display/audio/USB control |
| TP46 | `/MODEM_5G/MODEM_1V8` | 80.50 | 55.00 | 1.5 mm | modem control/status |
| TP47 | `MODEM_PWR_EN` | 60.50 | 48.00 | 1.5 mm | modem control/status |
| TP48 | `MODEM_RESET_CTRL` | 60.00 | 36.50 | 1.5 mm | modem control/status |
| TP49 | `MODEM_WOWWAN_N` | 59.00 | 29.50 | 1.5 mm | modem control/status |
| TP50 | `MODEM_FULL_CARD_POWER_OFF` | 48.50 | 53.50 | 1.0 mm | modem control/status |
| TP51 | `RAK_RESET_N` | 48.50 | 57.00 | 1.0 mm | Meshtastic/LoRa |
| TP52 | `RAK_UART_RX` | 61.00 | 15.50 | 1.5 mm | Meshtastic/LoRa |
| TP53 | `RAK_UART_TX` | 59.50 | 23.50 | 1.5 mm | Meshtastic/LoRa |
| TP54 | `/STORAGE/SD_CD_N` | 15.50 | 138.50 | 1.5 mm | storage/card detect |
| TP55 | `/CM5/{slash}CM5{slash}CC1` | 17.00 | 16.20 | 1.0 mm | CM5 USB-C CC1 diagnostic (isolated) |
| TP56 | `/CM5/{slash}CM5{slash}CC2` | 17.00 | 18.60 | 1.0 mm | CM5 USB-C CC2 diagnostic (isolated) |
