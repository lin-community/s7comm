# s7comm

[English](README.md) | 简体中文

纯 Lin 实现的西门子 S7comm / ISO-on-TCP 工业协议库，提供可移植 Sans-IO 协议核心（支持 `native`、`x86_64-linux`、`wasm32-wasi`、`js-none`）、默认只读 PLC 写入保护锁以及 `@file:When(BuildTarget.HAS_NET)` 隔离的 `smart-socket` RFC 1006 TPKT 传输适配器。

## 核心特性

- **RFC 1006 TPKT 与 ISO 8073 COTP**：严格校验 `version = 3` 与长度上限的 TPKT 帧编解码，COTP `CR`/`CC`/`DR`/`DT` 报文，覆盖 `S7-200`/`300`/`400`/`1200`/`1500` 的机架/槽位 TSAP 编码，以及带内存上限的 EOT 分片重组器（`CotpReassembler`）。
- **S7comm PDU（`0x32`）编解码**：完整支持 `Job`/`Ack`/`AckData`/`UserData` 报文、`SetupCommunication` PDU 长度协商、多条目 `ReadVar`/`WriteVar`（覆盖 `DB`/`M`/`I`/`Q`/`T`/`C` 存储区与 `Bit`/`Byte`/`Char`/`Word`/`DWord`/`Real`/`Timer`/`Counter`/S7 `STRING` 类型）以及 S7 错误类/错误码/返回码解析。
- **严格只读安全保护锁**：`S7ClientCore` 默认采用 `S7SafetyPolicy.ReadOnly()`（`allowWrite = false`），未显式开启 `S7SafetyPolicy.AllowReadWrite()` 前一律以 `WriteProtected` 拦截 `WriteVar`，防止误写现场 PLC。
- **`smart-socket` 传输适配器**：直接实现 `TpktProtocol(limits) -> smart_socket.Protocol[TpktFrame]`，并提供 `S7TcpClient` 与 `S7TcpServer`。

## 安装

在 `lin.toml` 中添加依赖（需要 Lin `>=0.22.0-rc.1`）：

```toml
[dependencies]
"lin-community/s7comm" = "^0.1.2"
```

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0-rc.1`，100% 安全纯 Lin / 零 `unsafe`）下运行 `lin bench . --samples 5 --time 200ms` 实测结果：

| Benchmark | `0.1.1` 基线 | `0.1.2` 优化后 | 加速比 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchS7ReadVarDecode` | `1.5 us` (`34.9 MB/s`) | `851.5 ns` | `1.76x` | `61.6 MB/s` | `355 B` | `6` |

## 快速开始

```lin
import s7comm

pub fun Main() {
	let limits = s7comm.S7Limits.Default()
	match s7comm.S7ClientCore.New(.S7_1500, 0u8, 1u8, limits) {
		.Ok(client) => {
			_ = client.safety.allowWrite // 默认 false（只读安全保护）
		}
		.Err(_) => {}
	}
}
```

## 许可证

[Apache-2.0](LICENSE)
