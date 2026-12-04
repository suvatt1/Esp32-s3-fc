# ESP32-S3 Flight Controller PCB & 3-inch Quadcopter Frame

An open-source flight-controller carrier board for an ESP32-S3 N16R8 development board with an MPU-9250 IMU,
and a matching 3-inch quadcopter frame. Designed in EasyEDA Std 6.5 and SOLIDWORKS 2021.

> **Status:** the design is complete and checked in CAD, and the fabrication files are prepared.
> The hardware has **not yet been fabricated or flight-tested**.

![Frame with the flight-controller board, top view](docs/images/frame_pcb_top_view.png)

## Specifications

### Flight-controller PCB

| Item | Value |
|---|---|
| Board | 2-layer FR-4, 42.0 × 43.4 mm (1.6 mm thickness recommended) |
| MCU | ESP32-S3 N16R8 development board (44 pins), plugged into two 2 × 11 female headers |
| IMU | GY-9250 (MPU-9250) module on SPI, mounted on the bottom side |
| Power input | 2S LiPo (7.4 V nominal, 8.4 V full), battery pads on both sides |
| 5 V rail | Pololu S9V11F5 step-up/step-down regulator (2–16 V input), 0.6 mm tracks |
| Bulk capacitors | 470 µF 25 V low-ESR + 47 µF 25 V across the battery input |
| Motor outputs | 4 ESC pad sets (VBAT / signal / GND) on both sides |
| Copper pours | VBAT on the top layer, GND on the bottom layer |
| Mounting | 4 × M2 holes on a 32 × 16.5 mm pattern |

### Frame

| Item | Value |
|---|---|
| Type | 3-inch X-frame, single 4 mm plate |
| Size | 115.3 × 114.0 × 4.0 mm |
| Motor spacing | 100 × 100 mm square (141.4 mm diagonal), 1503-size motors |
| Propellers | 3-inch (76.2 mm) |
| FC mounting | 4 × M2 holes on 32 × 16.5 mm, with M2 nut pockets (1.8 mm deep) on the underside |
| Features | R10 arm-root fillets, 3 mm air slots, centre wiring window, battery-strap slots, through-cut front arrows |
| Volume and mass | 13.6 cm³, 16.8 g in solid PLA |

![PCB top and bottom](docs/images/pcb_top_bottom.png)

## Pin map

| Function | ESP32-S3 | Pads |
|---|---|---|
| Motor M1 (front right) | IO21 | J6 (top), J3B (bottom) |
| Motor M2 (front left) | IO47 | J2 (top), J4B (bottom) |
| Motor M3 (rear left) | IO5 | J1 (top), J6B (bottom) |
| Motor M4 (rear right) | IO7 | J3 (top), J5B (bottom) |
| IMU SCLK (SCL) | IO14 | P1 pin 3 |
| IMU MOSI (SDA) | IO12 | P1 pin 4 |
| IMU MISO (AD0) | IO16 | P1 pin 7 |
| IMU INT | IO10 | P1 pin 8 |
| IMU chip select (NCS) | IO8 | P1 pin 9 |
| IMU FSYNC | GND | P1 pin 10 |

- ESC pads: pin 1 = VBAT, pin 2 = signal, pin 3 = GND.
- Battery pads J8 (top) and J8B (bottom): pin 1 = GND (−), pin 2 = VBAT (+).
- Regulator J7: pin 1 = VIN (VBAT), pin 2 = GND, pin 3 = 5 V output to the ESP32-S3 board and the IMU.
- The front of the board is the M1/M2 side.

## Bill of materials

