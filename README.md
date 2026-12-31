<div align="right">
  <a href="#中文简介">中文</a>
</div>

# Hi, I'm Zhiwei Lin 👋

**2nd-year M.S. Student @ University of Chinese Academy of Sciences (UCAS)** | **B.S. in Computer Science @ Nanjing University (NJU)**

29 merged upstream PRs across LLM inference and cloud-native systems — including **20k+ LOC / [24 merged PRs](https://github.com/kvcache-ai/Mooncake/pulls?q=is%3Apr+author%3ALin-z-w+is%3Amerged)** in **[Mooncake](https://github.com/kvcache-ai/Mooncake)**, with end-to-end multi-tenant KV cache integration landed in **[vLLM](https://github.com/vllm-project/vllm/pull/48069)** and **[SGLang](https://github.com/sgl-project/sglang/pull/30256)**.

🔭 **Current Focus**
- **LLM Inference Infrastructure & Distributed KV Cache**: multi-tenant isolation, dynamic quota control planes, lock-free accounting, and prefix-cache resilience.
- **Networked Systems**: congestion control for LEO satellite networks, datacenter and collective networking.

---

## Open Source Contributions

| Project | Merged PRs | What the PRs Cover | Highlights |
| :--- | :---: | :--- | :--- |
| **[Mooncake](https://github.com/kvcache-ai/Mooncake)** | **24** *(20k+ LOC)* | Multi-tenant KV cache isolation, dynamic/strict quota control plane, lock-free accounting, soft-pin lifecycle, segment mount/unmount APIs, RDMA & HA reliability | [#3162](https://github.com/kvcache-ai/Mooncake/pull/3162) Lock-free tenant quota charge/release<br>[#2612](https://github.com/kvcache-ai/Mooncake/pull/2612) Strict multi-tenant quota admission<br>[#2549](https://github.com/kvcache-ai/Mooncake/pull/2549) Dynamic tenant quota admin, eviction, metrics & snapshots<br>[#2909](https://github.com/kvcache-ai/Mooncake/pull/2909) Fixed soft-pin lifecycle<br>[#2065](https://github.com/kvcache-ai/Mooncake/pull/2065) Graceful segment unmount APIs |
| **[vLLM](https://github.com/vllm-project/vllm)** | **1** | End-to-end multi-tenant KV connector integration | [#48069](https://github.com/vllm-project/vllm/pull/48069) Add tenant ID support to `MooncakeStoreConnector` |
| **[SGLang](https://github.com/sgl-project/sglang)** | **1** | End-to-end multi-tenant KV cache serving integration | [#30256](https://github.com/sgl-project/sglang/pull/30256) Add Mooncake tenant ID support |
| **[kvcache-blog](https://github.com/kvcache-ai/kvcache-blog)** | **2** | KV cache blog & calculator improvements | [#25](https://github.com/kvcache-ai/kvcache-blog/pull/25), [#17](https://github.com/kvcache-ai/kvcache-blog/pull/17) |
| **[Fluid](https://github.com/fluid-cloudnative/fluid)** | **1** | Cloud-native data orchestration (CNCF) | [#3866](https://github.com/fluid-cloudnative/fluid/pull/3866) |

<details>
<summary>All 24 merged Mooncake PRs</summary>

| PR | Summary |
| :--- | :--- |
| [#3244](https://github.com/kvcache-ai/Mooncake/pull/3244) | Harden Put/Upsert completion against promotion lifecycle |
| [#3162](https://github.com/kvcache-ai/Mooncake/pull/3162) | Make tenant quota charge and release lock-free |
| [#3082](https://github.com/kvcache-ai/Mooncake/pull/3082) | Document multi-model KV cache isolation |
| [#2909](https://github.com/kvcache-ai/Mooncake/pull/2909) | Add fixed soft pin lifecycle |
| [#2822](https://github.com/kvcache-ai/Mooncake/pull/2822) | Expose client metrics HTTP config to Python |
| [#2755](https://github.com/kvcache-ai/Mooncake/pull/2755) | Allow configuring client tenant ID |
| [#2687](https://github.com/kvcache-ai/Mooncake/pull/2687) | Add etcd tenant quota connector |
| [#2612](https://github.com/kvcache-ai/Mooncake/pull/2612) | Implement strict multi-tenant quota admission |
| [#2549](https://github.com/kvcache-ai/Mooncake/pull/2549) | Complete dynamic tenant quota admin, eviction, metrics, and snapshots |
| [#2492](https://github.com/kvcache-ai/Mooncake/pull/2492) | Dynamic tenant quota master admission |
| [#2358](https://github.com/kvcache-ai/Mooncake/pull/2358) | Add tenant quota core |
| [#2337](https://github.com/kvcache-ai/Mooncake/pull/2337) | Clean up tenant-aware master service APIs |
| [#2294](https://github.com/kvcache-ai/Mooncake/pull/2294) | Support tenant-aware async storage tasks |
| [#2289](https://github.com/kvcache-ai/Mooncake/pull/2289) | Fix default port handling when parsing TENT RDMA bind address |
| [#2288](https://github.com/kvcache-ai/Mooncake/pull/2288) | Propagate tenant identity through object RPCs |
| [#2232](https://github.com/kvcache-ai/Mooncake/pull/2232) | Implement tenant metadata map isolation |
| [#2226](https://github.com/kvcache-ai/Mooncake/pull/2226) | Fix batch tensor allocation error code |
| [#2136](https://github.com/kvcache-ai/Mooncake/pull/2136) | Clarify Redis build options in docs |
| [#2111](https://github.com/kvcache-ai/Mooncake/pull/2111) | Validate HA backend availability during config parsing |
| [#2082](https://github.com/kvcache-ai/Mooncake/pull/2082) | Report master metrics as per-second rates over time window |
| [#2065](https://github.com/kvcache-ai/Mooncake/pull/2065) | Add graceful segment unmount APIs |
| [#2006](https://github.com/kvcache-ai/Mooncake/pull/2006) | Add allocate-backed segment mount and unmount APIs |
| [#1987](https://github.com/kvcache-ai/Mooncake/pull/1987) | Avoid in-process master port collisions in tests |
| [#1928](https://github.com/kvcache-ai/Mooncake/pull/1928) | Add standalone HTTP `mount_shm`/`unmount_shm` API with reconfiguration support |

</details>

## Selected Research & Projects

| Project | Language | What It Is |
| :--- | :---: | :--- |
| **[LIFE](https://github.com/Lin-z-w/LIFE)** | `C` | Congestion control for ambiguous signals in LEO satellite networks *(Apache-2.0)*. |

## Tech Stack

`C++` · `C` · `Python` · Distributed KV Cache · LLM Serving (`Mooncake`, `vLLM`, `SGLang`) · Networked Systems / RDMA

🤝 Open to connecting with researchers and engineers working on LLM inference infrastructure, distributed systems, and networking.

---

<div align="right">
  <a href="#hi-im-zhiwei-lin-">English</a>
</div>

## 中文简介

你好，我是 **Zhiwei Lin** 👋，本科毕业于**南京大学计算机系**，现为**中国科学院大学研二硕士生**。

目前主要关注 **LLM 推理基础设施与分布式 KV Cache 系统**（多租户隔离、动态配额控制面、无锁记账、前缀缓存容错）以及**网络系统**（低轨卫星网络拥塞控制、数据中心网络）。

- **开源贡献**：累计 **29 个上游 Merged PR**，在 **[kvcache-ai/Mooncake](https://github.com/kvcache-ai/Mooncake/pulls?q=is%3Apr+author%3ALin-z-w+is%3Amerged)** 贡献 **2w+ 行代码 / 24 个 Merged PR**（主导落地多租户隔离、动态与严格配额控制面、无锁配额记账、Soft Pin 生命周期及 Segment 挂载/卸载 API），并将 Mooncake 多租户支持同步合入 **[vLLM (#48069)](https://github.com/vllm-project/vllm/pull/48069)** 与 **[SGLang (#30256)](https://github.com/sgl-project/sglang/pull/30256)**。
- **科研项目**：**[LIFE](https://github.com/Lin-z-w/LIFE)**（C · Apache-2.0），面向低轨卫星网络模糊信号的拥塞控制实现。

欢迎对 LLM 推理系统、分布式缓存与底层网络感兴趣的同行交流合作！
