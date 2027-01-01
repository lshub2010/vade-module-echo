# echo module (reference module for G1)

[主项目](https://github.com/lshub2010/Vade) · [配对与部署](https://github.com/lshub2010/Vade/blob/dev_gingshan/docs/DEPLOYMENT.zh-CN.md) · [下载与校验](https://github.com/lshub2010/Vade/releases)

本分支面向 **Vade 0.10.0**。安装同次构建的 `vade-sdk==0.10.0` 和
`echo-module==1.0.0+sdk0100`，再运行 `python -m echo_module --check` 核对清单。
清单中的模块功能版本仍为 `1.0.0`。连接 Core 还需要匹配的协议库和 SDK 的 `core` 可选依赖。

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

This is a separate repository, process and virtual environment. Keep tool logic here;
Core routes calls, and modules do not call each other. `--check` validates the local
manifest, not connectivity. `--standalone` does not go through Core approval; use trusted inputs only.

## 页面（C-03 `ui.pages`，C-19）

`build_app()` 通过 SDK 的 `ui_pages=` 声明一页 `echo`（`icon: list`，三段说明文本）。
入口来自 manifest，不是客户端硬编码：`manifest.json` 里的 `ui` 块是生成物，
手改会被下面那条 `--print-manifest | diff -` 不变量抓住。模块若没有 `ui` 块，
`ui/modules` 里一个入口都不会出现（FR-8.79）。

## Layout

```
vade-module-echo/
├── manifest.json            generated — never hand-edited
├── pyproject.toml
├── src/echo_module/
│   ├── tools.py             pure functions, stdlib only, no SDK import
│   └── server.py            ModuleApp + ToolSpec, only forwards
├── tests/test_tools.py      runs without vade-sdk installed
├── tests/test_server.py     skipped when vade-sdk is missing
├── Dockerfile               build from this module repository
└── data/                    module key lives here (gitignored, volume it)
```

`manifest.json` is produced by the same function that feeds `module/register`:

```bash
PYTHONPATH=src python -m echo_module --print-manifest > manifest.json
PYTHONPATH=src python -m echo_module --print-manifest | diff - manifest.json   # empty
```

## Run

```bash
# From this module repository, in a dedicated Python 3.12 virtualenv.
# Put one verified SDK wheel matching pyproject.toml in ../wheels.
python -m pip install ../wheels/vade_sdk-*.whl -e '.[core]'
python -m pip check
python -m pip install pytest pytest-asyncio

python -m pytest tests -q -rs
python -m echo_module --check                      # exit 0
python -m echo_module --standalone echo --args '{"text":"hi"}'
# {"ok": true, "result": {"text": "hi", "len": 2}}
```

For `--core`, put the matching C-01 binding directory (`vade_protocol.py` and the native
library for this OS/architecture) on `PYTHONPATH`. Allowlist the module's public key and
preserve its matching private key. Set `CORE_PUBLIC_KEY` to the verified 64-hex Noise
public key and `VADE_CORE_URL` to the trusted, hostname-matched `wss://` endpoint.
A browser code, admin token or certificate fingerprint is not a Noise key.

```bash
CORE_PUBLIC_KEY="${CORE_PUBLIC_KEY:?}" MODULE_KEY_PATH=data/module.key \
  python -m echo_module --core "${VADE_CORE_URL:?}"
```

The original `v0.2.0-beta.1` Python SDK requires the allowlisted identity above.
Only matching Core and SDK builds with the optional module enrollment protocol
can use a new `purpose=module` invitation over direct, trusted WSS. Consult
Core's deployment guide §9 before first use. Never use the browser session code
or leave a one-time invitation in a service definition.

## Container

Build **from this repository**, not Core. Use a fresh `dist/container` directory with
exactly one verified SDK wheel matching `pyproject.toml`, plus reviewed dependencies
for the target Linux ABI. Example for a native Linux Docker host (POSIX shell):

```bash
set -eu
mkdir -p dist
mkdir dist/container
cp ../wheels/vade_sdk-*.whl dist/container/
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD/dist/container:/wheels" \
  python:3.12-slim python -m pip download --no-cache-dir --only-binary=:all: \
  -d /wheels 'setuptools>=68' wheel packaging 'websockets>=13' 'cryptography>=42'
docker build -t vade-echo:local .
docker run --rm --network=none vade-echo:local --check
```

**Build from a reviewed release pair instead.** The source build always enforces
`pyproject.toml`. Do not put a newer SDK into an older source build. For an already
built pair, start with a fresh `dist/container`, the matching dependency wheels
above, one `vade_sdk-*.whl` and one `echo_module-*.whl` from the same reviewed set.
The checkout must supply the matching manifest. Set the two lowercase SHA-256
values from an independently trusted record; do not derive trust from the files
you are checking. This selects wheel installation instead of a source build.
Missing or incorrect hashes, incompatible dependencies or manifest drift fail
the build. No version metadata is rewritten.

```bash
docker build --build-arg VADE_SDK_SHA256="${VADE_SDK_SHA256:?}" \
  --build-arg VADE_MODULE_SHA256="${VADE_MODULE_SHA256:?}" -t vade-echo:pair .
docker run --rm --network=none vade-echo:pair --check
```

The download step needs an index; pip uses only the supplied wheels **during the
build**. The image installs the SDK, runs as uid 10001 and accepts module CLI
arguments directly. For a real connection, mount persistent per-instance `/data`
(writable by uid 10001, including `module.key`), and mount the matching Linux C-01
binding directory read-only at `/opt/vade-protocol`. Pass the verified Noise public
key and `--core wss://…` at runtime. No source tree, Core config or private key
belongs in the build context. Compare bare-process and container calls separately;
`--check` does not establish deployment parity.

## The two rules this module demonstrates

1. `tools.py` does not import `vade_sdk` (checked by an AST test). Tools can be
   written, reviewed and tested before the SDK exists.
2. `server.py` contains no tool logic — it adapts metadata from the `@tool`
   decorator into `ToolSpec`s and translates `ToolFailure` into `ToolError`.
