# Controlling the Siemens SSA955 (Synco Living) TRV Outside the Siemens Ecosystem

This guide documents how to pair, monitor, and directly control **Siemens SSA955** 868.3 MHz KNX-RF thermostatic radiator valve (TRV) actuators completely outside the Siemens Synco Living ecosystem—without a Siemens `QAX913`/`QAX910` central unit, without an `OZW772` web server, and without modifying the actuator's stock firmware.

Using any compatible **868.3 MHz 2-FSK RF transceiver**—such as a Semtech LoRa/FSK gateway concentrator (`SX1301`/`SX1302`), a low-cost sub-GHz transceiver chip (`CC1101`, `SX1276`, `SX1262`, `RFM69`, `Si4463`) paired with an ESP32/RP2040/STM32, a raw-mode KNX-RF interface (`TDA5250`/`NCN5130`), or an 868 MHz-capable SDR—you can achieve:

- **Direct `0–100%` per-radiator valve positioning** (even when multiple radiators share a single room)
- **Live `0.02 °C` internal actuator temperature readout** with **zero extra battery wakeups**
- **Hardware battery-comparator & Siemens fault supervision telemetry** (`RF-Info` bit 1 + `0x03EA:00FDC4`)
- **Mechanical diagnostics** including measured physical valve pin stroke (`0x0160:0xE3`) and live effective PI input temperature (`0x00A7:0x76`)
- **Standalone factory commissioning and re-pairing** to your own custom KNX-RF Domain Address
- **Clean integration into Home Assistant**, MQTT, or any custom heating controller

| Front / Top View | Side Profile (Valve Mount Collar) |
| :---: | :---: |
| ![Siemens SSA955 Front View](ssa955_docs_images/ssa955_front.jpg) | ![Siemens SSA955 Side Profile](ssa955_docs_images/ssa955_side_profile.jpg) |
| *Siemens SSA955 868.3 MHz KNX-RF radiator actuator housing (`3 × AA` battery compartment under top cover).* | *Side profile showing the motorized drive body and radiator valve mounting collar.* |

> [!NOTE]
> **How This Document Is Structured**
> - **Sections 1–4** are written for humans: hardware overview, choosing and configuring different 868.3 MHz RF technologies, system architecture, and pairing without Siemens hardware.
> - **Sections 5–11** form a **self-contained, machine-actionable technical specification** designed so other developers—and **AI coding agents**—can implement a complete KNX-RF BiBat TDMA master, packet codec, pairing tool, and valve position servo from scratch without reverse-engineering a Siemens gateway.

> [!CAUTION]
> **RF Regulations & Copyright**
> - **868.3 MHz ISM/SRD Duty Cycle:** In Europe (ETSI EN 300 220, sub-band `868.0–868.6 MHz`), transmitters are subject to a **1% duty cycle** and `<= +14 dBm` ERP (25 mW) unless using Listen-Before-Talk / Adaptive Frequency Agility. Synchronous KNX-RF BiBat beacons and zone slots consume well under `0.1%` duty cycle; keep retransmissions bounded and comply with local RF regulations.
> - **No Stock Firmware Redistribution:** This repository contains clean-room protocol documentation and hardware-verified KNX interface specifications only. Do **not** distribute proprietary Siemens firmware binaries.

---

## 1. Why Control the Siemens SSA955 Directly?

Secondhand or existing Siemens Synco Living **SSA955** radiator actuators are mechanically robust, quiet, and unusually well-engineered compared to many consumer smart TRVs:

