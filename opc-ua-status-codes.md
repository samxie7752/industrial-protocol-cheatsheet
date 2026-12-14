# OPC UA StatusCodes Cheatsheet (32-Bit Bitfield & 58 Field Error Codes)

Quick reference for debugging **OPC UA** (`opc.tcp://...:4840`) connections in Siemens S7-1200/S7-1500, Kepware, Ignition, UaExpert, `node-opcua`, `asyncua`, and `.NET` / Java clients.

> **Interactive Decoder:** Paste any hex code (`0x80340000`), negative signed Int32 (`-2144075776`), or symbolic name (`Bad_NodeIdUnknown`) for an interactive 32-bit SVG bitfield diagram at **[SCADA Codec — OPC UA StatusCode Decoder](https://scadacodec.com/tools/opc-ua-status-code-decoder/)**.

---

## 1. 32-Bit OPC UA StatusCode Bitfield Layout

Every OPC UA `StatusCode` is an unsigned 32-bit integer (`UInt32`):

```text
Bits 31..30 : Severity (00 = Good, 01 = Uncertain, 10 = Bad, 11 = Reserved)
Bits 29..16 : SubCode (14-bit official symbolic error identifier)
Bit  15     : StructureChanged flag (DataType / structure definition changed)
Bit  14     : SemanticsChanged flag (EURange / engineering unit semantics changed)
Bits 13..12 : Reserved (00)
Bits 11..10 : InfoType (00 = NotUsed, 01 = DataValue, 10/11 = Reserved)
Bits  9..8  : LimitBits (00 = None, 01 = Low, 10 = High, 11 = Constant)
Bit   7     : Overflow flag (MonitoredItem queue overflowed)
Bits  6..5  : Reserved (00)
Bits  4..0  : HistorianBits (0=Raw, 1=Calculated, 2=Interpolated, bit 4=Partial)
```

### Why Do `.NET` / Java / SQL Logs Show Negative Numbers Like `-2144075776`?

All `Bad_*` codes have **Bit 31 = `1`** (`>= 0x80000000`). When printed as a signed 32-bit integer (`Int32`), they appear negative. Convert back to standard hex with unsigned 32-bit masking:

```python
# Python: convert signed Int32 log value to OPC UA hex
signed_code = -2144075776
print(f"0x{signed_code & 0xFFFFFFFF:08X}")  # -> 0x80340000 (Bad_NodeIdUnknown)
```

```js
// JavaScript / TypeScript
const hex = '0x' + ((-2144075776) >>> 0).toString(16).toUpperCase().padStart(8, '0');
// -> '0x80340000'
```

---

## 2. Top Field Errors & Immediate Fixes

| Code | Signed Int32 | Symbolic Name | Most Common Field Cause & Fix |
|---|---:|---|---|
| `0x80340000` | `-2144075776` | [`Bad_NodeIdUnknown`](https://scadacodec.com/opc-ua-status-code/0x80340000-bad-nodeidunknown/) | Typo, missing quotes in Siemens `ns=3;s="DB1"."Temp"`, shifted `ns=` index, or TIA Portal tag missing *Accessible from HMI/OPC UA*. Browse live with UaExpert. |
| `0x80130000` | `-2146238464` | [`Bad_SecurityChecksFailed`](https://scadacodec.com/opc-ua-status-code/0x80130000-bad-securitychecksfailed/) | Client X.509 cert is sitting in server `Rejected/` folder, or `SecurityPolicy` (`Basic256Sha256` vs `None`) mismatches. Move cert to `Trusted/`. |
| `0x800A0000` | `-2146828288` | [`Bad_Timeout`](https://scadacodec.com/opc-ua-status-code/0x800a0000-bad-timeout/) | Oversized batch `Read`, PLC CPU scan overload, or firewall silently dropping port `4840`. Chunk reads to 50–100 nodes and raise `RequestTimeout`. |
| `0x80740000` | `-2139881472` | [`Bad_TypeMismatch`](https://scadacodec.com/opc-ua-status-code/0x80740000-bad-typemismatch/) | Writing JS/Python `Double` to a PLC `Float` (`Float32`), or `Int32` to `Int16`/`UInt16`. Read node `DataType` first and cast Variant explicitly. |
| `0x801A0000` | `-2145779712` | [`Bad_CertificateUntrusted`](https://scadacodec.com/opc-ua-status-code/0x801a0000-bad-certificateuntrusted/) | First-time handshake before approving client cert on server trust store (Kepware / Ignition / Siemens Web UI). |
| `0x80770000` | `-2139684864` | [`Bad_TooManySessions`](https://scadacodec.com/opc-ua-status-code/0x80770000-bad-toomanysessions/) | Leaked sessions on reconnect or hitting compact PLC cap (e.g. S7-1200 ~10 sessions). Close cleanly and aggregate via one gateway. |

---

## 3. Complete Reference Table (58 Curated OPC UA StatusCodes)

Click any symbolic name to open its dedicated root-cause & PLC/SCADA troubleshooting guide (full index at **[scadacodec.com/opc-ua-status-code/](https://scadacodec.com/opc-ua-status-code/)**).

| Hex | Signed Int32 | Symbolic Name & Fix Guide | Severity | Category | Summary |
|---|---:|---|---|---|---|
| `0x00000000` | `0` | [`Good`](https://scadacodec.com/opc-ua-status-code/0x00000000-good/) | Good | General | The operation succeeded and the data value is valid. |
| `0x00A70000` | `10944512` | [`Good_LocalOverride`](https://scadacodec.com/opc-ua-status-code/0x00a70000-good-localoverride/) | Good | DataQuality | The value has been overridden locally (manual force or operator override). |
| `0x00300000` | `3145728` | [`Good_Clamped`](https://scadacodec.com/opc-ua-status-code/0x00300000-good-clamped/) | Good | DataQuality | The value written was accepted but clamped to the device engineering range. |
| `0x40000000` | `1073741824` | [`Uncertain`](https://scadacodec.com/opc-ua-status-code/0x40000000-uncertain/) | Uncertain | DataQuality | The quality of the value is uncertain for an unspecified reason. |
| `0x408F0000` | `1083113472` | [`Uncertain_NoCommunicationLastUsableValue`](https://scadacodec.com/opc-ua-status-code/0x408f0000-uncertain-nocommunicationlastusablevalue/) | Uncertain | Connection | Communication to the data source failed; displaying the last known usable value. |
| `0x40900000` | `1083179008` | [`Uncertain_LastUsableValue`](https://scadacodec.com/opc-ua-status-code/0x40900000-uncertain-lastusablevalue/) | Uncertain | DataQuality | No new value has been received; holding the last usable value. |
| `0x40910000` | `1083244544` | [`Uncertain_SubstituteValue`](https://scadacodec.com/opc-ua-status-code/0x40910000-uncertain-substitutevalue/) | Uncertain | DataQuality | The value is a configured fallback/substitute value rather than a live measurement. |
| `0x40920000` | `1083310080` | [`Uncertain_InitialValue`](https://scadacodec.com/opc-ua-status-code/0x40920000-uncertain-initialvalue/) | Uncertain | DataQuality | The value is an initial default before the first real poll completes. |
| `0x40930000` | `1083375616` | [`Uncertain_SensorNotAccurate`](https://scadacodec.com/opc-ua-status-code/0x40930000-uncertain-sensornotaccurate/) | Uncertain | DataQuality | The sensor reading is outside its calibrated accuracy limits. |
| `0x40940000` | `1083441152` | [`Uncertain_EngineeringUnitsExceeded`](https://scadacodec.com/opc-ua-status-code/0x40940000-uncertain-engineeringunitsexceeded/) | Uncertain | DataQuality | The value exceeded the configured engineering unit range. |
| `0x80000000` | `-2147483648` | [`Bad`](https://scadacodec.com/opc-ua-status-code/0x80000000-bad/) | Bad | General | The operation failed or the value is bad without a more specific subcode. |
| `0x80010000` | `-2147418112` | [`Bad_UnexpectedError`](https://scadacodec.com/opc-ua-status-code/0x80010000-bad-unexpectederror/) | Bad | General | An unexpected server-side error occurred. |
| `0x80020000` | `-2147352576` | [`Bad_InternalError`](https://scadacodec.com/opc-ua-status-code/0x80020000-bad-internalerror/) | Bad | General | An internal error occurred due to server programming or configuration fault. |
| `0x80030000` | `-2147287040` | [`Bad_OutOfMemory`](https://scadacodec.com/opc-ua-status-code/0x80030000-bad-outofmemory/) | Bad | General | Not enough memory available to complete the operation. |
| `0x80040000` | `-2147221504` | [`Bad_ResourceUnavailable`](https://scadacodec.com/opc-ua-status-code/0x80040000-bad-resourceunavailable/) | Bad | General | An operating system or PLC resource is temporarily unavailable. |
| `0x80050000` | `-2147155968` | [`Bad_CommunicationError`](https://scadacodec.com/opc-ua-status-code/0x80050000-bad-communicationerror/) | Bad | Connection | A low-level TCP/transport communication error occurred. |
| `0x80060000` | `-2147090432` | [`Bad_EncodingError`](https://scadacodec.com/opc-ua-status-code/0x80060000-bad-encodingerror/) | Bad | General | Encoding halted because of invalid data in the object being serialized. |
| `0x80070000` | `-2147024896` | [`Bad_DecodingError`](https://scadacodec.com/opc-ua-status-code/0x80070000-bad-decodingerror/) | Bad | General | Decoding halted because of invalid data in the binary/XML stream. |
| `0x800A0000` | `-2146828288` | [`Bad_Timeout`](https://scadacodec.com/opc-ua-status-code/0x800a0000-bad-timeout/) | Bad | Connection | The operation timed out before a response was received. |
| `0x800B0000` | `-2146762752` | [`Bad_ServiceUnsupported`](https://scadacodec.com/opc-ua-status-code/0x800b0000-bad-serviceunsupported/) | Bad | General | The server does not support the requested OPC UA service. |
| `0x800C0000` | `-2146697216` | [`Bad_Shutdown`](https://scadacodec.com/opc-ua-status-code/0x800c0000-bad-shutdown/) | Bad | Connection | The operation was cancelled because the application is shutting down. |
| `0x800D0000` | `-2146631680` | [`Bad_ServerNotConnected`](https://scadacodec.com/opc-ua-status-code/0x800d0000-bad-servernotconnected/) | Bad | Connection | The operation could not complete because the client is not connected to the server. |
| `0x80120000` | `-2146304000` | [`Bad_CertificateInvalid`](https://scadacodec.com/opc-ua-status-code/0x80120000-bad-certificateinvalid/) | Bad | Security | The X.509 certificate provided as a parameter is not valid. |
| `0x80130000` | `-2146238464` | [`Bad_SecurityChecksFailed`](https://scadacodec.com/opc-ua-status-code/0x80130000-bad-securitychecksfailed/) | Bad | Security | An error occurred verifying security (signature, encryption, or trust). |
| `0x80140000` | `-2146172928` | [`Bad_CertificateTimeInvalid`](https://scadacodec.com/opc-ua-status-code/0x80140000-bad-certificatetimeinvalid/) | Bad | Security | The certificate has expired or is not yet valid. |
| `0x80160000` | `-2146041856` | [`Bad_CertificateHostNameInvalid`](https://scadacodec.com/opc-ua-status-code/0x80160000-bad-certificatehostnameinvalid/) | Bad | Security | The HostName used to connect does not match the certificate DNS/IP SAN. |
| `0x80170000` | `-2145976320` | [`Bad_CertificateUriInvalid`](https://scadacodec.com/opc-ua-status-code/0x80170000-bad-certificateuriinvalid/) | Bad | Security | The ApplicationUri in the certificate does not match the ApplicationDescription URI. |
| `0x801A0000` | `-2145779712` | [`Bad_CertificateUntrusted`](https://scadacodec.com/opc-ua-status-code/0x801a0000-bad-certificateuntrusted/) | Bad | Security | The certificate is not trusted by the remote peer. |
| `0x801F0000` | `-2145452032` | [`Bad_UserAccessDenied`](https://scadacodec.com/opc-ua-status-code/0x801f0000-bad-useraccessdenied/) | Bad | Access | User does not have permission to perform the requested operation. |
| `0x80200000` | `-2145386496` | [`Bad_IdentityTokenInvalid`](https://scadacodec.com/opc-ua-status-code/0x80200000-bad-identitytokeninvalid/) | Bad | Access | The user identity token is not valid. |
| `0x80210000` | `-2145320960` | [`Bad_IdentityTokenRejected`](https://scadacodec.com/opc-ua-status-code/0x80210000-bad-identitytokenrejected/) | Bad | Access | The user identity token is valid syntactically but rejected by the server. |
| `0x80220000` | `-2145255424` | [`Bad_SecureChannelIdInvalid`](https://scadacodec.com/opc-ua-status-code/0x80220000-bad-securechannelidinvalid/) | Bad | Session | The specified secure channel is no longer valid. |
| `0x80250000` | `-2145058816` | [`Bad_SessionIdInvalid`](https://scadacodec.com/opc-ua-status-code/0x80250000-bad-sessionidinvalid/) | Bad | Session | The session id is not valid (expired or unknown to server). |
| `0x80260000` | `-2144993280` | [`Bad_SessionClosed`](https://scadacodec.com/opc-ua-status-code/0x80260000-bad-sessionclosed/) | Bad | Session | The session was closed by the client or server. |
| `0x80270000` | `-2144927744` | [`Bad_SessionNotActivated`](https://scadacodec.com/opc-ua-status-code/0x80270000-bad-sessionnotactivated/) | Bad | Session | The session cannot be used because ActivateSession has not been called. |
| `0x80280000` | `-2144862208` | [`Bad_SubscriptionIdInvalid`](https://scadacodec.com/opc-ua-status-code/0x80280000-bad-subscriptionidinvalid/) | Bad | Session | The subscription id is not valid. |
| `0x80310000` | `-2144272384` | [`Bad_NoCommunication`](https://scadacodec.com/opc-ua-status-code/0x80310000-bad-nocommunication/) | Bad | Connection | Communication with the underlying data source is not established. |
| `0x80320000` | `-2144206848` | [`Bad_WaitingForInitialData`](https://scadacodec.com/opc-ua-status-code/0x80320000-bad-waitingforinitialdata/) | Bad | DataQuality | Waiting for the server to obtain values from the underlying data source. |
| `0x80330000` | `-2144141312` | [`Bad_NodeIdInvalid`](https://scadacodec.com/opc-ua-status-code/0x80330000-bad-nodeidinvalid/) | Bad | AddressSpace | The syntax of the NodeId is not valid. |
| `0x80340000` | `-2144075776` | [`Bad_NodeIdUnknown`](https://scadacodec.com/opc-ua-status-code/0x80340000-bad-nodeidunknown/) | Bad | AddressSpace | The NodeId refers to a node that does not exist in the server address space. |
| `0x80350000` | `-2144010240` | [`Bad_AttributeIdInvalid`](https://scadacodec.com/opc-ua-status-code/0x80350000-bad-attributeidinvalid/) | Bad | AddressSpace | The attribute is not supported for the specified node. |
| `0x80360000` | `-2143944704` | [`Bad_IndexRangeInvalid`](https://scadacodec.com/opc-ua-status-code/0x80360000-bad-indexrangeinvalid/) | Bad | AddressSpace | The syntax of the index range parameter is invalid. |
| `0x803A0000` | `-2143682560` | [`Bad_NotReadable`](https://scadacodec.com/opc-ua-status-code/0x803a0000-bad-notreadable/) | Bad | Access | The access level does not allow reading or subscribing to the Node. |
| `0x803B0000` | `-2143617024` | [`Bad_NotWritable`](https://scadacodec.com/opc-ua-status-code/0x803b0000-bad-notwritable/) | Bad | Access | The access level does not allow writing to the Node. |
| `0x803C0000` | `-2143551488` | [`Bad_OutOfRange`](https://scadacodec.com/opc-ua-status-code/0x803c0000-bad-outofrange/) | Bad | DataQuality | The value is out of the acceptable range. |
| `0x803D0000` | `-2143485952` | [`Bad_NotSupported`](https://scadacodec.com/opc-ua-status-code/0x803d0000-bad-notsupported/) | Bad | General | The requested operation is not supported. |
| `0x803E0000` | `-2143420416` | [`Bad_NotFound`](https://scadacodec.com/opc-ua-status-code/0x803e0000-bad-notfound/) | Bad | AddressSpace | A requested item was not found or a search operation ended without success. |
| `0x80550000` | `-2141913088` | [`Bad_SecurityModeInsufficient`](https://scadacodec.com/opc-ua-status-code/0x80550000-bad-securitymodeinsufficient/) | Bad | Security | The channel security mode is insufficient for the requested operation. |
| `0x80740000` | `-2139881472` | [`Bad_TypeMismatch`](https://scadacodec.com/opc-ua-status-code/0x80740000-bad-typemismatch/) | Bad | DataQuality | The value supplied for the attribute is not of the same type as the attribute value. |
| `0x80730000` | `-2139947008` | [`Bad_WriteNotSupported`](https://scadacodec.com/opc-ua-status-code/0x80730000-bad-writenotsupported/) | Bad | Access | The server does not support writing the combination of value, status, and timestamps provided. |
| `0x80770000` | `-2139684864` | [`Bad_TooManySessions`](https://scadacodec.com/opc-ua-status-code/0x80770000-bad-toomanysessions/) | Bad | Session | The server has reached its maximum number of concurrent sessions. |
| `0x80780000` | `-2139619328` | [`Bad_TooManySubscriptions`](https://scadacodec.com/opc-ua-status-code/0x80780000-bad-toomanysubscriptions/) | Bad | Session | The server has reached its maximum number of subscriptions. |
| `0x80DB0000` | `-2133131264` | [`Bad_TooManyMonitoredItems`](https://scadacodec.com/opc-ua-status-code/0x80db0000-bad-toomanymonitoreditems/) | Bad | Session | The server has reached its maximum number of monitored items. |
| `0x80B80000` | `-2135425024` | [`Bad_RequestTooLarge`](https://scadacodec.com/opc-ua-status-code/0x80b80000-bad-requesttoolarge/) | Bad | Connection | The request message size exceeds limits set by the server. |
| `0x80B90000` | `-2135359488` | [`Bad_ResponseTooLarge`](https://scadacodec.com/opc-ua-status-code/0x80b90000-bad-responsetoolarge/) | Bad | Connection | The response message size exceeds limits set by the client or server. |
| `0x80830000` | `-2138898432` | [`Bad_TcpEndpointUrlInvalid`](https://scadacodec.com/opc-ua-status-code/0x80830000-bad-tcpendpointurlinvalid/) | Bad | Connection | The server does not recognize the EndpointUrl specified. |
| `0x80AE0000` | `-2136080384` | [`Bad_ConnectionClosed`](https://scadacodec.com/opc-ua-status-code/0x80ae0000-bad-connectionclosed/) | Bad | Connection | The network connection has been closed. |
| `0x80AF0000` | `-2136014848` | [`Bad_MaxConnectionsReached`](https://scadacodec.com/opc-ua-status-code/0x80af0000-bad-maxconnectionsreached/) | Bad | Connection | The server has reached its maximum number of TCP/SecureChannel connections. |

---

👉 **Decode any custom 32-bit StatusCode with flag bits (Overflow, LimitBits, HistorianBits) online:** [scadacodec.com/tools/opc-ua-status-code-decoder/](https://scadacodec.com/tools/opc-ua-status-code-decoder/)
