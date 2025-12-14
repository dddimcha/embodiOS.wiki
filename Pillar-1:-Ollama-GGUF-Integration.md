> **Goal:** Run industry-standard AI models (TinyLlama, Phi-2, Mistral-7B) using GGUF format   
> **Current Status:** 30% (POC only)  
>  **Last Updated:** 14 December 2025  

---
## Why GGUF?

**GGUF (GPT-Generated Unified Format)** is the industry standard for quantized LLMs:

- Used by **Ollama**, **llama.cpp**, **GPT4All**
- Self-contained (model weights + tokenizer + metadata in one file)
- Supports multiple quantization types (Q4_K, Q5_K, Q6_K, Q8_0)
- Well-documented with reference implementations

**Alternative considered:** ONNX Runtime
- ✅ More general (supports any model architecture)
- ❌ Larger binary size (~50 MB)
- ❌ Designed for userspace (hard to port to kernel)
- ❌ Overkill for our needs (we only need transformers)

**Why GGUF wins:**
- Minimal dependencies
- Kernel-friendly (fixed-point arithmetic)
- Community momentum (new models released daily)

---

## GGUF File Format

### Structure

```
GGUF File:
┌────────────────────┐
│ Header (32 bytes)  │ - Magic number, version, metadata count
├────────────────────┤
│ Metadata           │ - Key-value pairs (architecture, layers, etc.)
├────────────────────┤
│ Tensor Info        │ - Offsets, shapes, quantization types
├────────────────────┤
│ Weights Data       │ - Quantized tensor data
└────────────────────┘
```

### Metadata Keys (Examples)

```yaml
general.architecture: "llama"
general.name: "TinyLlama-1.1B-Chat-v1.0"
llama.context_length: 2048
llama.embedding_length: 2048
llama.block_count: 22
llama.attention.head_count: 32
llama.attention.head_count_kv: 4  # GQA
tokenizer.ggml.model: "gpt2"
tokenizer.ggml.tokens: [...1000 tokens...]
tokenizer.ggml.scores: [...1000 scores...]
```

### Quantization Types

| Type | Bits/Weight | Memory | Accuracy | Priority |
|------|------------|--------|----------|----------|
| **Q4_K_M** | 4.5 | Low | Good | ✅ Start here |
| **Q5_K_M** | 5.5 | Medium | Better | Chapter 2 |
| **Q6_K** | 6.5 | High | Best | Chapter 2 |
| **Q8_0** | 8.5 | Highest | Near-FP16 | Chapter 3 |
| Q4_0 | 4.5 | Low | OK | Legacy |
| Q5_0 | 5.5 | Medium | OK | Legacy |

---

## Implementation Phases

### Chapter 1: GGUF Parser

**Goal:** Parse GGUF files and extract metadata + weights

**Key Files to Create:**
```
kernel/gguf/
├── gguf_parser.c       - Main parser logic
├── gguf_metadata.c     - Metadata extraction
├── gguf_tensors.c      - Tensor loading
└── gguf_quant.c        - Quantization helpers

kernel/include/embodios/
└── gguf.h              - Public API
```

**Core API:**

```c
// gguf.h
struct gguf_context {
    void* data;              // Memory-mapped file
    size_t size;
    struct gguf_header* header;
    struct gguf_kv* metadata;
    struct gguf_tensor_info* tensors;
};

// Load GGUF from memory
struct gguf_context* gguf_load(void* data, size_t size);

// Extract metadata
const char* gguf_get_string(struct gguf_context* ctx, const char* key);
int gguf_get_int(struct gguf_context* ctx, const char* key);

// Load tensors
void* gguf_get_tensor_data(struct gguf_context* ctx, const char* name);
```

**Example Usage:**

