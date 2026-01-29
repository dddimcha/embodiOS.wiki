# EMBODIOS Console Commands

Complete reference for all console commands available in EMBODIOS.

## Quick Reference

| Command | Description |
|---------|-------------|
| `help` | Show basic commands |
| `help ai` | Show AI-specific commands |
| `help all` | Show all commands |
| `talk` | **Interactive chat mode** |
| `chat <msg>` | Single message chat |
| `perf` | Show chat performance stats |
| `status` | System and AI status |
| `benchmark` | Full inference benchmark |

---

## AI Chat Commands

### `talk` - Interactive Chat Mode ⭐

Enter a dedicated conversation session with the AI model.

```
> talk
 ╔════════════════════════════════════════╗
 ║         EMBODIOS Chat Mode             ║
 ╚════════════════════════════════════════╝

 Type your message and press Enter.
 Commands: 'exit' to leave, 'perf' for stats

 Loading model (468 MB)... done.
 Initializing tokenizer... done.
 Initializing inference engine... done.

 Ready! Start chatting.

You> Hello, how are you?

AI>  Hello! I'm doing well, thank you for asking. How can I help you today?

You> Tell me a story

AI>  Once upon a time in a magical forest, there lived a curious little fox...

You> perf
 [Session: 2 msgs, 45 tokens, 127 tok/s avg]

You> exit
 ────────────────────────────────────────
 Session ended.
 Messages: 2 | Tokens: 45 | Time: 354 ms
 ────────────────────────────────────────
```

**Features:**
- Auto-initializes model, tokenizer, and inference engine
- Continuous conversation loop
- Inline `perf` command for quick statistics
- Session summary on exit
- Exit with: `exit`, `quit`, `q`, or `/exit`

---

### `chat <message>` - Single Message

Send a single message and get a response. Ideal for scripting.

```
> chat Once upon a time
Loading model... OK
Initializing... OK

Once upon a time, in a land far away, there lived a young princess...
```

**Notes:**
- Auto-initializes on first use
- Clean output (just the response)
- Use `perf` afterwards to see timing

---

### `perf` - Performance Statistics

Display detailed timing information from chat sessions.

```
> perf
 ╔════════════════════════════════════════╗
 ║        Chat Performance Stats          ║
 ╚════════════════════════════════════════╝

 [Last Message]
   Prompt tokens:     5
   Generated tokens:  23
   Total time:        181 ms
   Throughput:        127 tok/s

 [Session Totals]
   Messages:          5
   Total tokens:      112
   Total time:        882 ms
   Avg throughput:    127 tok/s

 Tip: Run 'benchmark' for detailed timing breakdown.
```

---

### `benchmark` - Full Inference Benchmark

Run a comprehensive performance benchmark with detailed timing.

```
> benchmark
=== GGUF Inference Benchmark ===
Initializing REAL inference engine...
Loading embedded GGUF model (468 MB)...
GGUF model parsed successfully

[STREAM] Config: dim=576 hidden=1536 layers=30 heads=9 kv_heads=3
[STREAM] Parallel inference enabled with 4 threads

Running REAL inference (20 tokens)...

=== Benchmark Results ===
  Prompt: "Once upon a time"
  Tokens generated: 20
  Total time: 157 ms
  Throughput: 127 tok/s
  
  Prefill: 23 ms (4 tokens)
  Decode:  134 ms (20 tokens)
  Per-token avg: 6.7 ms
```

---

## System Status Commands

### `status` - System Overview

Show the current state of the AI subsystem and memory.

```
> status
 ╔════════════════════════════════════════╗
 ║           EMBODIOS Status              ║
 ╚════════════════════════════════════════╝

 [AI Model]
   Embedded Model:  Yes (468 MB)
   Model Loaded:    Yes
   Tokenizer:       Ready
   Inference:       Ready

 [Memory]
   Heap: 376 MB total, 45 MB used, 331 MB free

 Tip: AI ready! Try 'chat Hello, world!'
```

---

### `version` / `ver`

Show kernel version information.

