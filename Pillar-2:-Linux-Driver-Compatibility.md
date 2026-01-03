> **Goal:** Run unmodified Linux drivers without rewriting from scratch    
> **Current Status:** 0% (drivers/ is empty)    
>  **Last Updated:** 14 December 2025    

---

## Why Not Rewrite?

**Rewriting drivers from scratch would take years:**

| Driver | Complexity | Estimated Effort |
|--------|-----------|------------------|
| **NVMe** | 200+ page spec, 5000+ LOC | 3-4 months |
| **Intel e1000e** | 10,000+ LOC | 2-3 months |
| **VirtIO net** | 3000+ LOC | 1-2 months |
| **USB stack** | 50,000+ LOC | 6-12 months |
| **Total** | - | **12-21 months** |

**Better approach:** Thin Linux API compatibility shim (~50 APIs) → reuse existing drivers

---

## Strategy: Wrap, Don't Rewrite

**Inspired by successful unikernel projects:**
- **OSv** (Cloudius Systems) - runs Linux drivers in unikernel
- **Unikraft** - Linux driver compatibility layer
- **Hermit** (RWTH Aachen) - Linux syscall emulation

**Core concept:**
```c
// Linux driver expects this API:
void *kmalloc(size_t size, gfp_t flags);
int request_irq(unsigned int irq, irq_handler_t handler, ...);
void *ioremap(phys_addr_t phys_addr, size_t size);

// We provide thin shims mapping to EMBODIOS primitives:
void *kmalloc(size_t size, gfp_t flags) {
    return embodi_heap_alloc(size);
}

int request_irq(unsigned int irq, irq_handler_t handler, ...) {
    return embodi_irq_register(irq, handler, flags);
}

void *ioremap(phys_addr_t phys_addr, size_t size) {
    return embodi_map_physical(phys_addr, size);
}
```

**Drivers don't know they're not in Linux** → zero modifications needed

---

## Core Linux API Surface

### Memory Management (15 APIs)

```c
// Slab allocator
void *kmalloc(size_t size, gfp_t flags);
void *kzalloc(size_t size, gfp_t flags);
void kfree(const void *ptr);
void *krealloc(const void *ptr, size_t new_size, gfp_t flags);

// Virtual memory
void *vmalloc(unsigned long size);
void vfree(const void *addr);

// Page allocator
struct page *alloc_pages(gfp_t gfp_mask, unsigned int order);
void free_pages(unsigned long addr, unsigned int order);

// DMA memory
void *dma_alloc_coherent(struct device *dev, size_t size,
                         dma_addr_t *dma_handle, gfp_t gfp);
void dma_free_coherent(struct device *dev, size_t size,
                       void *cpu_addr, dma_addr_t dma_handle);

// Memory barriers
#define mb()    asm volatile("mfence" ::: "memory")
#define rmb()   asm volatile("lfence" ::: "memory")
#define wmb()   asm volatile("sfence" ::: "memory")
```

### Locking Primitives (12 APIs)

```c
// Spinlocks
typedef struct { volatile int locked; } spinlock_t;
void spin_lock(spinlock_t *lock);
void spin_unlock(spinlock_t *lock);
void spin_lock_irqsave(spinlock_t *lock, unsigned long flags);
void spin_unlock_irqrestore(spinlock_t *lock, unsigned long flags);

// Mutexes
typedef struct { volatile int owner; } mutex_t;
void mutex_init(struct mutex *lock);
void mutex_lock(struct mutex *lock);
void mutex_unlock(struct mutex *lock);
int mutex_trylock(struct mutex *lock);

// RCU (Read-Copy-Update)
void rcu_read_lock(void);
void rcu_read_unlock(void);
void synchronize_rcu(void);
```

### PCI Subsystem (18 APIs)

