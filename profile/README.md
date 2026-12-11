<p align="center">
  <img src="https://raw.githubusercontent.com/ChukarAI/.github/main/profile/chukar-banner.webp" alt="Chukar AI — Stop hiding your head in the snow and face the facts." width="100%">
</p>

<h1 align="center">Chukar AI</h1>

<p align="center">
  <strong>Zero-cloud AI systems in Rust &amp; JAX/XLA — built for efficiency, real hardware, and verifiable truth.</strong><br>
  <em>Stop hiding your head in the snow and face the facts.</em>
</p>

---

### Philosophy

Modern AI tooling often hides behind cloud lock-in, bloated runtimes, and saturated benchmarks. **Chukar AI** is an independent open-source lab built around three strict engineering rules:

1. **Verifiable over hyped:** Strict FP32 hardware parity, deterministic test gates, and anti-cheat quantization benchmarks—no fabricated numbers.
2. **Maximum output per watt:** Single-binary Rust tools (~9 MB RAM), sparse MoE on consumer/mobile hardware, and finding the *minimum safe quant* instead of burning datacenter power. Long-term goal: running our entire evaluation and conversion lab on a compact, **clean-power local AI rack**.
3. **Radical transparency:** Founded by a graphic designer ([@WYSTAF](https://github.com/WYSTAF)) building AI-assisted systems held to strict deterministic test suites, clippy `-D warnings`, and reproducible hardware receipts. Security reviews and audits from the community are always welcome.

---

### The Ecosystem

| Project | Layer | What It Does | Status |
|---|---|---|---|
| **[Vibe Assembly](https://github.com/ChukarAI/Vibe_Assembly)** | Workspace | Pure-Rust multi-agent coding workspace with hash-anchored patches, `.ai/` contracts, and deterministic judge gates—designed to get reliable output even from small/free models. | Public |
| **[Vibe Router](https://github.com/ChukarAI/Vibe_Router)** | Gateway | ~9 MB single-binary Rust LLM gateway (OpenAI & Anthropic `/v1/messages`) with failover combos, key rotation, local node discovery, and MCP support. | Public |
| **[Vibe Local & Grid](https://github.com/ChukarAI/Vibe_Local)** | Inference | Zero-cloud GGUF manager, hardware-aware MoE-vs-Dense recommender, Android Pocket Worker, and Wi-Fi distributed MoE sharding. | Public |
| **[Qwen Hybrid JAX/XLA](https://github.com/ChukarAI/qwen3.8-27b-jax-tpu)** | TPU Engine | Pure-JAX/XLA inference engine streaming Safetensors directly to Google Cloud TPU (`v5e` parity-verified) for the Qwen3.5 / 3.8 Dense family (`0.8B–27B`). | Public (`v1.1.0`) |
| **[Vibe Radar](https://github.com/ChukarAI/Vibe_Radar)** | Live Service | Automated 3-hour discovery & live verification of free-tier LLM endpoints—feeds `Vibe Router` automatically alongside public web/Telegram/X alerts. | Public |
| **Vibe Bench** | Leaderboard | Deterministic, anti-contamination quantization collapse (`KLD`, `Top-1%`, `<think>` stability) & reasoning effort leaderboard for local GGUFs. | Pre-Release (`v1.2`) |
| **[SDT](https://github.com/ChukarAI/SDT)** | Quantization | Surgical Dual-Ternary PTQ (multiplier-free, surgical T2 placement) with lightweight recovery (SDT+) — Phase-1 results on Qwen3-1.7B. | Public |
| **[BitNet](https://github.com/ChukarAI/BitNet)** | Engine (fork) | Fork of [microsoft/BitNet](https://github.com/microsoft/BitNet) — 1-bit LLM inference framework, adapted for SDT+ recovery. | Public (fork) |

---

### How the Pieces Connect

```text
Vibe Radar (free tiers) ──┐
                          ├──► Vibe Router (failover & routing) ──► Vibe Assembly (verified coding)
Vibe Local (PC / Phone) ──┘                 │
                                            ▼
                     Vibe Bench (honest quant & hardware speed truth)
```

### Connect

* X (Lab): @ChukarAI · Founder: @WYSTAF
* Hugging Face: huggingface.co/ChukarAI
* Contact: ChukarAI@proton.me
