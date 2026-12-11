# Qwen4-35B-A3B-Ciru-CROWN — local runner

One-command local server for [`ciruai/Qwen4-35B-A3B-Ciru-CROWN`](https://huggingface.co/ciruai/Qwen4-35B-A3B-Ciru-CROWN), a Q8-class Loom package for AMD Strix Halo with an exact Q8_0 per-layer embedding (PLE) shard, a Hybrid Q4_K DFlash2 draft, a G4 MTP-3 draft, and a BF16 vision projector.

`run.sh` creates a local `.venv`, installs the `hrx-loom` runtime, downloads the model on first run (resumable), swaps in the Ciru-patched engine wheel, and serves it through `loom-serve` on **`0.0.0.0:8000`**, exposing an OpenAI-compatible API. Nothing is installed globally.

> This is a **Loom package**, not a plain GGUF — `llama.cpp` cannot run it. It ships GGUF weights plus Loom programs that `loom-serve` executes.

> **Security:** `loom-serve` has no built-in authentication. `run.sh` binds to `0.0.0.0`, so the API is reachable from your network. Use `HOST=127.0.0.1` or a firewall/tunnel if that is not intended.

## Requirements

| Requirement | Details |
| --- | --- |
| OS / CPU | Linux x86-64 |
| glibc | ≥ 2.39 (e.g. Ubuntu 24.04 LTS) |
| Python | ≥ 3.12, with `venv` + `pip` (Ubuntu: `python3-venv`) |
| GPU | AMD Strix Halo (gfx1151 / Radeon 8060S) |
| Memory | ~128 GB unified memory recommended (default budget: 110 GB) |
| Disk | ~54 GB free for the model package |
| Tools | `curl` (optional, for request telemetry) |

On Debian/Ubuntu, `venv` support may need to be installed first:

```bash
sudo apt install python3 python3-venv
```

## Quick start

```bash
./run.sh
```

First run creates `./.venv`, installs `hrx-loom[hf]==0.3.0` + `huggingface_hub`, downloads `ciruai/Qwen4-35B-A3B-Ciru-CROWN` into `./ciru-crown` (~54 GB), verifies the expected files are present, force-reinstalls the Ciru `+ciru.1` engine wheel, then starts the server. Subsequent runs reuse the virtualenv and downloaded package (only the small engine wheel is reinstalled).

On startup `loom-serve` may prepare/compile the package; the model appears in `/v1/models` once ready. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop — the request-telemetry follower is stopped automatically.

Test the API:

```bash
curl -sS http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen4-35B-A3B-Ciru-CROWN",
    "messages": [{"role": "user", "content": "Explain why the sky is blue in one paragraph."}]
  }'
```

Streaming works with the usual OpenAI-compatible flag:

```bash
curl -N http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "Qwen4-35B-A3B-Ciru-CROWN",
    "messages": [{"role": "user", "content": "Count to five."}],
    "stream": true
  }'
```

Readiness, deployments and telemetry:

```bash
curl -sS http://127.0.0.1:8000/healthz
curl -sS http://127.0.0.1:8000/readyz
curl -sS http://127.0.0.1:8000/v1/models
curl -sS http://127.0.0.1:8000/v1/status
# live dashboard: http://127.0.0.1:8000/dashboard/
```

## Configuration

All settings are environment variables; defaults follow the model card unless noted.

| Variable | Default | Description |
| --- | --- | --- |
| `HOST` | `0.0.0.0` | Bind address |
| `PORT` | `8000` | Bind port |
| `MODEL_DIR` | `./ciru-crown` | Where the package is downloaded/stored |
| `VENV_DIR` | `./.venv` | Local virtualenv used for the runtime |
| `PRESET` | `vision-dflash-1m-c8` | Loom preset passed to `loom-serve` (see below) |
| `MEMORY_BYTES` | `110000000000` | Elastic memory budget (~110 GB) |
| `POOL_BACKING` | `elastic` | `elastic` or `fixed` |
| `DEVICE` | `amdgpu://?completion_spin_ns=4294967295` | Loom device URI |
| `HRX_LOOM_VERSION` | `0.3.0` | Base `hrx-loom` version installed from PyPI |
| `FORCE_DOWNLOAD` | `0` | Set to `1` to re-run the download check |
| `MODEL_REPO` | `ciruai/Qwen4-35B-A3B-Ciru-CROWN` | Hugging Face repo to download |
| `LOG_FILE` | *(unset)* | Optional: persist server stdout/stderr to a file |
| `REQUEST_LOGS` | `1` | Print request telemetry to stdout (`0` disables) |
| `BASE_URL` | `http://127.0.0.1:$PORT` | Server URL used for telemetry |

Examples:

```bash
# Different port / bind interface
PORT=8080 HOST=127.0.0.1 ./run.sh

# Store the model on a larger disk
MODEL_DIR=/data/models/ciru-crown ./run.sh

# Smaller-context preset
PRESET=vision-dflash-256k ./run.sh

# Re-check / repair a previous download
FORCE_DOWNLOAD=1 ./run.sh

# Also persist server stdout/stderr to a file
LOG_FILE=/var/log/ciru-crown.log ./run.sh
```

### Presets

The package ships several execution presets. `run.sh` defaults to the model card's `vision-dflash-1m-c8`; override it with `PRESET`:

| Preset | Context | Rows | Prefill chunk | Draft |
| --- | ---: | ---: | ---: | --- |
| `vision-dflash-1m-c8` *(default)* | 1,048,576 | 8 | 16,384 | DFlash2 `B=16`, depth 15 |
| `vision-dflash-1m-c8-prefill8k` | 1,048,576 | 8 | 8,192 | DFlash2 `B=16`, depth 15 |
| `vision-dflash` | 1,048,576 | 4 | — | DFlash2 |
| `vision-dflash-256k` | 262,144 | 8 | — | DFlash2 |
| `vision-mtp-1m-c8` | 1,048,576 | 8 | 16,384 | MTP-3 |
| `he-fast-c32` | — | 32 | — | MTP-3 |
| `he-fast-c64` | — | 64 | — | MTP-3 |
| `vision-ar` | 1,048,576 | 1 | — | none (target-only) |

The `-prefill8k` variant reads prompts in 8,192-token chunks, freeing roughly 11 GB of working memory at ~3% lower bulk prefill speed. Lower-context and lower-row presets generally need a smaller `MEMORY_BYTES` budget; raise or lower it to match your workload and available unified memory.

## Logs

`run.sh` prints **only `request_*` events** to stdout, prefixed with `[req]`. No log directory or log file is created:

```
[run.sh] Request logs enabled for Qwen4-35B-A3B-Ciru-CROWN
[req] {"event":"request_begin","request":1,...}
[req] {"event":"request_stats","request":1,...}
[req] {"event":"request_end","request":1,"outcome":"completed",...}
```

`loom-serve` has **no HTTP access log** and only writes lifecycle events to stdout (e.g. `{"event":"ready",…}`), so ordinary requests produce no server stdout output. The `[req]` lines come from its model-scoped telemetry stream `/logz/stream`; only `request_begin`, `request_stats` and `request_end` are shown.

Disable the telemetry follower with `REQUEST_LOGS=0 ./run.sh`. The follower uses `curl`; if `curl` is unavailable it is disabled automatically. If you want a log file, redirect the whole output yourself (or use `LOG_FILE` for server output only):

```bash
./run.sh > server.out 2>&1          # everything: server output + [req] lines
LOG_FILE=/var/log/ciru-crown.log ./run.sh # only loom-serve stdout/stderr
```

Other ways to inspect activity:

```bash
curl -sS http://127.0.0.1:8000/v1/requests -H 'X-Loom-Model: Qwen4-35B-A3B-Ciru-CROWN'
curl -sS http://127.0.0.1:8000/metrics
curl -N http://127.0.0.1:8000/logz/stream -H 'X-Loom-Model: Qwen4-35B-A3B-Ciru-CROWN'
# live dashboard: http://127.0.0.1:8000/dashboard/
```

## What `run.sh` does

1. Checks for Python ≥ 3.12 and `venv` support, warns if glibc is older than 2.39, and disables request telemetry if `curl` is missing.
2. Creates `./.venv` if needed and installs `'hrx-loom[hf]==0.3.0' huggingface_hub` (once; a stamp inside the venv records it).
3. If the model is missing (or `FORCE_DOWNLOAD=1`), warns about low disk space and runs:
   `hf download ciruai/Qwen4-35B-A3B-Ciru-CROWN --local-dir ./ciru-crown`
   Downloads resume automatically if interrupted.
4. Verifies `model.json`, `tokenizer.json`, the core/PLE/MTP/vision/DFlash2 weights and the engine wheel exist, then writes a `.download-complete` marker.
5. Force-reinstalls the Ciru-patched engine:
   `python -m pip install --force-reinstall --no-deps ./ciru-crown/engine/hrx_loom-0.3.0+ciru.1-py3-none-manylinux_2_39_x86_64.whl`
   This must happen **after** the base install, otherwise pip would replace the patched runtime with stock `0.3.0`.
6. Starts `loom-serve --model=./model.json --preset=vision-dflash-1m-c8 --device=… --pool_backing=elastic --memory_bytes=… --listen=0.0.0.0:8000`; its output goes to the console (persist with `LOG_FILE=<path>`).
7. In parallel, waits for the model to register and follows `/logz/stream`, printing only `request_*` events as `[req]` (`REQUEST_LOGS=0` disables).

The default `vision-dflash-1m-c8` preset configures up to 1,048,576 context tokens, 8 rows, 16,384-token prefill chunks, 16 prefix-cache slots, and a Hybrid Q4_K Burst-Gated DFlash2 draft at `B=16` / depth 15.

## Troubleshooting

- **`ensurepip is not available` / venv creation fails** — install venv support (`sudo apt install python3-venv`) and rerun.
- **`glibc` too old** — the prebuilt Loom wheel requires glibc ≥ 2.39; use Ubuntu 24.04+ or a newer distro.
- **Out of memory / device errors** — confirm the AMD GPU is visible and lower `MEMORY_BYTES` (or pick a smaller `PRESET`) if other workloads share unified memory.
- **Port already in use** — start with `PORT=8001 ./run.sh`.
- **No `[req]` lines** — `curl` must be installed and `REQUEST_LOGS` must not be `0`; the model must also be registered (`curl /v1/models`).
- **Model not ready yet** — first startup prepares/compiles the package; follow progress with `curl /v1/status`. Later starts reuse the compiled artifacts.
- **Interrupted download** — just rerun `./run.sh`; `hf download` resumes. Use `FORCE_DOWNLOAD=1` to force a re-check.
- **Free disk** — deleting `ciru-crown/` reclaims the ~54 GB; the next run downloads it again. Deleting `.venv/` reinstalls the runtime on the next run.

## Files

| Path | Purpose |
| --- | --- |
| `run.sh` | Create the venv, download (if needed), install the patched engine and start the server |
| `.gitignore` | Keeps the model package, weights, caches and venv out of git |
| `.venv/` | Local Python virtualenv (git-ignored) |
| `ciru-crown/` | Downloaded model package (git-ignored) |

## License

The model is released under **Apache-2.0**. See the [model card](https://huggingface.co/ciruai/Qwen4-35B-A3B-Ciru-CROWN) for details and benchmark results.