```c
// Load model file into memory (from initrd or NVMe)
void* model_data = load_file("/models/tinyllama-q4km.gguf");
size_t model_size = get_file_size("/models/tinyllama-q4km.gguf");

// Parse GGUF
struct gguf_context* ctx = gguf_load(model_data, model_size);

// Extract hyperparameters
int n_layers = gguf_get_int(ctx, "llama.block_count");
int n_heads = gguf_get_int(ctx, "llama.attention.head_count");
int embed_dim = gguf_get_int(ctx, "llama.embedding_length");

// Load tokenizer
const char* tokens = gguf_get_array(ctx, "tokenizer.ggml.tokens");
int vocab_size = gguf_get_int(ctx, "tokenizer.ggml.vocab_size");
```

**Quantization Parsing:**

```c
// Q4_K block structure (from llama.cpp)
typedef struct {
    uint8_t scales[QK_K/16];  // 16 scales
    uint8_t mins[QK_K/16];    // 16 minimums
    uint8_t qs[QK_K/2];       // 4-bit quantized values
    float d;                   // Delta (scale factor)
    float dmin;                // Min scale factor
} block_q4_K;

// Dequantize Q4_K to fixed-point
void dequantize_q4k(const block_q4_K* blocks, fixed_t* output, int n) {
    for (int i = 0; i < n / QK_K; i++) {
        const block_q4_K* b = &blocks[i];
        float d = b->d;

        for (int j = 0; j < QK_K; j++) {
            int scale_idx = j / 16;
            uint8_t scale = b->scales[scale_idx];
            uint8_t q = (b->qs[j/2] >> ((j%2)*4)) & 0xF;

            float val = (q - 8) * scale * d;
            output[i*QK_K + j] = float_to_fixed(val);
        }
    }
}
```

**Deliverables:**
- ✅ Parse GGUF header and metadata
- ✅ Extract all hyperparameters
- ✅ Load tokenizer vocabulary
- ✅ Dequantize Q4_K_M blocks

---

### Chapter 2: Transformer Inference

**Goal:** Implement [[llama.cpp-compatible transformer forward pass|llama.cpp Integration Roadmap]]

**Key Files:**

```
kernel/ai/
├── transformer.c       - Main forward pass
├── attention.c         - Multi-head attention
├── ffn.c              - Feed-forward network
├── rmsnorm.c          - RMS normalization
└── kv_cache.c         - Key-value cache

kernel/ai/ops/
├── matmul.c           - Matrix multiplication
├── rope.c             - Rotary positional encoding
├── softmax.c          - Softmax (with exp lookup)
└── silu.c             - SiLU activation
```

**Transformer Architecture (Llama):**

```
Input tokens → Embedding → [N Layers] → RMSNorm → Output logits
                              │
                              ├─ RMSNorm
                              ├─ Attention (Q, K, V + RoPE)
                              ├─ Residual
                              ├─ RMSNorm
                              ├─ FFN (SwiGLU)
                              └─ Residual
```

**Core Forward Pass:**

```c
// transformer.c
void llama_forward(
    struct llama_model* model,
    int* tokens,
    int n_tokens,
    fixed_t* logits
) {
    // 1. Embedding lookup
    fixed_t* x = model->embeddings + tokens[0] * model->embed_dim;

    // 2. Process each layer
    for (int layer = 0; layer < model->n_layers; layer++) {
        // Pre-attention RMSNorm
        rmsnorm(x, model->layers[layer].attn_norm, model->embed_dim);

        // Self-attention
        attention(
            x,  // input
            model->layers[layer].wq,  // query weights
            model->layers[layer].wk,  // key weights
            model->layers[layer].wv,  // value weights
            model->layers[layer].wo,  // output weights
            &model->kv_cache[layer],  // cache
            n_tokens
        );

        // Residual connection
        add_residual(x, x_orig, model->embed_dim);

        // Pre-FFN RMSNorm
        rmsnorm(x, model->layers[layer].ffn_norm, model->embed_dim);

        // Feed-forward network
        ffn_swiglu(
            x,
            model->layers[layer].w1,
            model->layers[layer].w2,
            model->layers[layer].w3,
            model->embed_dim,
            model->ffn_dim
        );

        // Residual
        add_residual(x, x_orig, model->embed_dim);
    }

    // 3. Final RMSNorm
    rmsnorm(x, model->output_norm, model->embed_dim);

    // 4. Output projection
    matmul(x, model->output_weight, logits, model->embed_dim, model->vocab_size);
}
```

