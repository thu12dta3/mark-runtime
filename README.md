# mark-runtime

Standalone, single-binary Rust inference engine and OpenAI-compatible local API server (`mark`) by `thu12dta3`.

No Python. No CUDA Toolkit. No ROCm. No Docker. Download one file, point it at a model folder, and run.

---

## Requirements

- **OS:** 64-bit Windows (10/11) or 64-bit Linux (x86_64).
- **GPU (Recommended):** Any 6-8 GB+ VRAM GPU with standard graphics drivers installed:
  - **NVIDIA (Tested & Verified):** GTX 1060 6GB+ / Pascal (`sm_61`), Turing (`sm_75`), Ampere, Ada, Hopper, Blackwell via CUDA PTX JIT.
  - **AMD & Intel (Experimental / Untested):** Vulkan 1.3 SPIR-V support is included in the binary (zero ROCm needed), **but `mark-runtime` has NOT been tested on physical AMD or Intel GPUs yet.** It may have bugs or fail to initialize on AMD/Intel hardware; if it does, use `--backend cpu` and feel free to report your GPU model and logs in Issues.
  - **CPU Fallback:** x86_64 SIMD (AVX-512 / AVX2 / portable scalar).
- **Disk Space:** ~6.5 GB free for 30B 1-bit hybrid model weights.
- **System RAM:** 8 GB minimum (16 GB recommended). Host RAM drops to ~1.25 GB after weights finish loading into GPU VRAM.

---

## Step 1: Download the Binary

Go to the [Releases](https://github.com/thu12dta3/mark-runtime/releases) page and download **only** the file for your operating system (plus `SHA256SUMS.txt` if you want to verify integrity).

### Windows Setup

1. Create a simple folder, for example: `C:\mark`
2. Move `mark-windows-x86_64.exe` into `C:\mark` and rename it to `mark.exe`.
3. Open `C:\mark` in File Explorer, click the address bar at the top, type `powershell`, and press **Enter**.
4. Test that it runs:

```powershell
.\mark.exe --version
```

You should see `mark 2.1.1`.

*(Note: If Windows SmartScreen displays "Windows protected your PC", click **More info** and then **Run anyway** because the binary is unsigned.)*

Optional checksum check on Windows:

```powershell
certutil -hashfile mark.exe SHA256
```

Compare the output against `mark-windows-x86_64.exe` inside `SHA256SUMS.txt`.

### Linux Setup

Open your terminal in the folder where you downloaded `mark-linux-x86_64` and run:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
chmod +x mark-linux-x86_64
sudo mv mark-linux-x86_64 /usr/local/bin/mark
mark --version
```

You should see `mark 2.1.1`.

*(If you do not have `sudo`, move it to `~/.local/bin/mark` instead and make sure `~/.local/bin` is in your `PATH`.)*

---

## Step 2: Download Model Weights

Run `mark pull` to download a compatible model repository from Hugging Face into a local folder:

**Linux:**
```bash
mark pull --repo <owner/model-repo> --dir ./model
```

**Windows (PowerShell inside `C:\mark`):**
```powershell
.\mark.exe pull --repo <owner/model-repo> --dir .\model
```

- If the repository is **private**, add your Hugging Face token:
  ```bash
  mark pull --repo <owner/model-repo> --dir ./model --token hf_YOUR_TOKEN_HERE
  ```
- If you **already downloaded** the model files manually, skip this step. Just make sure you know the exact folder path containing `tokenizer.json` and the `.safetensors` files.

---

## Step 3: Create an API Key

Before starting the API server, create an API key.

**Linux:**
```bash
mark key new --name default
```

**Windows:**
```powershell
.\mark.exe key new --name default
```

**IMPORTANT: COPY THE FULL KEY IMMEDIATELY.**
- The full key starts with `sk-mark-` and is **45+ characters long**.
- For security, keys are hashed with Argon2id and the full key is shown **only once** at creation time.
- Do **NOT** copy the short 16-character prefix shown later in `mark key list`. Using the short prefix will fail with `401 Unauthorized`.
- If you lose the full key, simply generate a new one with `mark key new --name mykey2`.

Key management commands:
```bash
mark key list
mark key revoke --id <key_id>
mark key delete --id <key_id>
```

---

## Step 4: Start the Engine

You have two ways to run `mark`:

### Option A: Interactive Terminal Menu (Easiest)

Just run:

**Linux:**
```bash
mark
```

**Windows:**
```powershell
.\mark.exe
```

This opens the built-in terminal cockpit (TUI) where you can set your model directory, toggle GPU backend and HRM mode, start/stop the gateway, chat directly, and watch live VRAM/speed telemetry.

### Option B: Command-Line Server Mode (Recommended for Apps & Agents)

Start the local OpenAI-compatible server on port `8931`:

**Linux:**
```bash
mark up --port 8931 --model-dir ./model
```

**Windows:**
```powershell
.\mark.exe up --port 8931 --model-dir .\model
```

Wait 10 to 30 seconds on first start while the model uploads into GPU VRAM.

Open a **second terminal window** to check if it is ready:

```bash
mark status
```

When `Status: ONLINE (ok)` appears, the server is ready.

- To chat directly from the terminal:
  ```bash
  mark chat
  ```
- To stop the server cleanly and free GPU VRAM:
  ```bash
  mark down
  ```

---

## Step 5: Test the API Before Connecting Other Apps

Replace `sk-mark-YOUR_FULL_KEY_HERE` with the full 45+ character key from Step 3.

**1. Health check (no key required):**
```bash
curl http://127.0.0.1:8931/health
```

**2. List loaded model:**
```bash
curl http://127.0.0.1:8931/v1/models \
  -H "Authorization: Bearer sk-mark-YOUR_FULL_KEY_HERE"
```

**3. Send a test chat message:**
```bash
curl http://127.0.0.1:8931/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-mark-YOUR_FULL_KEY_HERE" \
  -d '{
    "model": "Mark-Super-30B-HRM",
    "messages": [{"role": "user", "content": "Reply with only: OK"}],
    "max_tokens": 64
  }'
