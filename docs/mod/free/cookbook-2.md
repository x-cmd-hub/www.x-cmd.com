---
url: /mod/free/cookbook-2.md
---

# macOS Memory Model Deep Dive | x free Design Philosophy

## Why is macOS Memory So Complex?

If you've used Linux's `free` command and then looked at macOS's `vm_stat`, you might be confused—why is macOS memory statistics so messy? `wired`, `active`, `inactive`, `speculative`, `throttled`, `purgeable`, `occupied`... these terms are overwhelming.

**The root cause is that macOS adopts complex memory compression and layered caching mechanisms.**

Linux uses a simple Swap (swap to disk) strategy, while macOS, to balance performance and SSD lifespan, introduced the Memory Compressor—compressing inactive memory pages and keeping them in memory rather than writing directly to disk.

## Core Insight: x-cmd's Identity Model

**First, a disclaimer: This is not a model from official macOS documentation—it's an original memory understanding framework created by the x-cmd team.**

Facing macOS's complex memory statistics, we developed a **concise identity**:

```
app + purgeable + cache = active + inactive + spec
```

The profound meaning of this equation:
- **Detail layer (left)**: Understanding memory by **purpose**—application data, purgeable cache, file cache
- **vm_stat layer (right)**: Understanding memory by **state**—active pages, inactive pages, speculative pages

**Why is this identity important?**

It establishes a **mathematical mapping** between the two perspectives. Users can understand "what is my memory being used for" at the Detail layer (application, cache, reclaimable), while knowing which physical states in the vm_stat layer these correspond to.

**The value of this model**:
- **Avoids information overload**: Simplifies from vm_stat's 10+ fields to 6 concepts
- **Retains core insight**: Which memory is user data, which is reclaimable, which is system reserved
- **Verifiability**: Although there's 1-2% statistical error, the identity basically holds, proving the model is reliable

## Detail Layer and vm_stat Layer: Dual Representation of Memory

The core design of `x free` is the **dual-layer view**:

```
Detail layer (conceptual view): wired  compressed  app  purgeable  cache  available
                                      ↓         ↓      ↓        ↓       ↓         ↓
vm_stat layer (raw counters): wired   occupied    -        -       -   spec+throt+free
```

### Detail Layer: User-Oriented Conceptual View

This layer answers **"what is memory being used for"**:

| Field | Meaning | UI Metaphor |
|-------|---------|-------------|
| **wired** | Kernel reserved memory (Pages wired down) | 🔴 **Red** - Fully locked, cannot be reclaimed |
| **compressed** | Compressed data | 🔴 **Red** - Occupied, though compressed still locked |
| **app** | Application working set | 🔴 **Red** - Actively used app memory |
| **purgeable** | Purgeable cache | 🟢 **Green** + **Underline** - Reclaimable marker |
| **cache** | File cache | 🟢 **Green** + **Underline** - Reclaimable marker |
| **available** | Immediately allocatable | 🟢 **Green** - Truly "free" |

**Color Coding Meaning:**
- 🔴 **Red = Currently Occupied**: Memory currently being used by system or applications
- 🟢 **Green = Free or Likely Reclaimable**: `purgeable`, `cache`, `available`, and vm_stat layer's `free/spec/throt`
- **Underline = Sum Relationship**: `purgeable + cache + app = active + inactive`

**Note on app Color:**
While theoretically some app memory (inactive) can be compressed or swapped, we cannot accurately distinguish active/inactive app (estimation errors may cause mismatch with total). For conservative estimation, `app` is marked in red and **not counted in `reusable`**. Only clearly reclaimable `purgeable` and `cache` are counted as reusable.

### vm_stat Layer: Raw Counter View

This layer shows **raw counters from the vm_stat command**:

| Field | Corresponding Pages | Description |
|-------|---------------------|-------------|
| **wired** | Pages wired down | Same as Detail layer |
| **compressed** | Pages occupied by compressor | Physical pages occupied by compressor |
| **active** | Pages active | Recently active anonymous pages |
| **inactive** | Pages inactive | Inactive but uncompressed pages |
| **free** | Pages free | Completely free |
| **spec** | Pages speculative | Pre-allocated pages |
| **throt** | Pages throttled | Throttled pages (background app limits) |

### Detail Layer Field Reference

