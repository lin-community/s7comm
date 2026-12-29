# s7comm

English | [简体中文](README.zh-CN.md)

Pure-Lin Siemens S7comm / ISO-on-TCP library featuring a portable Sans-IO protocol core (`native`, `x86_64-linux`, `wasm32-wasi`, `js-none`), a strict Read-Only PLC write safety guard, and a `HAS_NET`-gated `smart-socket` RFC 1006 TPKT adapter.

## Features

- **RFC 1006 TPKT & ISO 8073 COTP**: TPKT (`version = 3`) framing with strict length caps, COTP `CR`/`CC`/`DR`/`DT` codecs, TSAP rack/slot derivation for Siemens `S7-200`, `S7-300`, `S7-400`, `S7-1200`, and `S7-1500`, and bounded EOT fragmentation reassembly (`CotpReassembler`).
- **S7comm PDU (`0x32`) Codec**: `Job`, `Ack`, `AckData`, and `UserData` PDUs covering `SetupCommunication` (PDU size negotiation), multi-item `ReadVar` and `WriteVar` across `DB`, `M`, `I`, `Q`, `T`, and `C` memory areas with `Bit`, `Byte`, `Char`, `Word`, `DWord`, `Real`, `Timer`, `Counter`, and S7 `STRING` helpers, plus S7 error class/code and return-code decoding.
- **Strict Read-Only Safety Guard**: `S7ClientCore` defaults to `S7SafetyPolicy.ReadOnly()` (`allowWrite = false`), rejecting accidental PLC `WriteVar` operations with `S7ErrorKind.WriteProtected` until explicitly enabled with `S7SafetyPolicy.AllowReadWrite()`.
- **`smart-socket` Transport Adapter**: Direct `TpktProtocol(limits) -> smart_socket.Protocol[TpktFrame]`, `S7TcpClient`, and `S7TcpServer` gated behind `@file:When(BuildTarget.HAS_NET)`.

## Installation

Add `s7comm` to your `lin.toml` (requires Lin `>=0.22.0-rc.1`):

```toml
[dependencies]
"lin-community/s7comm" = "^0.1.2"
```

## Benchmarks

Measured with `lin bench . --samples 5 --time 200ms` on `aarch64-macos` (`Lin 0.22.0-rc.1`, 100% safe pure Lin / zero `unsafe`):

| Benchmark | `0.1.1` Baseline | `0.1.2` Optimized | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchS7ReadVarDecode` | `1.5 us` (`34.9 MB/s`) | `851.5 ns` | `1.76x` | `61.6 MB/s` | `355 B` | `6` |

## Quick Start

```lin
import s7comm

pub fun Main() {
	let limits = s7comm.S7Limits.Default()
	match s7comm.S7ClientCore.New(.S7_1500, 0u8, 1u8, limits) {
		.Ok(client) => {
			_ = client.safety.allowWrite // false by default (Read-Only guard)
		}
		.Err(_) => {}
	}
}
```

## License

[Apache-2.0](LICENSE)
