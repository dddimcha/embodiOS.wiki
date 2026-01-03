> **Vision:** Bare-metal distributed AI inference using exo framework     
> **Status:** Design Phase (Post v1.0 enhancement)     
> **Last Updated:** 14 December 2025     
> **GitHub:** https://github.com/exo-explore/exo     

---

## Executive Summary

**Goal:** Enable EMBODIOS nodes to participate in exo's distributed inference network, creating a **bare-metal distributed AI cluster** where multiple EMBODIOS instances collaborate to run large models that don't fit on a single machine.

**Key Benefits:**
- Run models larger than single-node memory (e.g., Llama-70B across 4 nodes)
- Better resource utilization across heterogeneous hardware
- Lower latency than virtualized/containerized solutions
- Deterministic performance (bare-metal advantages)

**Architecture:** EMBODIOS becomes an exo peer, exposing a minimal HTTP/gRPC API for model shard coordination.

---

## What is exo?

**exo** is a distributed inference framework that enables running AI models across multiple devices by:
1. **Splitting models** into shards (layers/tensor groups)
2. **Distributing shards** across peers (laptops, desktops, edge devices)
3. **Coordinating inference** via a ring topology or hierarchical network
4. **Optimizing placement** based on device capabilities

**Key Features:**
- Model sharding (split Llama-70B across 8 GPUs)
- Dynamic peer discovery
- Load balancing and fault tolerance
- Support for multiple backends (ONNX, TVM, llama.cpp)

**Example:**
```
Node 1 (Mac M1): Layers 0-19 of Llama-70B
Node 2 (Linux GPU): Layers 20-39
Node 3 (EMBODIOS): Layers 40-59
Node 4 (EMBODIOS): Layers 60-79
```

Each node processes its layers, passes activations to the next node, until final output.

---

## Why EMBODIOS + exo?

### Current Limitations (EMBODIOS v1.0)

| Limitation | Impact |
|------------|--------|
| **Single-node only** | Can't run models >4GB (e.g., Llama-70B needs 40GB) |
| **No distributed inference** | Underutilizes multi-machine setups |
| **No coordination** | Each EMBODIOS instance runs independently |

### Benefits of Integration

| Benefit | Value |
|---------|-------|
| **Run massive models** | Llama-70B, Mixtral-8x7B across multiple EMBODIOS nodes |
| **Bare-metal performance** | No virtualization overhead in distributed setup |
| **Predictable latency** | Deterministic bare-metal + low jitter |
| **Heterogeneous clusters** | Mix EMBODIOS with Mac/Linux exo nodes |

---

## Architecture Overview

### High-Level Design

```
                    ┌─────────────────────────────────────┐
                    │        exo Coordinator              │
                    │  (Optional central orchestrator)    │
                    └──────────────┬──────────────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
    ┌─────▼──────┐         ┌──────▼─────┐         ┌───────▼──────┐
    │ EMBODIOS   │         │ EMBODIOS   │         │ Linux/Mac    │
    │ Node 1     │◄───────►│ Node 2     │◄───────►│ exo Node     │
    │ (Layers    │         │ (Layers    │         │ (Layers      │
    │  0-23)     │         │  24-47)    │         │  48-71)      │
    └────────────┘         └────────────┘         └──────────────┘
         │                        │                        │
         └────────────────────────┴────────────────────────┘
                    Peer-to-peer activation passing
```

### Components

1. **EMBODIOS Core** (existing v1.0)
   - Bare-metal kernel
   - GGUF model loader
   - Transformer inference engine
   - KV cache

2. **exo Adapter Layer** (NEW)
   - Network stack (TCP/IP via VirtIO or e1000e)
   - HTTP/gRPC server for exo protocol
   - Model shard manager
   - Activation serialization/deserialization

3. **exo Coordinator** (existing, runs on Linux/Mac)
   - Peer discovery
   - Model shard assignment
   - Load balancing

---

## Integration Layers

### Layer 1: Network Stack (Required for exo)

**Current State:** No network stack in v1.0

**Needs:**
- TCP/IP stack (lwIP or minimal custom stack)
- Socket API
- HTTP server (minimal, for exo API)

