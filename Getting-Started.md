# Getting Started with EMBODIOS

Welcome to EMBODIOS - the world's first bare-metal AI operating system. This guide will help you build and run EMBODIOS with AI inference.

## Prerequisites

### For Building
- **Linux or macOS** (with cross-compiler)
- **x86_64-elf-gcc** cross-compiler
- **QEMU** for testing
- **4GB+ RAM** on build machine

### Install Build Tools

**macOS:**
```bash
brew install x86_64-elf-gcc qemu
```

**Ubuntu/Debian:**
```bash
sudo apt install build-essential qemu-system-x86 nasm
# Cross-compiler: download from https://wiki.osdev.org/GCC_Cross-Compiler
```

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/dddimcha/embodiOS.git
cd embodiOS
```

### 2. Get a Model

Download a GGUF model (or use the included ones):

```bash
# SmolLM-135M (smallest, ~469MB) - good for testing
# TinyLlama (638MB) - better quality
# Already in models/ directory if you cloned with submodules
ls models/
```

### 3. Build the Kernel

```bash
cd kernel

# Build with embedded model
make GGUF_MODEL=../models/smollm-135m.gguf

# Or use TinyLlama for better output
make GGUF_MODEL=../models/tinyllama.gguf
```

### 4. Run in QEMU

```bash
qemu-system-x86_64 \
  -kernel embodios.elf \
  -m 1024M \
  -serial mon:stdio \
  -nographic
```

### 5. Interact with EMBODIOS

Once booted, you'll see:
```
EMBODIOS Ready (polling mode - no interrupts).
Type 'help' for available commands.

> 
```

Try these commands:
```bash
> help              # Show all commands
> chat Hello!       # Chat with AI (auto-loads model)
> benchmark         # Run inference benchmark
> mem               # Show memory stats
```

## Building a Bootable ISO

For real hardware or USB boot:

```bash
# Install ISO tools
# macOS: brew install grub xorriso
# Linux: apt install grub-pc-bin xorriso

# Build ISO with model
./scripts/create_iso.sh -m models/tinyllama.gguf

# Test ISO in QEMU
qemu-system-x86_64 -cdrom build/embodios.iso -m 1024M -serial stdio

# Write to USB (Linux)
sudo dd if=build/embodios.iso of=/dev/sdX bs=4M status=progress
```

## Shell Commands Reference

### AI Commands
| Command | Description |
|---------|-------------|
| `chat <message>` | Chat with AI (auto-initializes model, tokenizer, inference) |
| `benchmark` | Run inference benchmark with timing |
| `bpeinit` | Manually initialize BPE tokenizer |
| `streaminit` | Manually initialize streaming inference |

### System Commands
| Command | Description |
|---------|-------------|
| `help` | Show basic commands |
| `help advanced` | Show all commands |
| `mem` | Show memory statistics |
| `heap` | Show heap statistics |
| `memtest` | Run memory stress test |

### Hardware Commands
| Command | Description |
|---------|-------------|
| `lspci` | List PCI devices |
| `blkdevs` | List block devices |
| `netinfo` | Show network info |

## Example Session

```
EMBODIOS> chat Once upon a time
Loading model...
GGUF model parsed successfully
[STREAM] Config: dim=896 hidden=4864 layers=24 heads=14 kv_heads=2
[STREAM] Parallel inference enabled with 4 threads

You: Once upon a time
AI: in a magical kingdom, there lived a young princess named Aurora...

EMBODIOS> benchmark
=== GGUF Inference Benchmark ===
Prompt: "Once upon a time"
Max tokens: 20
...
Throughput: 85 tok/s
```

## Troubleshooting

### Build Fails: "x86_64-elf-gcc not found"
Install the cross-compiler:
```bash
# macOS
brew install x86_64-elf-gcc

# Linux - build from source or use package manager
```

### QEMU: "could not connect serial device"
Use `-serial mon:stdio` instead of `-serial stdio`

### Model Too Large
Use a smaller model:
- SmolLM-135M (469MB) - fastest
- TinyLlama (638MB) - good balance
- Don't embed Phi-2 (1.7GB) unless you have lots of RAM

### Inference Very Slow in QEMU
This is normal - QEMU is emulating x86_64 (especially slow on ARM Macs). 
Real performance comes from native hardware. Expect:
- QEMU: ~1-5 tok/s
- Native x86_64: ~85-120 tok/s

## Hardware Requirements

### Minimum
- x86_64 CPU with SSE2
- 512 MB RAM
- USB boot support

### Recommended
- x86_64 CPU with AVX2
- 2+ GB RAM
- NVMe SSD for model storage

### Tested Hardware
- Intel NUC (various generations)
- QEMU x86_64 emulation
- VirtualBox (limited)

## Next Steps

- [[Current-State-Analysis]] - See project status
- [[Architecture-Overview]] - Understand the design
- [[Performance-Benchmarks]] - Benchmark results
- [[Hardware-Requirements]] - Full hardware details
- [[API-Reference]] - Kernel APIs

## Getting Help

- **GitHub Issues:** [dddimcha/embodiOS/issues](https://github.com/dddimcha/embodiOS/issues)
- **Discord:** [discord.gg/xRsYfcdP](https://discord.gg/xRsYfcdP)
- **Wiki:** You're here!

---

**Welcome to bare-metal AI!** 🚀
