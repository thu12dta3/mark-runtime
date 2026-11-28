# Mark Runtime

Mark Runtime is a standalone, high-performance local inference engine and OpenAI-compatible API server for Linux and Windows. Built as a single self-contained executable with zero external runtime dependencies, it requires no Python environment, no PyTorch installation, and no standalone CUDA toolkit packages.

## Features

- Standalone Executable: Zero dependencies. No Python, Conda, or container runtime required.
- Hardware Acceleration: Direct driver dispatch via NVIDIA CUDA Driver API (PTX), Vulkan 1.2+, and optimized AVX2 CPU fallback.
- OpenAI-Compatible HTTP Server: Full implementation of `/v1/chat/completions` and `/v1/models` with streaming Server-Sent Events (SSE), reasoning tokens (`<think>` blocks), and structured tool calls.
- Interactive Cockpit TUI: Terminal interface featuring live generation telemetry, token latency graphs, and an interactive configuration center.
- Security and Access Control: Argon2id cryptographic password hashing, ephemeral loopback IPC authentication, and prompt injection defense filters.
- Daemon Supervision: Background service governor with automatic restart watchdog (systemd user unit on Linux, Task Scheduler on Windows).

## Supported Platforms

| Platform | Architecture | Binary | Requirements |
| :--- | :--- | :--- | :--- |
| Linux | x86_64 | `bin/mark-linux-x86_64` | glibc 2.28+, Linux kernel 4.4+ |
| Windows | x86_64 | `bin/mark-windows-x86_64.exe` | Windows 10 / Windows 11 / Windows Server 2019+ |

## Installation and Quick Start

### Linux

1. Download the executable from the `bin/` directory or GitHub Releases:
   ```bash
   curl -L -o mark https://github.com/thu12dta3/mark-runtime/raw/main/bin/mark-linux-x86_64
   chmod +x mark
   sudo mv mark /usr/local/bin/
   ```

2. Start the interactive cockpit:
   ```bash
   mark
   ```

3. Or run as a background service:
   ```bash
   mark up
   ```

### Windows

1. Download `bin/mark-windows-x86_64.exe` from GitHub Releases or the repository.
2. Place the executable in your PATH or target folder.
3. Launch from PowerShell or Command Prompt:
   ```powershell
   .\mark-windows-x86_64.exe
   ```

## CLI Reference

```
Usage: mark [COMMAND] [OPTIONS]

Commands:
  up          Start background daemon service
  down        Stop background daemon service
  status      Display gateway status and engine telemetry
  key         Manage API keys (create, list, revoke, prune)
  curl        Send a test prompt to the local gateway
  chat        Launch interactive command-line chat session
  service     Install or remove always-on system service
  config      Inspect and manage configuration parameters
  pull        Download supported model weights from remote storage
```

### Managing API Keys

Generate an authenticated API key:
```bash
mark key create my-app
```
Output:
```
Key created successfully:
Name: my-app
Token: sk-mark-[YOUR_SECRET_KEY]
Store this key safely. The secret is not recoverable.
```

List existing key identifiers:
```bash
mark key list
```

Revoke a key by prefix:
```bash
mark key revoke sk-mark-xxxx
```

## API Integration

The local server listens on `http://127.0.0.1:8080` by default.

### cURL

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-mark-YOUR_KEY" \
  -d '{
    "model": "mark-default",
    "messages": [
      {"role": "user", "content": "Explain binary search in Rust."}
    ],
    "temperature": 0.7,
    "stream": false
  }'
```

### Python (OpenAI SDK)

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="sk-mark-YOUR_KEY",
)

response = client.chat.completions.create(
    model="mark-default",
    messages=[
        {"role": "user", "content": "Write a fast matrix multiplication function."}
    ],
    stream=True,
)

for chunk in response:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
print()
```

## Configuration

Configuration is stored in `config.toml` inside the user data directory:
- Linux: `~/.local/share/mark/config.toml`
- Windows: `%APPDATA%\mark\config.toml`

Example configuration:
```toml
[server]
bind_address = "127.0.0.1"
port = 8080
threads = 4
max_payload_bytes = 10485760

[engine]
backend = "auto"
context_length = 4096
gpu_layers = 99
temperature = 0.7

[watchdog]
enabled = true
poll_interval_seconds = 15
```

## Integrity and Verification

Verify binary checksums against `SHA256SUMS.txt`:
```bash
sha256sum -c SHA256SUMS.txt
```

## License and Terms

Usage of this binary distribution is subject to the terms in [TERMS_OF_USE.md](TERMS_OF_USE.md).