**Attention Mechanism:**

```c
void attention(
    fixed_t* x,            // Input [embed_dim]
    fixed_t* wq,           // Query weights [embed_dim x embed_dim]
    fixed_t* wk,           // Key weights
    fixed_t* wv,           // Value weights
    fixed_t* wo,           // Output weights
    struct kv_cache* cache,
    int pos
) {
    int head_dim = embed_dim / n_heads;

    // Compute Q, K, V
    matmul(x, wq, q, embed_dim, embed_dim);  // Q = x @ wq
    matmul(x, wk, k, embed_dim, embed_dim);  // K = x @ wk
    matmul(x, wv, v, embed_dim, embed_dim);  // V = x @ wv

    // Apply RoPE (rotary positional encoding)
    rope(q, pos, head_dim, n_heads);
    rope(k, pos, head_dim, n_heads);

    // Cache K, V for next tokens
    cache_kv(cache, k, v, pos);

    // Compute attention scores
    for (int h = 0; h < n_heads; h++) {
        // attn = Q @ K^T / sqrt(head_dim)
        matmul(q + h*head_dim, cache->k, scores, head_dim, pos+1);
        scale(scores, 1.0f / sqrtf(head_dim), pos+1);
        softmax(scores, pos+1);

        // out = attn @ V
        matmul(scores, cache->v, out + h*head_dim, pos+1, head_dim);
    }

    // Output projection
    matmul(out, wo, x, embed_dim, embed_dim);
}
```

**Deliverables:**
- ✅ Complete transformer forward pass
- ✅ Multi-head attention with GQA support
- ✅ RoPE positional encoding
- ✅ SwiGLU feed-forward network
- ✅ Fixed-point arithmetic throughout

---

### Chapter 3: Multi-Model Support

**Goal:** Load, switch, and unload multiple models dynamically

**Model Registry:**

```c
// model_registry.c
struct model_entry {
    char name[64];
    struct llama_model* model;
    struct gguf_context* gguf;
    bool loaded;
    size_t memory_usage;
};

static struct model_entry models[MAX_MODELS];
static int active_model_idx = -1;

// Load model from file
int model_load(const char* name, const char* path) {
    int idx = find_free_slot();

    void* data = load_file(path);
    models[idx].gguf = gguf_load(data, get_file_size(path));
    models[idx].model = create_llama_model(models[idx].gguf);
    models[idx].loaded = true;

    strncpy(models[idx].name, name, 64);
    return idx;
}

// Switch active model
void model_activate(int idx) {
    active_model_idx = idx;
}

// Unload model (free memory)
void model_unload(int idx) {
    if (models[idx].loaded) {
        free_llama_model(models[idx].model);
        gguf_free(models[idx].gguf);
        models[idx].loaded = false;
    }
}
```

**Usage:**

```bash
# Load multiple models
model load tinyllama /models/tinyllama-q4km.gguf
model load phi2 /models/phi-2-q4km.gguf

# Switch between them
model use tinyllama
ai Once upon a time...

model use phi2
ai Explain quantum physics...

# Unload to free memory
model unload tinyllama
```

**Deliverables:**
- ✅ Model registry (up to 8 models)
- ✅ Dynamic loading/unloading
- ✅ Model switching
- ✅ Memory accounting

---

### Chapter 4: BPE Tokenizer

**Goal:** Implement proper BPE tokenizer from GGUF metadata

**Current State:** Hardcoded fallback tokenizer (POC only)

**Target:** Extract BPE merges from GGUF, implement proper encoding

**Key Files:**