**Implementation:**
```c
// kernel/net/tcp.c
int tcp_listen(uint16_t port);
int tcp_accept(int sockfd, struct sockaddr *addr);
int tcp_send(int sockfd, const void *buf, size_t len);
int tcp_recv(int sockfd, void *buf, size_t len);

// kernel/net/http.c
struct http_request {
    char method[8];      // GET, POST
    char path[256];      // /shard/0/forward
    uint8_t* body;
    size_t body_len;
};

void http_serve(uint16_t port, http_handler_t handler);
```

**Timeline:** Pillar 2 Phase 4 (VirtIO net) enables this

---

### Layer 2: exo Protocol Implementation

**exo API Endpoints (minimal subset):**

```
POST /shard/assign
  - Assign model shard to this node
  - Body: { "model": "llama-70b", "layers": [0, 23], "shard_id": 0 }

POST /shard/load
  - Load assigned shard into memory
  - Body: { "shard_id": 0 }

POST /shard/forward
  - Run inference on assigned layers
  - Body: { "activations": [...], "seq_len": 128 }
  - Returns: { "output_activations": [...] }

GET /status
  - Node health and capacity
  - Returns: { "available_memory": 8GB, "loaded_shards": [0], "status": "ready" }
```

**Implementation:**
```c
// kernel/exo/api.c

struct exo_shard {
    int shard_id;
    int layer_start;
    int layer_end;
    struct llama_model* model;  // Partial model (only assigned layers)
};

static struct exo_shard current_shard;

// Handle POST /shard/assign
void exo_handle_assign(struct http_request* req) {
    // Parse JSON: { "layers": [0, 23], "shard_id": 0 }
    json_t* json = json_parse(req->body, req->body_len);

    current_shard.shard_id = json_get_int(json, "shard_id");
    current_shard.layer_start = json_get_array_int(json, "layers", 0);
    current_shard.layer_end = json_get_array_int(json, "layers", 1);

    http_respond_json(req, "{\"status\": \"assigned\"}");
}

// Handle POST /shard/load
void exo_handle_load(struct http_request* req) {
    // Load only layers [layer_start, layer_end] from GGUF
    current_shard.model = load_model_shard(
        "/models/llama-70b.gguf",
        current_shard.layer_start,
        current_shard.layer_end
    );

    http_respond_json(req, "{\"status\": \"loaded\"}");
}

// Handle POST /shard/forward
void exo_handle_forward(struct http_request* req) {
    // Deserialize input activations
    float* input_activations = deserialize_activations(req->body);

    // Run inference on assigned layers
    float* output_activations = run_shard_inference(
        current_shard.model,
        input_activations,
        current_shard.layer_start,
        current_shard.layer_end
    );

    // Serialize and return
    uint8_t* serialized = serialize_activations(output_activations);
    http_respond_binary(req, serialized, serialized_len);
}
```

---

### Layer 3: Model Sharding

**Challenge:** Load only a subset of layers from GGUF

**Current GGUF Loader:**
- Loads entire model (all 80 layers for Llama-70B)
- Memory: 40 GB for full model

**Sharded GGUF Loader:**
- Load only layers [start, end]
- Memory: ~500 MB per layer × 24 layers = 12 GB

**Implementation:**
```c
// kernel/gguf/gguf_shard.c

struct llama_model* load_model_shard(
    const char* gguf_path,
    int layer_start,
    int layer_end
) {
    struct gguf_context* ctx = gguf_load(gguf_path);

    struct llama_model* model = kzalloc(sizeof(*model), GFP_KERNEL);

    // Load embedding layer (always needed)
    model->embeddings = load_tensor(ctx, "token_embd.weight");

    // Load ONLY assigned layers
    model->n_layers = layer_end - layer_start + 1;
    model->layers = kzalloc(model->n_layers * sizeof(struct layer), GFP_KERNEL);

    for (int i = layer_start; i <= layer_end; i++) {
        int local_idx = i - layer_start;

        // Load attention weights for layer i
        char name[256];
        snprintf(name, 256, "blk.%d.attn_q.weight", i);
        model->layers[local_idx].wq = load_tensor(ctx, name);

        snprintf(name, 256, "blk.%d.attn_k.weight", i);
        model->layers[local_idx].wk = load_tensor(ctx, name);

        // ... load other weights ...
    }

    // Skip layers outside [layer_start, layer_end]
    // This saves 70% memory for 24/80 layers

    return model;
}
```

