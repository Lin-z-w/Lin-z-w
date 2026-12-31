# Zhiwei Lin

Systems researcher and engineer focusing on **LLM Inference Infrastructure**, **Distributed KV Cache Systems**, and **Networked Systems**.

## Open Source Contributions

- **[kvcache-ai/Mooncake](https://github.com/kvcache-ai/Mooncake)** — **20k+ LOC** · **[24 Merged PRs](https://github.com/kvcache-ai/Mooncake/pulls?q=is%3Apr+author%3ALin-z-w+is%3Amerged)**
  - Multi-tenant KV cache isolation (scoped key & metadata isolation, tenant identity propagation across object RPCs and async storage tasks).
  - Dynamic & strict tenant quota control plane (master admission, `etcd` quota connector, lock-free quota charge/release accounting, eviction, metrics, and snapshots).
  - Storage lifecycle & control APIs (fixed soft-pin lifecycle, graceful segment mount/unmount APIs, and RDMA/HA reliability fixes).
- **[vllm-project/vllm](https://github.com/vllm-project/vllm)** — **[#48069](https://github.com/vllm-project/vllm/pull/48069)** *(Merged)*
  - Added tenant ID support to `MooncakeStoreConnector`.
- **[sgl-project/sglang](https://github.com/sgl-project/sglang)** — **[#30256](https://github.com/sgl-project/sglang/pull/30256)** *(Merged)*
  - Added Mooncake tenant ID support for multi-tenant KV cache serving.

## Selected Research

- **[LIFE](https://github.com/Lin-z-w/LIFE)** (`C` · Apache-2.0) — Congestion control for ambiguous signals in LEO satellite networks.

## Focus & Stack

`C++` · `C` · `Python` · Distributed KV Cache · LLM Serving (`Mooncake`, `vLLM`, `SGLang`) · Networked Systems
