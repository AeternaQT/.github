<p align="center">
  <img src="https://raw.githubusercontent.com/AeternaQT/.github/main/assets/aeternaqt-banner-dark.svg" alt="AeternaQT — Quantitative Systems • Algorithmic Research" width="100%" />
</p>

<p align="center">
  <strong>Independent Quantitative Fintech &amp; Applied AI Engineering Studio</strong><br />
  <sub>Engineering deterministic algorithmic trading infrastructure, institutional risk controls, and reproducible market intelligence.</sub>
</p>

<p align="center">
  <a href="https://github.com/kazanaruishere-max/OpenAeterna">
    <img src="https://img.shields.io/badge/Flagship_OSS-OpenAeterna-0EA5E9?style=flat-square&logo=github" alt="OpenAeterna" />
  </a>
  <img src="https://img.shields.io/badge/License-AGPL--3.0-1D4ED8?style=flat-square" alt="AGPL-3.0" />
  <img src="https://img.shields.io/badge/AI_Production-Deterministic_ONNX-6366F1?style=flat-square" alt="Deterministic ONNX" />
  <img src="https://img.shields.io/badge/Stack-Python_%7C_Rust_%7C_Go_%7C_MQL5-10B981?style=flat-square" alt="Tech Stack" />
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#bahasa-indonesia">Bahasa Indonesia</a> · <a href="https://github.com/kazanaruishere-max/OpenAeterna">OpenAeterna Repo</a> · <a href="https://github.com/AeternaQT/.github/blob/main/DISCLAIMER.md">Disclaimer</a> · <a href="https://github.com/AeternaQT/.github/blob/main/SECURITY.md">Security</a>
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/AeternaQT/.github/main/assets/aeternaqt-pipeline.gif" alt="AeternaQT Deterministic Execution &amp; Risk Pipeline" width="100%" />
</p>

---

<a id="english"></a>

## English

### Executive Summary
**AeternaQT** is an independent, solo-founded **quantitative fintech &amp; AI engineering studio**. We build **deterministic, audit-ready algorithmic trading infrastructure**—bridging quantitative market research with disciplined systems engineering.

Most retail trading software fails because it optimizes for marketing curves rather than production survivability. **AeternaQT** treats market software as mission-critical financial engineering: **fail-closed by default, bounded by hard risk invariants, and verified through staged evidence gates.**

| Domain | What We Engineer | Why It Matters |
| :--- | :--- | :--- |
| **Quantitative Finance** | Multi-timeframe regime detection, liquidity &amp; spread state machines, cost-aware backtesting, and strict capital-preservation controls | Eliminates discretionary drift and ensures every setup is bounded by measurable risk |
| **Applied AI &amp; Systems** | Native CPU inference (`ONNX Runtime`) in production paths, Rust (`PyO3`) compute kernels, Go watchdog supervision, and offline AI-assisted R&amp;D tooling | Combines modern AI research velocity with **100% deterministic, zero-LLM** live decision paths |
| **Trust &amp; Governance** | Two-key verification, immutable audit trails (`SQLite WAL`), strict separation of simulation vs. live evidence, and zero-secret repository hygiene | Built to be auditable by engineers, partners, and compliance reviewers from day one |

---

