# 工控协议现场速查手册（SCADA · PLC · 工业物联网）

[English](./README.md) | **简体中文**

面向 SCADA、PLC 与工业物联网（IIoT）工程师的一线现场速查手册：覆盖 **OPC UA 状态码**、**Modbus RTU/TCP（Float32 字节序与 CRC-16）**、**IEC 60870-5-104（CP56Time2a）** 与 **4–20 mA 西门子 PLC 模拟量换算**，提供真实报文样例与可直接运行的 Python / Go / C / SCL 代码片段。

> **需要交互式在线解码器？**
> 每一份速查表都配有 **100% 浏览器本地运行的动态 SVG 可视化工具**（工业报文零上传服务器、加载后离线可用）：**[SCADA Codec 中文版 (scadacodec.com/zh/)](https://scadacodec.com/zh/)**，并配套零敏感权限的 **[Chrome 划词解码扩展](https://chromewebstore.google.com/detail/dapgebianmlhhjemifmilgoalkjoagdp)**（任意网页选中 OPC UA / Modbus 十六进制右键秒解）。

---

## 快速导航

| 速查手册（标准英文协议表） | 核心内容 | 交互式在线工具（零上传 · 中文版） |
|---|---|---|
| **[OPC UA StatusCodes](./opc-ua-status-codes.md)** | 32 位位域结构、58 个现场高频十六进制/负 `Int32` 错误码（`0x80340000`、`0x800A0000`、`0x80130000` 等）与西门子/Kepware/Ignition 排查方案 | [OPC UA 状态码在线解码器](https://scadacodec.com/zh/tools/opc-ua-status-code-decoder/) · [58 码排错目录](https://scadacodec.com/zh/opc-ua-status-code/) |
| **[Modbus RTU/TCP、Float32 与 RS-485 时序](./modbus-float32-and-exceptions.md)** | `CRC-16 (0xA001)` 低字节在前线序、IEEE 754 `Float32` 四字节序、异常码 `0x01–0x0B` 与 RS-485 `t1.5 / t3.5` 网关超时计算 | [Modbus 报文解码器](https://scadacodec.com/zh/tools/modbus-frame-decoder/) · [RS-485 时序与超时计算器](https://scadacodec.com/zh/tools/modbus-rs485-timing-calculator/) · [异常码目录](https://scadacodec.com/zh/modbus-exception-code/) |
| **[IEC 60870-5-104 & CP56Time2a](./iec104-and-cp56time2a.md)** | U/S/I 帧 APCI 控制域、高频 TypeID 与 COT、7 字节 `CP56Time2a` 位图与 Python 解码函数 | [IEC 104 与 CP56Time2a 解析器](https://scadacodec.com/zh/tools/iec-104-frame-decoder/) |
| **[4–20 mA PLC 模拟量换算](./4-20ma-siemens-scaling.md)** | 西门子 `0–27648`、罗克韦尔 `4000–20000`、**NAMUR NE43** 断线故障区间与博途 SCL / IEC ST 代码 | [4–20 mA 模拟量换算计算器](https://scadacodec.com/zh/tools/4-20ma-scaling-calculator/) |

---

## 现场高频避坑 5 条速记

1. **`.NET` / Java 日志里 OPC UA 报错显示负数（如 `-2144075776`）**：
   - 所有 `Bad_*` 状态码第 31 位均为 `1`（`>= 0x80000000`），按有符号 `Int32` 打印就会变负。转无符号 32 位十六进制即可还原为 `0x80340000`（`Bad_NodeIdUnknown`）。
2. **Modbus RTU 的 CRC-16 在 RS-485 线上是「低字节在前」**：
   - 经典请求 `01 03 00 00 00 02` 算出的 CRC 为 `0x0BC4`，报文末尾必须发 **`C4 0B`**。
3. **Modbus 32 位浮点读出 `-2.42e-41` 或 `NaN`**：
   - 99% 是字交换字节序不匹配（电表/变频器最常见 **`CDAB`** 而非大端 **`ABCD`**），先同时对照 4 种字节序再怀疑硬件。
4. **Modbus 异常码 `0x0B`（网关目标从站无响应）**：
   - 说明 TCP 转串口网关已经把请求发上了 RS-485 总线，但下游仪表没回包：依次查从站地址、A/B 线是否接反、波特率/校验位（`8N1` vs `8E1`）、120 Ω 终端电阻与网关串口超时。
5. **西门子 S7-1200/S7-1500 的 `4–20 mA` 满量程码值是 `27648`（不是 `32767`）**：
   - `27649–32511` 为过量程诊断区；按 NAMUR NE43 标准，`<= 3.6 mA` 即可精准判定传感器断线或失电。
6. **RS-485 `t3.5` 帧间隔与网关超时预算**：
   - 按 *Modbus over Serial Line V1.02* 规范，波特率 `> 19,200 bps` 时 `t1.5 / t3.5` 固定为 **`750 µs` / `1.75 ms`**；SCADA 侧 TCP 超时必须大于 `网关串口超时 × (1 + 重试次数)`，否则会在网关返回 `0x0B` 前提前断连。

---

## 参与贡献

欢迎提交 PR 或 Issue 补充各厂家罕见字节序坑点、额外 IEC 104 TypeID 或一线验证过的 OPC UA 排查方案。

由 **[SCADA Codec](https://scadacodec.com/zh/)** 维护 · 基于 [MIT 协议](./LICENSE) 开源。
