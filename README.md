# ESP32-S3 flight controller · Type E

An open-hardware carrier for a **44-pin ESP32-S3 N16R8 development board**, an MPU-9250 breakout and **four external ESCs**. The current EasyEDA board is **V2 Type E**. Its plated U-slots let each wire enter from the edge, while a separate row of holes provides a second soldering position.

[EasyEDA source](hardware/pcb/easyeda/Type-E.json) · [Open Type E in 3D](hardware/models/type-e.stl) · [STEP](hardware/models/type-e.step) · [All models & views](https://github.com/suvatt1/Esp32-s3-fc/raw/refs/heads/main/hardware/models/models.zip) · [Revision gallery](#pcb-3d-gallery)

![Type E bare PCB: oblique, top and bottom views. The four motor groups are on the chamfered corners.](docs/images/type-e.png)

> **Revision boundary:** the existing [Gerber archive](hardware/pcb/gerber/) and [original schematic](hardware/pcb/easyeda/ESP32_FC_MPU9250_Module_Schematic.json) predate Type E. They are historical references, not a matching Type E production set. Do not order the Type E board from that archive.

**ภาษาไทย:** บอร์ดหลักคือ **V2 Type E** ใช้ ESC แยก 4 ตัว ขั้วมุมบอร์ดเป็นไฟแบต สัญญาณ และกราวด์ ไม่ใช่ขั้วมอเตอร์สามเฟส ดูภาพด้านบน ด้านล่าง และมุมเอียงของแต่ละรุ่นได้ใน [แกลเลอรี](#pcb-3d-gallery) ส่วนไฟล์ Gerber รุ่นเดิมไม่ตรงกับ Type E

## Choose a file

| Task | Use |
|---|---|
| Edit the current board | [Type E EasyEDA Std source](hardware/pcb/easyeda/Type-E.json). Open as EasyEDA source in the Standard editor. |
| Check the board envelope in CAD | [Type E STEP](hardware/models/type-e.step). Align the four mounting holes, not the origins of unrelated files. |
| Rotate the board in GitHub | [Type E STL](hardware/models/type-e.stl). Interpret STL coordinates in millimetres. |
| Compare versions offline | [Download the model pack](hardware/models/models.zip). Each PCB folder contains its STEP, STL and three full-resolution PNG views. The pack also has three frame variants, a model index and file checksums. |
| Find the older SOLIDWORKS design | [V2 Classic native part](hardware/pcb/3d/FC_PCB_v2.SLDPRT) · [STEP](hardware/pcb/3d/FC_PCB_v2.step) · [STL](hardware/pcb/3d/FC_PCB_v2.STL). Its edge cuts are different from Type E. |

## PCB 3D gallery

The left column in each row is an oblique view. The two face views are shown from their respective sides, so left and right reverse when the board is flipped. Click the gallery for a larger image.

[![Nine layouts in two families, with isometric, top and bottom views for each](docs/images/pcb-gallery.webp)](docs/images/pcb-gallery.webp)

### EasyEDA carrier series

| Model folder in the pack | Board size | What distinguishes this revision | GitHub 3D |
|---|---|---|---|
| `pcb/module` | 41 × 26 mm | Early QFN-footprint layout. Some elements extend outside the outline. Use as a design study only. | [View](hardware/models/module.stl) |
| `pcb/gy9250` | 26 × 58 mm | Long board with a single-row GY-9250 module interface. | [View](hardware/models/gy9250.stl) |
| `pcb/module-v1` | 42 × 43.4 mm | First compact layout. The mounting centres are **32 × 20.32 mm**. | [View](hardware/models/module-v1.stl) |
| `pcb/v2-first` | 42 × 43.4 mm | [Original V2 release](https://github.com/suvatt1/Esp32-s3-fc/tree/e832fc0/hardware/pcb). The mounting centres changed to **32 × 16.5 mm**. | [View](hardware/models/v2-first.stl) |
| `pcb/v2-classic` | 42 × 43.4 mm | [V2 Classic source](hardware/pcb/easyeda/PCB_ESP32_FC_MPU9250_Modulev2.json). Round edge castellations and two battery slots. | [View](hardware/pcb/3d/FC_PCB_v2.STL) |
| **`pcb/v2-type-e`** | **42 × 43.4 mm** | **Current design.** 28 plated U-slots, separate inboard holes, a horizontal C2 and local 5 V bypass capacitors. | [View](hardware/models/type-e.stl) |

### KiCad 1S prototypes

These are a **separate 26 × 41 mm family**. Their version numbers do not refer to the EasyEDA V1/V2 boards. The three PCB layouts use the same bare mechanical body, so only one mesh is needed for the [interactive 3D view](hardware/models/1s-common.stl). The pack includes each layout separately.

| Model folder | Sensor arrangement |
|---|---|
| `pcb/kicad-1s-v1` | MPU-9250 footprint |
| `pcb/kicad-1s-v2` | ICM-42688-P footprint |
| `pcb/kicad-1s-v3` | No on-board IMU |

### Reading the 3D files

- The gallery contains **CAD renders, not photographs**. The views come from the saved board layouts using KiCad 10.0.2. The EasyEDA imports are for visualization and mechanical export, not alternate routing or manufacturing sources. Hidden fields and solder paste are suppressed for the bare-board views. The early Module image omits crowded package annotations.
- The new board models use a **1.60 mm nominal thickness**. Their origins are at the centre of the outline bounding box, with the lower face at Z = 0. They include the physical perimeter, component bores and edge cutouts. They do not include the copper stack as individual solids, small electrical via bores, solder fillets or component bodies.
- Reserve clearance separately for the development board, headers, USB connector, IMU, regulator, capacitor and cable bends. The archived SOLIDWORKS files and frame exports have different axes and origins. Do not derive a drill program from a mesh.

## Type E board guide

### Power and assembly

The J8 positive pad supplies VBAT to all four ESC connections, the battery divider and J7. J7 is the footprint for a [Pololu S9V11F5](https://www.pololu.com/product/2836) regulator. The 5 V net supplies the development board, P1, the side connector and the local bypass capacitors. The two main pours are VBAT on top and GND on the bottom.

| Connection | Function | Assembly note |
|---|---|---|
| J8 | Battery positive and negative | The two solder lands also connect to C2. Check lead polarity before applying power. |
| J7 | 1 = VBAT, 2 = GND, 3 = 5 V | Match the regulator pinout and its mounting side before soldering. |
| `1S` | Connects raw VBAT to rail `V` at U1 pads 9 and 20 | **Leave open** unless the exact module explicitly permits the full input voltage. This is not a regulator mode selector. |
| JP12 / JP13 | SP1 `VO` selected from 5 V or rail `V` | JP12 selects 5 V. JP13 selects `V`. Never close both. With neither bridged, `VO` is disconnected. |
| P1 | 1 = 5 V, 2 = GND, 10 = FSYNC grounded | Use a breakout whose supply input accepts 5 V and whose logic is compatible with 3.3 V. This is not a 5 V supply for a bare MPU-9250 chip. |

For 1S or 2S operation, confirm regulator startup under load, the full battery voltage accepted by every device on VBAT, and the combined current through the battery lead and connector. Check the module's USB power path before connecting USB and external power together.

### Edge connections

The pin order below is by **pad number**, not left-to-right from an arbitrary viewing angle. Each motor group provides **1 = VBAT, 2 = signal, 3 = GND** to an external ESC. The M1/M2 edge is the front reference. A brushless motor cannot be wired directly to these three pads.

| Group | Top / bottom | Signal net | U1 footprint pad |
|---|---|---:|---:|
| M1 | J6 / J3B | 21 | 8 |
| M2 | J2 / J4B | 47 | 44 |
| M3 | J1 / J6B | 5 | 36 |
| M4 | J3 / J5B | 7 | 2 |

| Side header | Pads 1–5, in order | Pad 6 | Pad 7 |
|---|---|---|---|
| SP1 | 9, 11, 13, 15, 17 | GND | VO |
| SP2 | 45, 42, 41, 40 (TX), 38 (RX) | GND | 5 V |

The marked TX/RX functions require matching UART assignments in firmware. GPIO45 is a strapping pin; check external bias at boot. Confirm the actual 44-pin module pinout before using numeric net labels as GPIO numbers.

### IMU and battery monitor

| P1 pad | Breakout label | SPI role | PCB net |
|---|---|---|---|
| 3 | SCL | Clock | 14 |
| 4 | SDA | MOSI | 12 |
| 7 | AD0 | MISO | 16 |
| 8 | INT | Interrupt | 10 |
| 9 | NCS | Chip select | 8 |

The battery divider sends `VBAT_ADC` to **U1 pad 23**. This is a footprint position, not a claim that the MCU has a GPIO23. The distinct net labelled `ADC` at U1 pad 34 is not the battery divider. Check the actual ADC channel, attenuation and calibration against the chosen development board.

### Type E parts and footprints

| Ref | Part or value | Footprint / placement |
|---|---|---|
| U1 | ESP32-S3 N16R8 Mini development board | 44 contacts; two 2 × 11 banks, 2.54 mm pitch |
| P1 | MPU-9250 breakout | 1 × 10, underside |
| J7 | S9V11F5 | Three contacts, 2.54 mm pitch |
| R1 / R2 | 27 kΩ / 10 kΩ | 0603; R1 from VBAT, R2 to GND |
| C3 | 100 nF | 0603, `VBAT_ADC` to GND |
| C4 | 10 µF, 16 V, X5R | 0805, 5 V bypass |
| C5 | 100 nF, 50 V, X7R | 0603, 5 V bypass |
| C2 | 470 µF, 25 V, polarized | 3.5 mm pitch; nominal Ø8 × 15 mm, horizontal on the back |

The C2 assembly outline projects approximately **17 mm past the board edge**. Allow for retention and clearance to the frame. C1 belongs to the older layout, not Type E.

### Mechanical integration and fabrication notes

| Group | U-slot width × depth | Inboard hole | Pitch |
|---|---|---|---|
| Motor power / return | 1.00 × 1.10 mm | Ø0.80 mm | 2.00 mm |
| Motor signal | 0.80 × 0.90 mm | Ø0.80 mm | 2.00 mm |
| SP1 / SP2 signal | 0.80 × 0.90 mm | Ø0.60 mm | 1.80 mm |
| SP1 / SP2 power / return | 0.90 × 1.10 mm | Ø0.60 mm | 1.80 mm |
| J8 battery | 1.60 × 1.60 mm | Ø1.30 mm | Individual wire lands |

The Type E slots require a **plated edge / half-slot process**. Confirm the slot geometry, finished hole size and mask webs with the fabricator. The inboard holes and the wire lands share copper but have separate mask openings. Check header body clearance as well as pitch; the side pads are not a standard 2.00 mm header footprint.

Use the EasyEDA source to regenerate the fabrication set for the intended revision. Inspect the board outline, drill files and solder-mask layers before ordering. These models are not production approvals.

## Frame options

The [model pack](hardware/models/models.zip) contains STEP and STL pairs under `frames/`. The PCB mount pattern is 32 × 16.5 mm in these frame exports. The Module V1 mounting pattern differs. Check standoff height and orientation separately.

| Folder | Frame | Envelope, length × width × height |
|---|---|---|
| `frame-3inch` | [Original SOLIDWORKS part](hardware/frame/ESP32_FC_Frame_3inch.SLDPRT) · [STL](hardware/frame/ESP32_FC_Frame_3inch.STL) | 115.3 × 114.0 × 4.0 mm |
| `frame-v2` | Alternate V2 geometry | 124 × 124 × 16 mm |
| `frame-liion` | Li-ion version | 115.3 × 114.0 × 10.0 mm |

The archived [frame and board view](docs/images/frame_pcb_top_view.png) illustrates orientation. It is not a model of the populated Type E assembly.

## Firmware and safety

Firmware is not included. [esp-fc](https://github.com/rtlopez/esp-fc) and [madflight](https://github.com/qqqlab/madflight) are independent projects; select a supported target and check each pin assignment. Remove propellers before powering hardware on the bench. Observe battery polarity and use a current-limited supply for initial power-up.

## License

| Content | License |
|---|---|
| Hardware design files (`hardware/`) | [CERN-OHL-S-2.0](LICENSES/CERN-OHL-S-2.0.txt) |
| Documentation (`README.md`, `docs/`) | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) |
| Software | None included |

Third-party parts are not covered. See [LICENSE](LICENSE) for the notices.

Source location: <https://github.com/suvatt1/Esp32-s3-fc>

## Author

Suwatcha Manop · https://github.com/suvatt1