```
> version
 EMBODIOS v0.1.0-native
 Build: Jan 29 2026 12:09:30
```

---

### `mem` - Memory Statistics

Show physical and heap memory usage.

```
> mem
PMM: 137592 pages free (537 MB)
Heap: 376 MB total, 45 MB used, 331 MB free
```

---

### `heap` - Heap Statistics

Show heap allocator details.

```
> heap
Heap: 376 MB total, 45 MB used, 331 MB free
```

---

## Model Management

### `models` - List Loaded Models

```
> models
=== Model Registry ===
Loaded models: 1
Active model: 0

[0] SmolLM-135M (active)
    Type: GGUF
    Params: 135M
    Memory: 468 MB
```

### `model` - Active Model Info

```
> model
Active model [0]: SmolLM-135M
  Architecture: llama
  Parameters: 135000000
  Version: 1.0
```

### `model load <name>` - Load Embedded Model

```
> model load tinystories
Model loaded successfully with ID 1
```

### `model switch <id>` - Switch Active Model

```
> model switch 1
Switched to model 1: TinyStories
```

### `model unload <id>` - Unload Model

```
> model unload 1
Model 1 unloaded
```

### `loadmodel` - Load from Disk

Load a GGUF model from VirtIO block device.

```
> loadmodel
Loading GGUF model from virtio-blk0...
Model loaded successfully!
```

---

## Hardware Commands

### `lspci` - List PCI Devices

```
> lspci
[PCI] Device list:
  00:00.0 Host bridge: Intel 440FX
  00:01.0 ISA bridge: Intel PIIX3
  00:02.0 VGA: QEMU VGA
  00:03.0 Network: VirtIO-Net
```

### `blkdevs` - List Block Devices

```
> blkdevs
=== Block Devices ===
  virtio-blk0: 1024 MB, 512-byte sectors
```

### `blkinfo` - Block Device Info

```
> blkinfo
VirtIO Block Device Info:
  Capacity: 2097152 sectors (1024 MB)
  Sector size: 512 bytes
  Features: 0x70000000
```

### `blkread <sector> [count]` - Read Sectors

```
> blkread 0 2
Reading 2 sectors from sector 0...
[Hex dump of sector data]
```

---

## Network Commands

### `net` / `netinfo` - Network Info

```
> net
=== Network Configuration ===
  IP:      10.0.2.15
  Netmask: 255.255.255.0
  Gateway: 10.0.2.2
  MAC:     52:54:00:12:34:56
```

### `nettest` - Network Self-Test

```
> nettest
Running network stack tests...
  ARP:  PASS
  ICMP: PASS
  TCP:  PASS
```

### `ping <ip>` - Ping Host

```
> ping 10.0.2.2
Pinging 10.0.2.2...
  [1] ICMP echo request sent
  [2] ICMP echo request sent
  [3] ICMP echo request sent
  [4] ICMP echo request sent
Done (use 'net' to see ICMP statistics)
```

---

## Testing Commands

### `memtest` - Memory Stress Test

```
> memtest
=== Memory Stress Test ===

[Test 1] Small allocations (64 bytes x 1000)...
  Allocated: 1000/1000
  Freed all. Heap: 376 MB total, 45 MB used

[Test 2] Medium allocations (4KB x 100)...
  Allocated: 100/100 (total 400 KB)
  Freed all.

[Test 3] Large allocation (64 MB)...
  SUCCESS: Allocated 64 MB
  Memory write/read: PASS
  Freed.

=== Memory Test Complete ===
```

### `dmatest` - DMA Subsystem Test

```
> dmatest
=== DMA Tests ===
  Coherent alloc: PASS
  Transfer test:  PASS
  Scatter-gather: PASS
```

### `pcitest` - PCI Subsystem Test

```
> pcitest
=== PCI Tests ===
  Config space read: PASS
  BAR mapping:       PASS
  MSI setup:         PASS
```

---

## Industrial Protocol Commands

### `deterministic` - Real-Time Mode

Control deterministic timing for industrial applications.

