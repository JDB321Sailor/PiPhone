# STUSB4500 (U2) NVM provisioning procedure and safety release gate

**Purpose:** enforce the mandatory STUSB4500 NVM provisioning required by `requirements.md`
PWR-9 / USB-5 / PWR-16 and `docs/decisions.md` §10.3.1. Factory-default NVM includes **15 V/1.5 A
and 20 V/1.0 A PDOs**, which exceed the PiPhone 9 V design and the 12 V-standoff VBUS TVS D1.
The carrier must be provisioned to request only **5 V/3 A** and **9 V/3 A** (PDO3 unused/disabled)
before it is ever connected to a >5 V-capable USB-C PD source.

**Status of this document:** controlled manufacturing procedure and fixture specification; it
is a prerequisite gate for any assembled carrier. No NVM-provisioned board has been produced or
verified in the repository (no hardware fabrication/order has been authorized). Do not claim
provisioning complete until readback and the 5 V source test are recorded on the traveler.

## 1. Required provisioning fixture

Use a **5 V-only** USB-C or bench-supply fixture that cannot negotiate or source >5 V:

- 5 V DC supply with current limit (e.g., 1 A) feeding a USB-C breakout/bench fixture that
  presents only 5 V VBUS and has CC lines accessible through a series resistor / USB-C sink
  adapter; do not use a PD charger or any source capable of 9/15/20 V for provisioning.
- Battery power may alternatively be used with the CM5 booted and the carrier's own I2C bus
  accessible at U2 (address 0x28, 7-bit) through test points or pogo/probe pads; if the USB-C
  data/CC path is used, ensure the fixture is 5 V-only and current-limited.
- I2C host interface (3.3 V logic; U2 I2C pins 7/8 are 3.3 V pull-up domain) with ability to
  write/read STUSB4500 registers and NVM through the STMicroelectronics STUSB4500 NVM programming
  sequence (e.g., ST USB PD GUI / approved production programmer using the STUSB4500 NVM
  password/programming sequence). The programmer must verify the device's NVM write/readback
  status and not merely write volatile registers.
- A known-good **5 V-only** USB-C source for the post-programming acceptance test.
- A USB-C PD analyzer or equivalent capable of verifying the advertised Request Data Object
  (RDO) / source PDO match; a >5 V-capable PD source must only be used **after** NVM readback and
  only in a current-limited, supervised test with the 12 V TVS and design limits understood.

## 2. Target NVM configuration

Program and verify the following sink PDO/NVM settings:

| Parameter | Target value | Verification |
|---|---|---|
| SNK PDO1 (mandatory 5 V profile) | **5 V, 3 A** | Read back from NVM; check POWER_OK behavior and 5 V contract |
| SNK PDO2 | **9 V, 3 A** | Read back from NVM; confirm 9 V is the highest requested voltage |
| SNK PDO3 | **Unused/disabled** (must not request 15 V or 20 V) | Read back from NVM; confirm disabled/no PDO3 match |
| PDO priority/auto-run configuration | All PDOs on single VBUS path; normal auto-run sink behavior; no unsupported alternate paths | Read back NVM configuration registers; compare against `docs/decisions.md` §10.3.1 |
| USB-C dead-battery behavior | CC1DB/CC2DB tied to CC1/CC2 (hardware); normal sink Rd when U2 is out of reset | Verify with 5 V-only source before battery installed and again with battery/CM5 boot |
| U2 RESET pin (U2 pin 6 / **`HOST_GATE_DRV`**) | Low in normal sink/bring-up mode; high only when hardware-gated host mode is active (raw `USB_HOST_EN` high AND no source attached) | Measure U2 pin 6 / U3 EN / U35 IN (`HOST_GATE_DRV`) and verify low during provisioning; TP30 is raw CM5 `USB_HOST_EN` request only |
| NVM lock/readback | After programming, power-cycle VBUS and re-read NVM; verify settings persist | Record NVM dump/checksum and programmed date in traveler |

The STUSB4500 NVM write procedure must use ST's documented NVM password/unlock and NVM
programming sequence for the installed silicon; do not substitute a volatile-only register write.
The exact register map/sequence is defined by the STUSB4500 programming documentation/tool
version used by the production house; record the tool/version and the full NVM readback bytes in
the traveler.

## 3. Production workflow and release gates

1. **Incoming bare/assembled board gate:** visual/AOI check; verify U2 orientation/pin 1, U35
   orientation, R99/R100 = 22 kΩ, C160 = 100 nF, and no solder bridge on CC1/CC2. Verify the
   board has not been connected to a PD charger.
2. **Pre-power check:** measure no short on `USB_VBUS`, `VSYS`, `+5V_SYS`, `+3V3`, `1V8`,
   `VBAT_MODEM`, and check `USB_HOST_EN` low at TP30.
3. **5 V-only power-up:** connect the 5 V-only fixture; verify U2 VDD/VREG rails, I2C ACK at
   address 0x28, and that only 5 V is present on USB_VBUS.
4. **NVM programming:** run the approved STUSB4500 NVM programming sequence to set PDO1 5 V/3 A,
   PDO2 9 V/3 A, PDO3 unused/disabled; power-cycle and read back NVM.
5. **Acceptance test:** with the 5 V-only source, confirm attach and 5 V contract; then (only if
   the production test fixture is supervised/current-limited and the 9 V contract is intended for
   the product) verify the 9 V/3 A contract is the maximum request and 15 V/20 V are never
   requested. A PD source capable of >9 V must not be used until the NVM readback is recorded and
   accepted. **No board may ship with a 15 V or 20 V request.**
6. **Mark/traveler:** apply a "NVM PROGRAMMED / 5V-9V ONLY" label or traveler sign-off with the
   programmer ID, date, NVM readback checksum, and operator initials.
7. **Firmware/boot coordination (Phase 7):** firmware must not enable host VBUS while a PD sink
   contract is active and must respect the BQ25890 input current limit and the carrier power
   budget; confirm the U2 NVM provisioning is inspected at incoming assembly and re-verified
   after any firmware update that touches the STUSB4500.

## 4. Failure handling

- If NVM readback does not match the target, treat the board as **NOT RELEASED**; do not connect
  a >5 V-capable source. Re-run the programming/readback procedure; if it still fails, quarantine
  the board and record the failure.
- If U2 is replaced/reworked, the NVM must be re-programmed and re-verified before shipment.
- If a 5 V-only source cannot attach, check U35/CC wiring and U2 RESET polarity; do not bypass
  the NVM gate.
- A host-mode role assertion (raw `USB_HOST_EN` high with no source attached → hardware-gated
  `HOST_GATE_DRV` high) drives Q4/U3/U35/Q14 and Q14/U2 RESET together; `HOST_GATE_DRV` high
  holds U2 in reset (active-high RESET) and connects the 22 kΩ Rp resistors to CC1/CC2 via U35
  (ADG1436 IN=1 selects S1A/S2A); this is a hardware role change, not a PD source contract. A
  source attached while host mode is already active cannot assert U2 ATTACH because U2 CC is
  Hi-Z; firmware must deassert `USB_HOST_EN` and return to sink before connecting a charger. Verify
  on the Phase 7 bench that no unintended PD >9 V request occurs in either mode.
