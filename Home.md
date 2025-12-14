# EMBODIOS Wiki

> **Bare-Metal AI Operating System**     
> **Current Status:** 40% complete after 5 months     
> **Last Updated:** 14 December 2025     

---

## Welcome

EMBODIOS is the world's first **bare-metal AI operating system** - where the AI model runs directly on hardware without a traditional OS layer. No userspace. No OS overhead. Just transformers and hardware.

**What started as a Friday night experiment** has evolved into a production roadmap demonstrating that kernel-space AI inference is not only possible, but offers significant advantages for specific use cases.

---

## Project Status

| Component | Status | Completion |
|-----------|--------|------------|
| **Kernel Foundation** | Memory management, boot process, I/O | 80% |
| **AI Runtime** | TinyStories POC, basic inference | 30% |
| **Drivers** | Empty (needs PCI, VirtIO, NVMe) | 0% |
| **Performance** | Needs 5x improvement for v1.0 | 20% |
| **Overall** | Foundation complete, features needed | 40% |

---

## Wiki Navigation

**Overview & Planning:**
- [Executive Summary](executive-summary) - Vision, targets, and roadmap overview
- [Current State Analysis](current-state) - Detailed status, what works, what's missing
- [Development Roadmap](roadmap) - Three-phase plan to v1.0

**Architecture & Strategy:**
- [Three Strategic Pillars](three-pillars) - Core development tracks
- [Pillar 1: Ollama GGUF Integration](ollama-gguf) - Industry-standard model support
- [Pillar 2: Linux Driver Compatibility](linux-drivers) - Reuse existing drivers
- [Pillar 3: Performance Optimization](performance-architecture) - 85+ tokens/sec target

**Integration Guides:**
- [llama.cpp Integration Roadmap](llamacpp-integration) - Core transformer implementation
- [EMBODIOS exo Integration Architecture](exo-integration) - Distributed inference (post-v1.0)

---

## v1.0 Goals

**Functionality:**
- Load TinyLlama-1.1B Q4_K_M from disk using GGUF format
- Generate coherent text (10+ tokens)
- Switch between models dynamically
- Boot on real hardware (Intel NUC)

**Performance:**
- 85+ tokens/sec inference (match/exceed llama.cpp)
- <20ms first token latency
- ±0.5ms latency jitter (10x better than userspace)
- <1 second boot time

**Deliverables:**
- Production ISO with manifest system
- Complete documentation
- Example models included
- Works in QEMU and real hardware

---

## Performance Targets

| Metric | llama.cpp | EMBODIOS v1.0 | Improvement |
|--------|-----------|---------------|-------------|
| **Speed** | 83-86 tok/s | 85-95 tok/s | 0-15% faster |
| **Memory** | 160 MB | 120 MB | **25% less** |
| **Latency** | ±5-10ms | ±0.5ms | **10x better** |
| **Boot** | N/A | <1 sec | **Instant** |
| **First token** | ~50ms | <20ms | 2.5x faster |

---

## Technology Stack

**Core Technologies:**
- **Kernel:** x86_64 and ARM64 multiboot2
- **AI Format:** GGUF (Ollama-compatible)
- **Reference:** llama.cpp (transformer implementation)
- **Drivers:** Linux compatibility layer
- **Optimization:** SIMD (SSE2, AVX2), fixed-point math

**Development Tools:**
- GRUB 2.x (bootloader)
- QEMU (testing)
- GCC/Clang (compilation)
- Docker (reproducible builds)

---

## Key Design Principles

1. **No Userspace:** AI model runs in kernel mode with direct hardware access
2. **Zero-Copy:** Identity-mapped memory eliminates DMA overhead
3. **Reuse, Don't Rewrite:** Linux driver compatibility layer
4. **Industry Standard:** GGUF format for Ollama ecosystem compatibility
5. **Performance First:** SIMD throughout, cache-optimized data structures

---

## Development Phases

**Phase 1: Foundation**
- GGUF parser with metadata extraction
- Core Linux compatibility shim
- Quick performance wins (KV cache, pre-computed embeddings)

**Phase 2: Drivers & Models**
- Multi-model support (load/switch/unload)
- VirtIO drivers (net, block)
- Minimal TCP/IP stack
- 50+ tokens/sec achieved

**Phase 3: Performance & Polish**
- NVMe driver for real hardware
- SIMD kernels (SSE2 → AVX2)
- 85+ tokens/sec validation
- Production ISO and documentation

See [Development Roadmap](roadmap) for complete breakdown.

---

## Contributing

**Choose Your Pillar:**
- **Kernel hacker?** → [Linux Driver Compatibility](linux-drivers)
- **AI researcher?** → [Ollama/GGUF Integration](ollama-gguf)
- **Performance engineer?** → [Performance Optimization](performance-architecture)

**Getting Started:**
1. Read the [Executive Summary](executive-summary)
2. Check [Current State](current-state) for what's done
3. Review [Three Pillars](three-pillars) strategy
4. Pick a task from [Roadmap](roadmap)

---

## Quick Links

- **GitHub:** [EMBODIOS Repository](https://github.com/your-repo/embodios)
- **Models:** GGUF format from Hugging Face/Ollama
- **Reference:** [llama.cpp](https://github.com/ggerganov/llama.cpp)
- **Testing:** QEMU x86_64 and ARM64

---

## Why This Matters

**Kernel-space AI enables:**
- **Ultra-low latency:** 10x better consistency for real-time AI
- **Minimal footprint:** 25% less memory for edge/embedded devices
- **Direct hardware access:** No syscall overhead, zero-copy DMA
- **Security:** Model isolation at kernel level

What started as "that's crazy" is now a production roadmap.

**This underground, cyberpunk project is looking for contributors.**

---

**Last Updated:** 14 December 2025     
**Project Status:** 40% complete, foundation solid, features in development     
**Next Milestone:** GGUF parser + PCI enumeration + 2x performance improvement     