```c
// PCI device enumeration
int pci_register_driver(struct pci_driver *drv);
void pci_unregister_driver(struct pci_driver *drv);

// Configuration space access
int pci_read_config_byte(struct pci_dev *dev, int where, u8 *val);
int pci_read_config_word(struct pci_dev *dev, int where, u16 *val);
int pci_read_config_dword(struct pci_dev *dev, int where, u32 *val);
int pci_write_config_byte(struct pci_dev *dev, int where, u8 val);

// BAR (Base Address Register) mapping
int pci_enable_device(struct pci_dev *dev);
void pci_disable_device(struct pci_dev *dev);
void __iomem *pci_iomap(struct pci_dev *dev, int bar, unsigned long maxlen);
void pci_iounmap(struct pci_dev *dev, void __iomem *addr);

// MSI/MSI-X interrupts
int pci_enable_msi(struct pci_dev *dev);
void pci_disable_msi(struct pci_dev *dev);
int pci_enable_msix(struct pci_dev *dev, struct msix_entry *entries, int nvec);
void pci_disable_msix(struct pci_dev *dev);

// DMA setup
int pci_set_dma_mask(struct pci_dev *dev, u64 mask);
int pci_set_consistent_dma_mask(struct pci_dev *dev, u64 mask);
void pci_set_master(struct pci_dev *dev);
```

### Interrupt Handling (8 APIs)

```c
// IRQ registration
int request_irq(unsigned int irq, irq_handler_t handler,
                unsigned long flags, const char *name, void *dev);
void free_irq(unsigned int irq, void *dev_id);

// IRQ control
void disable_irq(unsigned int irq);
void enable_irq(unsigned int irq);
void disable_irq_nosync(unsigned int irq);

// Softirqs/tasklets
void tasklet_init(struct tasklet_struct *t, void (*func)(unsigned long),
                  unsigned long data);
void tasklet_schedule(struct tasklet_struct *t);
void tasklet_kill(struct tasklet_struct *t);
```

### Printing and Logging (10 APIs)

```c
// Kernel logging
int printk(const char *fmt, ...);
int pr_info(const char *fmt, ...);
int pr_warn(const char *fmt, ...);
int pr_err(const char *fmt, ...);
int pr_debug(const char *fmt, ...);

// Device-specific logging
int dev_info(const struct device *dev, const char *fmt, ...);
int dev_warn(const struct device *dev, const char *fmt, ...);
int dev_err(const struct device *dev, const char *fmt, ...);
int dev_dbg(const struct device *dev, const char *fmt, ...);
```

### Timers and Delays (8 APIs)

```c
// Delays
void udelay(unsigned long usecs);
void mdelay(unsigned long msecs);
void msleep(unsigned int msecs);
void usleep_range(unsigned long min, unsigned long max);

// Timers
void timer_setup(struct timer_list *timer, void (*func)(struct timer_list *),
                 unsigned int flags);
void add_timer(struct timer_list *timer);
int mod_timer(struct timer_list *timer, unsigned long expires);
void del_timer(struct timer_list *timer);
```

**Total: ~80 core APIs** (many more exist, but these cover 90% of driver needs)

---

## Implementation Phases

### Chapter 1: Core Compatibility Shim

**Goal:** Implement foundation APIs that all drivers need

**Key Files to Create:**
```
kernel/linux_compat/
├── include/linux/
│   ├── types.h           - Linux type definitions (u8, u16, u32, u64, etc.)
│   ├── kernel.h          - Core macros (ARRAY_SIZE, container_of, etc.)
│   ├── slab.h            - kmalloc, kfree, kzalloc
│   ├── vmalloc.h         - vmalloc, vfree
│   ├── spinlock.h        - Spinlock primitives
│   ├── mutex.h           - Mutex primitives
│   ├── printk.h          - printk and pr_* macros
│   └── device.h          - struct device, dev_* macros
├── mm/
│   ├── slab.c            - Slab allocator implementation
│   ├── vmalloc.c         - Virtual memory allocator
│   └── dma.c             - DMA allocation
├── kernel/
│   ├── printk.c          - Kernel logging
│   ├── spinlock.c        - Spinlock implementation
│   └── mutex.c           - Mutex implementation
└── lib/
    ├── string.c          - memcpy, memset, strlen, etc.
    └── vsprintf.c        - snprintf, vsnprintf
```

**Example: kmalloc shim**