| Field | Calculation | Detailed Description |
|-------|-------------|----------------------|
| **hardware** | `hw.memsize - hw.memsize_usable` | **Hardware reserved memory**. Permanently used by firmware, GPU, EFI, etc. OS cannot manage or use. On 128GiB Macs, typically ~1.8-1.9 GiB is reserved |
| **wired** | `Pages wired down` | **Kernel reserved memory**. Includes kernel code, drivers, critical structures, and memory locked via `mlock()`. **Cannot be swapped or compressed**. Under memory pressure, the only completely non-reclaimable part |
| **compressed** | `Pages occupied by compressor` | **Compressed data size**. Physical pages occupied by memory compressor. Still occupied despite compression, cannot be used for other purposes |
| **app** | `Anonymous pages - Pages purgeable` | **Application working set**. Anonymous memory actually used by apps (excluding purgeable). Marked red because reclaimable portion cannot be accurately distinguished |
| **purgeable** | `Pages purgeable` | **Reclaimable cache**. App-marked memory that can be purged or swapped under pressure. Counted as reclaimable memory |
| **cache** | `File-backed pages` | **File cache**. Memory pages mapped from files, can be reclaimed. Counted as reclaimable memory |
| **available** | `Pages free + Pages throttled` | **Immediately allocatable**. Truly free memory (excluding speculative). Memory the system can allocate to new requests immediately |

**Why don't `purgeable/cache` in Detail layer have direct counterparts in vm_stat layer?**

Because they are scattered in `active/inactive`—macOS purgeable memory is a **marker**, not an independent page type. `vm_stat` sees physical page states, while `purgeable` is a logical attribute.

## Identities: Mathematical Expression of Data Consistency

```
total ≈ wired + compressed + app + purgeable + cache + available
available = free + spec + throt
app + purgeable + cache = active + inactive  (Detail layer sum = vm_stat layer sum)
```

The last line is the deep meaning of underlines in `x free`: **establishing mapping between Detail layer and vm_stat layer through visual alignment and mathematical identity**.

## Design Philosophy: Why These Concepts?

### 1. Positioning: The Middle Layer

`x free` is positioned as: **More professional than GUI (Activity Monitor), easier than vm_stat**.

| Tool | Characteristics | Problem |
|------|-----------------|---------|
| Activity Monitor | Too simplified (App/Wired/Compressed/Used only) | Insufficient info, can't understand memory allocation |
| vm_stat | Too low-level (raw page counts) | Hard to understand, abstract concepts |
| **x free** | Middle ground—professional yet understandable | ✅ Balance between professionalism and readability |

### 2. Naming Anchored to vm_stat

Naming principle: **Use vm_stat terminology directly, avoid introducing unnecessary new concepts**.

| x free Field | Source | Why not create new terms? |
|--------------|--------|---------------------------|
| `wired` | `Pages wired down` | Direct use, users can cross-reference vm_stat |
| `compressed` | `Pages occupied by compressor` | Direct use, clear and explicit |
| `free` | `Pages free` | Direct use, consistent with system |
| `spec` | `Pages speculative` | Abbreviation but recognizable |

**Deliberately avoided terms**:
- No Linux `buff/cache`, `shared` concepts (avoid cross-platform confusion)
- No new terminology system detached from vm_stat (maintain comparability)

### 3. Detail Layer Introduces Limited Intuitive Concepts

Based on vm_stat, only introduce 3 new concepts:

| New Concept | Meaning | Reason for Introduction |
|-------------|---------|-------------------------|
| **reusable** | Reclaimable memory (purgeable + cache + available) | Avoid confusion with vm_stat's `free` and Detail's `available` |
| **app** | Application working set (Anonymous - purgeable) | More intuitive than `anonymous`, avoids Linux `anon` concept |
| **cache** | File cache (File-backed pages) | Intuitive, similar to Linux but different implementation |

**Why not introduce more concepts?**
- Each new concept adds cognitive burden
- Goal is to find balance between "complete understanding" and "easy understanding"

### 4. Value of Identities (Approximate Equalities)

**Question**: Why allow 1-2% discrepancy instead of exact equality?

**Answer**:
1. **Physical reality**: vm_stat is not an atomic snapshot, counters collected at different times
2. **Kernel dynamics**: Kernel may be allocating/reclaiming memory during collection
3. **Model value**: Despite approximation, identities help users build **complete memory concept model**

```
app + purgeable + cache ≈ active + inactive + spec
```

This approximate identity through **underline visual cues** helps users understand: **same physical memory, different representations at different abstraction layers**.

**Design Trade-offs**:
- Precision vs Understandability: Choose the latter
- Completeness vs Simplicity: Achieve both through layering (Mem/Detail/vm_stat)

### Design Principles Summary

```
┌─────────────────────────────────────────────────────────┐
│  x free Design Principles                                │
├─────────────────────────────────────────────────────────┤
│  1. Middle layer: Professional < x free < Low-level     │
│  2. Naming anchor: Direct vm_stat terminology use       │
│  3. Limited concepts: Only 3 necessary new concepts     │
│  4. Approximation has value: Concept model > precision  │
│  5. Visual metaphor: Color + underline = max density    │
└─────────────────────────────────────────────────────────┘
```

### Design Evolution: From Identity Failure to the Hardware Column