```
> deterministic status
Deterministic Mode Status:
==========================
Interrupt Disable:    DISABLED
Preallocate Buffers:  DISABLED
Max Latency Target:   0 us

Mode: INACTIVE

> deterministic on
Deterministic mode ENABLED
  - Interrupts will be disabled during inference
  - Buffers pre-allocated for fixed-time execution
  - Target max latency: 500 us (0.5 ms)

> deterministic off
Deterministic mode DISABLED
```

### `modbustest` - Modbus TCP Test

```
> modbustest
=== Modbus TCP Integration Test ===
Creating Modbus TCP server on port 502...
SUCCESS: Modbus TCP server started

Processing requests for 60 seconds...
...

=== Modbus Statistics ===
Requests received:    42
Responses sent:       42
Bytes sent:           1680
```

### `ethercattest` - EtherCAT Test

```
> ethercattest
=== EtherCAT Frame Processing Test ===
Creating EtherCAT slave (station address 1001)...
SUCCESS: EtherCAT slave initialized

=== Test 1: Broadcast Read (BRD) ===
  BRD processed successfully
...

=== EtherCAT Statistics ===
Frames processed:     10
Datagrams processed:  15
State transitions:    4
```

### `timingtest` - Timing Verification

```
> timingtest
=== Industrial Protocol Timing Verification ===

Part 1: Modbus TCP Response Time
  Average time: 0.023 ms
  Requirement:  < 100 ms
  Status:       ✓ PASSED (4347x faster)

Part 2: EtherCAT Frame Processing
  Average time: 12 µs
  Requirement:  < 1000 µs
  Status:       ✓ PASSED (83x faster)

✓ ALL TIMING REQUIREMENTS MET
```

---

## Advanced AI Commands

### `stream <prompt>` - Streaming Inference

Low-level streaming inference with debug output.

```
> stream Hello world
Tokenizing with BPE...
Tokenized: 3 tokens
Token IDs: 9707 1835 <eos>
Starting streaming inference...
Generation complete, generated=20

Generated 20 tokens:
Hello world! How are you today?...
```

### `gguf <prompt>` - GGUF Inference

```
> gguf Hello
Loading GGUF model...
GGUF model loaded
Tokenizing with BPE...
Starting inference...

Generated 20 tokens:
Hello! I'm happy to help...
```

### `bpeinit` - Initialize Tokenizer

```
> bpeinit
BPE tokenizer initialized successfully
```

### `bpetest` - Test Tokenizer

```
> bpetest
=== BPE Tokenizer Test ===
Input: "Hello, world!"
Tokens: [9707, 13, 1835, 0]
Decoded: "Hello, world!"
Test: PASS
```

### `streaminit` - Initialize Streaming Engine

```
> streaminit
Initializing streaming inference (on-the-fly dequant)...
Streaming inference engine initialized successfully
```

---

## Utility Commands

### `help` - Basic Help

```
> help
 ╔════════════════════════════════════════╗
 ║         EMBODIOS Commands              ║
 ╚════════════════════════════════════════╝

 [AI Chat]
   talk             Enter interactive chat mode
   chat <message>   Single message chat
   perf             Show last chat performance
   status           Show AI model status

 [System]
   mem              Show memory usage
   lspci            List PCI devices
   reboot           Reboot system

 Type 'help all' for advanced commands.
 Type 'help ai' for AI-specific commands.
```

### `clear` / `cls` - Clear Screen

Clears the terminal (uses ANSI escape codes).

### `reboot` - Reboot System

```
> reboot
Rebooting...
```

---

## Tips

1. **First time?** Just run `talk` - it handles everything automatically
2. **Want benchmarks?** Use `perf` after chatting, or `benchmark` for full analysis
3. **Performance issues?** Check `status` to verify everything is initialized
4. **Real-time needs?** Enable `deterministic on` for guaranteed timing
5. **Unknown command?** The shell suggests similar commands automatically

---

## See Also

- [[Getting-Started]] - Quick start guide
- [[Performance-Benchmarks]] - Detailed benchmark results
- [[Architecture-Overview]] - System architecture
- [[Hardware-Requirements]] - Supported hardware