```c
// kernel/linux_compat/mm/slab.c
#include <linux/slab.h>
#include <embodios/heap.h>

void *kmalloc(size_t size, gfp_t flags) {
    void *ptr = embodi_heap_alloc(size);

    if (!ptr && !(flags & __GFP_NOWARN)) {
        pr_warn("kmalloc: allocation of %zu bytes failed\n", size);
    }

    return ptr;
}

void *kzalloc(size_t size, gfp_t flags) {
    void *ptr = kmalloc(size, flags);
    if (ptr) {
        memset(ptr, 0, size);
    }
    return ptr;
}

void kfree(const void *ptr) {
    if (ptr) {
        embodi_heap_free((void*)ptr);
    }
}
```

**Example: spinlock shim**

```c
// kernel/linux_compat/kernel/spinlock.c
#include <linux/spinlock.h>
#include <embodios/irq.h>

void spin_lock(spinlock_t *lock) {
    while (__sync_lock_test_and_set(&lock->locked, 1)) {
        while (lock->locked) {
            __asm__ __volatile__("pause" ::: "memory");
        }
    }
}

void spin_unlock(spinlock_t *lock) {
    __sync_lock_release(&lock->locked);
}

void spin_lock_irqsave(spinlock_t *lock, unsigned long flags) {
    flags = embodi_irq_save();
    spin_lock(lock);
}

void spin_unlock_irqrestore(spinlock_t *lock, unsigned long flags) {
    spin_unlock(lock);
    embodi_irq_restore(flags);
}
```

**Deliverables:**
- ✅ Memory allocation (kmalloc, kzalloc, kfree, vmalloc)
- ✅ Locking primitives (spinlock, mutex)
- ✅ Printing (printk, pr_*, dev_*)
- ✅ Basic types and macros
- ✅ String functions (memcpy, memset, strlen)

---

### Chapter 2: PCI Subsystem

**Goal:** Enumerate PCI devices and expose them to drivers

**Architecture:**

```
                   ┌─────────────────────┐
                   │   PCI Driver        │ (e.g., e1000e, nvme)
                   └──────────┬──────────┘
                              │
                   ┌──────────▼──────────┐
                   │  Linux PCI API      │ pci_read_config_*, pci_iomap, etc.
                   └──────────┬──────────┘
                              │
                   ┌──────────▼──────────┐
                   │  PCI Compatibility  │ Shim layer
                   │      Shim           │
                   └──────────┬──────────┘
                              │
                   ┌──────────▼──────────┐
                   │  EMBODIOS PCI Core  │ Low-level PCI enumeration
                   └─────────────────────┘
```

**Key Files:**

```
kernel/linux_compat/include/linux/
├── pci.h                  - PCI device/driver structures
└── pci_ids.h              - PCI vendor/device ID definitions

kernel/linux_compat/pci/
├── pci.c                  - Core PCI API implementation
├── probe.c                - Device enumeration and probing
├── msi.c                  - MSI/MSI-X interrupt support
└── access.c               - Config space read/write

kernel/pci/                - EMBODIOS native PCI subsystem
├── pci_scan.c             - Scan PCI bus
├── pci_config.c           - Config space access (I/O ports or MMIO)
└── pci_bar.c              - BAR mapping
```

**PCI Device Enumeration Flow:**

```c
// kernel/linux_compat/pci/probe.c

static int pci_scan_and_probe(void) {
    // 1. Scan PCI bus (use EMBODIOS native code)
    struct embodi_pci_device *native_devs = embodi_pci_scan_bus();

    // 2. Convert to Linux pci_dev structures
    for (int i = 0; native_devs[i].valid; i++) {
        struct pci_dev *dev = kzalloc(sizeof(*dev), GFP_KERNEL);

        dev->vendor = native_devs[i].vendor_id;
        dev->device = native_devs[i].device_id;
        dev->subsystem_vendor = native_devs[i].subsystem_vendor;
        dev->subsystem_device = native_devs[i].subsystem_device;
        dev->class = native_devs[i].class_code;

        // Copy BAR info
        for (int j = 0; j < 6; j++) {
            dev->resource[j].start = native_devs[i].bars[j].base;
            dev->resource[j].end = native_devs[i].bars[j].base +
                                    native_devs[i].bars[j].size - 1;
        }

        // 3. Try to match with registered drivers
        pci_device_probe(dev);
    }

    return 0;
}

// Called during kernel init
subsys_initcall(pci_scan_and_probe);
```

**Config Space Access:**