**This is not an error—it's the story of a design journey.**

In early versions of `x free`, we relied on a core identity to validate data correctness:
```
app + purgeable + cache = active + inactive
```

On a **32GiB Mac**, this equation seemed to "basically hold"—the discrepancy was only a few hundred MiB, within acceptable range. We attributed it to timing differences or kernel dynamic allocation.

But when we deployed the code to a **128GiB Mac**, the problem became undeniable:
- `vm_stat` counters added up to only **~126GiB**
- **Missing a full 1.9GiB** (not just a few hundred MiB!)
- If this were statistical error, the rate would be **1.5%**—completely unacceptable

**The Investigation**:
1. **Suspected calculation error**: Checked AWK scripts, confirmed no overflow or rounding issues
2. **Suspected vm_stat omission**: Compared `vm_stat` with `sysctl hw.memsize`, confirmed the latter really is 128GiB
3. **Key discovery**: `sysctl hw.memsize_usable` returned **126.1GiB**
4. **Truth revealed**: `hw.memsize - hw.memsize_usable = 1.9GiB`—exactly the missing amount

**What is Hardware Reserved Memory?**
```
hw.memsize          : 128.0 GiB  (Total hardware memory)
hw.memsize_usable   : 126.1 GiB  (OS usable memory)
hardware reserved   :   1.9 GiB  (Firmware/GPU/EFI usage)
```

**Where did this memory go?**
- **Firmware code**: EFI/UEFI firmware reserved regions loaded at boot
- **GPU memory mapping**: Reserved memory mapping for integrated or discrete GPUs
- **System management**: Secure Enclave and other security regions on Apple Silicon
- **Memory alignment overhead**: Alignment costs for large-page memory management

**Why wasn't it obvious on 32GiB machines?**
- 32GiB machines reserve about **0.8GiB** (2.5%)
- 128GiB machines reserve about **1.9GiB** (1.5%)
- Similar percentages, but vastly different absolute values (0.8 vs 1.9)
- On 32GiB, 0.8GiB was easy to dismiss as "kernel overhead"

**Design Decision: Add the Hardware Column**

This discovery led us to add the `hardware` column to the UI:
- **Color**: Dim Red—indicating "permanently occupied, OS cannot manage"
- **Position**: Leftmost column—indicating "deducted from total first"
- **Purpose**: Explaining why `vm_stat` cannot see all memory

This is the design philosophy of `x free`: **Not masking complexity, but clearly presenting it.**

## wired: Special Kernel Memory

**Special nature of wired memory**:

| Type | Can swap | Can compressed | Description |
|------|----------|----------------|-------------|
| **wired** | ❌ **NO** | ❌ **NO** | **Kernel locked, completely non-reclaimable** |
| compressed | ❌ NO | ✅ Already compressed | Already compressed in memory |
| app | ⚠️ Partially | ✅ Partially | inactive portion reclaimable, but cannot distinguish accurately |
| purgeable | ✅ Yes | ✅ Yes | Can be cleared anytime |
| cache | ✅ Yes | ✅ Yes | File cache |
| available | N/A | N/A | Already free |

**Color Note**: Red only indicates "currently occupied", not completely non-reclaimable. However, `wired` is indeed the only completely non-reclaimable type, while `app` is marked red and not counted in `reusable` due to inability to accurately estimate reclaimable portions.

## UI Design Philosophy

`x free` interface design follows the **"cognitive layering"** principle:

1. **First row Mem/Swap**: Highest overview, answering "is memory sufficient"
2. **Detail layer**: Conceptual abstraction, answering "what is memory being used for"
3. **vm_stat layer**: Raw details, answering "how exactly is it counted at the low level"

**Meaning of indentation and blank lines:**
- 2-column indentation: Pushes content from the beginning of the line, visually forming a unified reading block
- Blank line separation: In `-c` repeat mode, sufficient visual gaps between each output

**Underline rather than reverse video:**
- Reverse video is too abrupt and grabs attention
- Underline gently hints "this is a group with mathematical relationships"

## From vm_stat to Detail: Information Recoding

Raw `vm_stat` output:
```
Pages wired down: 823142
Pages occupied by compressor: 456789
Pages active: 1234567
Pages inactive: 987654
Pages speculative: 12345
Pages throttled: 0
Pages free: 567890
```

After `x free` recoding:
```
wired  compressed  app       purgeable  cache   available
3.2 Gi  10.4 Gi     10.7 Gi   341 Mi     5.5 Gi  837.5 Mi
```

**Value of recoding:**
- From "page counts" to "human-readable units"
- From "raw states" to "conceptual purposes"
- From "isolated numbers" to "color-coded systems"

This is the design philosophy of `x free`: **making the complex macOS memory model understandable, inferable, and actionable**.