---

### Layer 4: Activation Passing

**Challenge:** Pass activations between nodes efficiently

**Activation Size:**
- Llama-70B hidden dim: 8192
- Batch size: 1 (single token generation)
- Size per token: 8192 floats × 4 bytes = **32 KB**

**Serialization Format:**
```c
// Simple binary format (no compression initially)
struct activation_packet {
    uint32_t magic;           // 0xACT1
    uint32_t seq_len;         // Number of tokens
    uint32_t hidden_dim;      // 8192 for Llama-70B
    uint32_t data_len;        // seq_len × hidden_dim × sizeof(float)
    float data[];             // Activation tensor
};

uint8_t* serialize_activations(float* activations, int seq_len, int hidden_dim) {
    size_t packet_size = sizeof(struct activation_packet) +
                         seq_len * hidden_dim * sizeof(float);

    struct activation_packet* pkt = malloc(packet_size);
    pkt->magic = 0xACT1;
    pkt->seq_len = seq_len;
    pkt->hidden_dim = hidden_dim;
    pkt->data_len = seq_len * hidden_dim * sizeof(float);

    memcpy(pkt->data, activations, pkt->data_len);

    return (uint8_t*)pkt;
}
```

**Network Overhead:**
- 32 KB per layer transition
- 80 layers → 79 transitions
- Total: 2.5 MB per token (acceptable on 1 Gbps network)

---

## Deployment Scenarios

### Scenario 1: Homogeneous EMBODIOS Cluster

**Setup:**
- 4× Intel NUC machines running EMBODIOS
- Each has 8 GB RAM
- Connected via 1 Gbps Ethernet

**Model:** Llama-70B Q4_K_M (40 GB total, 500 MB per layer)

**Shard Assignment:**
```
Node 1: Layers 0-19   (10 GB)
Node 2: Layers 20-39  (10 GB)
Node 3: Layers 40-59  (10 GB)
Node 4: Layers 60-79  (10 GB)
```

**Inference Flow:**
1. Node 1 receives prompt, tokenizes, computes layers 0-19
2. Sends activations to Node 2 over network
3. Node 2 computes layers 20-39, sends to Node 3
4. Node 3 computes layers 40-59, sends to Node 4
5. Node 4 computes layers 60-79, returns final logits
6. Node 1 samples token, repeats

**Performance Estimate:**
- Compute per node: ~100 ms (optimistic with SIMD)
- Network latency: 4 × 1 ms = 4 ms (32 KB at 1 Gbps)
- Total per token: ~400 ms → **2.5 tokens/sec**

---

### Scenario 2: Heterogeneous exo Cluster

**Setup:**
- 1× Mac M1 Max (64 GB RAM, fast)
- 2× EMBODIOS nodes (8 GB RAM each)
- 1× Linux GPU server (16 GB VRAM)

**Model:** Mixtral-8x7B (47B params, ~25 GB)

**Shard Assignment:**
```
Mac M1:       Layers 0-10  + Expert routing (8 GB)
EMBODIOS 1:   Layers 11-20 (6 GB)
EMBODIOS 2:   Layers 21-31 (6 GB)
Linux GPU:    Heavy layers (FFN) (12 GB)
```

**Benefits:**
- Mac handles early layers (fast inference)
- EMBODIOS handles middle layers (deterministic timing)
- Linux GPU handles compute-heavy FFN layers

---

### Scenario 3: Edge AI Swarm

**Setup:**
- 10× Raspberry Pi 5 running EMBODIOS (4 GB each)
- Connected via Wi-Fi mesh

**Model:** TinyLlama-1.1B (sharded for redundancy)

