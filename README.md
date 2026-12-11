# Bookspool

**Local indie audiobook studio — turn your DRM-free EPUBs into studio-grade audiobooks on your own hardware.**

Zero monthly fees. Zero word caps. Built for *listening 100 hours without fatigue* — with automatic ASR & speaker-drift quality control, single-sentence caching & fixes, and two-way Audiobookshelf sync.

🌐 **Website & Audio Comparisons**: [https://bookspool.app](https://bookspool.app)  
📊 **Open Benchmark Report**: [2026-12-10 English Long-Form TTS Benchmark](benchmarks/2026-12-10-english-tts-benchmark.md)  
💬 **Community & Feedback**: [GitHub Discussions](https://github.com/bookspool/bookspool/discussions) · [Issues](https://github.com/bookspool/bookspool/issues) · [X (@bookspoolapp)](https://x.com/bookspoolapp) · `hello@bookspool.app`

---

> **Repository scope**: This is the public documentation, open benchmark, issue tracker, and community repository for Bookspool. Bookspool is a self-funded, one-time-purchase indie studio (with a perpetual Free tier for Kokoro-82M + `.m4b`/MP3 export). Windows portable Beta (`v0.1.1`) is built and preparing for Early Bird rollout; Docker & macOS (Apple Silicon) are next on the roadmap.

---

## Why Bookspool Exists

Most local TTS scripts work fine for a 15-second demo, then break down over a 15-hour novel:
- Proper nouns, ALL-CAPS headings, and Roman numerals get mangled silently (`ELLIOT OF KELLYNCH HALL` spelled out letter-by-letter; `Charles II` -> `"Charles eye-eye"`; `Queequeg` -> `"Quee-quee"`).
- Pipelines are **write-only**: hearing one misread sentence in Chapter 9 while walking means digging into text files and re-rendering the entire chapter.
- Multi-voice AI casts sound fun for 2 minutes and exhausting after 20.

Bookspool closes the loop around **single-narrator craft** and **two-way Audiobookshelf sync**:

![Bookspool Chapter Review and Audiobookshelf Bookmark Fix](docs/screenshots/02-chapter-review-qc.png)

1. **Listen & Bookmark in Audiobookshelf** — Hear a mispronounced name on your walk? Drop a normal bookmark.
2. **Pulled into Bookspool automatically** — Bookspool polls your local ABS server and maps the timestamp straight back to the exact sentence.
3. **Fix 1 sentence, not the whole chapter** — Add a rule to your Global or Per-Book Pronunciation Dictionary (or re-roll that single segment). Segment-level caching (`text + voice + engine + seed`) leaves every untouched sentence intact.
4. **Incremental re-sync & auto-clear** — Bookspool re-splices the chapter, masters loudness (`-23 LUFS / -1 dBTP`), uploads only the changed chapter to ABS, triggers a rescan, and clears the resolved bookmark.

---

## Open Full-Chapter Benchmark (RTX 5070 Ti, Zero Retries)

Full methodology, raw error catches, and multi-book metrics are documented in [benchmarks/2026-12-10-english-tts-benchmark.md](benchmarks/2026-12-10-english-tts-benchmark.md). Loudness-matched A/B audio clips (*Moby-Dick*, *Sherlock Holmes*, *The War of the Worlds*, and Before/After Auto-QC pairs) are playable directly at **[bookspool.app/#samples](https://bookspool.app/#samples)**.

### *The War of the Worlds* — Book I, Chapter 1 (2,213 words · 100 units · single pass, `seed=42`)

| Engine | Audio (min) | Gen Time (min) | RTF | Mean WER | Bad Units (>10%) | Voice Sim (ref) | Drift p10 |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Kokoro-82M** (`bm_george`) | 14.7 | 0.2 | **0.01** | 0.8% | 1 (1%) | — | **0.96** |
| **Qwen3-TTS** (`Arthur`) | 12.2 | 20.9 | 1.71 | 1.3% | 3 (3%) | 0.87 | 0.87 |
| **Fish Audio Drama 3 FP8** (`Arthur`) | 14.6 | 11.3 | **0.78** | **0.6%** | **1 (1%)*** | **0.88** | 0.92 |

*\*Drama 3 had **0 true misreads across all 100 units** (its lone >10% WER flag was Whisper hyphenating `seriocomic` as `serio-comic`). On the exact same chapter, Whisper caught Qwen3-TTS reading `"dated August 2."` as `"dated August 2000."` and Kokoro reading `seriocomic` as `"Syria comic"` and `Ottershaw` as `"Ottoshore"`.*

---

## Bring Your Own Hardware (Zero Bundled Weights)

Bookspool ships as a lightweight installer and **never bundles or resells third-party model weights**. Inside the app, you pick the engine that matches your machine and download open weights directly from Hugging Face under each model's own license:

| Tier | Engine | License | Recommended Hardware | Plan |
|---|---|---|---|---|
| **Fast / Everyday** | **Kokoro-82M** | Apache-2.0 | CPU, Apple Silicon Mac, or any entry GPU | **Free** |
| **All-Rounder Workhorse** | **Qwen3-TTS** | Apache-2.0 | Mainstream GPU (8–12 GB VRAM) · Voice Design + Cloning (EN/ZH) | **Pro** |
| **Ultra / Enthusiast** | **Fish Audio Drama 3 FP8** | Fish Audio Community License | RTX 40/50 GPU + 48–64 GB RAM + ~50 GB disk | **Pro** |

---

## Interface Tour (`v0.1.1` Release UI)

| Library Shelf | Export (`.m4b` / MP3 / Read-Along EPUB 3) |
|---|---|
| ![Library Shelf](docs/screenshots/01-library-shelf.png) | ![Export](docs/screenshots/03-book-export.png) |

| Voice Library | Plain-Text Voice Design Studio |
|---|---|
| ![Voice Library](docs/screenshots/04-voice-library.png) | ![Voice Design](docs/screenshots/07-voice-design.png) |

| Global & Per-Book Pronunciation Dictionary | Hardware Detection & Local Engines |
|---|---|
| ![Pronunciation Dictionary](docs/screenshots/05-pronunciation-dict.png) | ![Local Engines](docs/screenshots/06-local-engines.png) |

---

## Pricing & Roadmap

- **Free Tier (`$0` forever)**: Built-in **Kokoro-82M** workflow, clean EPUB/TXT import & chapter splitting, single-file chaptered **`.m4b`** export + ABS-ready chapter MP3/`metadata.opf` folders, `-23 LUFS / -1 dBTP` loudness mastering, unlimited words, 100% local.
- **Pro License (`$29` Early Bird / `$49` Regular — One-Time Purchase)**: Perpetual license for v1.x + 1 year of updates (works completely offline after activation, 14-day refund). Unlocks Voice Design & Voice Cloning Studio (Qwen3-TTS + Fish Audio Drama 3), Auto-QC & Auto-Retry (Whisper + CAM++), Pronunciation Dictionary + single-sentence re-roll, Two-Way Audiobookshelf Sync, Read-Along EPUB 3 export, and Voice Studio tools (waveform trimmer, lossless mic recorder, vocal cleanup, `.voice.zip` packs).

### Current Roadmap
- [x] `v0.1.1` core desktop studio (Windows portable build, 3 local engines, Auto-QC, Pronunciation Dict, Two-Way ABS Sync, `.m4b` + MP3 + Read-Along EPUB 3, Built-in Voice Studio)
- [x] Open English full-chapter benchmark & public audio comparisons ([bookspool.app](https://bookspool.app))
- [ ] Wave 2 Early Bird Beta rollout (Windows Free + Pro offline license activation)
- [ ] Docker Compose build for HomeLab / Unraid / TrueNAS (`r/selfhosted` & `r/homelab`)
- [ ] Signed macOS (Apple Silicon) & Windows installers (`v1.0`)

---

## Strict DRM-Free & Privacy Pledge

- Bookspool is designed exclusively for **DRM-free** EPUB and TXT files (your personal Calibre library, Project Gutenberg / Standard Ebooks public-domain classics, indie books, or your own manuscripts). It includes zero DRM-removal tools.
- All text processing, synthesis, Auto-QC transcription, and audio export run **100% locally** on your machine. See [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md).

---

*Not officially affiliated with Audiobookshelf, Calibre, Qwen, Kokoro, or Fish Audio. Join the Early Bird Beta list at [https://bookspool.app](https://bookspool.app).*
