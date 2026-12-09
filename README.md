# 🚀 Custom 4-Layer Rocketry Flight Controller PCB

![KiCad](https://img.shields.io/badge/EDA-KiCad%2010.0-314CB0?style=for-the-badge&logo=kicad&logoColor=white)
![Layers](https://img.shields.io/badge/PCB-4%20Layer%20FR4%20(1.6mm)-008000?style=for-the-badge)
![MCU](https://img.shields.io/badge/MCU-ESP32--S3--WROOM--1-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![DRC](https://img.shields.io/badge/DRC-0%20Errors%20%7C%200%20Unconnected-brightgreen?style=for-the-badge)
![ERC](https://img.shields.io/badge/ERC-0%20Active%20Errors-brightgreen?style=for-the-badge)
![Board Size](https://img.shields.io/badge/Dimensions-75mm%20%C3%97%2075mm-blue?style=for-the-badge)

A compact, high-density **4-layer custom flight computer PCB** designed in KiCad for model and high-power rocketry avionics. Built around the **ESP32-S3-WROOM-1**, the board integrates dual-deployment parachute pyro channels, 868 MHz LoRa telemetry, GNSS tracking, high-G inertial and barometric sensing, onboard Micro SD logging, and dual-input Schottky OR-ed power (2S LiPo / USB-C).

---

## ✨ Key Features

* **Processing & Connectivity:** ESP32-S3-WROOM-1 MCU with native USB-C programming/debugging, Reset/Boot tactile switches, and 3 status LEDs (Power, Status, Error).
* **Flight Dynamics & Altitude Sensing:** Bosch **BMI088** 6-DOF IMU and Bosch **BMP388** high-precision barometric pressure sensor over a shared SPI bus, plus a **DS18B20** avionics bay temperature sensor.
* **Long-Range Telemetry & Recovery:** **RFM95W-868S2** LoRa transceiver and **u-blox NEO-M8N** GPS module, each paired with dedicated SMA RF connectors (`AE1`, `AE2`) routed directly over a solid ground reference plane.
* **Dual-Deployment Pyro Channels:** Two independent high-current N-MOSFET (`AO3400A`) output stages for **Drogue** (`J3`) and **Main** (`J4`) parachute ejection charges powered directly from `V_BATT`.
* **Robust Power Architecture:** Automatic Schottky diode OR-ing (`D1`, `D2`) between a **7.4V 2S LiPo** (`J2`) and **5V USB-C** (`J1`), stepped down via a **TPS54202D** synchronous buck converter to a solid internal **`+3V3`** plane.
* **Onboard Data Logging:** Dedicated Micro SD card slot (`J5`) on SPI for high-rate flight telemetry capture.

---

## 🖼️ Visual Showcase

### Circuit Schematic
![Flight Controller Schematic](images/schematic.png)

### 2D Routed PCB Layout & 3D Views
| 2D Routed PCB Layout | 3D Render (Top View) | 3D Render (Bottom View) |
| :---: | :---: | :---: |
| ![2D PCB Layout](images/pcb_2d_layout.png) | ![3D Top View](images/pcb_3d_top.png) | ![3D Bottom View](images/pcb_3d_bottom.png) |

---

## 🧩 System Architecture

```mermaid
flowchart TB
    subgraph PWR["Power Stage (7.4V 2S LiPo / 5V USB-C)"]
        direction LR
        J2["J2: 2S LiPo Input (7.4V)"] --> OR["D1 & D2: Schottky Power OR-ing"]
        J1["J1: USB-C (5V VBUS)"] --> OR
        OR --> U2["U2: TPS54202D Buck (3.3V)"]
    end

    subgraph MCU["Core Processor"]
        U1["U1: ESP32-S3-WROOM-1"]
    end

    subgraph SENS["Shared SPI Sensors & Storage"]
        direction LR
        U4["U4: BMI088 6-DOF IMU"]
        U3["U3: BMP388 Barometer"]
        J5["J5: Micro SD Card Slot"]
    end

    subgraph RF["Telemetry & GNSS"]
        direction LR
        U5["U5: RFM95W-868S2 LoRa"] --- AE1["AE1: SMA Connector"]
        U6["U6: NEO-M8N GPS"] --- AE2["AE2: SMA Connector"]
    end

    subgraph PYRO["Dual Parachute Pyro Channels"]
        direction LR
        Q1["Q1: AO3400A N-MOSFET"] --> J3["J3: Drogue Chute"]
        Q2["Q2: AO3400A N-MOSFET"] --> J4["J4: Main Chute"]
    end

    subgraph AUX["Thermal & Status UI"]
        direction LR
        U7["U7: DS18B20 Temp Sensor"]
        UI["SW1/SW2 + D3/D4/D5 LEDs"]
    end

    U2 -- "+3V3 Plane (In2.Cu)" --> U1
    J2 -- "V_BATT (1.0 mm Trace)" --> PYRO
    J1 -- "USB D+ / D-" --> U1
    U1 <-- "SPI Bus + Chip Selects" --> SENS
    U1 <-- "SPI + DIO0 / DIO1" --> U5
    U1 <-- "UART TX / RX" --> U6
    U1 -- "FIRE_DROGUE / FIRE_MAIN" --> PYRO
    U1 <-- "1-Wire / GPIO" --> AUX
```

---

## ⚙️ Hardware Subsystems & Bill of Materials (BOM)

| Subsystem | Designator(s) | Component / Value | Function |
| :--- | :--- | :--- | :--- |
| **Microcontroller** | `U1` | `ESP32-S3-WROOM-1` | Main flight computer, SPI/UART control, native USB |
| **LoRa Transceiver** | `U5`, `AE1` | `RFM95W-868S2` + SMA | 868 MHz telemetry downlink (SPI) |
| **GNSS Receiver** | `U6`, `AE2` | `u-blox NEO-M8N` + SMA | Live GPS fix & recovery tracking (UART) |
| **6-DOF IMU** | `U4` | `Bosch BMI088` | High-vibration accelerometer + gyroscope (SPI) |
| **Barometer** | `U3` | `Bosch BMP388` | Altitude & apogee detection (SPI) |
| **Temperature** | `U7`, `R13` | `DS18B20` + `4.7 kΩ` | Internal avionics temperature monitoring (1-Wire) |
| **Storage** | `J5` | `Micro_SD_Card` | Onboard flight telemetry logging (SPI) |
| **USB-C Interface** | `J1`, `R2`, `R3` | `USB2.0_14P` + `2× 5.1 kΩ` | Programming, debugging, and 5V bench power |
| **Power Supply** | `J2`, `D1`, `D2`, `U2`, `L1` | 2S LiPo, Schottky OR-ing, `TPS54202D`, `4.7 µH` | High-efficiency 7.4V/5V to 3.3V regulation |
| **Buck Passives** | `C6`–`C10`, `R4`, `R5` | `0.1 µF`, `10 µF`, `2× 22 µF`, `100 kΩ`, `22.1 kΩ` | Input/output filtering, bootstrap, and 3.3V feedback |
| **Pyro Channels** | `Q1`, `Q2`, `J3`, `J4`, `R6`–`R9` | `2× AO3400A` N-MOSFET + Terminals + Gate/Pulldown Resistors | Drogue & Main parachute deployment triggers |
| **Controls & LEDs** | `SW1`, `SW2`, `D3`–`D5`, `R1`, `R10`–`R12`, `C4`, `C5` | Reset/Boot switches, Green/Blue/Red LEDs, `330 Ω`, `10 kΩ`, `0.1 µF` | Programming control and visual flight status |
| **Decoupling** | `C1`–`C3`, `C11`–`C15` | `10 µF` + `7× 0.1 µF` | Local power rail decoupling for MCU & sensors |

---

## 📐 4-Layer PCB Stackup & Design Rules

### Physical Stackup (75 mm × 75 mm FR4, 1.6 mm Total Thickness)

```text
  Top Silkscreen / Soldermask (0.01 mm, Er = 3.3)
 ┌─────────────────────────────────────────────────────────────────┐
 │ F.Cu    (0.035 mm / 1 oz)  │ SMD Pads, Signals, High-Current    │
 ├────────────────────────────┴────────────────────────────────────┤
 │ Dielectric 1 (0.10 mm)     │ FR4 PrePreg (Er = 4.5)             │
 ├────────────────────────────┬────────────────────────────────────┤
 │ In1.Cu  (0.035 mm / 1 oz)  │ Solid GND Reference Plane          │
 ├────────────────────────────┴────────────────────────────────────┤
 │ Dielectric 2 (1.24 mm)     │ FR4 Core    (Er = 4.5)             │
 ├────────────────────────────┬────────────────────────────────────┤
 │ In2.Cu  (0.035 mm / 1 oz)  │ Solid +3V3 Power Plane             │
 ├────────────────────────────┴────────────────────────────────────┤
 │ Dielectric 3 (0.10 mm)     │ FR4 PrePreg (Er = 4.5)             │
 ├────────────────────────────┬────────────────────────────────────┤
 │ B.Cu    (0.035 mm / 1 oz)  │ Short Signal Underpasses Only      │
 └─────────────────────────────────────────────────────────────────┘
  Bottom Soldermask (0.01 mm, Er = 3.3) / Silkscreen
```

### Routing Constraints & Net Classes

| Net Class / Signal Group | Track Width | Clearance | Via Size (Outer / Drill) | Routing Notes |
| :--- | :---: | :---: | :---: | :--- |
| **`Default`** (SPI, UART, I/O) | `0.25 mm` | `0.20 mm` | `0.60 mm / 0.30 mm` | Parallel signal lanes with short `B.Cu` underpasses |
| **`Power`** (`+3V3`, `GND`) | `0.50 mm` | `0.20 mm` | `0.60 mm / 0.30 mm` | Short pad stubs with direct vias to `In1.Cu` & `In2.Cu` |
| **`High_Current`** (`V_BATT`, `VBUS`, `V_IN`, `SW`, Pyro) | `1.00 mm` | `0.25 mm` | `0.80 mm / 0.40 mm` | Wide `F.Cu` power/pyro tracks and multi-via plane ties |
| **RF Antenna Traces** (`AE1 → U5`, `AE2 → U6`) | `0.50 mm` | `0.20 mm` | *No Vias* | Direct `F.Cu` routing over uninterrupted `In1.Cu` GND |

### Layout & Mechanical Details
* **Keep-Out Zones:** Copper planes cleared around the `U1` PCB antenna and beneath the `J5` Micro SD card slot.
* **Thermal & Reliability Features:** Teardrops enabled across pad/via junctions; `U1` center thermal pad (`Pad 41`) stitched directly to `In1.Cu` (`GND`) with `12× 0.20 mm` thermal vias.

---

## 🔌 ESP32-S3 (`U1`) Pinout Reference

| Subsystem | Signal Names | `U1` Pin(s) | Connected Component(s) |
| :--- | :--- | :---: | :--- |
| **Shared SPI Bus** | `SPI_MISO`, `SPI_SCK`, `SPI_MOSI` | `18`, `19`, `20` | `U5` (LoRa), `U4` (IMU), `U3` (Baro), `J5` (SD) |
| **SPI Chip Selects** | `CS_ACCEL`, `CS_RFM`, `CS_GYRO`, `CS_SD`, `CS_BARO` | `7`, `8`, `12`, `15`, `21` | `U4`, `U5`, `U4`, `J5`, `U3` |
| **Interrupts & LoRa DIO** | `INT_BARO`, `RFM_RESET`, `INT_ACCEL`, `INT_GYRO`, `DIO1`, `DIO0` | `6`, `9`, `17`, `22`, `38`, `39` | `U3`, `U5`, `U4` |
| **GPS UART** | `GPS_TX`, `GPS_RX` | `10`, `11` | `U6` (`NEO-M8N`) |
| **Parachute Pyro Triggers** | `FIRE_DROGUE`, `FIRE_MAIN` | `4`, `5` | `Q1` (`J3`), `Q2` (`J4`) |
| **USB Differential Pair** | `USB_D-`, `USB_D+` | `13`, `14` | `J1` (USB-C) |
| **Temperature & LEDs** | `TEMP_DATA`, `LED_STATUS`, `LED_ERR` | `32`, `23`, `31` | `U7`, `D4`, `D5` |
| **System Control** | `RESET`, `BOOT` | `3`, `27` | `SW1`, `SW2` |
| **Power & Ground** | `GND`, `+3V3`, `Thermal Pad` | `1`, `2`, `40`, `41` | `In1.Cu` (`GND`), `In2.Cu` (`+3V3`) |

---

## ✅ Verification Status (KiCad 10.0)

* **DRC (Design Rules Check):** `0` Violations | `0` Unconnected Pads | `0` Footprint Errors *(minimum through-hole constraint set to `0.20 mm` for `U1` Pad 41 thermal vias)*.
* **ERC (Electrical Rules Check):** `0` Active Electrical Errors *(only benign library version differences, hidden `VSS`/`GND` merge on `U3`, and shared SPI `Tri-state` pin notes excluded)*.

---

## 📂 Repository Structure

```text
Flight_Controller_PCB/
├── BMP388/                                    # Custom BMP388 symbol & footprint library files
├── Custom_Footprints.pretty/                  # Custom KiCad footprints used in the layout
├── Flight_Controller1/                        # Main KiCad 10.0 project folder
│   ├── Flight_Controller1.kicad_pro           # Project settings, stackup & design rules
│   ├── Flight_Controller1.kicad_sch           # Complete circuit schematic
│   ├── Flight_Controller1.kicad_pcb           # Routed 4-layer PCB layout
│   ├── fp-lib-table                           # Project footprint library table
│   ├── sym-lib-table                          # Project symbol library table
│   ├── DRC                                    # Final DRC report
│   └── ERC                                    # Final ERC report
├── images/                                    # Visual documentation
│   ├── schematic.png
│   ├── pcb_2d_layout.png
│   ├── pcb_3d_top.png
│   └── pcb_3d_bottom.png
├── esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf # ESP32-S3-WROOM-1 datasheet
└── README.md                                  # Project documentation
```

---

## 🛠️ How to Open & Manufacture

1. Clone or download this repository.
2. Open `Flight_Controller1/Flight_Controller1.kicad_pro` in **KiCad 10.0** (or newer).
3. Select a **4-layer FR4 (1.6 mm)** PCB manufacturing service supporting **`0.20 mm` minimum drill holes** (such as JLCPCB or PCBWay). If using a fab with a `0.30 mm` drill limit, enlarge the 12 thermal holes in `U1` Pad 41 to `0.30 mm` before plotting.
4. Generate fabrication files via **File → Fabrication Outputs**:
   * **Gerbers:** `F.Cu`, `In1.Cu`, `In2.Cu`, `B.Cu`, `F.Mask`, `B.Mask`, `F.Silkscreen`, `B.Silkscreen`, `Edge.Cuts`
   * **Drill Files:** Excellon format (PTH and NPTH)

---

## 👤 Author

**MD Hazijul Haque**  
GitHub: [@Hazijul-rbot](https://github.com/Hazijul-rbot)