**Use Case:**
- Distributed sensor network
- Each Pi processes local sensor data
- Collaborate on inference for complex queries
- Fallback if one node fails

---

## Implementation Roadmap

**Note:** Implementation follows a phased approach. Each phase builds upon the previous one. Timeline depends on v1.0 completion.

---

### Phase 1: Network Stack

**Dependencies:** Pillar 2 (VirtIO net or e1000e driver)

**Tasks:**
- [ ] Integrate lwIP or implement minimal TCP/IP stack
- [ ] Implement socket API (`tcp_listen`, `tcp_accept`, `tcp_send`, `tcp_recv`)
- [ ] Test: ping between EMBODIOS nodes
- [ ] Test: TCP echo server

**Milestone:** Two EMBODIOS nodes can exchange data over TCP

---

### Phase 2: HTTP Server

**Tasks:**
- [ ] Implement minimal HTTP/1.1 server
- [ ] Support GET and POST methods
- [ ] JSON parsing library (jsmn or cJSON)
- [ ] Test: HTTP GET /status returns JSON

**Milestone:** EMBODIOS exposes HTTP API

---

### Phase 3: Model Sharding

**Tasks:**
- [ ] Modify GGUF loader to load partial layers
- [ ] Implement `load_model_shard(path, layer_start, layer_end)`
- [ ] Test: Load layers 0-23 of Llama-70B (verify <12 GB memory)
- [ ] Test: Run inference on partial model

**Milestone:** EMBODIOS can load and run model shards

---

### Phase 4: Activation Serialization

**Tasks:**
- [ ] Implement activation packet format
- [ ] Serialize/deserialize activations
- [ ] Test: Send 32 KB activations between nodes
- [ ] Optimize: compression (optional)

**Milestone:** EMBODIOS can pass activations over network

---

### Phase 5: exo Protocol Implementation

**Tasks:**
- [ ] Implement `/shard/assign` endpoint
- [ ] Implement `/shard/load` endpoint
- [ ] Implement `/shard/forward` endpoint
- [ ] Implement `/status` endpoint
- [ ] Test: exo coordinator assigns shard to EMBODIOS

**Milestone:** EMBODIOS becomes exo-compatible peer

---

### Phase 6: Integration Testing

**Tasks:**
- [ ] Test: 2-node EMBODIOS cluster running Llama-70B
- [ ] Test: Mixed cluster (EMBODIOS + Mac + Linux)
- [ ] Test: Fault tolerance (one node crashes)
- [ ] Benchmark: tokens/sec vs single-node
- [ ] Optimize: reduce network overhead

**Milestone:** Production-ready exo integration

---

## Performance Analysis

### Latency Breakdown (per token)

| Component | Time | Notes |
|-----------|------|-------|
| Compute (per shard) | 100 ms | 24 layers with SIMD optimizations |
| Network (per hop) | 1 ms | 32 KB at 1 Gbps Ethernet |
| Serialization | 0.5 ms | memcpy 32 KB |
| Deserialization | 0.5 ms | memcpy 32 KB |
| **Total (4 nodes)** | **~408 ms** | **2.4 tokens/sec** |

### Comparison with Alternatives

| Setup | Tokens/Sec | Latency | Memory per Node |
|-------|-----------|---------|-----------------|
| **Single Mac M1 Max** | 15 tok/s | 67 ms | 40 GB (requires expensive hardware) |
| **4× EMBODIOS (distributed)** | 2.4 tok/s | 408 ms | 10 GB each (affordable) |
| **4× Linux VMs (exo)** | 1.8 tok/s | 550 ms | 12 GB each (OS overhead) |

**Key Insight:** EMBODIOS distributed is slower than single powerful machine, but:
- Uses affordable hardware (4× $300 NUCs vs 1× $3000 Mac)
- Scales horizontally (add more nodes for bigger models)
- Better latency than VMs (bare-metal advantage)

---

## Challenges and Mitigations

### Challenge 1: Network Bandwidth

**Problem:** Passing 32 KB activations 79 times per token = 2.5 MB/token

**Mitigations:**
- Use 10 Gbps Ethernet (reduces latency 10×)
- Compress activations (quantize to FP16 or INT8)
- Pipeline layers (overlap compute and network)