```c
// kernel/linux_compat/pci/access.c

int pci_read_config_dword(struct pci_dev *dev, int where, u32 *val) {
    // Map to EMBODIOS PCI config space access
    *val = embodi_pci_config_read32(dev->bus->number, dev->devfn, where);
    return 0;
}

int pci_write_config_dword(struct pci_dev *dev, int where, u32 val) {
    embodi_pci_config_write32(dev->bus->number, dev->devfn, where, val);
    return 0;
}
```

**BAR Mapping:**

```c
// kernel/linux_compat/pci/pci.c

void __iomem *pci_iomap(struct pci_dev *dev, int bar, unsigned long maxlen) {
    struct resource *res = &dev->resource[bar];

    if (!res->start) {
        return NULL;
    }

    unsigned long len = resource_size(res);
    if (maxlen && len > maxlen) {
        len = maxlen;
    }

    // Map physical address to virtual
    return embodi_map_physical(res->start, len);
}

void pci_iounmap(struct pci_dev *dev, void __iomem *addr) {
    embodi_unmap_physical(addr);
}
```

**MSI/MSI-X Support:**

```c
// kernel/linux_compat/pci/msi.c

int pci_enable_msi(struct pci_dev *dev) {
    // Find MSI capability
    int cap_pos = pci_find_capability(dev, PCI_CAP_ID_MSI);
    if (!cap_pos) {
        return -EINVAL;
    }

    // Allocate IRQ vector
    int irq = embodi_irq_alloc_vector();

    // Write MSI address/data to config space
    u64 msi_addr = embodi_irq_get_msi_addr(irq);
    u32 msi_data = embodi_irq_get_msi_data(irq);

    pci_write_config_dword(dev, cap_pos + PCI_MSI_ADDRESS_LO,
                           (u32)msi_addr);
    pci_write_config_dword(dev, cap_pos + PCI_MSI_ADDRESS_HI,
                           (u32)(msi_addr >> 32));
    pci_write_config_word(dev, cap_pos + PCI_MSI_DATA, msi_data);

    // Enable MSI
    u16 ctrl;
    pci_read_config_word(dev, cap_pos + PCI_MSI_FLAGS, &ctrl);
    ctrl |= PCI_MSI_FLAGS_ENABLE;
    pci_write_config_word(dev, cap_pos + PCI_MSI_FLAGS, ctrl);

    dev->irq = irq;
    return 0;
}
```

**Deliverables:**
- ✅ PCI bus enumeration
- ✅ Config space read/write
- ✅ BAR mapping (pci_iomap/pci_iounmap)
- ✅ MSI/MSI-X interrupt allocation
- ✅ Device probing infrastructure

---

### Chapter 3: DMA Infrastructure

**Goal:** Support DMA operations for drivers

**DMA Allocation:**

```c
// kernel/linux_compat/mm/dma.c

void *dma_alloc_coherent(struct device *dev, size_t size,
                         dma_addr_t *dma_handle, gfp_t gfp) {
    // Allocate physically contiguous memory
    void *cpu_addr = embodi_alloc_contiguous(size);
    if (!cpu_addr) {
        return NULL;
    }

    // Get physical address (identity mapped in EMBODIOS)
    *dma_handle = embodi_virt_to_phys(cpu_addr);

    return cpu_addr;
}

void dma_free_coherent(struct device *dev, size_t size,
                       void *cpu_addr, dma_addr_t dma_handle) {
    embodi_free_contiguous(cpu_addr, size);
}
```

**Scatter-Gather Lists:**

```c
// kernel/linux_compat/include/linux/scatterlist.h

struct scatterlist {
    unsigned long page_link;
    unsigned int offset;
    unsigned int length;
    dma_addr_t dma_address;
};

// kernel/linux_compat/lib/scatterlist.c

void sg_init_table(struct scatterlist *sgl, unsigned int nents) {
    memset(sgl, 0, sizeof(*sgl) * nents);
}

void sg_set_buf(struct scatterlist *sg, const void *buf, unsigned int buflen) {
    sg->dma_address = embodi_virt_to_phys(buf);
    sg->length = buflen;
}

int dma_map_sg(struct device *dev, struct scatterlist *sg,
               int nents, enum dma_data_direction dir) {
    // In EMBODIOS, physical = virtual (identity mapped)
    // So DMA addresses are already set
    return nents;
}
```

