# Lian ([@derLogik](https://github.com/derLogik))

> Building toward **LLM inference engine** mastery — vLLM internals, KV cache, prefix caching, CUDA/Triton kernels.

## Current focus

- Hand-writing Qwen3-1.7B inference loop + profile driver on RTX 3070 Laptop (BF16, memory-bound regime)
- Content-hashed block-pool prefix caching, benchmarked against vLLM v1 `block_pool.py`
- vLLM source navigation: `v1/engine/core` → `v1/core/sched` → `v1/core/kv_cache_manager` → `v1/worker/gpu_model_runner`

## Stack

PyTorch · vLLM · CUDA · Triton (learning) · ModelScope · Linux / WSL2

## Writing

- *(Coming)* Bilingual blog series on prefix cache trade-offs in 3070-class GPUs
- *(Coming)* [`qwen3-prefix-cache-bench`](https://github.com/derLogik/qwen3-prefix-cache-bench) — reproducible vanilla vs prefix cache benchmark

## Reach out

Open to inference engine collaborations. Email / Twitter / 知乎 — happy to discuss vLLM internals, KV cache designs, kernel-level perf.

---

<sub>BS, Shandong University of Technology, Information & Computing Science (2025). China-based.</sub>
