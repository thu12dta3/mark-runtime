# Mark 30B Class Deployment Guide

This guide describes operational procedures for deploying 30B to 32B parameter models using Mark Runtime on consumer hardware with 8 GB to 16 GB VRAM.

## Hardware Profiles and Memory Allocations

| Target Hardware | VRAM | System RAM | Execution Strategy |
| :--- | :--- | :--- | :--- |
| Single GPU (Consumer) | 8 GB | 16 GB | Hybrid offload: active expert layers in VRAM, embeddings pinned to host RAM |
| Mid-Tier GPU | 12 GB - 16 GB | 16 GB - 32 GB | High-residency offload: full layer weights in VRAM, zero host swap |
| High-End / Multi-GPU | 24 GB+ | 32 GB+ | Complete VRAM residency with extended KV cache context window |
| CPU-Only / Fallback | N/A | 32 GB+ | AVX2 vectorized execution with multi-threaded matrix operations |

## Model Directory Structure

Mark Runtime scans the default application data directory for model weights and tokenizer configurations.

### Linux

```
~/.local/share/mark/
├── config.toml
├── keys.json
└── models/
    └── mark-30b/
        ├── model.safetensors (or *.gguf / *.mkbin)
        └── tokenizer.json
```

### Windows

```
%APPDATA%\mark\
├── config.toml
├── keys.json
└── models\
    └── mark-30b\
        ├── model.safetensors (or *.gguf / *.mkbin)
        └── tokenizer.json
```

### Portable Mode

Running `mark --portable` or placing a `mark_data` directory next to the binary redirects all storage to `./mark_data/`:
```
./
├── mark (or mark.exe)
└── mark_data/
    ├── config.toml
    ├── keys.json
    └── models/
```

## Step-by-Step Setup

### 1. Download Model Checkpoints

Download compatible model weights using the built-in pull tool:
```bash
mark pull --repo "organization/model-name" --dir models/mark-30b
```

Alternatively, copy existing local safetensors or GGUF files directly into the `models/` directory.

### 2. Verify Hardware Detection

Check that Mark Runtime detects your GPU driver and available memory:
```bash
mark status
```

Example status output:
```
Gateway Status: ONLINE
Bind: 127.0.0.1:8080
Active Backend: CUDA (NVIDIA GeForce RTX 2060 SUPER)
Total VRAM: 8192 MiB | Free VRAM: 7200 MiB
System Memory RSS: 480 MiB
Active Model: mark-30b
```

### 3. Launching the Engine

To start the engine in interactive mode with real-time telemetry:
```bash
mark
```

To run as a headless background daemon:
```bash
mark up
```

To stop the background daemon:
```bash
mark down
```

## Memory Management

Mark Runtime incorporates specific memory hygiene mechanisms designed for 16 GB system RAM environments:

1. Dynamic CPU Heap Eviction: Once layer weights are transferred to GPU VRAM, host heap allocations are cleared and trimmed (`malloc_trim` on Linux, `K32EmptyWorkingSet` on Windows). Process RSS remains compact.
2. Single Instance Lock: An atomic process lock prevents accidental concurrent daemon launches that would duplicate memory consumption.
3. Host Page Protection: Embedding tables retained in host RAM are mapped using non-dumpable memory flags to prevent unnecessary swapping and core dump exposure.

## Performance Tuning

Add these parameters to `config.toml` to optimize token throughput:

```toml
[engine]
# Select compute backend: "auto", "cuda", "vulkan", or "cpu"
backend = "auto"

# Maximum context token window
context_length = 4096

# Number of layers to offload to GPU VRAM (99 = all layers)
gpu_layers = 99

# Number of CPU worker threads for host-side layers
cpu_threads = 4

# Sampling configuration
temperature = 0.7
top_p = 0.9
repetition_penalty = 1.05

[server]
bind_address = "127.0.0.1"
port = 8080
keep_alive_timeout_seconds = 60
```

## Verifying Model Generation

Test the deployment using the local CLI test command:
```bash
mark curl "Summarize the key advantages of static typing."
```

Or execute an interactive chat session:
```bash
mark chat
```