### Active Project: **OpenAeterna**
> **Repository:** [`kazanaruishere-max/OpenAeterna`](https://github.com/kazanaruishere-max/OpenAeterna) · **License:** `AGPL-3.0-only`

**OpenAeterna** is the public open-source release of our deterministic **XAUUSD quantitative research engine**. It showcases the core architecture behind **AETERNA**:

- **Zero-LLM Production Path:** All market regime classification, signal evaluation, and risk gating run deterministically on CPU (`ONNX Runtime` + rule-based engines).
- **5-Layer Risk &amp; Exit Architecture:** Fixed per-trade risk caps, daily loss circuit breakers, drawdown killswitches, spread/news blackout state machines, and multi-stage exit invalidation.
- **Polyglot Reliability:** Python `3.12+` orchestration, Rust (`PyO3`) hot-path computation, Go watchdog daemon, and `SQLite WAL` audit persistence.
- **Evidence-First Progression:** Capabilities advance strictly through offline verification, `SIGNAL_ONLY` live-origin virtual journaling, and human audit gates—never unverified claims.

---

### Core Engineering Guarantees
1. **Deterministic &amp; Reproducible** — Identical inputs yield identical state transitions; zero non-deterministic LLM calls in production execution.
2. **Fail-Closed Safety** — Stale feeds, anomalous spreads, or missing contract specifications automatically halt entry (`NO-ENTRY`).
3. **Radical Honesty in Evidence** — Offline simulations, historical replays, and virtual journals are strictly labeled and never marketed as live track records.

---

<a id="bahasa-indonesia"></a>

## Bahasa Indonesia

### Ringkasan Eksekutif
**AeternaQT** adalah **studio rekayasa fintech kuantitatif dan AI terapan** yang dibangun secara independen (*solo-founded*). Kami merancang **infrastruktur trading algoritmik yang deterministik dan siap diaudit**—menjembatani riset pasar kuantitatif dengan standar *systems engineering* yang ketat.

Sebagian besar perangkat lunak trading ritel gagal karena mengejar grafik simulasi yang rapuh, bukan ketahanan sistem di dunia nyata. **AeternaQT** memperlakukan sistem pasar sebagai rekayasa keuangan kritis: ***fail-closed* secara default, dibatasi *risk invariants* yang keras, dan divalidasi lewat gerbang bukti bertahap.**

| Pilar | Yang Kami Bangun | Nilai Tambah |
| :--- | :--- | :--- |
| **Finance Kuantitatif** | Deteksi rezim multi-timeframe, *state machine* likuiditas &amp; spread, backtest sadar-biaya, dan kontrol proteksi modal yang ketat | Menghilangkan bias emosional dan memastikan setiap setup terikat batas risiko terukur |
| **AI Terapan &amp; Sistem** | Inferensi CPU native (`ONNX Runtime`) di jalur produksi, kernel komputasi Rust (`PyO3`), *watchdog* Go, dan tooling riset AI offline | Memadukan kecepatan riset AI modern dengan jalur keputusan produksi **100% deterministik tanpa LLM** |
| **Tata Kelola &amp; Kepercayaan** | Verifikasi dua-kunci (*two-key review*), jejak audit `SQLite WAL`, pemisahan tegas bukti simulasi vs. *live*, dan kebersihan *zero-secrets* | Dirancang agar dapat diaudit oleh engineer, mitra, maupun peninjau kepatuhan sejak hari pertama |

---

### Proyek Aktif Saat Ini: **OpenAeterna**
> **Repositori:** [`kazanaruishere-max/OpenAeterna`](https://github.com/kazanaruishere-max/OpenAeterna) · **Lisensi:** `AGPL-3.0-only`

**OpenAeterna** adalah rilis publik *open-source* dari mesin riset kuantitatif **XAUUSD** deterministik kami, yang merepresentasikan arsitektur inti **AETERNA**:

- **Jalur Produksi Nol-LLM:** Seluruh klasifikasi rezim pasar, evaluasi sinyal, dan gerbang risiko berjalan deterministik di CPU (`ONNX Runtime` + algoritma berbasis aturan).
- **Arsitektur Risiko &amp; Exit 5 Lapis:** Pembatasan risiko per transaksi, *daily loss circuit breaker*, *drawdown killswitch*, *state machine* berita/spread, serta invalidasi keluar berlapis.
- **Keandalan Multi-Bahasa:** Orkestrasi Python `3.12+`, komputasi performa tinggi Rust (`PyO3`), *watchdog daemon* Go, dan persistensi audit `SQLite WAL`.
- **Progres Berbasis Bukti:** Setiap fitur hanya naik tahap melalui verifikasi offline, *virtual journaling* berbasis pasar real-time (`SIGNAL_ONLY`), dan audit manusia—bukan klaim sepihak.

---

### Jaminan Rekayasa Inti
1. **Deterministik &amp; Reprodusibel** — Input yang sama menghasilkan transisi state yang identik; nol pemanggilan LLM non-deterministik di jalur produksi.
2. **Keamanan *Fail-Closed*** — Data usang, lonjakan spread ekstrem, atau spesifikasi kontrak yang belum terverifikasi otomatis menghentikan entry (`NO-ENTRY`).
3. **Kejujuran Taksonomi Bukti** — Simulasi offline, *replay* historis, maupun jurnal virtual selalu diberi label jelas dan tidak pernah diklaim sebagai rekam jejak *live*.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/AeternaQT/.github/main/assets/aeternaqt-icon.svg" width="28" alt="AeternaQT" /><br />
  <sub><strong>AeternaQT</strong> · Quantitative Systems &amp; Applied AI Studio · <a href="https://github.com/AeternaQT/.github/blob/main/DISCLAIMER.md">Disclaimer</a> · <a href="https://github.com/AeternaQT/.github/blob/main/SECURITY.md">Security</a> · <a href="https://github.com/AeternaQT/.github/blob/main/CONTRIBUTING.md">Contributing</a></sub>
</p>
