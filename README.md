# mark-runtime

Standalone, single-binary Rust inference runtime and OpenAI-compatible local gateway (`mark`) by `thu12dta3`.

## Installation

Download the binary for your platform from the [Releases](https://github.com/thu12dta3/mark-runtime/releases) page and verify its SHA-256 checksum against `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
chmod +x mark-linux-x86_64
sudo mv mark-linux-x86_64 /usr/local/bin/mark
```

On Windows, rename `mark-windows-x86_64.exe` to `mark.exe` and place it in a directory on your `PATH`.

## Quickstart

Launch the interactive TUI cockpit:

```bash
mark
```

Download model weights from Hugging Face:

```bash
mark pull --repo <owner/model-repo> --dir ./models
```

Generate an API key for the OpenAI-compatible gateway:

```bash
mark key new --name default
```

Start the local OpenAI-compatible HTTP gateway on port `8931`:

```bash
mark up --port 8931
```

Install as an always-on system service (systemd on Linux, Task Scheduler on Windows):

```bash
mark service install
```

## Hardware Support

- NVIDIA GPUs: CUDA PTX backend (`sm_61`, `sm_75` and newer)
- AMD GPUs: Vulkan 1.3 SPIR-V backend (Polaris / RDNA, zero-ROCm)
- Intel Arc / CPU: Vulkan 1.3 SPIR-V and CPU SIMD (AVX-512 / AVX2+FMA+POPCNT / portable scalar)

Select a backend explicitly with `--backend auto|cuda|vulkan|cpu`.

## Release v2.1.0 Highlights

- Full 52-layer W8A32 Nemotron-H execution with Rayon parallelism (`27.1 tok/s` on 8 GB class GPUs)
- Exact BPE merges and unified multi-byte UTF-8 decoding
- HRM v8 damped gamma support (Post-Norm, `mean_gamma >= 0.0`, 8 inner steps `M=2`)
- `<think>` budget valve (`force_close_at` capped at 384 tokens for `max_tokens >= 192`) and `reasoning_content` SSE/JSON routing
- `loop_breaker_64` repetition circuit breaker
- Verified `77.30%` on the full 1,172-question ARC-Challenge benchmark at `27.1 tok/s` and `5/5` on 2M-token blind NIAH on 8 GB class GPUs
