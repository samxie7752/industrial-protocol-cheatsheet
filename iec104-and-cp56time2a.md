# IEC 60870-5-104 (IEC 104) & CP56Time2a Cheatsheet

Quick reference for substation automation and SCADA telemetry over **TCP Port 2404**.

> **Interactive Decoder:** Paste raw `0x68...` hex APDUs or bidirectionally encode/decode 7-byte `CP56Time2a` timestamps with live SVG byte maps at **[SCADA Codec — IEC 104 & CP56Time2a Decoder](https://scadacodec.com/tools/iec-104-frame-decoder/)**.

---

## 1. APDU Frame Format (APCI + ASDU)

Every IEC 104 frame starts with `0x68`, followed by 1-byte APDU length (`4..253`) and 4-byte APCI control octets (`C0 C1 C2 C3`):

| Frame Format | Detection Rule (`C0`) | Purpose | Real Hex Sample |
|---|---|---|---|
| **U-Format** | `(C0 & 0x03) == 0x03` | Unnumbered link control (`STARTDT`, `STOPDT`, `TESTFR`) | `68 04 07 00 00 00` (`STARTDT act`) |
| **S-Format** | `(C0 & 0x03) == 0x01` | Supervisory ACK carrying Receive Sequence `N(R)` | `68 04 01 00 18 00` (`ACK N(R)=12`) |
| **I-Format** | `(C0 & 0x01) == 0x00` | Information transfer (`N(S)`, `N(R)` + ASDU payload) | `68 0E 00 00 00 00 64 01 06 00 01 00 00 00 00 14` (`C_IC_NA_1`) |

### Sequence Numbers (`N(S)` and `N(R)`)
Both are 15-bit unsigned integers stored little-endian and shifted left by 1 bit:
```python
n_s = ((c1 << 8) | c0) >> 1
n_r = ((c3 << 8) | c2) >> 1
```

### U-Frame Control Byte (`C0`) Bits
| Hex (`C0`) | Command | Meaning |
|---|---|---|
| `0x07` | `STARTDT act` | Master requests start of data transfer |
| `0x0B` | `STARTDT con` | Outstation confirms start of data transfer |
| `0x13` | `STOPDT act` | Request stop of data transfer |
| `0x23` | `STOPDT con` | Confirm stop of data transfer |
| `0x43` | `TESTFR act` | Keep-alive test frame request |
| `0x83` | `TESTFR con` | Keep-alive test frame confirmation |

---

## 2. Common ASDU TypeIDs

| TypeID (Dec) | TypeID (Hex) | Symbolic Name | Description |
|---:|---|---|---|
| 1 | `0x01` | `M_SP_NA_1` | Single-point information (without timestamp) |
| 3 | `0x03` | `M_DP_NA_1` | Double-point information (without timestamp) |
| 9 | `0x09` | `M_ME_NA_1` | Measured value, normalized |
| 11 | `0x0B` | `M_ME_NB_1` | Measured value, scaled (16-bit signed) |
| 13 | `0x0D` | `M_ME_NC_1` | Measured value, short floating point (IEEE 754 Float32 LE) |
| 15 | `0x0F` | `M_IT_NA_1` | Integrated totals (energy counters) |
| 30 | `0x1E` | `M_SP_TB_1` | Single-point information with **CP56Time2a** |
| 31 | `0x1F` | `M_DP_TB_1` | Double-point information with **CP56Time2a** |
| 34 | `0x22` | `M_ME_TD_1` | Normalized measured value with **CP56Time2a** |
| 35 | `0x23` | `M_ME_TE_1` | Scaled measured value with **CP56Time2a** |
| 36 | `0x24` | `M_ME_TF_1` | Short floating point measured value with **CP56Time2a** |
| 37 | `0x25` | `M_IT_TB_1` | Integrated totals with **CP56Time2a** |
| 45 | `0x2D` | `C_SC_NA_1` | Single command |
| 46 | `0x2E` | `C_DC_NA_1` | Double command |
| 50 | `0x32` | `C_SE_NC_1` | Set-point command, short float |
| 70 | `0x46` | `M_EI_NA_1` | End of initialization |
| 100 | `0x64` | `C_IC_NA_1` | Station interrogation command (`QOI = 20`) |
| 101 | `0x65` | `C_CI_NA_1` | Counter interrogation command |
| 103 | `0x67` | `C_CS_NA_1` | Clock synchronization command (**CP56Time2a**) |

---

## 3. Common Causes of Transmission (COT)

| COT | Meaning | Typical Usage |
|---:|---|---|
| `1` | Periodic / cyclic | Cyclic analog telemetry |
| `3` | Spontaneous | Change-of-state events / alarms |
| `4` | Initialized | Outstation startup (`M_EI_NA_1`) |
| `6` | Activation | Master sends command / interrogation |
| `7` | Activation confirmation | Outstation acknowledges command |
| `10` | Activation termination | End of general interrogation |
| `20` | Interrogated by station interrogation | Response data to `C_IC_NA_1` |
| `44–47` | Unknown TypeID / COT / Common Address / IOA | Negative confirmation error codes |

---

## 4. 7-Byte `CP56Time2a` Timestamp Layout

```text
Byte 0..1 : Milliseconds within minute (0..59999, Little-Endian uint16)
Byte 2    : [Bit 7: IV (Invalid)] [Bit 6: RES1] [Bits 5..0: Minutes (0..59)]
Byte 3    : [Bit 7: SU (Summer/DST)] [Bits 6..5: RES2] [Bits 4..0: Hours (0..23)]
Byte 4    : [Bits 7..5: Day of Week (1=Mon..7=Sun)] [Bits 4..0: Day of Month (1..31)]
Byte 5    : [Bits 7..4: RES3] [Bits 3..0: Month (1..12)]
Byte 6    : [Bit 7: RES4] [Bits 6..0: Year offset from 2000 (0..99)]
```

### Quick Python Decoder
```python
def decode_cp56time2a(hex_str: str) -> dict:
    b = bytes.fromhex(hex_str)
    assert len(b) == 7, "CP56Time2a requires exactly 7 bytes"
    ms_total = b[0] | (b[1] << 8)
    return {
        "iso": f"{2000 + (b[6] & 0x7F):04d}-{b[5] & 0x0F:02d}-{b[4] & 0x1F:02d}"
               f"T{b[3] & 0x1F:02d}:{b[2] & 0x3F:02d}:{ms_total // 1000:02d}.{ms_total % 1000:03d}",
        "iv_invalid": bool(b[2] & 0x80),
        "su_dst": bool(b[3] & 0x80),
        "day_of_week": (b[4] >> 5) & 0x07,
    }

# Example: B8 0B 15 0F 1A 05 1A -> 2026-05-26T15:21:03.000
print(decode_cp56time2a("B8 0B 15 0F 1A 05 1A"))
```

👉 **Try interactive byte-highlighted IEC 104 & CP56Time2a decoding online:** [scadacodec.com/tools/iec-104-frame-decoder/](https://scadacodec.com/tools/iec-104-frame-decoder/)