```

If this returns a JSON response with `"OK"`, your server is 100% working.

---

## Step 6: Connect External Apps, IDEs, and Coding Agents

`mark` exposes a standard OpenAI-compatible API supporting streaming SSE, `reasoning_content` (`<think>` separation), OpenAI `tools` / `tool_calls` (with automatic JSON repair), `role: "tool"`, CORS preflight (`OPTIONS`), VRAM-synced 2-slot Prefix Caching, and up to `2,097,152` (2M) advertised context length.

In any compatible client (Open WebUI, Cline, Roo Code, Continue, Hermes Agent, SillyTavern, custom scripts), enter these exact values:

| Field | Value |
| :--- | :--- |
| **Provider / API Format** | `OpenAI Compatible` / `Custom` |
| **Base URL** | `http://127.0.0.1:8931/v1` |
| **API Key** | Your full 45+ char `sk-mark-...` key from Step 3 |
| **Model ID** | `Mark-Super-30B-HRM` (or the ID returned by `/v1/models`) |

*(Note: If your client appends `/v1` automatically, set the URL to `http://127.0.0.1:8931` instead.)*

---

## Useful Modes & Options

### Force a Specific Compute Backend
By default `--backend auto` picks CUDA on NVIDIA and Vulkan on AMD/Intel. You can override it manually:
```bash
mark up --port 8931 --model-dir ./model --backend cuda     # NVIDIA CUDA PTX (tested & verified)
mark up --port 8931 --model-dir ./model --backend vulkan   # AMD / Intel Vulkan 1.3 (experimental, NOT tested on AMD/Intel hardware)
mark up --port 8931 --model-dir ./model --backend cpu      # CPU SIMD fallback
```

### Portable Mode (External Drive / USB)
Store configuration, keys, and lockfiles in `./mark_data` right next to the executable instead of your user profile folder:
```bash
mark --portable up --port 8931 --model-dir ./model
```

