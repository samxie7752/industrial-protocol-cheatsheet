# Modbus RTU/TCP, CRC-16, Float32 Endianness & Exception Codes Cheatsheet

Field-tested reference for **Modbus RTU (RS-485)** and **Modbus TCP (Port 502)** framing, `CRC-16/MODBUS` verification, IEEE 754 `Float32` 4-byte-order decoding (`ABCD` / `CDAB` / `BADC` / `DCBA`), and Exception Codes `0x01–0x0B`.

> **Interactive Decoder:** Paste any raw RTU/TCP hex frame (auto-checks CRC-16 and decodes all 4 Float32 byte orders side-by-side) at **[SCADA Codec — Modbus Frame & Float32 Decoder](https://scadacodec.com/tools/modbus-frame-decoder/)**.

---

## 1. Modbus RTU vs. Modbus TCP Framing

```text
Modbus RTU (RS-485): [Slave ID (1B)] [Func Code (1B)] [Data (N bytes)] [CRC Lo (1B)] [CRC Hi (1B)]
Modbus TCP (MBAP)  : [Trans ID (2B)] [Proto ID 00 00 (2B)] [Length (2B)] [Unit ID (1B)] [Func Code (1B)] [Data (N bytes)]
```

### Common Function Codes

| FC (Dec) | FC (Hex) | Operation | Register Prefix (1-based) | Wire Offset (0-based) |
|---:|---|---|---|---|
| `1` | `0x01` | Read Coils | `00001–09999` | `0x0000+` |
| `2` | `0x02` | Read Discrete Inputs | `10001–19999` | `0x0000+` |
| `3` | `0x03` | Read Holding Registers | `40001–49999` | `0x0000+` |
| `4` | `0x04` | Read Input Registers | `30001–39999` | `0x0000+` |
| `5` | `0x05` | Write Single Coil | `00001–09999` | `0xFF00` = ON, `0x0000` = OFF |
| `6` | `0x06` | Write Single Holding Register | `40001–49999` | `0x0000+` |
| `15` | `0x0F` | Write Multiple Coils | `00001–09999` | Max 1968 coils |
| `16` | `0x10` | Write Multiple Holding Registers | `40001–49999` | Max 123 registers |

> **Off-by-one rule:** Vendor register `40001` means **Function Code `0x03`** with wire start address **`0x0000`** (subtract `40001`).

---

## 2. Modbus RTU CRC-16 (`0xA001`) — Low Byte First!

- **Init:** `0xFFFF` · **Reflected Polynomial:** `0xA001` · **Wire Order:** **Low byte first, High byte second**.
- **Verified textbook sample:** Request `01 03 00 00 00 02` (Slave 1, FC03, Addr 0, Qty 2) → CRC word `0x0BC4` → transmitted on RS-485 as **`C4 0B`** (`01 03 00 00 00 02 C4 0B`).

```python
def modbus_crc16(frame_without_crc: bytes) -> bytes:
    crc = 0xFFFF
    for byte in frame_without_crc:
        crc ^= byte
        for _ in range(8):
            crc = ((crc >> 1) ^ 0xA001) if (crc & 1) else (crc >> 1)
    return bytes([crc & 0xFF, (crc >> 8) & 0xFF])  # Wire order: Low byte first

# Example: b'\x01\x03\x00\x00\x00\x02' -> 'C4 0B'
print(modbus_crc16(bytes.fromhex('01 03 00 00 00 02')).hex(' ').upper())
```

---

## 3. IEEE 754 `Float32` 4-Byte-Order Comparison (`123.45`)

Modbus only defines 16-bit big-endian registers, **not** how two 16-bit registers combine into a 32-bit IEEE 754 float. When a sensor reads `1.24e-39` or `NaN`, you almost certainly have a word-swap mismatch.

For example, `123.45` (standard IEEE 754 big-endian hex `42 F6 E6 66`) appears on the wire as:

| Byte Order | Common Name | Typical Vendors / PLCs | Wire Hex (`Reg0` `Reg1`) | `Reg[0]` | `Reg[1]` |
|---|---|---|---|---|---|
| **`ABCD`** | Big-Endian | Siemens, standard network order (varies by PLC family/firmware) | `42 F6 E6 66` | `0x42F6` | `0xE666` |
| **`CDAB`** | Word-Swapped / Mid-Little | **Widely used in smart meters, VFDs, Omron, Mitsubishi, classic Modicon/Schneider** | `E6 66 42 F6` | `0xE666` | `0x42F6` |
| **`BADC`** | Byte-Swapped / Mid-Big | Legacy serial gateways & select telemetry RTUs | `F6 42 66 E6` | `0xF642` | `0x66E6` |
| **`DCBA`** | Little-Endian | Direct x86/ARM memory dumps | `66 E6 F6 42` | `0x66E6` | `0xF642` |

### Copy-Paste `CDAB` (Word-Swapped) Decoders

**Python:**
```python
import struct

def modbus_regs_to_float32_cdab(reg0: int, reg1: int) -> float:
    b0, b1 = (reg0 >> 8) & 0xFF, reg0 & 0xFF
    b2, b3 = (reg1 >> 8) & 0xFF, reg1 & 0xFF
    raw = bytes([b2, b3, b0, b1])  # Word-swap (CDAB -> ABCD)
    return struct.unpack('>f', raw)[0]

# 0xE666, 0x42F6 -> 123.45
print(round(modbus_regs_to_float32_cdab(0xE666, 0x42F6), 2))
```

**Go:**
```go
package modbus

import (
	"encoding/binary"
	"math"
)

func RegsToFloat32CDAB(reg0, reg1 uint16) float32 {
	b0, b1 := byte(reg0>>8), byte(reg0)
	b2, b3 := byte(reg1>>8), byte(reg1)
	ordered := []byte{b2, b3, b0, b1} // Word-swap (CDAB -> ABCD)
	return math.Float32frombits(binary.BigEndian.Uint32(ordered))
}
```

**C (strict-aliasing safe):**
```c
#include <stdint.h>
#include <string.h>

// reg0 / reg1 must be unpacked big-endian from wire bytes: ((uint16_t)rx[0] << 8) | rx[1].
// Do not cast a raw uint8_t* UART buffer to uint16_t* on little-endian MCUs (flips CDAB -> DCBA).
float modbus_regs_to_float32_cdab(uint16_t reg0, uint16_t reg1) {
    uint32_t bits = ((uint32_t)reg1 << 16) | reg0; // Word-swap (CDAB)
    float out;
    memcpy(&out, &bits, sizeof(out));
    return out;
}
```

### Field Verification Caveats: Two-Point Checks, Torn Reads, and Config Keys

- **Absurd exponents are a filter, not proof (do a two-point check):** Wrong byte order does not always produce `e-41` or `NaN`—it can quietly land on a physically plausible number. For example, `1234.0` in IEEE 754 big-endian is `0x449A4000`; word-swapping it (`CDAB`) gives `0x4000449A` ≈ **`2.004`**, which looks like a normal flow or temperature reading while being off by ~600×. Always verify byte order at **two distinct operating points** or against a second register with a known ratio (e.g., line-to-line vs. phase voltage, `√3 ≈ 1.732`).
- **Steady wrong value vs. flickering value (torn reads):** An endianness mismatch produces a wrong but *steady* value when the measured quantity is stable. If a steady-state reading jumps or flickers on every poll, suspect a **torn (non-atomic) read**—the two 16-bit registers were fetched in separate requests (or split across two `FC03` frames by a polling optimizer) while the device updated the float in between. Read both registers atomically in a single `FC03`/`FC04` request; for critical tags where polling policy can still split reads, use a fail-safe **double-read guard** (read the pair twice and accept only when both raw bit patterns match so torn reads are rejected instead of silently averaged).
- **Keep byte order in config, not hardcoded branches:** Key byte-order profiles in your collector configuration by `(vendor, model, firmware)` rather than hardcoding per-vendor rules in decoder code—and store the **commissioning timestamp plus the first verified raw register pair** alongside it, since even the same firmware string can occasionally ship with a changed layout.
- **MCU / RS-485 transceiver traps (STM32 / ESP32 / AVR):**
  - *DE/RE direction timing:* Dropping the MAX485 `DE/RE` pin back to receive as soon as the UART TX FIFO empties (`TXE`)—instead of waiting for the shift-register **Transmission Complete (`TC`)** flag (e.g., STM32 hardware DE mode / `USART_FLAG_TC`, or ESP-IDF `uart_wait_tx_done()`)—clips the final stop bit or trailing CRC byte, masquerading as intermittent CRC failures or Gateway Exception `0x0B`.
  - *Unpack UART bytes big-endian first:* In C on little-endian MCUs, unpack each register from raw RX bytes via `((uint16_t)rx[i] << 8) | rx[i + 1]` before passing `reg0`/`reg1` to `modbus_regs_to_float32_cdab`; casting `uint8_t*` directly to `uint16_t*` silently flips `CDAB` into `DCBA` and risks unaligned access.

*Field credits: thanks to [@zediot](https://dev.to/zediot/comment/3palo) for the `1234.0` counterexample, torn-read double-read guard, and commissioning audit-record detail, and to [@gokino](https://dev.to/gokino/comment/3pgjh) for the MCU RS-485 `DE/RE` timing and little-endian `uint16_t` unpacking callouts.*

---

## 4. Modbus Exception Codes (`0x01–0x0B`)

When a slave rejects a request, it sets **Bit 7 (`+ 0x80`)** on the Function Code (e.g., `FC 0x03` → `0x83`) and appends a 1-byte Exception Code. Full troubleshooting index at **[scadacodec.com/modbus-exception-code/](https://scadacodec.com/modbus-exception-code/)**.

| Code | Exception Name & Troubleshooting Guide | Sample RTU Frame (FC03 Error) | Sample TCP Frame (FC03 Error) | Summary |
|---|---|---|---|---|
| `0x01` | [**Illegal Function**](https://scadacodec.com/modbus-exception-code/0x01-illegal-function/) | `01 83 01 80 F0` | `00 01 00 00 00 03 01 83 01` | The slave device received a function code that is not supported or not permitted in its current state. |
| `0x02` | [**Illegal Data Address**](https://scadacodec.com/modbus-exception-code/0x02-illegal-data-address/) | `01 83 02 C0 F1` | `00 01 00 00 00 03 01 83 02` | The requested register/coil start address or address + quantity range does not exist in the slave device. |
| `0x03` | [**Illegal Data Value**](https://scadacodec.com/modbus-exception-code/0x03-illegal-data-value/) | `01 83 03 01 31` | `00 01 00 00 00 03 01 83 03` | The value contained in the query data field is not allowable by the slave device. |
| `0x04` | [**Slave Device Failure**](https://scadacodec.com/modbus-exception-code/0x04-slave-device-failure/) | `01 83 04 40 F3` | `00 01 00 00 00 03 01 83 04` | An unrecoverable internal error occurred while the slave was attempting to perform the requested action. |
| `0x05` | [**Acknowledge**](https://scadacodec.com/modbus-exception-code/0x05-acknowledge/) | `01 83 05 81 33` | `00 01 00 00 00 03 01 83 05` | The slave has accepted the request and is processing it, but a long duration of time is required. |
| `0x06` | [**Slave Device Busy**](https://scadacodec.com/modbus-exception-code/0x06-slave-device-busy/) | `01 83 06 C1 32` | `00 01 00 00 00 03 01 83 06` | The slave is engaged in processing a long-duration program command and cannot accept a new request right now. |
| `0x08` | [**Memory Parity Error**](https://scadacodec.com/modbus-exception-code/0x08-memory-parity-error/) | `01 83 08 40 F6` | `00 01 00 00 00 03 01 83 08` | The slave attempted to read extended file/record memory (FC20/21) and detected a parity error in memory. |
| `0x0A` | [**Gateway Path Unavailable**](https://scadacodec.com/modbus-exception-code/0x0a-gateway-path-unavailable/) | `01 83 0A C1 37` | `00 01 00 00 00 03 01 83 0A` | The Modbus TCP-to-RTU gateway could not allocate an internal communication path from input port to output port. |
| `0x0B` | [**Gateway Target Device Failed to Respond**](https://scadacodec.com/modbus-exception-code/0x0b-gateway-target-device-failed-to-respond/) | `01 83 0B 00 F7` | `00 01 00 00 00 03 01 83 0B` | The Modbus gateway forwarded the request onto the serial bus, but no response came back from the target slave within timeout. |

---

## 5. RS-485 Timing (`t1.5 / t3.5`) & TCP-to-RTU Gateway Timeout Budget

Per *Modbus over Serial Line Specification V1.02*, Modbus RTU frames use 11-bit characters (`1 start + 8 data + 1 parity + 1 stop`, or `8N2`) and delimit frame boundaries using silent intervals:

| Baud Rate | 1 Char Time (11 bits) | Max Inter-Char Gap (`t1.5`) | Min Frame Silence (`t3.5`) |
|---:|---:|---:|---:|
| `9600` | `1.146 ms` | `1.719 ms` | `4.010 ms` |
| `19200` | `0.573 ms` | `0.859 ms` | `2.005 ms` |
| `38400` (`> 19200` fixed) | `0.286 ms` | `0.750 ms` | `1.750 ms` |
| `115200` (`> 19200` fixed) | `0.095 ms` | `0.750 ms` | `1.750 ms` |

- **Why timeouts cascade on TCP-to-RTU gateways:** Half-duplex RS-485 can only serve one slave at a time. Always keep `SCADA TCP Timeout > Gateway Serial Timeout × (1 + Gateway Retries) + safety margin`, otherwise the SCADA master aborts TCP before the gateway can cleanly return Exception [`0x0B`](https://scadacodec.com/modbus-exception-code/0x0b-gateway-target-device-failed-to-respond/).
- **Interactive Calculator:** Size exact per-slave round-trip time, multi-slave polling cycles, and safe gateway/SCADA timeout thresholds at **[SCADA Codec — Modbus RS-485 Timing & Gateway Timeout Calculator](https://scadacodec.com/tools/modbus-rs485-timing-calculator/)**.

---

👉 **Inspect live RTU/TCP frames, verify CRC-16, and compare all 4 Float32 byte orders online:** [scadacodec.com/tools/modbus-frame-decoder/](https://scadacodec.com/tools/modbus-frame-decoder/) · **Size RS-485 polling & gateway timeouts:** [scadacodec.com/tools/modbus-rs485-timing-calculator/](https://scadacodec.com/tools/modbus-rs485-timing-calculator/)