**Deliverables:**
- ✅ dma_alloc_coherent/dma_free_coherent
- ✅ Scatter-gather list support
- ✅ dma_map_sg/dma_unmap_sg
- ✅ DMA address translation (virt_to_phys)

---

### Chapter 4: VirtIO Network Driver

**Goal:** Port VirtIO net driver (simplest real-world driver)

**Why VirtIO First?**
- Designed for virtualization (QEMU, VirtualBox)
- Simple ring buffer interface
- Well-documented spec
- Only ~2000 LOC
- Proves the shim works

**VirtIO Architecture:**

```
┌────────────────────────────┐
│   Linux Network Stack      │  (Future: integrate with EMBODIOS)
└────────────┬───────────────┘
             │
┌────────────▼───────────────┐
│   virtio_net.c             │  Unmodified Linux driver
└────────────┬───────────────┘
             │
┌────────────▼───────────────┐
│   VirtIO Core (virtio.c)   │  VirtIO ring buffer handling
└────────────┬───────────────┘
             │
┌────────────▼───────────────┐
│   PCI Transport            │  VirtIO-PCI binding
│   (virtio_pci_common.c)    │
└────────────┬───────────────┘
             │
┌────────────▼───────────────┐
│   Linux Compat Shim        │  kmalloc, request_irq, etc.
└────────────────────────────┘
```

**Files to Port (from Linux):**

```
drivers/virtio/
├── virtio.c                  - VirtIO core (~500 LOC)
├── virtio_ring.c             - Ring buffer handling (~800 LOC)
└── virtio_pci_common.c       - PCI transport (~600 LOC)

drivers/net/
└── virtio_net.c              - VirtIO net driver (~2000 LOC)
```

**Integration Steps:**

1. **Copy Linux driver files**:
```bash
cp linux/drivers/virtio/virtio.c kernel/drivers/virtio/
cp linux/drivers/virtio/virtio_ring.c kernel/drivers/virtio/
cp linux/drivers/net/virtio_net.c kernel/drivers/net/
```

2. **Add missing headers** (these are just typedefs/macros):
```c
// kernel/linux_compat/include/linux/virtio.h
// kernel/linux_compat/include/linux/virtio_config.h
// kernel/linux_compat/include/linux/netdevice.h
```

3. **Implement minimal network stack shim**:
```c
// kernel/linux_compat/net/core.c

struct sk_buff *alloc_skb(unsigned int size, gfp_t priority) {
    struct sk_buff *skb = kzalloc(sizeof(*skb) + size, priority);
    skb->data = (void*)(skb + 1);
    skb->len = size;
    return skb;
}

void kfree_skb(struct sk_buff *skb) {
    kfree(skb);
}

int netif_rx(struct sk_buff *skb) {
    // For now: print packet and discard
    pr_info("RX packet: %d bytes\n", skb->len);
    kfree_skb(skb);
    return 0;
}
```

4. **Register driver**:
```c
// kernel/init/main.c

static int virtio_net_init(void) {
    return pci_register_driver(&virtio_pci_driver);
}
device_initcall(virtio_net_init);
```

**Testing:**

```bash
# QEMU with VirtIO net
qemu-system-x86_64 \
    -kernel embodios.elf \
    -device virtio-net-pci,netdev=net0 \
    -netdev user,id=net0

# Expected output:
# [  0.123] virtio-pci 0000:00:03.0: PCI INT A -> GSI 11 (level, low) -> IRQ 11
# [  0.125] virtio-pci 0000:00:03.0: virtio_net: TX ring 0 has 256 entries
# [  0.127] virtio-pci 0000:00:03.0: virtio_net: RX ring 0 has 256 entries
```

**Deliverables:**
- ✅ VirtIO PCI transport working
- ✅ VirtIO ring buffers working
- ✅ VirtIO net driver loads
- ✅ Can detect link up
- ✅ Can receive packets (even if discarded)

---

### Chapter 5: Intel e1000e Driver

**Goal:** Real hardware NIC support (not just QEMU)

