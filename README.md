# Industrial Protocol Field Cheatsheet (SCADA · PLC · IIoT)

**English** | [简体中文](./README.zh-CN.md)

Practical, field-tested reference tables, bitfield layouts, real packet examples, and copy-paste decoding snippets for **OPC UA**, **Modbus RTU/TCP**, **IEC 60870-5-104 (CP56Time2a)**, and **4–20 mA PLC Analog Scaling**.

> **Prefer an interactive browser-local decoder?**
> Every reference below has a matching **100% client-side visual SVG tool** (zero server uploads, works offline once loaded) at **[SCADA Codec (scadacodec.com)](https://scadacodec.com/)**, plus a zero-tracking right-click **[Chrome Extension](https://chromewebstore.google.com/detail/dapgebianmlhhjemifmilgoalkjoagdp)** for instant OPC UA & Modbus hex decoding.

---

## Quick Navigation

| Reference Guide | What's Inside | Interactive Online Tool (Zero Upload) |
|---|---|---|
| **[OPC UA StatusCodes](./opc-ua-status-codes.md)** | 32-bit bitfield layout, 58 field-encountered hex/signed-Int32 error codes (`0x80340000`, `0x800A0000`, `0x80130000`, etc.) & Siemens/Kepware/Ignition fixes | [OPC UA StatusCode Hex Decoder](https://scadacodec.com/tools/opc-ua-status-code-decoder/) |
| **[Modbus RTU/TCP, Float32 & RS-485 Timing](./modbus-float32-and-exceptions.md)** | CRC-16 (`0xA001`) wire order, IEEE 754 Float32 byte swaps (`ABCD` / `CDAB` / `BADC` / `DCBA`), Exception Codes `0x01–0x0B` & RS-485 `t1.5 / t3.5` gateway timing | [Modbus Frame & Float32 Decoder](https://scadacodec.com/tools/modbus-frame-decoder/) · [RS-485 Timing Calculator](https://scadacodec.com/tools/modbus-rs485-timing-calculator/) |
| **[IEC 60870-5-104 & CP56Time2a](./iec104-and-cp56time2a.md)** | U/S/I-frame APCI control bytes, common TypeIDs & COTs, 7-byte `CP56Time2a` bit map & Python decoder | [IEC 104 & CP56Time2a Decoder](https://scadacodec.com/tools/iec-104-frame-decoder/) |
| **[4–20 mA PLC Analog Scaling](./4-20ma-siemens-scaling.md)** | Siemens `0–27648`, Rockwell `4000–20000`, 12-bit/16-bit tables, **NAMUR NE43** fault bands & TIA Portal SCL / IEC ST code | [4–20 mA Scaling Calculator](https://scadacodec.com/tools/4-20ma-scaling-calculator/) |

---

## High-Frequency Field Reminders (Save Hours On-Site)

1. **OPC UA negative decimal errors in `.NET` / Java logs** (e.g. `-2144075776`):
   - `Bad` status codes set bit 31 (`>= 0x80000000`), so signed 32-bit formatters print negative numbers. Mask as unsigned 32-bit hex (`code >>> 0`) → `0x80340000` (`Bad_NodeIdUnknown`).
2. **Modbus RTU CRC-16 is transmitted Low Byte First**:
   - Standard textbook frame `01 03 00 00 00 02` computes `0x0BC4`, which goes on the RS-485 wire as `C4 0B`.
3. **Modbus 32-bit Float looks like `1.24e-39` or `NaN`**:
   - Almost always a word-swap mismatch (**`CDAB`** vs **`ABCD`**). Compare all 4 endianness orders before blaming the sensor.
4. **Modbus Exception `0x0B` (Gateway Target Device Failed to Respond)**:
   - Your TCP-to-RTU gateway received the request, but the downstream RS-485 slave never replied. Check Slave ID, A/B polarity swap, baud/parity (`8N1` vs `8E1`), 120 Ω termination, and gateway serial timeout.
5. **Siemens S7-1200/S7-1500 `4–20 mA` full scale is `27648` (not `32767`)**:
   - Counts `27649–32511` are reserved for over-range diagnostics; under NAMUR NE43, `<= 3.6 mA` flags wire break / sensor power loss.
6. **RS-485 `t3.5` frame silence & gateway timeout sizing**:
   - Per *Modbus over Serial Line V1.02*, `t1.5` / `t3.5` are capped at fixed **`750 µs` / `1.75 ms`** for all baud rates `> 19,200 bps`. Always size your SCADA TCP timeout above `Gateway RTU Timeout × (1 + Retries)` so TCP doesn't drop before the gateway can return `0x0B`.

---

## Contributing

Found an undocumented vendor byte-order quirk, an extra IEC 104 TypeID, or a field-verified OPC UA fix? Pull requests and issues are welcome.

Maintained by **[SCADA Codec](https://scadacodec.com/)** · Licensed under [MIT](./LICENSE).
