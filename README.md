# Verse2Lab

Independent systems R&D lab working on **shared-memory-constrained neural physics solvers** and **deterministic cross-backend verification harnesses** for real-time interactive engines (**Unreal Engine 5.9**, **CUDA Warp**, **Apple Metal**, and **C++17 SIMD**).

- **Website**: https://0x3rs7777.github.io/verse2lab/
- **Contact**: shenweitaihuzhiguang@gmail.com

---

## Verified Engineering Baseline (Dec 2026)

| Component | Measured Result | Scope / Notes |
| --- | --- | --- |
| Packed FP16 V-cycle solver | `27,028 B` (`26.4 KiB`, ~`13.4K` params) | `26,768 B` weights + `260 B` layout table; built on Apache-2.0 [`zhojyu/nedo`](https://github.com/zhojyu/nedo) |
| C++17 NEON safety net | `5,284/5,284` checks · `p50 1.625 us` / `p99 2.000 us` | `1,296` verts / `3,745` edges, `0` heap allocs / `20,000` frames, Clang 17 `-Werror -pedantic`, SIMD-vs-scalar max rel. err `2.26e-7` |
| Unreal Engine 5.9 codebase | `32,223 LOC` across `103` C++17 files | `CL 61469031`; CLI offscreen capture and automated verification |
| Deterministic fault suite | `16` held-out replay scenes (`30` train isolated) | `2,048` malformed-packet fuzz rejections, `23/23` mutation traps |

## Active Research Question

Under a **32 KB per-threadgroup/groupshared ceiling** (Apple Metal `threadgroup` / D3D12 HLSL `groupshared`; configurable up to `100–228 KB` SMEM on NVIDIA GPUs), static weights occupy `26.4 KiB`, leaving tight headroom for tiled vertex activations and halos. Our active evaluation scope covers:

1. **Distillation & topology changes**: Distilling a 6-step teacher into a 2–3 step student while keeping raw unclipped interpenetration `< 5%` on held-out tear paths, compared against classical GPU XPBD / UE5 Chaos baselines under matched memory and frame-time budgets.
2. **Cross-backend numerical & ABI parity**: Eliminating Python per-lane launch overhead in CUDA Warp training and verifying single-step max relative L2 error `<= 1e-3` (identical FP16 weights, FP32 accumulation) across one real-time GPU backend (UE 5.9 RDG Async Compute HLSL or Apple M3 Metal).
3. **Cross-boundary invariants**: Catching semantic bugs that pass isolated unit tests—such as continuum strain guards falsely tripping on valid torn edges and exit-code contract mismatches silently quarantining reproducible fault packets.

## Prototype Evidence

| Pre-cracked seam tear + 6-DOF body | 80-particle multi-impact tear + dent |
| --- | --- |
| ![Pre-cracked seam tearing](./assets/demo2_inflated_parachute_tear.png) | ![Multi-impact particle tearing](./assets/demo4_80frag_ricochet_tear_and_dent.png) |
| `0 → 182 cm` seam opening coupled to an `85 kg` 6-DOF body (`43.0°` peak tilt). | `637` torn triangles across `80` particles plus a 3-frame transient elastoplastic dent test. |

![UE 5.9 real-time cloth tearing](./assets/shot4_sniper_tear_and_sig_tiers.png)
*Real-time Unreal Engine 5.9 (CL 61469031) playable cloth tearing inside our 32K LOC C++17 environment.*

## Attribution & Repository Scope

- **Public vs. private boundary**: This repository is a **public technical overview and landing page only**. Game source code, private model weights, art assets, and internal test datasets are **not** published here.
- **Upstream attribution**: Our solver formulation builds on the Apache-2.0 [`zhojyu/nedo`](https://github.com/zhojyu/nedo) core. Original additions by Verse2Lab include the packed `27,028 B` FP16 layout, pre-cracked seam-tear coupling, C++17 NEON guardrail suite, and UE 5.9 CLI verification harness.
- **Governance**: Partner evaluations run inside isolated, access-controlled CI environments. No partner benchmarks, traces, or outputs are published without prior written approval.