```
kernel/ai/tokenizer/
├── bpe.c              - Byte-pair encoding
├── vocab.c            - Vocabulary management
└── unicode.c          - UTF-8 handling
```

**BPE Algorithm:**

```c
// Encode string to tokens using BPE
int bpe_encode(const char* text, int* tokens, int max_tokens) {
    // 1. Convert UTF-8 to bytes
    uint8_t* bytes = utf8_to_bytes(text);
    int n_bytes = strlen(text);

    // 2. Apply BPE merges
    while (true) {
        // Find highest-priority merge
        int best_pair = find_best_merge(bytes, n_bytes);
        if (best_pair == -1) break;

        // Merge the pair
        bytes = merge_pair(bytes, best_pair);
        n_bytes--;
    }

    // 3. Map bytes to token IDs
    for (int i = 0; i < n_bytes; i++) {
        tokens[i] = vocab_lookup(bytes[i]);
    }

    return n_bytes;
}
```

**Deliverables:**
- ✅ BPE encoding from GGUF vocabulary
- ✅ UTF-8 handling
- ✅ Special tokens (<s>, </s>, <|endoftext|>)

---

## Performance Targets

**Current (TinyStories POC):** ~17 tokens/sec
**Target (GGUF v1.0):** 85+ tokens/sec

**Expected Improvements:**

| Optimization | Speedup | Status |
|--------------|---------|--------|
| KV cache | 2x | Chapter 1 |
| SIMD matmul | 4x | Chapter 2 |
| Quantization kernels | 1.5x | Chapter 3 |
| **Total** | **12x** | |

From 17 → **204 tokens/sec** (theoretical max)
Conservative target: **85 tokens/sec**

---

## Testing Strategy

### Unit Tests

```bash
# Test GGUF parser
./test_gguf_parser tinyllama-q4km.gguf

# Test tokenizer
echo "Hello world" | ./test_tokenizer tinyllama-q4km.gguf

# Test single layer forward pass
./test_layer tinyllama-q4km.gguf layer=0
```

### Integration Tests

```bash
# Load model and generate
ai load /models/tinyllama-q4km.gguf
ai infer "Once upon a time"

# Compare with llama.cpp
./compare_with_llamacpp.sh tinyllama-q4km.gguf "Once upon a time"
```

### Benchmarks

```c
// Measure tokens/sec
int n_tokens = 100;
uint64_t start = get_timestamp_ms();
for (int i = 0; i < n_tokens; i++) {
    sample_next_token(model, tokens, i);
}
uint64_t end = get_timestamp_ms();

float tok_per_sec = n_tokens * 1000.0f / (end - start);
printk("Performance: %.2f tokens/sec\n", tok_per_sec);
```

---

## Target Models

### v1.0 (Must-have)

- **TinyLlama-1.1B** (Q4_K_M) - 700 MB
  - Why: Small, fast, good for testing
  - Context: 2048 tokens
  - Use case: Chat, basic QA

### v1.1 (Nice-to-have)

- **Phi-2-2.7B** (Q4_K_M) - 1.6 GB
  - Why: Better quality than TinyLlama
  - Context: 2048 tokens
  - Use case: Coding, reasoning

- **Mistral-7B** (Q4_K_M) - 4.1 GB
  - Why: Production-quality
  - Context: 8192 tokens (long!)
  - Use case: Complex tasks

---

## Success Criteria

**v1.0 complete when:**

1. ✅ Load TinyLlama-1.1B Q4_K_M from disk
2. ✅ Generate 50 coherent tokens
3. ✅ Tokenizer matches llama.cpp output
4. ✅ Achieves 85+ tokens/sec
5. ✅ Can switch between models
6. ✅ Memory usage <150 MB

---

## Links

- [[three-pillars|Three Strategic Pillars]]
- [[llama.cpp-integration|llama.cpp Integration Roadmap]]
- [[index|↑ Back to Index]]

---

#embodios #gguf #ollama #llama #ai-runtime #transformer #pillar-1