### Challenge 2: Model Loading Time

**Problem:** Loading 10 GB shard from NVMe takes ~5 seconds

**Mitigations:**
- Pre-load shards at boot time
- Keep models in memory (no swapping)
- Use faster NVMe drives (PCIe 4.0)

### Challenge 3: Fault Tolerance

**Problem:** If one node crashes, entire inference fails

**Mitigations:**
- Replicate shards across multiple nodes
- Implement heartbeat/health checks
- Reassign shards on failure

### Challenge 4: Debugging Distributed Inference

**Problem:** Hard to debug across 4 bare-metal nodes

**Mitigations:**
- Add extensive logging (HTTP requests, activation checksums)
- Implement distributed tracing (track inference ID across nodes)
- Serial console for each node

---

## Alternative Architectures

### Option 1: Ring Topology (Current Design)

```
Node 1 → Node 2 → Node 3 → Node 4 → Output
```

**Pros:** Simple, low coordination overhead
**Cons:** High latency (sequential)

### Option 2: Star Topology

```
        Coordinator
         /  |  \
      N1  N2  N3  N4
```

**Pros:** Lower latency (parallel layer execution)
**Cons:** Requires smart coordinator, complex synchronization

### Option 3: Hybrid (Pipeline + Parallel)

```
Node 1 (Layers 0-19)  →  Node 3 (Layers 40-59)
Node 2 (Layers 20-39) →  Node 4 (Layers 60-79)
```

**Pros:** 2× faster (parallel pipelines)
**Cons:** Requires duplicate embedding/output layers

---

## Success Criteria

**v1.5 (exo Integration MVP):**
- [ ] EMBODIOS nodes can join exo cluster
- [ ] 2-node EMBODIOS cluster runs Llama-70B
- [ ] Achieves >1 token/sec on distributed setup
- [ ] Network overhead <5 ms per hop
- [ ] Compatible with existing exo coordinator

**v2.0 (Production Distributed Inference):**
- [ ] 4-8 node EMBODIOS clusters
- [ ] Heterogeneous clusters (EMBODIOS + Mac/Linux)
- [ ] Fault tolerance (node failure recovery)
- [ ] Achieves 80% efficiency vs single-node
- [ ] Supports Llama-70B, Mixtral-8x7B, GPT-J

---

## Code Structure

```
kernel/
├── exo/
│   ├── api.c              - HTTP endpoints for exo protocol
│   ├── shard.c            - Model shard management
│   ├── activation.c       - Serialization/deserialization
│   └── coordinator.c      - Peer discovery (optional)
├── net/
│   ├── tcp.c              - TCP/IP stack (lwIP integration)
│   ├── http.c             - Minimal HTTP server
│   └── socket.c           - Socket API
├── gguf/
│   ├── gguf_shard.c       - Partial model loading (NEW)
│   └── gguf_parser.c      - Existing GGUF parser
└── ai/
    ├── shard_inference.c  - Run inference on partial model (NEW)
    └── transformer.c      - Existing transformer code
```

---

## Next Steps

1. **Validate Design with exo Maintainers**
   - Share this architecture with exo team
   - Ensure protocol compatibility
   - Discuss optimizations

2. **Prioritize Network Stack**
   - Complete Pillar 2 (Linux drivers)
   - VirtIO net is critical dependency

3. **Prototype Shard Loading**
   - Start with simple 2-layer shard
   - Test memory savings
   - Benchmark inference speed

4. **Build HTTP Server**
   - Minimal implementation
   - Focus on POST /shard/forward first

5. **Integration Testing**
   - Set up 2-node test cluster
   - Run TinyLlama (small model) distributed
   - Measure latency and throughput

---

## Links

- [[Three-Strategic-Pillars|Three Strategic Pillars]]
- [[Pillar-2:-Linux-Driver-Compatibility|Pillar 2: Linux Driver Compatibility]] **[Network Drivers Required]**
- [[Home|↑ Back to Index]]

---

#embodios #exo #distributed-inference #architecture #networking #model-sharding
