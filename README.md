# echo module (reference module for G1)

Four trivial tools that exist to prove the plumbing: registration, schema
generation, error mapping, timeout, cancellation, drain and reconnect.

| Tool | Signature | Result | risk |
|---|---|---|---|
| `echo` | `echo(text: str)` | `{"text": ..., "len": <chars>}` | low |
| `add` | `add(a: float, b: float)` | `{"sum": <number>}` | low |
| `sleep` | `sleep(ms: int)` (async) | `{"slept_ms": ms}` | low |
| `boom` | `boom(message: str)` | raises `INTERNAL` with `message` | low |

Boundaries: `text` is limited to 65519 UTF-8 bytes (`PAYLOAD_TOO_LARGE` above
it — one frame of plaintext), `ms` is an integer in `0…30000`, `add` accepts
finite numbers and sums only (`bool` is rejected), and every argument not in the signature is
`INVALID_ARGUMENT`. There is no filesystem, network or subprocess access.

The normal echo response is unchanged. When JSON-escaping the text would
exceed the 48 KiB result budget, `text` is a UTF-8-safe prefix, `len` retains
the original character count and `truncated: true` marks the shorter result.

## 页面（C-03 `ui.pages`，C-19）

`build_app()` 通过 SDK 的 `ui_pages=` 声明一页 `echo`（`icon: list`，三段说明文本）。
入口来自 manifest，不是客户端硬编码：`manifest.json` 里的 `ui` 块是生成物，
手改会被下面那条 `--print-manifest | diff -` 不变量抓住。模块若没有 `ui` 块，
`ui/modules` 里一个入口都不会出现（FR-8.79）。

## Layout

```
modules/echo/
├── manifest.json            generated — never hand-edited
├── pyproject.toml
├── src/echo_module/
│   ├── tools.py             pure functions, stdlib only, no SDK import
│   └── server.py            ModuleApp + ToolSpec, only forwards
├── tests/test_tools.py      runs without vade-sdk installed
├── tests/test_server.py     skipped when vade-sdk is missing
├── Dockerfile               build from the REPO ROOT (needs sdk/python)
└── data/                    module key lives here (gitignored, volume it)
```

`manifest.json` is produced by the same function that feeds `module/register`:

```bash
PYTHONPATH=src python -m echo_module --print-manifest > manifest.json
PYTHONPATH=src python -m echo_module --print-manifest | diff - manifest.json   # empty
```

## Run

```bash
# From this module checkout, with the matching 0.2.x SDK wheel in ../wheels.
# Place exactly one matching SDK wheel there. Connecting also needs the C-01
# vade_protocol Python binding and its native library; standalone can omit [core].
python -m pip install ../wheels/vade_sdk-0.2.*.whl -e '.[core]'

pytest tests -q                       # 19 tests, no core
python -m echo_module --check                      # exit 0
python -m echo_module --standalone echo --args '{"text":"hi"}'
# {"ok": true, "result": {"text": "hi", "len": 2}}
```

Against a core (needs the module key whitelisted and core's Noise public key):

```bash
CORE_PUBLIC_KEY=<64 hex> MODULE_KEY_PATH=data/module.key \
  python -m echo_module --core wss://127.0.0.1:8443
```

`--pair-code` is not usable yet (core only builds IK responders); see
`sdk/PYTHON_SDK.md` §5.

## Container

```bash
docker build -f modules/echo/Dockerfile -t vade-echo .
docker run --rm -v vade-echo-data:/data \
  -e CORE_PUBLIC_KEY=<64 hex> vade-echo
```

The image mounts `/data` and sets `MODULE_KEY_PATH=/data/module.key`: **the key
must survive the container**, otherwise the fingerprint changes and core's
whitelist rejects the module (AMEND-01). The image runs as uid 10001 with no
writable layer outside `/data`.

## The two rules this module demonstrates

1. `tools.py` does not import `vade_sdk` (checked by an AST test). Tools can be
   written, reviewed and tested before the SDK exists.
2. `server.py` contains no tool logic — it adapts metadata from the `@tool`
   decorator into `ToolSpec`s and translates `ToolFailure` into `ToolError`.