**Why e1000e?**
- Common in Intel hardware (NUC, laptops)
- Well-documented (Intel provides spec)
- Linux driver is mature (~10,000 LOC)
- Proves compatibility shim works on real hardware

**Integration:**

```bash
# Copy Intel e1000e driver (unmodified)
cp -r linux/drivers/net/ethernet/intel/e1000e/ kernel/drivers/net/
```

**Additional APIs needed:**

```c
// kernel/linux_compat/include/linux/ethtool.h
// kernel/linux_compat/include/linux/mii.h
// kernel/linux_compat/include/linux/phy.h
```

**Testing on Real Hardware:**

```bash
# Boot EMBODIOS on Intel NUC
# Expected output:
# [  0.234] e1000e 0000:00:1f.6: Interrupt Throttling Rate (ITR) set to dynamic conservative mode
# [  0.245] e1000e 0000:00:1f.6: eth0: (PCI Express:2.5GT/s:Width x1) 00:1e:67:89:ab:cd
# [  0.247] e1000e 0000:00:1f.6: eth0: Intel(R) PRO/1000 Network Connection
# [  0.249] e1000e 0000:00:1f.6: eth0: MAC: 11, PHY: 12, PBA No: FFFFFF-0FF
```

**Deliverables:**
- ✅ e1000e driver loads on real hardware
- ✅ PHY (physical layer) detection works
- ✅ Link status detection
- ✅ Can send/receive packets

---

### Chapter 6: NVMe Driver

**Goal:** Load AI models from NVMe SSD

**Why NVMe?**
- Modern SSDs all use NVMe (replaces AHCI/SATA)
- Fast (multi-GB/s bandwidth)
- Needed for large models (Mistral-7B is 4.1 GB)
- Linux driver is clean (~5000 LOC)

**NVMe Overview:**

```
┌─────────────────────────┐
│   File System           │  (Future: simple read-only FS)
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   Block Layer           │  read_block(lba, buffer)
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   nvme.ko               │  Linux NVMe driver (unmodified)
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│   Linux Compat Shim     │  request_irq, dma_alloc, etc.
└─────────────────────────┘
```

**NVMe Architecture:**

```c
// NVMe uses two types of queues:

1. Admin Queue (AQ):
   - Commands: Identify, Create I/O Queue, Delete Queue
   - One per controller

2. I/O Queues (IOQ):
   - Commands: Read, Write, Flush
   - Many per controller (up to 64K)

Each queue has:
- Submission Queue (SQ) - host writes commands here
- Completion Queue (CQ) - device writes completions here
```

**Integration:**

```bash
# Copy Linux NVMe driver
cp -r linux/drivers/nvme/host/ kernel/drivers/nvme/
```

**Additional APIs needed:**

```c
// Block layer stubs (minimal, no full VFS)
// kernel/linux_compat/include/linux/blkdev.h
// kernel/linux_compat/include/linux/bio.h

struct request_queue *blk_alloc_queue(gfp_t gfp);
void blk_cleanup_queue(struct request_queue *q);
```

**Simple Block Read API:**

```c
// kernel/drivers/block/embodios_block.c

int nvme_read_sectors(u64 lba, u32 count, void *buffer) {
    struct nvme_command cmd = {
        .rw.opcode = nvme_cmd_read,
        .rw.nsid = 1,  // namespace 1
        .rw.slba = lba,
        .rw.length = count - 1,
    };

    // Submit to NVMe I/O queue
    return nvme_submit_sync_cmd(nvme_queue, &cmd, buffer, count * 512);
}

// Load model from NVMe
void load_model_from_nvme(const char *model_path) {
    u64 lba = find_file_lba(model_path);  // Simple partition table
    u32 size_sectors = get_file_size_sectors(model_path);

    void *model_data = vmalloc(size_sectors * 512);
    nvme_read_sectors(lba, size_sectors, model_data);

    // Load GGUF model
    struct gguf_context *ctx = gguf_load(model_data, size_sectors * 512);
}
```

**Testing:**