### Access From Other Devices on Your Wi-Fi / LAN
By default, `mark` listens only on `127.0.0.1` (your own PC). To allow phones or other PCs on your local network to connect (still protected by your `sk-mark-...` Argon2id API key):
```bash
mark up --port 8931 --model-dir ./model --lan
```

### Auto-Start on Boot (Background Service)
Install `mark` as a background user service (`systemd` on Linux, Task Scheduler on Windows):
```bash
mark service install --port 8931 --model-dir /absolute/path/to/model
```

To remove the background service:
```bash
mark service uninstall
```

### Configuration File (`config.toml`)
Settings (temperature, top_p, repetition_penalty, HRM mode, context window) are saved in:
- **Linux:** `~/.local/share/mark/config.toml`
- **Windows:** `%APPDATA%\mark\config.toml`
- **Portable mode:** `./mark_data/config.toml`

Recommended sampling values for 1-bit hybrid models:
```toml
temperature = 0.20
top_p = 0.70
repetition_penalty = 1.03
```
Changes in `config.toml` take effect on the next request without restarting the server.

---

## Troubleshooting

### `401 Unauthorized: Invalid or revoked API key`
- You likely copied the short 16-character key prefix from `mark key list` instead of the full 45+ character key.
- Fix: Run `mark key new --name fresh` and copy the entire `sk-mark-...` string printed immediately.

### `429 Too Many Requests: IP temporarily locked out`
- Sending multiple requests with an invalid API key triggers automatic brute-force lockout.
- Fix: Wait for the cooldown timer shown in the error message (or run `mark down` and `mark up`), then send the full valid API key.

### `Path "..." is neither file nor directory` or Missing Weights Error
- `--model-dir` must point to the exact folder containing `tokenizer.json` and the `.safetensors` files, not a parent directory.
- If your folder path contains spaces, wrap it in quotes: `--model-dir "/path/with spaces/model"`

### `Port 8931 already in use` or Server Stuck
- Another instance of `mark` is already running in the background.
- Fix: Run `mark down` first, wait 2 seconds, and run `mark up` again (or pick another port with `--port 8932`).

### Crashes or Issues on AMD / Intel GPUs
- The Vulkan backend has **not** been tested on physical AMD or Intel hardware yet.
- Fix: Make sure your Vulkan drivers are up to date, try `--backend vulkan`, and if it fails or produces broken output, fall back to `--backend cpu` and open an Issue with your GPU model and terminal output.

### Slow Speed / Running on CPU Instead of GPU (NVIDIA)
- Verify your NVIDIA graphics driver is up to date.
- Start explicitly with `--backend cuda`.
- Check `mark status` and `nvidia-smi` to confirm weights are loaded on the GPU.

### Strange or Invented Words in Output
- 1-bit models are sensitive to high sampling temperatures (`0.70+` with `top_p = 0.96`).
- Fix: Lower `temperature` to `0.10 - 0.30` and `top_p` to `0.45 - 0.75` inside `config.toml`.

### `curl` Works, But My Client App Falls Back to Another Provider
- Check that your client's provider type is set to `custom` / `OpenAI Compatible` (not an unknown provider name), that `base_url` is `http://127.0.0.1:8931/v1`, and that automatic cloud fallback providers are disabled in your client settings.

---

## Release v2.1.1 Summary

- Full NVIDIA GPU offload via 6 CUDA PTX kernels (Mamba-2 conv1d/SSM/gated RMSNorm, NoPE GQA Attention KV + 8K-window Online-Softmax SDPA, and FP32 MoE Router) reaching `~40 tok/s` on 8 GB class GPUs with minimal CPU usage.
- VRAM-synced 2-slot Prefix Cache for fast multi-turn agent loops.
- Full OpenAI agent/tool-calling compatibility (`tools`, `tool_calls`, `role: "tool"`, `content: null | string | parts[]`, streaming SSE `delta.tool_calls`, CORS `OPTIONS`, and `2,097,152` context advertised on `/v1/models`).
- Zero-allocation scratch buffers, exact BPE merges with unified UTF-8 decoding, and leak-audited stripped binaries for Linux x86_64 and Windows x64.