- **2–3 Year Battery Life (`3 × 1.5 V AA LR6`):** Powered by three standard AA alkaline cells (`4.5 V` nominal) using **KNX-RF BiBat System 2** synchronous TDMA sleep scheduling (`Mask 0x2300`), where the `TDA5250` radio wakes only for brief millisecond windows every ~4.9 minutes.
- **Superior 868.3 MHz Building Penetration:** Operates at `868.300 MHz` (`32.768 kcps` 2-FSK, Manchester-coded), penetrating thick masonry walls and concrete floors far better than 2.4 GHz Zigbee, Thread, or Wi-Fi TRVs.
- **Smooth `0–100%` Motorized Valve Positioning:** Uses a geared DC motor with automatic mechanical valve-stroke adaptation (measuring each radiator valve's exact pin travel during installation) and reports physical stem position at `1%` resolution.
- **High-Resolution Internal Temperature Sensor (`0.02 °C`):** Houses an internal NTC thermistor readable on demand at `0.02 °C` resolution (`int16 / 50.0`), alongside support for an external room temperature sensor broadcast over RF.
- **Zero Hardware Modification Required:** Unlike repurposing a central panel (see the companion [Siemens QAX913 Repurposing Guide](https://github.com/eimose/siemens-qax913-repurposing)), you never need to open the `SSA955` or flash custom firmware—everything works over the air with stock `SSA955` firmware (`Mask 0x2300`, FW `0x004F` / `C041801`).

### What You Gain Over Stock Siemens Synco Living
1. **True Per-Radiator Control:** In stock Synco Living, multiple radiators in the same room share one zone (`Subzone 1` Primary + `Subzone 2..5` Secondary followers). By pairing each `SSA955` as `Subzone 1` of its own dedicated zone (`Z = 1..12`), you can control and hydraulically balance every individual radiator independently while sharing one external room temperature sensor in software.
2. **Direct `0–100%` Valve Position Authority:** Stock Synco Living only lets you set a target room temperature and leaves valve opening to the actuator's opaque internal PI loop. Using a frozen-setpoint synthetic temperature servo (**Section 9**), your host controller (Home Assistant, MPC, weather-compensated return-temp limiter, etc.) can command any exact `0–100%` valve opening.
3. **Hidden Telemetry Unlocked:** Stock Siemens central units never expose the `SSA955`'s internal actuator temperature while an external room sensor is active, and never surface measured physical valve stroke (`0x0160:0xE3`) or live PI input echo (`0x00A7:0x76`). An open master unlocks all of them cleanly.

---

## 2. Controlling the SSA955 Across Different 868.3 MHz RF Technologies

Every `SSA955` uses an Infineon `TDA5250` 868.3 MHz FSK transceiver speaking **KNX-RF Mode S (Format A)** over a synchronous **BiBat TDMA** schedule. Any radio capable of **raw 2-FSK at `868.300 MHz`, `32,768 chips/s` (`±50 kHz` deviation)** and **deterministic millisecond-level TX timing** can act as a master controller.

### 2.1 RF Hardware Comparison Matrix

| RF Hardware Family | Example Chipsets / Boards | Approx. Cost | TX Timing Precision | Effort | Best Use Case |
|---|---|---:|---|---|---|
| **LoRa/FSK Gateway Concentrators** | Semtech `SX1301` / `SX1302` / `SX1308` + `SX1257` (e.g. Kerlink, RAK2245/2287, WM1302) | \$60–\$200 | **`±0.5 ms`** (hardware `count_us` FIFO) | Medium | **Production multi-TRV setups** — hardware-timestamped TX eliminates host OS/network jitter completely |
| **Commodity Sub-GHz MCU Transceivers** | TI **`CC1101`**, Semtech **`SX1276`/`SX1278`**, **`SX1262`**, **`RFM69`/`SX1231`**, **`Si4463`** + ESP32 / RP2040 / STM32 | \$5–\$20 | **`±0.2 ms`** (MCU hardware timer ISR) | Low–Medium | **Best DIY / Home Assistant bridge** — cheap, compact, rock-solid when the MCU handles TDMA timing locally |
| **Dedicated KNX-RF Transceivers / Bridges** | Infineon **`TDA5250`**, onsemi **`NCN5130`**, raw-mode KNX-RF USB dongles, or a repurposed **`QAX913`** RF daughterboard | \$30–\$120 | **`±1 ms`** (if transparent/raw mode) | Medium | Native KNX-RF PHY; **caveat:** commercial ETS KNX-RF USB sticks often filter out BiBat `Ctrl=0x50`/`0x70` and Siemens LTE frames unless flashed or put in raw mode |
| **868 MHz Transceiver SDRs** | **HackRF One**, **ADALM-Pluto**, **LimeSDR**, **Ettus USRP** | \$150–\$1,000+ | `±1–5 ms` (requires TX timestamps / IQ buffer) | Medium–High | Protocol research, bench pairing, waveform verification; overkill for 24/7 operation |
| **RX-Only SDRs** | **RTL-SDR** (`RTL2832U` + `R820T2`) | \$25–\$35 | RX only | Very Low | **Passive sniffing, debugging & verifying your TX frames** (paired with `rtl_433` or Python IQ demodulator) |

### 2.2 Implementation Notes by RF Technology

#### A. Semtech `SX1301` / `SX1302` Gateway Concentrators
- Configure the FSK demodulator/transmitter to `868.300 MHz`, `32,768` bps chip rate, `f_dev = 50 kHz`, `preamble = 8` bytes (`0x55` alternating), 16-bit sync word **`0x7696`**, and disable automatic whitening/CRC/postamble (`no_postamble = 1`).
- Perform Format A block CRC-16 DNP and IEEE 802.3 Manchester encoding (`1 -> 01`, `0 -> 10`) in software, passing raw chip bytes to the concentrator FIFO.
- Use the concentrator's internal 1 MHz `count_us` hardware counter for **timestamped TX** (`TIMESTAMPED` mode): schedule every TDMA beacon, `Slot 3*z` Frame 1, `Slot 3*z + 2` Frame 1, and `+2.000 s` `Ctrl=0x70` resync reply directly in `count_us` ticks (remembering to subtract TX packet airtime if your RX `count_us` timestamps packet *end* while TX `count_us` triggers preamble *start*).

#### B. Commodity Sub-GHz Chips (`CC1101`, `SX1276`, `SX1262`, `RFM69`) + Microcontroller
This is the most accessible path for most makers and Home Assistant users:
- **Radio Registers (Generic 2-FSK Settings):**
  - Frequency: `868.300 MHz`
  - Modulation: `2-FSK` (no Gaussian shaping needed, or `BT = 0.5–1.0`; `TDA5250` tolerates standard 2-FSK cleanly)
  - Frequency deviation: **`±50 kHz`** (`45–55 kHz` works reliably; avoid `< 35 kHz` or `> 65 kHz`)
  - Raw bit (chip) rate: **`32,768 bit/s`** (exact crystal division: `32.768 kHz`!)
  - RX filter bandwidth: `~150–250 kHz` (wide enough to cover `±50 kHz` deviation + crystal offset across battery units)
  - Preamble: `6–8 bytes` of `0x55` (48–64 alternating chips)
  - Sync word: **`0x7696`** (16-bit, or 24-bit **`0x557696`** / **`0x547696`** depending on whether your chip requires 3-byte sync; test `0x7696` first!)
  - Packet format: **Fixed-length or infinite/raw byte mode**, **hardware CRC OFF**, **hardware whitening OFF**, **hardware Manchester OFF** (do KNX-RF Format A per-block CRC-16 DNP + Manchester encoding/decoding in firmware so you also gain full multi-block support and chip-erasure error repair!).
- **Critical Architecture Rule — Put the TDMA Timer on the MCU, Not on Linux/Wi-Fi:**
  - Have the ESP32 / RP2040 / STM32 maintain the 64-slot modulo-13 superframe clock using a local hardware timer (`1 µs` resolution, synced to an external `32.768 kHz` or `>= 10–20 ppm` crystal).
  - Let your host server (Raspberry Pi / Home Assistant / Python daemon) send high-level slot payloads (`temp_bcast`, `sp_act`, `mode_act`, `temp_fread`) over USB-serial or MQTT **seconds in advance**, while the MCU fires each packet at exact `±0.5 ms` hardware-timer boundaries and answers `Ctrl=0x60` resync requests autonomously at exact `+2.000 s`!
  - **Never** try to time Frame-1 wake slots or `+2.000 s` resync replies using `time.sleep()` over Wi-Fi/MQTT from a remote host—Wi-Fi jitter (`5–100 ms`) will cause `SSA955`s to miss their narrow Frame-1 RX window.

#### C. Dedicated KNX-RF Hardware (`TDA5250`, `NCN5130`, or Repurposed `QAX913`)
- Hardware built around `TDA5250` or `NCN5130` natively handles KNX-RF Mode S framing and Manchester coding.
- **Watch out for cEMI/ETS filtering:** Many commercial KNX-RF USB interfaces designed for ETS S-Mode drop BiBat link-layer frames (`Ctrl=0x50` beacon, `Ctrl=0x60`/`0x70` sync) or proprietary Siemens LTE-HEE (`0x07E8..0x07EB`) frames unless configured in raw/transparent link mode.
- If you already own a retired Siemens `QAX913` central unit, its internal `MSP430F149` + `TDA5250` radio daughterboard talks standard `19,200 baud 8E1` FT1.2 cEMI over UART1—see [siemens-qax913-repurposing](https://github.com/eimose/siemens-qax913-repurposing) for full details.

#### D. 868 MHz SDR (`HackRF`, `PlutoSDR`, `LimeSDR`, `RTL-SDR`)
- **RTL-SDR (RX only)** is invaluable while developing your controller: you can capture live 868.3 MHz IQ bursts, verify your transmitter's actual center frequency (`868.300 MHz`), deviation (`±50 kHz`), chip rate (`32.768 kcps`), and exact millisecond spacing between beacons and `SSA955` replies (`+336 ms` after slot start).
- **TX-capable SDRs** (`PlutoSDR`, `LimeSDR`, `USRP`, `HackRF`) can synthesize the exact 2-FSK baseband waveform in Python/C++ (`fs = 1.024 MS/s` -> exact `31.25` samples/chip, or `fs = 655.36 kS/s` -> exact `20` samples/chip) for bench pairing and testing. For 24/7 TDMA operation, use hardware-timestamped TX (`SoapySDR` / `UHD`) or move to a `CC1101`/`SX1276`/`SX1301` transceiver.

### 2.3 The Universal Golden Rule Across All RF Technologies
> [!IMPORTANT]
> **Timing Accuracy Trumps Everything Else**
> 1. An `SSA955` opens its receiver at **Frame 1 (`+0.000 ms`)** of its assigned wake slots (`Slot 0`, `Slot 3*z`, `Slot 3*z + 2`) with a tight tolerance of roughly **`±8–15 ms`**.
> 2. If a beacon or Frame-1 downlink slips outside that window, the actuator silently drops it—and after missing several beacons, it transmits a **`Ctrl=0x60` TDMA Resync Request** and wakes **exactly `2.000 s` later** to listen for your **`Ctrl=0x70` Resync Reply**.
> 3. **Battery `SSA955`s only decode Frame 1 (`+0.000 ms`) of a wake slot** and shut off their `TDA5250` receiver immediately afterward. Do **not** transmit back-to-back multi-frame bursts (`+0 ms`, `+32 ms`, `+64 ms`) expecting a sleeping `SSA955` to hear Frames 2 and 3—rotate one single Frame-1 packet per superframe instead!

---

## 3. System Architecture: How an Open SSA955 Controller Works

```mermaid
sequenceDiagram
    participant Host as Open Master Controller<br/>(Home Assistant / Python / Rust)
    participant RF as 868.3 MHz RF Bridge<br/>(CC1101 / SX1276 / SX1301)
    participant SSA as Siemens SSA955 TRV<br/>(Zone z, Subzone 1 Primary)

    Note over RF,SSA: Slot 0 (+0.000s): TDMA Superframe Beacon (~293.5s period, cycle 0x0C..0x00)
    RF->>SSA: Ctrl=0x50 Beacon (DA=0000, cycle_idx)

    Note over Host,SSA: Slot 3*z (+0.000ms Frame 1): Zone Climate & Valve Control Bus (DA=04z1)
    Host->>RF: Queue 1 Frame-1 packet (rotated: temp_bcast / sp_act=21.0C / mode_act=1)
    RF->>SSA: Exact +0.000ms Frame 1 on 04z1
    SSA-->>RF: +336ms Uplink: 00A7:34 Valve %, 00A7:35/36 Echoes, RF-Info Battery, 03EA:00FDC4 Fault
    RF-->>Host: Telemetry -> Valve Position, Battery OK, Fault Code, RSSI

    Note over Host,SSA: Slot 3*z + 2 (+0.000ms Frame 1): Parameter & Telemetry Query Bus (DA=04z0 / Unicast)
    Host->>RF: Queue 0x07E8 FRead 0x0141:01:33 (staggered non-keepalive SFs)
    RF->>SSA: Exact +0.000ms Frame 1 on 04z0
    SSA-->>RF: +336ms Uplink: 0x07E9 0141:01:33 Internal NTC Temp (0.02 °C) + RF-Info Battery
    RF-->>Host: Actuator Body Temperature (isolated from room air sensor)

    Note over RF,SSA: Asynchronous Recovery (if SSA955 loses beacon lock or batteries replaced)
    SSA-->>RF: Ctrl=0x60 Resync Request (DA=0501)
    RF->>SSA: Exact +2.000s Ctrl=0x70 Resync Reply (24-bit ticks, next_slot, parity, mod13)
```

### Core Architectural Principles
1. **One Zone per Radiator (`Subzone = 1` Primary):** Assign each `SSA955` its own Zone `z` (`1..12`) and `Subzone = 1`. Each actuator then gets its own independent `Slot 3*z` (`04z1`) control bus and `Slot 3*z + 2` (`04z0`) query bus, allowing independent control of multiple radiators in the same room.
2. **Direct `0–100%` Control via Frozen-Setpoint Servo:** Because Subzone-1 Primary `SSA955`s run their own internal PI loop (`Kp ≈ 77 %/K`, `Ti = 5400 s`) and ignore direct valve-percentage writes (`00FDF3`), freeze all 4 mode setpoints (`0x0064:35`) at `21.0 °C` and mode (`0x0064:33`) at `1` (Comfort), then drive the valve to any exact target `0..100%` by sending a calculated synthetic temperature `T_bcast = 21.0 - err_k` on `04z1` (**Section 9**).
3. **Zero-Cost Internal Temperature Polling:** Because Primary `SSA955`s ignore `00FDF3` on `Slot 3*z + 2` (`04z0`), repurposing Frame 1 of `Slot 3*z + 2` on non-keepalive superframes to transmit **`0x07E8` `FRead` `0x0141:01:33`** elicits a `+336 ms` **`0x07E9`** reply containing the actuator's internal `0.02 °C` thermistor reading—using a wake slot the actuator already opens anyway (**zero extra battery drain**).
4. **Hardware-Verified Battery & Supervision Monitoring:** Every incoming frame carries the hardware `~3.6 V` battery comparator in `RF-Info` bit 1 (`clean[3] & 0x02`), complemented every ~29 minutes by the 11-byte `0x03EA:00FDC4` supervision/fault struct.

---

## 4. Commissioning & Pairing SSA955s Without Siemens Hardware

You do **not** need a Siemens central unit or ETS to factory-reset and pair an `SSA955` to your own controller:

1. **Choose Your Controller Identity:**
   - Pick any 6-byte KNX-RF Domain Address (`DoA`), e.g. `00FD00AABBCC` (keeping the `00FD` prefix matches Siemens Synco Living conventions).
   - Pick a Master Individual Address, conventionally **`0.5.1`** (`0x0501`).
   - Assign each `SSA955` a unique Zone `z` (`1..12`) and Individual Address `0.5.x` (e.g. `0.5.10`, `0.5.11`, ...).
2. **Factory-Reset / Enter Pairing Mode on the `SSA955`:**
   - Insert 3 fresh AA batteries (`4.5 V`). Allow the actuator to retract/adapt if freshly mounted, or press and hold the actuator's physical pairing button until its LED indicates commissioning/learn mode (and emits a pairing beacon / serial announcement on `868.300 MHz`).
   - While in commissioning mode, the `SSA955` keeps its receiver open continuously (no TDMA sleep yet), accepting immediate point-to-point KNX management frames (`Ctrl = 0x00`).
3. **Run the 6-Step Over-the-Air Commissioning Sequence (exact APDUs in Section 8):**
   - **Step 1:** Capture the actuator's 6-byte factory serial number (`00FD00XXXXXX`) from its announcement or read it from the label inside the battery cover.
   - **Step 2:** Assign its Individual Address (`0.5.x`) via `0x03DE` (`A_IndividualAddressSerialNumber_Write`) × 2, and verify with `0x03DC` -> `0x03DD`.
   - **Step 3:** Assign your custom 6-byte Domain Address (`00FD00AABBCC`) via `0x03EE` (`A_DomainAddressSerialNumber_Write`) × 2.
   - **Step 4:** Program its 16-byte dual-parity TDMA wake-slot mask `00:4B` (bits `0`, `3*z`, `3*z + 2`) and 12-byte mod-13 slot duration table `00:4C` (`0E030B040808010B0D0A0A0D`) via `0x03D7` (`A_PropertyValue_Write`).
   - **Step 5:** Program its LTE Geographic Binding on `ObjIdx = 0x0C` (`0x0160`) via `0x03D7`: Area `0x65 = 01 04`, Zone `0x66 = <z> 04`, Subzone `0x67 = 01 04` (Primary).
   - **Step 6:** Reboot the actuator via `0x0380` (`A_Restart`) × 2.
4. **Lock to TDMA Superframe:**
   - Upon rebooting, the `SSA955` immediately emits a **`Ctrl = 0x60` TDMA Resync Request** to `0.5.1`. Your controller replies **exactly `2.000 s` later** with **`Ctrl = 0x70`**, locking the actuator onto your superframe schedule within one cycle!

---

# Part II — Comprehensive Technical & AI-Agent Implementation Specification

> [!TIP]
> **For AI Agents & Implementers:** Everything below is self-contained, empirically verified against live `SSA955` silicon (`Mask 0x2300`, FW `0x004F` / `C041801`, Order `RA10`), cross-checked against Siemens `QAX913` central-unit protocol behavior, and scrubbed of any site-specific identifiers. All multi-byte integers are **big-endian** unless explicitly noted. Example DoA = `00FD00AABBCC`, Master SA = `0.5.1` (`0x0501`), Example Actuator SA = `0.5.10` (`0x050A`), Example SN = `00FD00123456`.

---

## 5. Physical Layer, Format A Framing, CRC-16 DNP & Manchester Codec

### 5.1 RF Physical Layer Parameters
- **Center Frequency:** `868.300 MHz`
- **Modulation:** `2-FSK`
- **Frequency Deviation (`f_dev`):** `±50 kHz` (nominal KNX-RF Mode S `±40..60 kHz`; `50 kHz` verified optimal for `SSA955` `TDA5250`)
- **Chip Rate (on-air symbol rate):** `32,768 chips/s` (exact `2^15` Hz)
- **Effective Data Rate (after Manchester):** `16,384 bits/s`
- **Preamble:** `6–8 bytes` (`48–64` chips) of `0x55` (`01010101...`)
- **Sync Word:** 16-bit **`0x7696`** (`0111 0110 1001 0110`) immediately preceding Block 1 chip 0
- **Postamble:** None required (`no_postamble = 1`; trailing chip byte `0xE3` is optional on TX)
- **Manchester Coding (IEEE 802.3 / KNX-RF):** MSB-first; **`bit 1 -> 01` (`0x01`)**, **`bit 0 -> 10` (`0x02`)**. Invalid dibits `00` and `11` indicate RF bit erasures and can be repaired via CRC-16 backtracking.

### 5.2 KNX-RF Format A Block & Wire Layout
A **clean frame** (`clean_bytes`) has length `L + 1`, where `clean[0] = L` (`9 <= L <= 46` for Synco Living frames):

```text
Clean Byte Offsets:
  [0]     L        : Payload length minus 1 (total clean bytes = L + 1)
  [1]     C        : 0x44 (KNX-RF Format A constant)
  [2]     ESC      : 0xFF (KNX-RF extended header escape)
  [3]     RF-Info  : Bit 1 (0x02) = battery_ok (1 = OK >=3.6V, 0 = LOW <3.6V)
                     Bit 0 (0x01) = unidirectional (0 = BiBat bidirectional, 1 = unidirectional)
                     Bits 7..2    = 0x00 (or RF signal strength / repeater flags)
  [4..9]  DoA / SN : 6-byte Domain Address (e.g. 00FD00AABBCC) or 6-byte factory SN during pairing
  --- Block 1 ends at byte 9 (10 data bytes -> append 2-byte CRC-16 DNP on wire) ---
  [10]    Ctrl     : Link-layer control byte:
                       0x00 = Point-to-point KNX management (unicast DA=SA)
                       0x04 = LTE-HEE / standard response or actuator uplink
                       0x44 = Master LTE-HEE broadcast/command
                       0x50 = Master TDMA Superframe Beacon (DA=0000)
                       0x60 = Slave TDMA Resync Request (DA=0501)
                       0x70 = Master TDMA Resync Reply (DA=slave_sa)
  [11..12] SA      : 2-byte Source Individual Address (Area:4 | Line:4 | Device:8; e.g. 0.5.1 = 0x0501)
  [13..14] DA      : 2-byte Destination Address (Group/LTE bus e.g. 0x04z1 / 0x04z0, or unicast SA)
  [15]    NPCI     : Bit 7 = AddrType (1=Group/LTE, 0=Individual/Unicast)
                     Bits 6..4 = Hop count (typically 6 = 0b110 -> 0xE0 for group, 0x60 for unicast)
                     Bits 3..1 = LFN (Link Frame Number, 3-bit rolling counter 0..7)
                     Bit 0     = Top bit of extended APCI / TPCI
  [16..]  APDU     : 2-byte APCI (big-endian) + Object/Channel/Property/Payload
  --- Wire blocks after Block 1: split remaining clean[10:] into chunks of up to 16 bytes,
      appending a 2-byte big-endian CRC-16 DNP after EACH chunk! ---
```

### 5.3 Reference CRC-16 DNP & Manchester Implementation (Python)

```python
import struct

def crc16_dnp(data: bytes) -> int:
    """KNX-RF per-block CRC-16 DNP: poly=0x3D65, init=0x0000, xorout=0xFFFF."""
    crc = 0
    for byte in data:
        for b in range(7, -1, -1):
            bit = (byte >> b) & 1
            one = (crc >> 15) & 1
            crc = (crc << 1) & 0xFFFF
            if one ^ bit:
                crc ^= 0x3D65
    return (~crc) & 0xFFFF

def add_wire_crcs(clean: bytes) -> bytes:
    """Insert 2-byte big-endian CRC-16 DNP after Block 1 (10B) and every <=16B block."""
    assert len(clean) >= 10 and clean[0] + 1 == len(clean)
    out = bytearray(clean[:10])
    out += struct.pack(">H", crc16_dnp(clean[:10]))
    pos = 10
    while pos < len(clean):
        blk = clean[pos : pos + 16]
        out += blk
        out += struct.pack(">H", crc16_dnp(blk))
        pos += len(blk)
    return bytes(out)

def manchester_encode(wire: bytes) -> bytes:
    """KNX-RF Manchester: bit 1 -> 01 (0x01), bit 0 -> 10 (0x02), MSB-first."""
    out = bytearray(len(wire) * 2)
    for i, byte in enumerate(wire):
        val16 = 0
        for bit_pos in range(8):
            dibit = 0x01 if ((byte >> (7 - bit_pos)) & 1) else 0x02
            val16 = (val16 << 2) | dibit
        out[2 * i] = (val16 >> 8) & 0xFF
        out[2 * i + 1] = val16 & 0xFF
    return bytes(out)
```

**Erasure-Repair Tip for RX:** When decoding Manchester chip pairs, collect positions whose dibit is `0x00` or `0x03` as erasures. For up to 6 erasures per block, brute-force `2^k` candidates and accept only if a **unique** candidate satisfies `crc16_dnp(block) == wire_crc`. This dramatically boosts fringe-RSSI reception (`-85` to `-95 dBm`) without false positives.

---

## 6. Exact 64-Slot Modulo-13 TDMA Schedule & `Ctrl=0x60`/`0x70` Resync Math

### 6.1 Modulo-13 Slot Duration Table
A Siemens Synco Living BiBat superframe has **`64` slots (`0..63`)**, with a cycle index **`cycle_idx`** that counts **down** modulo `13` (`0x0C -> 0x0B -> ... -> 0x00 -> 0x0C`) and a 1-bit **`parity`** that toggles (`parity ^= 1`) on every superframe boundary.

Each slot's exact duration is drawn from a 13-entry table in **`1/16 s` (`62.5 ms`)** ticks (programmed into every `SSA955` at `00:4C` as `slot_len - 64` for entries `1..12`, with entry `0` fixed at `80 = 5.000 s`):

```python
SUPERFRAME_SLOTS = 64
BEACON_COUNTDOWN_MOD = 13  # cycle_idx counts down: 12, 11, ..., 0, 12
TDMA_TICKS_PER_SEC = 16384.0
RESYNC_REPLY_DELAY_S = 2.000

# Exact slot lengths in 1/16 s (62.5 ms) ticks (verified <= 0.041 ms residual):
SLOT_LENGTHS_16THS = (80, 78, 67, 75, 68, 72, 72, 65, 75, 77, 74, 74, 77)

def slot_offset_s(cycle_idx: int, slot_idx: int) -> float:
    """Exact start offset (seconds from beacon) of TDMA slot_idx (0..64)."""
    return sum(SLOT_LENGTHS_16THS[(cycle_idx + k) % 13] for k in range(slot_idx)) / 16.0

def superframe_period_s(cycle_idx: int) -> float:
    """Exact superframe period (293.1250 s .. 294.0625 s; mean 293.498 s)."""
    return slot_offset_s(cycle_idx, SUPERFRAME_SLOTS)
```

### 6.2 Master TDMA Beacon (`Slot 0`, `+0.000 s`, `Ctrl = 0x50`)
- Clean frame (`L = 16`, 17 bytes total):
  `10 44 FF 02 <6B DoA> 50 <2B Master SA> 0000 <NPCI> <cycle_idx>`
  - `NPCI = 0xE0 | ((lfn & 7) << 1) | 1` (e.g. `0xEB` for `lfn = 5`)
  - Example (`DoA = 00FD00AABBCC`, `SA = 0.5.1`, `cycle_idx = 0x09`, `lfn = 5`):
    `1044FF0200FD00AABBCC5005010000EB09`

### 6.3 Slave TDMA Resync Request (`Ctrl = 0x60`) -> Master Reply (`Ctrl = 0x70`)
When an `SSA955` boots, wakes from battery pull, or loses beacon lock, it transmits an asynchronous **`Ctrl = 0x60`** frame (`L = 16`) addressed to the master (`DA = 0501`):
- Request (`SSA955 -> 0.5.1`): `10 44 FF 02 <6B DoA> 60 <2B SSA SA> 0501 <NPCI> 00`
- **Reply Timing:** The `SSA955` opens its RX window **exactly `2.000 s`** (`2,000,000 µs`) after transmitting `Ctrl = 0x60`!
- Reply (`0.5.1 -> SSA955`, `L = 20`, 21 bytes total):
  `14 44 FF 02 <6B DoA> 70 0501 <2B SSA SA> <NPCI_uni> <ticks_24be:3B> <b3:1B> <b4:1B>`
  - `NPCI_uni = 0x60 | ((lfn & 7) << 1)` (bit 0 = `0`, unicast)
  - Exact 5-byte resync payload formula (where `elapsed_s` is the exact time of the `Ctrl = 0x70` transmission relative to the current superframe's `Slot 0` beacon):

```python
def compute_resync_fields(cycle_idx: int, parity: int, elapsed_s: float, min_lead_s: float = 0.020):
    """Return (ticks_u24_even, b3, b4, next_slot_abs) for Ctrl=0x70 payload."""
    cyc = cycle_idx % 13
    par = parity & 1
    dt = max(0.0, float(elapsed_s))
    period = superframe_period_s(cyc)
    while dt >= period - min_lead_s:
        dt -= period
        cyc = (cyc - 1) % 13
        par ^= 1
        period = superframe_period_s(cyc)

    cum = 0.0
    chosen_s = 64
    for s in range(1, 65):
        cum += SLOT_LENGTHS_16THS[(cyc + s - 1) % 13] / 16.0
        if cum - dt >= min_lead_s:
            chosen_s = s
            break

    rem_s = max(0.0, cum - dt)
    ticks = max(2, min(0xFFFFFE, int(round(rem_s * 16384.0)) & ~1))
    next_slot = 0 if chosen_s == 64 else chosen_s
    next_par = (par ^ 1) if chosen_s == 64 else par
    b3 = (next_par << 6) | (next_slot & 0x3F)
    b4 = (cyc + chosen_s - 1) % 13
    return ticks, b3, b4, chosen_s
```

### 6.4 Zone Wake-Slot Mapping (`00:4B` Dual-Parity Bitmask)
For a Primary `SSA955` assigned to Zone `z` (`1 <= z <= 12`):
- **Wake Slots:** `[0, 3*z, 3*z + 2]`
  - `Slot 0`: Master TDMA Beacon (`Ctrl = 0x50`)
  - `Slot 3*z`: Zone Climate & Control Bus (`DA = 04z1`) — `SSA955` listens at `+0.000 ms` (Frame 1) and transmits its uplink burst at **`+336 ms` (`±8 ms`)**
  - `Slot 3*z + 2`: Zone Parameter & Query Bus (`DA = 04z0` or unicast `DA = SA`) — `SSA955` listens at `+0.000 ms` (Frame 1) and replies to `0x07E8` / `0x03D5` / `0x03D8` queries at **`+336 ms`**
- **16-byte `00:4B` Encoding:** Build an 8-byte little-endian bitmask `m` (`m[s // 8] |= 1 << (s % 8)` for `s in [0, 3*z, 3*z + 2]`) and write **`m + m`** (16 bytes total: parity-0 mask followed by identical parity-1 mask).
- **Zone Destination Addresses:** For Zone `z` (`1..12` = `0x1..0xC`):
  - `DA = 04{z:X}1` (e.g. `0411` for Z1, `04A1` for Z10, `04C1` for Z12): Zone Climate Bus (`temp_bcast`, `sp_act`, `mode_act`, and all `SSA955` uplinks)
  - `DA = 04{z:X}0` (e.g. `0410` for Z1, `04A0` for Z10, `04C0` for Z12): Zone Actuator Parameter & `FRead` Query Bus

---

## 7. Complete LTE-HEE Runtime Telegram Reference

All LTE-HEE runtime frames use `NPCI = 0xE0 | ((lfn & 7) << 1) | 1` and APDU layout:
`<APCI:2B> <ObjID:2B> <Channel:1B> <PropID:1B> [Subcmd:3B if PropID==0xFF] <Payload>`

Temperature scaling throughout KNX-RF Siemens Synco Living is **`int16_be / 50.0 °C`** (`0.02 °C` LSB; e.g. `21.00 °C = 1050 = 0x041A`).

### 7.1 Outbound Commands, Setpoints & Queries (Master `0.5.1` -> `SSA955`)

| Purpose | Bus & Slot (Frame 1 `+0.000 ms`) | `Ctrl` | `APCI` | `Obj` | `Ch` | `Prop / Subcmd` | Payload & Range | Primary (`Subz 1`) | Secondary (`Subz 2..5`) |
|---|---|---|---|---|---|---|---|---|---|
| **External Room Temp (`temp_bcast`)** | `04z1`, `Slot 3*z` | `0x44` | `0x07EB` | `0x0141` | `z` | `0x33` | `int16_be(T*50)` + `0x00` (`-20..+70 °C`) | **Honored** (drives PI; 13-SF watchdog) | Ignored |
| **Operating Mode (`mode_act`)** | `04z1`, `Slot 3*z` | `0x44` | `0x07EB` | `0x0064` | `z` | `0x33` | `u8 mode` (`1=Comfort..4=Prot`) + `0x00` | **Honored** (13-SF watchdog) | Ignored |
| **4-Mode Setpoints (`sp_act`)** | `04z1`, `Slot 3*z` | `0x44` | `0x07EB` | `0x0064` | `z` | `0x35` | `4 × int16_be(SP*50)` (`5.0..35.0 °C`) | **Honored** (13-SF -> `21.0 °C` failsafe) | Ignored |
| **Poll Internal Temp (`FRead`)** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07E8` | `0x0141` | `1` | `0x33` | `b""` (`L = 21`) | **Honored** (`-> +336ms 0x07E9` on `04z1`) | Honored |
| **Poll Valve Position (`FRead`)** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07E8` | `0x00A7` | `0` | `0x34` | `b""` (`L = 21`) | **Honored** (`-> +336ms 0x07E9` on `04z1`) | Honored |
| **Follower Valve Command** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF3` | `u8 pct (0..100)` + `u8 flag` (`01`/`03`) | **Ignored** | **Honored** |
| **PI Integral Time `Ti`** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDFD` | `uint16_be s` (`5400` s radiator) | **Honored** | Ignored |
| **Actuator Cycle Time** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDFC` | `uint16_be s` (`450` s radiator) | **Honored** | Honored |
| **Minimum Valve Stroke** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF9` | `uint16_be pct` (`5%` deadband) | **Honored** | Honored |
| **Emergency Failsafe `%`** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF1` | `uint16_be pct` (`40%`) | **Honored** | Honored |
| **Acoustic / Speed Profile** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF4` | `u8` (`0x00` standard) | **Honored** | Honored |
| **Valve Direction (NC/NO)** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF0` | `u8` (`0x00` NC standard) | **Honored** | Honored |
| **Max Stroke Limit** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDFE` | `uint16_be pct` (`0..100%`) | **Ignored** as cap on stock `SSA955` | Ignored |
| **Override Stroke** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF6` | `uint16_be` (`0x0000`) | **Ignored** in normal run | Ignored |
| **Window-Open Drop Threshold** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x0160` | `0` | `0xFF / 00FDD8` | `uint16_be(dT*50)` (`0x0096` = `3.00 K`) | **Honored** (30-min `0%` shutoff) | Ignored |
| **Summer Limitation Lock** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x0160` | `0` | `0xFF / 00FDE0` | `u8` (`0x00` normal, `0x01` locked closed) | **Honored** | Honored |
| **Internal NTC Offset** | `04z0`, `Slot 3*z+2` | `0x44` | `0x07EA` | `0x0141` | `0` | `0x6F` | `int16_be(K*50)` + `0x04` (`000004` = `0 K`) | **Honored** | Honored |

### 7.2 Inbound Telemetry & Faults (`SSA955` -> Master)

| Telemetry | `APCI` / Header | `Obj` | `Ch` | `Prop / Subcmd` | Payload & Decoding | Cadence / Trigger |
|---|---|---|---|---|---|---|
| **Battery Comparator** | Block-1 `clean[3]` | — | — | Bit 1 (`0x02`) | `1` = OK (`>= 3.6 V` on `4.5 V` `3×AA`), `0` = LOW (`< 3.6 V`) | **Every** received frame |
| **Physical Valve `%` & Flags** | `0x07EB` / `0x07E9` | `0x00A7` | `1` | `0x34` | `u8 pct (0..100)`, `u8 flags` (`0x01` = adapted, `0x08` = ext-temp sync -> `0x09` normal) | Every `2..3` SFs, on `>=5%` move, or via `0x07E8` |
| **Internal NTC Temp (`0.02 °C`)** | `0x07E9` (polled) / `0x07EB` (fallback) | `0x0141` | `1` or `z` | `0x33` | `int16_be / 50.0 °C` + `u8 status` (`0x00` = OK) | `+336 ms` on `0x07E8` poll; `0x07EB` only after 13-SF ext-temp timeout |
| **Internal PI Demand** | `0x07EA` | `0x00A7` | `0` | `0xFF / 00FDF7` | `u8 demand_pct`, `u8 state` (`0x01` active, `0x03` idle) | Alongside valve updates (Primary only) |
| **Active Setpoint Echo** | `0x07EB` | `0x00A7` | `1` | `0x35` | `int16_be / 50.0 °C` + `u8 flags` (`0x02`) | Periodic (`~15–30 min`) & after `sp_act`/`mode_act` |
| **Active Mode Echo** | `0x07EB` | `0x00A7` | `1` | `0x36` | `u8 mode (1..4)` + `0x00` | Periodic & after `mode_act` |
| **Actuator Fault Bitset** | `0x07EB` / `0x07E9` | `0x00A7` | `1` | `0x37` | `u8 fault_flags` (`0x00` = healthy) | Event-driven on fault transition |
| **Climate / Window Status** | `0x07EB` | `0x0160` | `1` | `0x37` | `u8 flags` (bit 0 = window open) + `u8 aux` | Event-driven |
| **Supervision & Fault Struct** | `0x07EB` | `0x03EA` | `1` | `0xFF / 00FDC4` | `6B factory_sn` + `uint16_be fault_code` (`0x0000` OK; `0x13A6..0x13A9` = `5030..5033`) + `u8 subcode` + `u8 prio (0x03)` + `u8 flags` (`0x03` normal; bit 7 `0x80` active alarm) | Every ~6 SFs (`~29.3 min`) |

---

## 8. Point-to-Point Commissioning & KNX Management APDU Reference

All management frames use **`Ctrl = 0x00`**, `SA = 0501`, and `NPCI = 0x60 | ((lfn & 7) << 1) | 1` (unicast) or `0xE0 | ((lfn & 7) << 1) | 1` (broadcast `DA = 0000` for serial-numbered commissioning). During live TDMA operation (outside commissioning mode), send point-to-point reads (`0x0300`, `0x03D5`, `0x03D8`) at **exact Frame 1 (`+0.000 ms`) of `Slot 3*z + 2`**; the `SSA955` replies **`+336 ms`** later with `Ctrl = 0x00, DA = 0501`.

| Step / Function | Request APDU (`Master -> SSA955`) | Expected Reply APDU (`SSA955 -> Master`) | Notes |
|---|---|---|---|
| **Write Individual Address** | `03DE <6B_SN> <2B_IA> 00000000` (`DA=0000`) | *(none; send ×2)* | Assigns `0.5.x` by 6-byte serial number |
| **Verify Individual Address** | `03DC <6B_SN>` (`DA=0000`) | `03DD` (`SA=<2B_IA>`) | Confirms IA assignment |
| **Write Domain Address** | `03EE <6B_SN> <6B_DoA>` (`DA=0000`) | *(none; send ×2)* | Binds actuator to your custom 6-byte DoA |
| **Read Device Descriptor** | `0300` (`DA=<IA>`) | `0340 2300` | Returns KNX Mask Version **`0x2300`** |
| **Read Property Value** | `03D5 <obj_idx:1B> <prop_id:1B> <(cnt<<12)\|start:2B>` | `03D6 <obj_idx> <prop_id> <(cnt<<12)\|start> <data...>` | `cnt=1, start=1` -> `1001`; `cnt=0` in reply = unreadable/OOB |
| **Write Property Value** | `03D7 <obj_idx:1B> <prop_id:1B> <(cnt<<12)\|start:2B> <data...>` | `03D6 <obj_idx> <prop_id> <(cnt<<12)\|start> <data...>` | Used for `00:4B` (`C001` 12B + `400D` 4B), `00:4C` (`C001` 12B), and `0C:65/66/67` (`1001 <val>04`) |
| **Read Property Description** | `03D8 <obj_idx:1B> <prop_id:1B> <prop_idx:1B>` | `03D9 <obj_idx> <prop_id> <prop_idx> <type> <max_elem:2B> <access>` | Set `prop_id=0x00` to walk by `prop_idx=0,1,2,...`; end-of-object when **`prop_id==0x00` and `max_elem==0`** (ignore stale `type` byte!) |
| **Restart Actuator** | `0380` (`DA=<IA>`) | *(none; send ×2)* | Reboots actuator into new DoA/IA/TDMA schedule (`-> Ctrl=0x60`) |

---

## 9. Actuator Physics, Direct Valve Servo & Implementer Pitfalls

### 9.1 Empirical Internal PI Model of the `SSA955`
Fitted from live hardware step responses:
- **Proportional Gain:** `Kp ≈ 77 %/K` (`±3 %/K`)
- **Integral Action Time:** `Ti = 5400 s` (`90 min`, configurable via `00FDFD`)
- **Cracking Deadband:** `5%` (configurable via `00FDF9`; computed outputs `< 5%` snap to `0%`)
- **Step Rebound:** Large single-step movements (`>= 15%`) exhibit ~`5%` settling rebound over the next superframe
- **Autonomous Reporting Cadence:** Every `2..3` superframes (`~10–15 min`), or immediately on `>= 5%` stem movement

### 9.2 Direct `0–100%` Position Control (Frozen-Setpoint Synthetic Temperature Servo)
To command any exact target valve opening `target_pct` (`0..100%`) on a Primary `SSA955`:
1. **Freeze all 4 setpoints** (`0x0064:35`) to **`21.0 °C`** (`041A 041A 041A 041A`) and hold **mode** (`0x0064:33`) at **`1` (Comfort)**. Choosing `21.0 °C` is deliberate: if a rare RF outage triggers the actuator's 13-superframe setpoint watchdog, it reverts to its internal `21.0 °C` failsafe—so there is **zero setpoint jump**!
2. **Drive Valve Position via `temp_bcast` (`0x0141:z:33` on `04z1`):**
   - To hold valve closed (`0%`): broadcast `T_bcast = 21.0 + 0.30..1.50 °C` (e.g. `21.30–22.50 °C`).
   - To open/track `target_pct > 0`: compute `T_bcast = 21.0 - err_k`, seeding `err_k ≈ target_pct / 77.0` and applying gentle closed-loop trim against `reported_valve_pct` (`0x00A7:34`)—**clamping trim when downlink frames are unacknowledged** so asymmetric RF packet loss never winds up `err_k` into a sudden 80%+ valve slam when the next packet lands!
3. **Frame-1 Rotation Inside the 13-Superframe Watchdog:**
   - Send **exactly one** Frame-1 packet at `+0.000 ms` of `Slot 3*z` per superframe on a 6-step schedule: **`temp, sp, temp, mode, temp, temp`**.
   - Every `sp_act` and `mode_act` refreshes every `6` superframes (`~29.3 min`, surviving a lost packet well inside the `13`-SF `~63.6 min` watchdog), while `66.7%` of slots deliver fresh `temp_bcast` updates (and urgent transitions/overshoots can temporarily preempt `sp`/`mode` as long as `since_sp < 10` and `since_mode < 10`).

### 9.3 Six Critical Gotchas Every Implementer / AI Agent Must Handle
1. **Frame-1-Only Sleep Gate:** Never place `mode_act` or `sp_act` at `+32 ms` / `+64 ms` behind `temp_bcast`—a sleeping battery `SSA955` will drop Frames 2 and 3 silently and hit its 13-SF failsafe an hour later.
2. **RAM Reset / Battery Pull Handshake:** After a battery swap, an `SSA955` boots with default factory setpoints and `mode != 1`. Always verify `observed_setpoint_c == 21.0` (`0x00A7:35`) before assuming frozen-setpoint alignment; if it drifts, transmit `sp_act(21.0)` twice before `mode_act(1)`.
3. **Never Confuse Polled `0x07E9` Internal Temperature With Room Air Temperature:** Differentiate `APCI = 0x07E9` (response to your `0x07E8` poll on `04z0`) from `APCI = 0x07EB` (external room sensor or autonomous 13-SF fallback). An actuator mounted on a hot radiator reads `+2` to `+8 K` above room air!
4. **Keep `Slot 3*z + 2` Polls Off Keepalive Superframes:** If you periodically send parameter keepalives (`00FDF1..00FDE0`) at `valve_off + 35 ms..315 ms`, never transmit an `0x07E8` / `0x03D5` poll on that same superframe—its `+336 ms` reply could collide with trailing keepalive frames.
5. **Do Not Use `Slot 3*z + 2` Replies for `Slot 3*z` Phase-Drift Tracking:** Replies to `Slot 3*z` arrive at `slot_offset_s(cyc, 3*z) + 0.336 s`, whereas replies to `Slot 3*z + 2` arrive at `slot_offset_s(cyc, 3*z + 2) + 0.336 s`. Keep phase-error monitors keyed to the matching slot!
6. **Home Assistant `device_class: battery` Polarity:** If exposing `battery_ok` as a Home Assistant MQTT `binary_sensor` with `device_class: battery`, remember Home Assistant defines **`ON` = Low Battery** and **`OFF` = Normal/OK** (so map `payload_on: "OFF", payload_off: "ON"` if your state topic publishes `"ON"` for OK, or expose a `sensor` with `unit_of_measurement: "%"` publishing `100` / `10` plus voltage-threshold attributes).

---

## 10. Complete 104-Property Hardware-Enumerated KNX Mask `0x2300` Catalog

The tables below list **every single property** implemented inside stock `SSA955` firmware (`Mask 0x2300`, `PID_VERSION = 0x004F`, FW build `"C041801"`, Order `"RA10"`), obtained via an exhaustive live **`A_PropertyDescription_Read` (`0x03D8 -> 0x03D9`)** walk across all 7 populated Interface Objects (`PID_IO_LIST 00:47` contains 15 slots: `0x0000`, eight `0xFFFD` empty slots, `0xC3B4`, `0x03EA`, `0x0141`, `0x0160`, `0x00A7`, `0x0064`), with every undocumented read-only property live-verified via **`A_PropertyValue_Read` (`0x03D5 -> 0x03D6`)**.

### 10.1 Explicit Negative Proofs (Verified Unsupported on Stock `SSA955` Mask `0x2300`)
- **`A_ADC_Read` (`0x0180`) & `T_Connect` (`0x80`):** **Not implemented** (tested both connection-oriented and connectionless at Frame 1 of `Slot 3*z + 2`; zero response).
- **Analog Battery Voltage (mV) or Battery Percentage Property:** **Does not exist** anywhere among all 104 properties across all 7 Interface Objects. Battery health is exposed exclusively via Block-1 `RF-Info` bit 1 (`~3.6 V` hardware comparator) and `0x03EA:0xC4` (`00FDC4`).
- **Direct Valve Position / Cap (`00FDF3`, `00FDF6`, `00FDFE`):** Present in `ObjIdx 13` (`0x00A7`), but **ignored** for valve actuation by Subzone-1 Primary `SSA955`s (`00FDF3` is obeyed only by Subzone `2..5` followers).

#### `ObjIdx 0` (`0x00`) — `0x0000` (Device, 18 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0x0000`) |
| `1` | `0x0B` (`11`) | `RO` | `GENERIC_06` | `1` | PID_SERIAL_NUMBER (6B factory SN, `00FD00XXXXXX`) |
| `2` | `0x0C` (`12`) | `RO` | `UNSIGNED_INT` | `1` | PID_MANUFACTURER_ID (`0x0001` Siemens) |
| `3` | `0x0F` (`15`) | `RO` | `GENERIC_10` | `1` | PID_ORDER_INFO (`"RA10  "` + `00020002`) |
| `4` | `0x19` (`25`) | `RO` | `VERSION` | `1` | PID_VERSION (`0x004F`) |
| `5` | `0x33` (`51`) | `RW` | `UNSIGNED_CHAR` | `1` | PID_SERVICE_CONTROL / programming mode |
| `6` | `0x36` (`54`) | `RW` | `BITSET8` | `1` | PID_DEVICE_CONTROL (bitset8) |
| `7` | `0x37` (`55`) | `RO` | `GENERIC_10` | `1` | Siemens serial + product block (`<6B_SN>18040100`) |
| `8` | `0x38` (`56`) | `RO` | `UNSIGNED_INT` | `1` | PID_MAX_APDU_LENGTH |
| `9` | `0x39` (`57`) | `RO` | `UNSIGNED_CHAR` | `1` | PID_SUBNET_ADDR (high byte of Individual Address) |
| `10` | `0x3A` (`58`) | `RO` | `UNSIGNED_CHAR` | `1` | PID_DEVICE_ADDR (low byte of Individual Address) |
| `11` | `0x47` (`71`) | `RO` | `UNSIGNED_INT` | `15` | PID_IO_LIST (15 × `uint16_be` Interface Object types) |
| `12` | `0x48` (`72`) | `RO` | `GENERIC_10` | `1` | PID_HARDWARE_TYPE (`02000200000000000000`) |
| `13` | `0x4B` (`75`) | `RW` | `UNSIGNED_CHAR` | `16` | TDMA wake-slot bitmask (16B = 2× 8B 64-slot parity masks) |
| `14` | `0x4C` (`76`) | `RW` | `UNSIGNED_CHAR` | `12` | Mod-13 TDMA slot duration offsets (`0E030B040808010B0D0A0A0D`) |
| `15` | `0x4D` (`77`) | `RO` | `UNSIGNED_CHAR` | `1` | RF / BiBat status byte (`0x04`) |
| `16` | `0x51` (`81`) | `RW` | `UNSIGNED_INT` | `1` | RF configuration word (`0x0105`) |
| `17` | `0xFE` (`254`) | `RW` | `UNSIGNED_CHAR` | `1` | Manufacturer control/diag byte (`0x00`) |

#### `ObjIdx 9` (`0x09`) — `0xC3B4` (RF_Commissioning, 12 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0xC3B4`) |
| `1` | `0x33` (`51`) | `RO` | `GENERIC_12` | `1` | Device identity block (`<6B_SN>041800010040`) |
| `2` | `0x34` (`52`) | `RW` | `BINARY_INFORMATION` | `1` | Commissioning / link trigger flag |
| `3` | `0x35` (`53`) | `RO` | `VARIABLE_LENGTH` | `1` | Firmware build string (`"C041801"`) |
| `4` | `0x3A` (`58`) | `RO` | `GENERIC_06` | `1` | Factory serial number (6B) |
| `5` | `0x5A` (`90`) | `RO` | `VARIABLE_LENGTH` | `1` | Model string (`"SSA955"`) |
| `6` | `0x5C` (`92`) | `RO` | `GENERIC_06` | `1` | Factory serial number mirror (6B) |
| `7` | `0x65` (`101`) | `RW` | `GENERIC_02` | `1` | LTE Geographic Area binding (`01 04`) |
| `8` | `0x66` (`102`) | `RW` | `GENERIC_02` | `1` | LTE Zone binding (`<zone> 04`) |
| `9` | `0x67` (`103`) | `RW` | `GENERIC_02` | `1` | LTE Subzone binding (`01 04` = Primary, `02..05 04` = Secondary) |
| `10` | `0xFD` (`253`) | `RW` | `UNSIGNED_INT` | `1` | RF commissioning parameter (`0x0000`) |
| `11` | `0xFA` (`250`) | `RO` | `UNSIGNED_LONG` | `1` | 32-bit reset / event counter (observed `14` on live unit) |

#### `ObjIdx 10` (`0x0A`) — `0x03EA` (Supervision_Faults, 2 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0x03EA`) |
| `1` | `0xC4` (`196`) | `RO` | `GENERIC_11` | `1` | Supervision & fault struct (`00FDC4`: 6B SN + u16 fault_code + subcode + prio + flags) |

#### `ObjIdx 11` (`0x0B`) — `0x0141` (Temp_Sensor, 7 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0x0141`) |
| `1` | `0x33` (`51`) | `RO` | `GENERIC_03` | `1` | Internal NTC thermistor (`int16_be / 50.0 °C` + status byte; polled via `0x07E8`) |
| `2` | `0x33` (`51`) | `RW` | `GENERIC_03` | `1` | External room temperature input (`int16_be / 50.0 °C` + status byte; received on `04z1`) |
| `3` | `0x65` (`101`) | `RW` | `GENERIC_02` | `1` | LTE Area binding |
| `4` | `0x6F` (`111`) | `RW` | `GENERIC_03` | `1` | Internal thermistor calibration offset (`int16_be / 50.0 K` + `0x04`) |
| `5` | `0x66` (`102`) | `RW` | `GENERIC_02` | `1` | LTE Zone binding |
| `6` | `0x67` (`103`) | `RW` | `GENERIC_02` | `1` | LTE Subzone binding |

#### `ObjIdx 12` (`0x0C`) — `0x0160` (Room_Climate_LTE, 39 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0x0160`) |
| `1` | `0xE0` (`224`) | `RW` | `BINARY_INFORMATION` | `1` | Summer / heating limitation lock flag (`00FDE0`) |
| `2` | `0xDF` (`223`) | `RW` | `BINARY_INFORMATION` | `1` | One-shot valve maintenance / adaptation trigger (`00FDDF`) |
| `3` | `0xDE` (`222`) | `RW` | `BINARY_INFORMATION` | `1` | One-shot maintenance trigger (`00FDDE`) |
| `4` | `0xDD` (`221`) | `RW` | `BINARY_INFORMATION` | `1` | Auxiliary valve / climate binary flag (`00FDDD`) |
| `5` | `0x37` (`55`) | `RO` | `GENERIC_02` | `1` | Room climate / window-open status (`0000` normal; bit 0 = window open) |
| `6` | `0xE4` (`228`) | `RO` | `GENERIC_06` | `1` | Motor / adaptation calibration triplet (`3 × uint16_be`, per-unit values e.g. `4195/3917/4711`) |
| `7` | `0xE1` (`225`) | `RO` | `UNSIGNED_CHAR` | `1` | Valve adaptation state (`0x02` = adapted) |
| `8` | `0xE3` (`227`) | `RO` | `UNSIGNED_INT` | `1` | Measured physical valve pin stroke (steps; e.g. `65–87` short-travel, `205` long-travel) |
| `9` | `0xE2` (`226`) | `RO` | `UNSIGNED_INT` | `1` | Full-stroke / reference travel ceiling (`500`) |
| `10` | `0x65` (`101`) | `RW` | `GENERIC_02` | `1` | LTE Area binding (`01 04`) |
| `11` | `0x66` (`102`) | `RW` | `GENERIC_02` | `1` | LTE Zone binding (`<zone> 04`) |
| `12` | `0x67` (`103`) | `RW` | `GENERIC_02` | `1` | LTE Subzone binding (`01 04` Primary / `02..05 04` Secondary) |
| `13` | `0xFD` (`253`) | `RW` | `INT` | `1` | Motor/drive param (`20`) |
| `14` | `0xFC` (`252`) | `RW` | `INT` | `1` | Motor/drive param (`250`) |
| `15` | `0xFB` (`251`) | `RW` | `CHAR` | `1` | Internal motor/drive RW parameter |
| `16` | `0xFA` (`250`) | `RW` | `CHAR` | `1` | Internal motor/drive RW parameter |
| `17` | `0xF9` (`249`) | `RW` | `INT` | `1` | Signed motor/thermal coeff (`-1440`) |
| `18` | `0xF8` (`248`) | `RW` | `INT` | `1` | Signed motor/thermal coeff (`74`) |
| `19` | `0xF7` (`247`) | `RW` | `INT` | `1` | Signed motor/thermal coeff (`-199`) |
| `20` | `0xF6` (`246`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `21` | `0xD6` (`214`) | `RW` | `UNSIGNED_CHAR` | `1` | Motor/drive byte param (`35`) |
| `22` | `0xF5` (`245`) | `RW` | `CHAR` | `1` | Internal motor/drive RW parameter |
| `23` | `0xF4` (`244`) | `RW` | `CHAR` | `1` | Internal motor/drive RW parameter |
| `24` | `0xF3` (`243`) | `RW` | `CHAR` | `1` | Internal motor/drive RW parameter |
| `25` | `0xF2` (`242`) | `RW` | `UNSIGNED_INT` | `1` | Motor/drive uint16 param (`64`) |
| `26` | `0xF1` (`241`) | `RW` | `UNSIGNED_INT` | `1` | Motor/drive uint16 param (`224`) |
| `27` | `0xF0` (`240`) | `RW` | `INT` | `1` | Motor/stall threshold (`2150`) |
| `28` | `0xEF` (`239`) | `RW` | `UNSIGNED_INT` | `1` | Motor/drive uint16 param (`128`) |
| `29` | `0xEE` (`238`) | `RW` | `UNSIGNED_INT` | `1` | Nominal stroke ceiling (`500`, mirrors `0C:E2`) |
| `30` | `0xED` (`237`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `31` | `0xEC` (`236`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `32` | `0xEB` (`235`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `33` | `0xEA` (`234`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `34` | `0xE9` (`233`) | `RW` | `INT` | `1` | Signed open/backlash coeff (`+110`) |
| `35` | `0xE8` (`232`) | `RW` | `INT` | `1` | Signed close/backlash coeff (`-100`) |
| `36` | `0xE7` (`231`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `37` | `0xE6` (`230`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |
| `38` | `0xE5` (`229`) | `RW` | `UNSIGNED_CHAR` | `1` | Internal motor/drive RW parameter |

#### `ObjIdx 13` (`0x0D`) — `0x00A7` (Valve_Actuator, 23 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0x00A7`) |
| `1` | `0x34` (`52`) | `RO` | `GENERIC_02` | `1` | Physical valve stem position (`u8 0..100%` + `u8 flags`: `0x09` = adapted + ext-temp sync) |
| `2` | `0x35` (`53`) | `RO` | `GENERIC_03` | `1` | Active setpoint echo (`int16_be / 50.0 °C` + flags) |
| `3` | `0x36` (`54`) | `RO` | `GENERIC_02` | `1` | Active operating mode echo (`u8 1..4` + `0x00`) |
| `4` | `0xF7` (`247`) | `RO` | `GENERIC_02` | `1` | Internal PI demand output (`00FDF7`: `u8 pct` + `u8 active/idle`) |
| `5` | `0xF6` (`246`) | `RW` | `GENERIC_02` | `1` | Commissioning / override stroke (`00FDF6`; ignored by Primary in normal run) |
| `6` | `0xFE` (`254`) | `RW` | `INT` | `1` | Max valve stroke param (`00FDFE`, `100`; ignored as cap by stock Primary SSA955) |
| `7` | `0xFD` (`253`) | `RW` | `UNSIGNED_INT` | `1` | PI integral action time `Ti` (`00FDFD`, default `5400` s) |
| `8` | `0xFC` (`252`) | `RW` | `UNSIGNED_INT` | `1` | Actuator cycle / PWM period (`00FDFC`, default `450` s) |
| `9` | `0xF9` (`249`) | `RW` | `INT` | `1` | Minimum cracking stroke / deadband (`00FDF9`, default `5`%) |
| `10` | `0xF5` (`245`) | `RW` | `GENERIC_02` | `1` | Actuator control flags (`00FDF5`, `0x0101`) |
| `11` | `0xF4` (`244`) | `RW` | `UNSIGNED_CHAR` | `1` | Motor speed / acoustic profile (`00FDF4`, `0x00`) |
| `12` | `0xF3` (`243`) | `RW` | `GENERIC_02` | `1` | Follower direct valve command (`00FDF3`; obeyed by Subzone 2..5, ignored by Subzone 1) |
| `13` | `0xF0` (`240`) | `RW` | `UNSIGNED_CHAR` | `1` | Valve action direction / NC-NO config (`00FDF0`, `0x00`) |
| `14` | `0x75` (`117`) | `RO` | `GENERIC_02` | `1` | Auxiliary actuator status (`0x0000`) |
| `15` | `0x76` (`118`) | `RO` | `GENERIC_03` | `1` | Live effective PI input temperature (`int16_be / 50.0 °C` + status; echoes active `temp_bcast`) |
| `16` | `0x37` (`55`) | `RO` | `BITSET8` | `1` | Actuator fault bitset8 (`0x00` healthy) |
| `17` | `0x65` (`101`) | `RW` | `GENERIC_02` | `1` | LTE Area binding |
| `18` | `0x66` (`102`) | `RW` | `GENERIC_02` | `1` | LTE Zone binding |
| `19` | `0x67` (`103`) | `RW` | `GENERIC_02` | `1` | LTE Subzone binding |
| `20` | `0xFB` (`251`) | `RW` | `UNSIGNED_CHAR` | `1` | Actuator PI/control byte param (`50`) |
| `21` | `0xFA` (`250`) | `RW` | `UNSIGNED_INT` | `1` | Actuator PI/control uint16 param (`20`) |
| `22` | `0xF8` (`248`) | `RW` | `UNSIGNED_INT` | `1` | Actuator PI/control uint16 param (`0`) |

#### `ObjIdx 14` (`0x0E`) — `0x0064` (Mode_Setpoints, 3 properties)

| `PropIdx` | `PropID` | Access | KNX `PDT` | `Max` | Role / Observed Generic Value |
|---:|---|---|---|---|---|
| `0` | `0x01` (`1`) | `RO` | `UNSIGNED_INT` | `1` | PID_OBJECT_TYPE (`0x0064`) |
| `1` | `0x33` (`51`) | `RW` | `GENERIC_02` | `1` | Active operating mode (`1=Comfort, 2=Precomfort, 3=Economy, 4=Protection` + `0x00`) |
| `2` | `0x35` (`53`) | `RW` | `GENERIC_08` | `1` | 4-mode setpoint tuple (`4 × int16_be / 50.0 °C`: `[Comfort, Precomfort, Economy, Protection]`) |

---

## 11. Quick Troubleshooting Checklist

- **`SSA955` never replies to Frame-1 downlinks (`04z1` / `04z0`) and repeatedly sends `Ctrl=0x60`:**
  - Verify your RF center frequency (`868.300 MHz`), deviation (`±50 kHz`), chip rate (`32,768 chips/s`), preamble (`>= 6–8` bytes `0x55`), and 16-bit sync word (`0x7696`) using an RTL-SDR or second transceiver.
  - Check **timing jitter**: ensure the beacon (`Slot 0`), `Slot 3*z`, `Slot 3*z + 2`, and `+2.000 s` `Ctrl=0x70` resync reply are fired by a local hardware timer (`<= ±5 ms`), not delayed across Wi-Fi/TCP.
  - Confirm your `Ctrl=0x70` resync reply accounts for RX/TX packet airtime (`~23 ms`) and uses `ticks = round(rem_s * 16384) & ~1` (even 24-bit integer) with exact `SLOT_LENGTHS_16THS`.
- **Valve opens unexpectedly to ~`21.0 °C` setpoint after ~1 hour:**
  - Your controller is either sending `sp_act`/`mode_act` in Frame 2/3 (`+32 ms`) instead of Frame 1 (`+0.000 ms`), or letting `>= 13` superframes (`~63.6 min`) elapse without refreshing `sp_act` or `mode_act`. Use the 6-step Frame-1 rotation (`temp, sp, temp, mode, temp, temp`).
- **Actuator starts broadcasting its own internal temperature (`0x07EB 0x0141:z:33`) every superframe:**
  - It missed `13` consecutive `temp_bcast` frames on `04z1` and fell back to its internal thermistor. Prioritize Frame-1 `temp_bcast` on the next `Slot 3*z` wakeup; it immediately exits fallback once one `temp_bcast` lands.
- **Actuator ignores `00FDF3` valve commands or `00FDFE` max-stroke caps:**
  - Expected behavior on Subzone-1 Primary `SSA955`s (`Mask 0x2300`). Use the frozen-setpoint (`21.0 °C`) synthetic `temp_bcast` servo (**Section 9.2**) instead.
- **Polled `0x07E8 0x0141:01:33` returns no reply:**
  - Confirm it is sent at **exact Frame 1 (`+0.000 ms`) of `Slot 3*z + 2`** (`Ctrl=0x44`, `DA=04z0`), **not** at `+35 ms` behind `00FDF3` and **not** on a parameter-keepalive superframe.
- **Measured valve stroke (`0x0160:0xE3`) is abnormally small or valve never fully closes (`0%` still leaks heat):**
  - Re-seat the `SSA955` on its valve adapter / ring nut and trigger mechanical re-adaptation (battery pull or `0x0160:0xDF`), then re-read `0x0160:0xE3` and `0x0160:0xE1` (`2` = adapted).
- **`0x03D8` (`A_PropertyDescription_Read`) walk keeps returning weird `PDT` types past the end of an object:**
  - Stock `SSA955` firmware leaves uninitialized memory in the `type` byte past the last property. Always detect end-of-object via **`prop_id == 0x00 and max_elem == 0`** (and `access == 0x00`).

---

## License & Disclaimer

- **License:** This documentation and its original photos are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
- **Trademark & Non-Affiliation Disclaimer:** *Siemens* and *Synco Living* are trademarks of Siemens AG. This is an independent community hardware and protocol documentation project and is not affiliated with, endorsed by, or supported by Siemens AG.
