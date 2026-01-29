# Contributing to EMBODIOS

Welcome! EMBODIOS is an open-source bare-metal AI operating system, and we appreciate contributions of all kinds.

## Quick Links

- [GitHub Repository](https://github.com/dddimcha/embodiOS)
- [Issues](https://github.com/dddimcha/embodiOS/issues)
- [Discord Community](https://discord.gg/xRsYfcdP)
- [Wiki Documentation](https://github.com/dddimcha/embodiOS/wiki)

---

## Getting Started

### 1. Fork and Clone

```bash
# Fork on GitHub, then:
git clone --recurse-submodules https://github.com/YOUR_USERNAME/embodiOS.git
cd embodiOS
```

### 2. Set Up Development Environment

**Prerequisites:**
- Linux or macOS (with cross-compiler)
- x86_64-elf-gcc cross-compiler
- QEMU for testing
- 4GB+ RAM

**macOS:**
```bash
brew install x86_64-elf-gcc qemu
```

**Ubuntu/Debian:**
```bash
sudo apt install build-essential qemu-system-x86 nasm
```

### 3. Build and Test

```bash
cd kernel
make GGUF_MODEL=../models/smollm-135m.gguf

# Run in QEMU
qemu-system-x86_64 -kernel embodios.elf -m 1024M -serial stdio -nographic

# Run tests
make test
```

---

## Choose Your Pillar

EMBODIOS development is organized into three strategic pillars:

### 🤖 Pillar 1: AI Runtime
*For AI researchers and ML engineers*

- GGUF model loading and parsing
- BPE tokenization
- Transformer inference optimization
- Quantization support (Q4_K, Q5_K, Q6_K, Q8_0)

**Getting Started:** [[Pillar-1:-Ollama-GGUF-Integration]]

### 🔧 Pillar 2: Linux Driver Compatibility
*For kernel hackers and systems programmers*

- Linux driver compatibility shim
- VirtIO drivers (block, network)
- NVMe driver
- PCI subsystem

**Getting Started:** [[Pillar-2:-Linux-Driver-Compatibility]]

### ⚡ Pillar 3: Performance Optimization
*For performance engineers*

- SIMD acceleration (SSE2, AVX2, NEON)
- Memory optimization
- Parallel inference
- Cache optimization

**Getting Started:** [[Pillar-3:-Performance-Optimization]]

---

## Code Style

### C Code (Kernel)

```c
/* EMBODIOS uses Linux kernel style with some modifications */

/* Function comments use this style */
int example_function(int param)
{
    /* Local variables at top of block */
    int result = 0;
    
    /* 4-space indentation */
    if (param > 0) {
        result = param * 2;
    }
    
    return result;
}

/* Struct definitions */
typedef struct {
    uint32_t field1;
    uint32_t field2;
} example_struct_t;

/* Constants use UPPER_CASE */
#define MAX_BUFFER_SIZE 4096

/* Use explicit types from <embodios/types.h> */
uint32_t value;    /* Not: unsigned int */
size_t length;     /* For sizes */
uintptr_t addr;    /* For addresses */
```

### Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| Functions | `snake_case` | `streaming_inference_init()` |
| Types | `snake_case_t` | `chat_perf_t` |
| Constants | `UPPER_CASE` | `MAX_TOKENS` |
| Globals | `g_` prefix | `g_chat_perf` |
| Statics | `s_` prefix (optional) | `s_initialized` |

### File Organization

```
kernel/
├── ai/                 # AI runtime
│   ├── streaming_inference.c
│   ├── bpe_tokenizer.c
│   └── gguf_parser.c
├── core/               # Core kernel
│   ├── kernel.c
│   ├── console.c
│   └── stubs.c        # Command processor
├── drivers/            # Hardware drivers
├── mm/                 # Memory management
├── net/                # Network stack
└── include/            # Headers
    └── embodios/       # Public headers
```

---

## Pull Request Process

### 1. Create a Branch

```bash
git checkout -b feature/my-feature
# or
git checkout -b fix/bug-description
```

### 2. Make Changes

- Keep commits focused and atomic
- Write clear commit messages
- Add tests if applicable
- Update documentation

### 3. Commit Message Format

```
<type>: <short description>

<longer description if needed>

<references to issues>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `perf:` Performance improvement
- `docs:` Documentation
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance

**Example:**
```
feat: Add interactive chat mode with performance tracking

- New 'talk' command for dedicated chat sessions
- New 'perf' command for timing statistics
- Session-level token counting and throughput

Closes #141
```

### 4. Push and Create PR

```bash
git push origin feature/my-feature
```

Then create a Pull Request on GitHub with:
- Clear title describing the change
- Description of what/why/how
- Link to related issues
- Screenshots if UI changes

### 5. CI Checks

PRs must pass these checks:
- **kernel-lint** - Code style
- **kernel-docs** - Documentation builds
- **kernel-security** - Security scan
- **kernel-benchmark** - Performance regression check

### 6. Review Process

- PRs require at least one approval
- Address review feedback
- Squash commits if requested
- Maintainer will merge when ready

---

## Testing

### Unit Tests

```bash
cd kernel
make test                    # Run all tests
make test TESTNAME=pmm      # Run specific test
```

### Manual Testing

```bash
# Boot and test interactively
qemu-system-x86_64 -kernel embodios.elf -m 1024M -serial stdio -nographic

# Test commands
> talk           # Test chat
> benchmark      # Test performance
> memtest        # Test memory
```

### Stability Tests

```bash
# 1-hour stability test
./scripts/run_kernel_tests.sh stability_1h

# Long-running test
./scripts/run_kernel_tests.sh stability_72h
```

---

## Documentation

### Wiki Updates

The wiki is a separate repository:
```bash
cd embodiOS.wiki
git pull
# Make changes
git add -A && git commit -m "docs: Update X" && git push
```

### README Updates

README changes go through normal PR process.

### Code Comments

- Use `/* */` for multi-line comments
- Document public APIs in headers
- Add `@param` and `@return` for complex functions

```c
/**
 * streaming_inference_generate - Generate tokens from prompt
 * @prompt_tokens: Input token array
 * @prompt_len: Number of prompt tokens
 * @output_tokens: Output token buffer
 * @max_output: Maximum tokens to generate
 *
 * Returns: Number of tokens generated, or negative on error
 */
int streaming_inference_generate(const int* prompt_tokens, int prompt_len,
                                  int* output_tokens, int max_output);
```

---

## Good First Issues

Look for issues labeled:
- `good first issue` - Beginner-friendly
- `help wanted` - We need help!
- `documentation` - Docs improvements

[Browse Good First Issues](https://github.com/dddimcha/embodiOS/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

---

## Getting Help

- **Discord:** [discord.gg/xRsYfcdP](https://discord.gg/xRsYfcdP) - Real-time chat
- **Issues:** [GitHub Issues](https://github.com/dddimcha/embodiOS/issues) - Bug reports & features
- **Discussions:** Start a discussion on GitHub

---

## Code of Conduct

Be respectful, inclusive, and constructive. We're building something cool together.

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to EMBODIOS! 🚀
