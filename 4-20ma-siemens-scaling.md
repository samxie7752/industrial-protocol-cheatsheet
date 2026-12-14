# 4–20 mA / 0–10 V PLC Analog Scaling Cheatsheet (Siemens · Rockwell · NAMUR NE43)

Field lookup tables, NAMUR NE43 wire-break thresholds, and copy-paste PLC scaling blocks.

> **Interactive Tool:** Four-way live scaling (`mA/V ↔ % ↔ Raw PLC Count ↔ Engineering Unit`) with a live SVG NAMUR NE43 fault-band gauge and auto-generated SCL/ST/Python code at **[SCADA Codec — 4–20 mA Scaling Calculator](https://scadacodec.com/tools/4-20ma-scaling-calculator/)**.

---

## 1. Standard Linear Scaling Formula

```text
EngineeringValue = EU_min + (Raw - Raw_min) * (EU_max - EU_min) / (Raw_max - Raw_min)
```

---

## 2. Quick Reference Table (4–20 mA Loop vs Common PLC Raw Counts)

| Loop Current | Span (%) | Siemens S7-1200 / S7-1500 (`0–27648`) | Rockwell / AB (`4000–20000`) | 15-bit Signed (`0–32767`) | 12-bit ADC (`0–4095`) |
|---:|---:|---:|---:|---:|---:|
| **4.0 mA** | 0% | `0` | `4000` | `0` | `0` |
| **8.0 mA** | 25% | `6912` | `8000` | `8192` | `1024` |
| **12.0 mA** | 50% | `13824` | `12000` | `16384` | `2048` |
| **16.0 mA** | 75% | `20736` | `16000` | `24575` | `3071` |
| **20.0 mA** | 100% | `27648` | `20000` | `32767` | `4095` |

> **Why Siemens stops at `27648`:** Counts `27649..32511` (`~117.6%`) are reserved for over-range diagnostics, and negative counts (`-1..-4864`) diagnose under-range / wire breaks.

---

## 3. NAMUR NE43 Failure Signal Thresholds (4–20 mA)

| Current Band | NAMUR NE43 Status | Typical Field Cause |
|---|---|---|
| **`<= 3.6 mA`** | **Low Failure (Fault)** | Broken wire, open loop, or dead transmitter power supply |
| `3.6 – 3.8 mA` | Under-Range Warning | Sensor drifting slightly below calibrated zero |
| **`3.8 – 20.5 mA`** | **Normal Measurement** | Healthy operating band (4–20 mA active span + tolerance) |
| `20.5 – 21.0 mA` | Over-Range Warning | Process variable slightly above full scale |
| **`>= 21.0 mA`** | **High Failure (Fault)** | Sensor saturation, short circuit, or transmitter hardware fault |

---

## 4. Copy-Paste PLC & Backend Code Snippets

### Siemens TIA Portal SCL (`NORM_X` + `SCALE_X`)
```pascal
// Example: 0..27648 raw count -> 0.0..10.0 bar
#NormVal := NORM_X(
    MIN   := 0,
    VALUE := #RawInput,
    MAX   := 27648
);
#EngValue := SCALE_X(
    MIN   := 0.0,
    VALUE := #NormVal,
    MAX   := 10.0
);
```

### IEC 61131-3 Structured Text (Generic PLC)
```pascal
EngValue := 0.0 + (INT_TO_REAL(RawInput) - 0.0) * (10.0 - 0.0) / (27648.0 - 0.0);
```

### Python (Edge Gateway / Collector)
```python
def scale_analog(raw: float, raw_min=0.0, raw_max=27648.0, eu_min=0.0, eu_max=10.0) -> float:
    return eu_min + (raw - raw_min) * (eu_max - eu_min) / (raw_max - raw_min)
```

👉 **Calculate custom ranges & inspect live NAMUR NE43 bands:** [scadacodec.com/tools/4-20ma-scaling-calculator/](https://scadacodec.com/tools/4-20ma-scaling-calculator/)