| Qty | Ref | Part | Notes |
|---|---|---|---|
| 1 | U1 | ESP32-S3 N16R8 mini development board, 44 pins | Plugs into the two 2 × 11 headers |
| 2 | – | Female header, 2 × 11, 2.54 mm pitch | For U1 |
| 1 | P1 | GY-9250 (MPU-9250) 9-axis IMU module | Bottom side, 1 × 10 header |
| 1 | J7 | Pololu S9V11F5 5 V step-up/step-down regulator | 3 pins |
| 1 | C2 | 470 µF 25 V low-ESR electrolytic capacitor, radial, 3.5 mm pitch | Battery input |
| 1 | C1 | 47 µF 25 V electrolytic capacitor, SMD, Ø6.3 mm | Battery input |
| – | J1–J3, J6, J3B–J6B | ESC solder pads, 1.25 × 2.5 mm, 2 mm pitch | Solder the ESC wires |
| – | J8, J8B | Battery solder pads, 6.4 × 3.4 mm | 2S LiPo lead |
| 4 | – | M2 screws with nuts or standoffs | Board to frame |

Motors, propellers, ESCs and the battery are not part of this design.

## Repository contents

```
hardware/
  pcb/easyeda/PCB_ESP32_FC_MPU9250_Modulev2.json        EasyEDA Std PCB source
  pcb/easyeda/ESP32_FC_MPU9250_Module_Schematic.json    EasyEDA Std schematic source
  pcb/gerber/Gerber_ESP32_FC_MPU9250_Modulev2_2026-12-04.zip    Gerber and drill files
  frame/ESP32_FC_Frame_3inch.SLDPRT                     SOLIDWORKS 2021 part (source)
  frame/ESP32_FC_Frame_3inch.STL                        Mesh for 3D printing
docs/images/                                            Figures used in this README
LICENSES/                                               Full license texts
LICENSE                                                 Licensing summary and notices
```

Open the EasyEDA sources in EasyEDA Standard with **File › Open › EasyEDA Source**.

## Manufacturing

### PCB

Upload the Gerber zip to a PCB manufacturer such as JLCPCB. A standard 2-layer process is enough:

- 2 layers, FR-4, 1.6 mm, 42 × 43.4 mm
- HASL surface finish (with lead or lead-free). Every part is through-hole or has pads of at least 1.25 mm, so ENIG is not needed.
- Design rules used: 0.152 mm (6 mil) clearance, 0.2 mm minimum track, 0.3 mm via drill

### Frame, 3D printed

- Print the plate flat with 100 % infill. The strength estimate below assumes solid PLA.
- The M2 nut pockets are on the underside.

### Frame, CNC carbon fibre

The frame is designed for 3D printing. Before ordering a 2D-cut carbon plate:

- change the 4 blind nut pockets to plain through holes
- give the 18 sharp inside corners a radius of at least 1 mm
- widen the 1.3 mm webs to at least 1.5–2 mm

A 4 mm carbon plate weighs about 21 g, a 3 mm plate about 16 g.

## Design checks

- EasyEDA design-rule check: 0 errors
- All 13 multi-pad nets are connected, including through the copper pours
- The Gerber outline (42.0 × 43.4 mm) matches the board, and copper stays at least 0.5 mm from the edge
- The M2 hole patterns of the frame and the PCB coincide (32 × 16.5 mm)
- Arm strength estimated with beam theory (cantilever, L = 44.2 mm, 10 × 4 mm PLA section); first arm bending mode ≈ 106 Hz

![Arm strength by location](docs/images/arm_strength.png)

*Motor load at which each arm location reaches 40 MPa. The final model uses R10 arm-root fillets.*

## Firmware

This repository contains no firmware. The board is intended for open ESP32 flight-control firmware such as
[esp-fc](https://github.com/rtlopez/esp-fc) or [madflight](https://github.com/qqqlab/madflight). Both are
third-party projects under the MIT license. Configure the firmware to the pin map above.

## Safety

LiPo batteries and spinning propellers can cause injury and fire. Remove the propellers for bench tests.
The design is provided without warranty; see [LICENSE](LICENSE).

## License

| Content | License |
|---|---|
| Hardware design files (`hardware/`) | [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt) |
| Documentation (`README.md`, `docs/`) | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) |
| Software | None included |

Third-party parts are not covered. See [LICENSE](LICENSE) for the notices.

Source location: <https://github.com/suvatt1/Esp32-s3-fc>

<!-- After OSHWA certification, add the UID here, for example: OSHWA certified, UID TH000001 -->

## Author

Suwatcha Manop · https://github.com/suvatt1
