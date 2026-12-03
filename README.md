# mark-runtime

Standalone, single-binary Rust inference runtime and OpenAI-compatible local gateway (`mark`) by `thu12dta3`.

## Installation

Download the binary for your platform from the [Releases](https://github.com/thu12dta3/mark-runtime/releases) page and verify its SHA-256 checksum against `SHA256SUMS.txt`:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
chmod +x mark-linux-x86_64
sudo mv mark-linux-x86_64 /usr/local/bin/mark
On Windows, rename mark-windows-x86_64.exe to mark.exe and place it in a directory on your PATH.
Quickstart
Bash
mark                                        # Interactive TUI cockpit
mark pull --repo <owner/model-repo> --dir ./models
mark key new --name default                 # Generate API key (sk-mark-...)
mark up --port 8931                         # Start OpenAI-compatible HTTP/SSE gateway
mark service install                        # Always-on service (systemd / Task Scheduler)
Hardware Support
NVIDIA GPUs: Full CUDA PTX JIT backend (sm_61, sm_75 and newer) — all 52 layers (1-bit W1A4 MoE, INT8 W8A32 Highway, Mamba-2 SSM scan, NoPE GQA Attention, FP32 Router, and HRM FP16) execute directly on GPU VRAM.
AMD GPUs: Vulkan 1.3 SPIR-V backend (Polaris / RDNA, zero-ROCm).
Intel Arc / CPU: Vulkan 1.3 SPIR-V and CPU SIMD (AVX-512 / AVX2+FMA+POPCNT / portable scalar).
Release v2.1.1 Highlights
6 New CUDA PTX GPU Kernels: Moved Mamba-2 (conv1d + SSM scan + gated RMSNorm), NoPE GQA Attention (KV append + 8K-window Online-Softmax SDPA), and MoE FP32 Router from CPU Rayon loops into GPU VRAM (~40 tok/s on 8 GB class GPUs, near-idle CPU even at long context).
VRAM-Synced 2-Slot Prefix Cache: Caches shared system/tools anchor and rolling multi-turn prefixes to cut follow-up agent turn latency from minutes to seconds.
Full OpenAI / Agent Tool-Calling Support: tools, tool_choice, stream_options, stop, top_p, content: null | string | parts[], role: "tool", OPTIONS CORS, streaming SSE delta.tool_calls + finish_reason, : keep-alive during prefill, and 2,097,152 (2M) context_length advertised on /v1/models.
Zero-Alloc Scratch Buffers & Leak-Hardened Binaries: Reusable activation buffers in MarkInferenceCore, XOR-vaulted PTX modules, and --remap-path-prefix stripped builds.
