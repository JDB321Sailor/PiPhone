# Carrier power/thermal firmware sequencing and limits — required Phase 7 implementation (not in PCB package)

This note records the firmware-dependent requirements that are **not implemented in this
hardware repository** and must be implemented and verified in Phase 7 before the assembled PiPhone
can be claimed compliant. It is included in the manufacturing package so the board is not released
or energized under an unconfigured power state.

## 1. Mandatory configuration at boot (before enabling loads)

1. **STUSB4500 U2 NVM** must be programmed and verified per
   `stusb4500-nvm-provisioning.md` (5 V/3 A + 9 V/3 A, PDO3 unused; never request 15 V/20 V).
2. **TPS55288 U13 modem supply** must be configured over I2C before enabling the modem:
   target `VBAT_MODEM` **3.794 V nominal** (must remain within SIM8260G-M2 3.135–4.40 V), current
   limit appropriate for the 3 A supply / 1.8 A Sub-6 peak envelope, then enable the modem load
   switch U14 through its GPIO/control (verify `MODEM_PWR_EN`, `MODEM_FULL_CARD_POWER_OFF`,
   `MODEM_RESET_CTRL`, `MODEM_WOWWAN_N` at TP47–TP50). Never connect the modem to an unconfigured
   TPS55288 default output.
3. **BQ25890 charger** charge voltage must be firmware-capped to **≤4.30 V** (below BQ29702 4.35 V
   OVP; default VREG 4.208 V is acceptable), charge current/input current limit set within the
   thermal/charging budget; OTG/VBUS boost must be disabled unless the explicit host-mode path is
   requested.
4. **Host-mode VBUS policy:** CM5 raw `USB_HOST_EN` requests host mode; the hardware source-
   attach lockout derives **`HOST_GATE_DRV`** (Q12/Q13) which drives AP22653 U3 EN, Q4 host FETs,
   U35 IN1/IN2 (22 kΩ Rp), Q14 (`USB_OTG_ID` inverter) and U2 RESET together. Firmware must not
   assert raw `USB_HOST_EN` while a PD sink contract is attached; verify `PD_ATTACH_N` (TP22),
   TP30 (`USB_HOST_EN` raw request) and `HOST_GATE_DRV` (U2 pin6/U3 pin3/U35 pin1/Q4 pin1).
   **Critical source-after-host limitation:** the hardware lockout detects a source already
   attached before host mode, but cannot detect a source plugged in after host mode is active
   because U2 CC is Hi-Z and only Rp is presented. Firmware must deassert `USB_HOST_EN` and return
   to sink mode before connecting a charger/source; host mode is for USB-C peripherals when no
   charger is present. A compliant source seeing Rp should not assert VBUS; contention/backfeed
   with an always-on legacy 5 V source and host power-up sequencing (HOST_GATE_DRV/U2 RESET/U35
   IN rising from +3V3 while USB_VBUS starts at 0 V) require Phase 7 bench verification. Software
   must enforce the explicit role select and never treat host mode as recovery. For recovery, use
   `BOOT_N`/SW2 and the USB-C device path as documented.
5. **Power-limit governor (battery mode):** contract hard limits are **total battery power
   <15 W AND total battery current <5 A** (both simultaneous hard ceilings) and **display ≤1.75 W
   at 70% brightness locked on battery**. The design analysis in `docs/decisions.md` §10 shows a
   worst-case simultaneous-load state of ~15.5–15.8 W (~5.2 A at 3.0 V) if all peripherals run at
   maximum; this state is **not allowed**. Firmware must enforce a documented power governor:
   - CM5 battery-mode budget ≤7 W, with the documented **5 W software cap** available/used as
     needed;
   - display brightness locked to 70% maximum on battery;
   - modem TX power/generation reduced or 5G disabled/LTE-only band restrictions under battery
     and thermal limits; modem rail gate/sequence per §1.2;
   - host VBUS off or budget-limited when on battery (USB host VBUS shares the remaining budget,
     max 2.4 A hardware limit of AP22653);
   - thermal monitor via MCP9808/NTC and charger thermal regulation, with throttle/disable actions.
   These software limits are **not implemented in this repository** (`piphone-software/` is
   unrelated legacy software) and require Phase 7 implementation and bench/thermal verification.

## 2. USB-C connected budget

With USB-C power connected (excluding charging), total system budget is **25 W** (CM5 up to
12.5 W + carrier remaining 12.5 W) subject to BQ25890 SYS/SW continuous current capability
(~21 W at 4.2 V, less at low SYS; battery supplement only for short peaks). Charging has a
separate thermally limited budget; the charger input current limit must be set for the negotiated
PDO (5 V/3 A or 9 V/3 A) and reduced when thermal/other loads require. Do not claim continuous
25 W at all battery voltages without bench verification.

## 3. Phase 7 verification status (unavailable; do not claim pass)

Physical verification of battery/PD rails, charge current/termination, NTC/thermal behavior,
boost/load regulation at battery extremes, PD 5 V/9 V fallback, host/device USB modes, modem
5G/LTE disable and rail gating, call audio, display brightness lock, simultaneous-load thermal
soak, and all mechanical fit/mating tests has **not been performed**. These are Phase 7 items and
remain unavailable evidence; no hardware pass is claimed by the Phase 6 manufacturing package.