```bash
# Boot EMBODIOS with NVMe SSD containing model
# Expected output:
# [  0.456] nvme 0000:01:00.0: pci function 0000:01:00.0
# [  0.458] nvme nvme0: 16/0/0 default/read/poll queues
# [  0.460] nvme nvme0: Ignoring bogus Namespace Identifiers
# [  0.462]  nvme0n1: p1
# [  0.500] Loading model from nvme0n1p1:/models/tinyllama-q4km.gguf
# [  0.650] GGUF: TinyLlama-1.1B-Chat-v1.0 (700 MB) loaded
```

**Deliverables:**
- ✅ NVMe driver loads and detects SSD
- ✅ Can read blocks from NVMe
- ✅ Simple partition table parser
- ✅ Load GGUF model from NVMe successfully

---

## Driver Priority and Development Phases

### Phase 1: Foundation
- Core compatibility shim
- PCI subsystem

**Goal:** PCI enumeration working

### Phase 2: First Driver
- DMA infrastructure
- VirtIO net (basic)

**Goal:** Ping works in QEMU

### Phase 3: Real Hardware
- VirtIO net (complete)
- Intel e1000e

**Goal:** Network on real hardware (Intel NUC)

### Phase 4: Storage
- NVMe driver
- Simple block layer

**Goal:** Load models from SSD

### Phase 5: Optimization
- Driver stability
- Performance tuning

**Goal:** Production-ready drivers

---

## Testing Strategy

### Unit Tests

```c
// Test kmalloc
void test_kmalloc(void) {
    void *ptr = kmalloc(1024, GFP_KERNEL);
    assert(ptr != NULL);
    kfree(ptr);
}

// Test spinlock
void test_spinlock(void) {
    spinlock_t lock = SPIN_LOCK_UNLOCKED;
    spin_lock(&lock);
    assert(lock.locked == 1);
    spin_unlock(&lock);
    assert(lock.locked == 0);
}
```

### Integration Tests

```bash
# Test PCI enumeration
./test_pci.sh
# Expected: List of PCI devices

# Test VirtIO net
./test_virtio_net.sh
# Expected: Link up message

# Test e1000e on real hardware
./test_e1000e_real.sh
# Expected: eth0 interface up

# Test NVMe
./test_nvme.sh
# Expected: Read 1 MB from SSD successfully
```

### Compatibility Validation

**Goal:** Ensure drivers work identically to Linux

```python
# compare_with_linux.py
# Compare EMBODIOS driver output with Linux

import subprocess

def test_pci_devices():
    # Run on EMBODIOS
    embodios_out = run_embodios("lspci")

    # Run on Linux
    linux_out = subprocess.check_output(["lspci"])

    assert embodios_out == linux_out

def test_network_ping():
    # Ping from EMBODIOS
    embodios_ping = run_embodios("ping -c 1 8.8.8.8")

    # Should get ICMP reply
    assert "1 packets transmitted, 1 received" in embodios_ping
```

---

## Performance Targets

**Network (VirtIO / e1000e):**
- Throughput: 1 Gbps (line rate)
- Latency: <1ms (ping RTT)

**Storage (NVMe):**
- Sequential read: 2 GB/s
- Random read (4KB): 500K IOPS
- Model load time: <500ms for 700 MB TinyLlama

---

## Success Criteria

**Pillar 2 is complete when:**

1. ✅ VirtIO net driver works in QEMU
2. ✅ Intel e1000e driver works on real hardware (Intel NUC)
3. ✅ Can ping external host (8.8.8.8)
4. ✅ NVMe driver reads from SSD
5. ✅ Can load GGUF model from NVMe
6. ✅ Drivers use <50 compatibility APIs
7. ✅ Zero modifications to Linux driver code

---

## Future Drivers (Post-v1.0)

**v1.1 Targets:**
- USB 3.0 (xHCI) - for external storage
- Graphics (Intel i915) - for console output
- Audio (Intel HDA) - for TTS output

**v2.0 Targets:**
- GPU (NVIDIA/AMD) - for AI inference acceleration
- Wi-Fi (Intel iwlwifi) - for wireless networking
- Bluetooth - for wireless peripherals

---

## Links

- [[Three-Strategic-Pillars|Three Strategic Pillars]] | [[Pillar-3:-Performance-Optimization|Pillar 3: Performance Optimization]]
- [[Home|↑ Back to Index]]

---

#embodios #drivers #linux-compatibility #pci #virtio #nvme #e1000e #pillar-2
