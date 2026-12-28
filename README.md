<p align="center">
  <img src="./assets/github_banner.png" alt="Verse2Lab — AI-Native 3D Instant Game Factory" width="100%" />
</p>

# Verse2Lab（二号宇宙）— AI-Native 3D Instant Game Factory

**Verse2Lab** is an independent bootstrapped AI-native game studio founded by **Zhuoheng Jiang** (蒋卓衡). We operate a dual-hub **Multi-Agent industrial pipeline** producing original **3D/2.5D instant web games** on **4-hour level cycles**, protected by an anti-“AI plastic” visual/audio overhaul mandate and an independent **3+1 QA & release red-team gate**, and shipped across **7+ global and domestic platforms** via a single CLI toolchain — feeding our long-term flagship IP universe, ***MicroVoid*（《微缩暗域》）**.

- **Website**: https://0x3rs7777.github.io/verse2lab/
- **Play Live on OpenGame**: https://opengame.io/@kk3rs
- **Founder Douyin Channel**: https://v.douyin.com/TBAkWiHseEM/ *(active gameplay clips)*
- **Founder**: Zhuoheng Jiang · [LinkedIn](https://www.linkedin.com/in/zhuoheng-jiang/) · [GitHub](https://github.com/0x3rs7777) · [ORCID](https://orcid.org/0009-0000-0869-2628) · [Credly](https://www.credly.com/users/jiang-zhuoheng)
- **Contact**: shenweitaihuzhiguang@gmail.com

---

## Live 3D Games & Active Slate (Dec 2026)

| Stage | Code / Title | Core Mechanic & Platform Status |
| --- | --- | --- |
| **Live (5 Platforms)** | `C01` **Cup Catastrophe**（《谁喝了我的掩体》） | 3D physics-destruction hide-and-seek action · [Play on OpenGame](https://opengame.io/g/akwvsjnbri) · [itch.io](https://0x3rs.itch.io/cup-catastrophe) · Also live on Bilibili Toy, TapTap Play Global, Xiaoheihe Workshop · Xiaohongshu Mini-Tool in review |
| **Live (4 Platforms)** | `A05` **The Last Pot: Lion Dance Night**（《收摊前最后一锅 · 醒狮夜》） | Rainy-night Guochao 3D cooking & precision-feed rhythm action · [Play on OpenGame](https://opengame.io/g/3jtsjiajk6) · [itch.io](https://0x3rs.itch.io/the-last-pot-lion-dance-night) · Also live on Bilibili Toy, TapTap Play Global · Xiaoheihe Workshop in review |
| **In Dev** | `D01` **Golden Hotpot**（《黄金涮锅》） | 3D split-pot fire control & broth physics |
| **In Dev** | `D02` **Don't Wake the Boss!**（《别吵醒主子！》） | 3D orange-cat belly balance-stacking game |
| **Queued** | `D03` *Snowy Christmas Village* / `D04` *Abyssal Claw* | Nordic snow-shoveling 3D town / deep-sea industrial claw extraction |
| **Flagship IP** | **MicroVoid**（《微缩暗域》） | Long-term original mid/hardcore **FPS / miniature-world** IP (R&D roadmap) — planned real-time neural cloth hit-deformation & tearing cosmetics (building on Apache-2.0 [`zhojyu/nedo`](https://github.com/zhojyu/nedo) + C++17 `phys-guardrail` in UE 5.9), bridging instant-game cashflow and our FPS streamer audience network |

| `C01` Cup Catastrophe | `A05` The Last Pot: Lion Dance Night |
| --- | --- |
| [<img src="./assets/cup_catastrophe_cover.jpg" alt="Cup Catastrophe" width="100%" />](https://opengame.io/g/akwvsjnbri) | [<img src="./assets/the_last_pot_cover.jpg" alt="The Last Pot: Lion Dance Night" width="100%" />](https://opengame.io/g/3jtsjiajk6) |
| *Dodge a cat's paws and kick cups across a dessert shop.* [**Play Free on OpenGame →**](https://opengame.io/g/akwvsjnbri) | *A late-night noodle stall for a lion, a cat, and the last bus.* [**Play Free on OpenGame →**](https://opengame.io/g/3jtsjiajk6) |

---

## Why Verse2Lab? (Pipeline Moats)

1. **Dual-Hub Multi-Agent Architecture**: A planning/distribution hub (concepting, benchmarking, multi-platform CLI publishing) paired with an execution hub (lead arbiter + 3-seat × 4-phase rotating agents on a shared local render queue).
2. **Anti-“AI Plastic” Mandate**: Original 2.5D/3D art only; after the first playable invite, fresh art & audio agents replace 100% of temporary prototype assets.
3. **5 Automated Test Bots + 3+1 Red-Team Gate**: Built-in offline CSP, bilingual font subsetting, touch debounce, and accessibility fallbacks; every build passes 3 independent non-author playtests + a 4th release red-team audit.
4. **One-Core Multi-Platform CLI Toolchain**: Ajv Schema checks, SHA-256 fingerprint locks, and duplicate-push protection across 7+ channels.
5. **Low-Cost FPS Streamer GTM Advantage**: Prior creator-media experience built direct gaming streamer connections spanning thousands to hundreds of thousands of followers (**heavily concentrated in FPS players**), paired with the founder's active Douyin clip channel ([v.douyin.com/TBAkWiHseEM](https://v.douyin.com/TBAkWiHseEM/)) — powering a disciplined bridge from fast AI 3D instant-game cashflow to flagship FPS/miniature-world IP *MicroVoid*.

---

## Open-Source & Real-Time Physics Verification

| Component | Verified Scope / Result |
| --- | --- |
| [`phys-guardrail`](https://doi.org/10.5281/zenodo.25627046) v0.1.0 (Apache-2.0, C++17) | Header-only ARM NEON/AVX2/scalar guardrails, edge strain checks, FNV-1a hashing, 24-byte header validation · ASan/UBSan: `2,313/2,313` checks passed, `2,048` malformed packets rejected, `0` steady-state heap allocs · OpenSSF Best Practices Passing · Zenodo DOI `10.5281/zenodo.25627046` |
| Packed FP16 V-cycle solver | `27,028 B` (`26.4 KiB`, ~`13.4K` params); built on Apache-2.0 [`zhojyu/nedo`](https://github.com/zhojyu/nedo) |
| Unreal Engine 5.9 harness | `32,223 LOC` across `103` C++17 files (`CL 61469031`); CLI offscreen capture & 16 held-out replay scenes |

| Pre-cracked seam tear + 6-DOF body | 80-particle multi-impact tear + dent |
| --- | --- |
| ![Pre-cracked seam tearing](./assets/demo2_inflated_parachute_tear.png) | ![Multi-impact particle tearing](./assets/demo4_80frag_ricochet_tear_and_dent.png) |

![UE 5.9 real-time cloth tearing](./assets/shot4_sniper_tear_and_sig_tiers.png)

---

## Selected Verified Credentials (Zhuoheng Jiang)

- **Responsible AI & Governance**: [Oxford Saïd × UNESCO — AI, Justice, and the Rule of Law](https://certify.sbs.ox.ac.uk/d7676b60-6206-4692-b27b-acb0159f5736#acc.TFvGEyD0) (`100%`, `24/24` final, CPD Certified) · [IIAS — AI Governance & Risk Management](https://portal.iiasec.org/certificate/IIAS-AIGRM-5H7X-WVX7/) (`12 CE hrs`, `7/7` quizzes `100%`) · UNITAR/UNOSAT — *GIT in Fragile Contexts* (`38/38 = 100%`, PDF archived, no public ID) · [AFP / Google News Initiative — Election Disinformation Part 2](https://digitalcourses.afp.com/certificates/pl4ag1g5le) (`35/35`)
- **AI / ML & Engineering**: [AI Campus × MCML (LMU Munich) — Intro to ML Micro-Degree](https://moodle.ki-campus.org/mod/customcert/verify_certificate.php) (`95.39%`, code `GDAovcsHz6`; professional micro-credential, non-degree / no ECTS) · Harvard [CS50AI](https://cs50.harvard.edu/certificates/47d93173-f375-46f2-a065-cb953fb9201f) (`12/12`) & [CS50P](https://cs50.harvard.edu/certificates/d79e6d9d-369d-486d-9cd2-58cb26fbb1ff) (`10/10 wks`) · [Microsoft × freeCodeCamp — Foundational C#](https://www.freecodecamp.org/certification/fcc-ad203bd5-7093-44d7-b9ac-72e77174bcc9/foundational-c-sharp-with-microsoft) (`76/80 = 95%`) · IBM SkillsBuild ×3 ([Agentic AI](https://www.credly.com/badges/960d7410-4c8b-4bf3-a571-b5ebb8ad7af6/public_url), [AI Literacy](https://www.credly.com/badges/7886f085-ee38-4a4b-871d-81deb3ff8587/public_url), [GenAI](https://www.credly.com/badges/dc6dd86e-c9d5-4bd5-8671-743bbfb53be8/public_url)) · Kaggle Learn ×3 (`ML` `13/13`, `Pandas` `12/12`, `AI Ethics` `9/9`)
- **GPU & Prior Verified**: [AMD ROCm Certified Associate](https://www.credly.com/earner/earned/badge/bef3903c-94b9-45f7-b076-1e72140d05ff) (`30/30 = 100%`, valid `2026-12 – 2028-12`) · Databricks ×2 (`100/100`) · DeepLearning.AI ×4 · Claude Academy ×3 · Hugging Face ×2 · Elements of AI (`2 ECTS`)

---

## Suggested GitHub Repository "About" Description

> `Verse2Lab (二号宇宙) — AI-Native 3D Instant Game Factory | Dual-hub Multi-Agent pipeline, 4h cycles, 3+1 QA gate, 7+ platforms, MicroVoid IP & C++17 physics guardrails.`

## Public vs. Private Boundary

This repository hosts the **public studio overview and GitHub Pages landing page only**. Game source code, private model weights, art assets, and internal test datasets are **not** published here. Upstream physics solver attribution belongs to Apache-2.0 [`zhojyu/nedo`](https://github.com/zhojyu/nedo).
