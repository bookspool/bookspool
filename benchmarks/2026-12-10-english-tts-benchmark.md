# English Long-Form TTS Benchmark Report (Kokoro-82M vs Qwen3-TTS vs Fish Audio Drama 3 FP8)

> **Date**: 2026-12-10  
> **Hardware**: Single NVIDIA RTX 5070 Ti (15.9 GB VRAM, `sm_120`) · 95.5 GB System RAM · Windows 11  
> **Corpus**: 100% Worldwide Public-Domain Standard Ebooks / Project Gutenberg English classics  
> **Listen to the actual loudness-matched MP3s**: [https://bookspool.app/#samples](https://bookspool.app/#samples)

---

## Methodology

Most public TTS leaderboards evaluate 5–15 second isolated sentences. Long-form audiobook narration exposes completely different failure modes: skipped clauses, proper-noun corruption, ALL-CAPS letter-by-letter spelling, Roman numeral misreads, loudness swings, and gradual speaker timbre drift across 100+ segments.

### Controlled Test Protocol
- **Single pass, `seed=42`, zero retries**: Deliberately disables Bookspool's Auto-QC retry loop so we measure each engine's **raw long-form stability**.
- **Reference voice (cloning engines)**: Same built-in AI-designed single-narrator reference WAV (`Arthur` on *The War of the Worlds*, *Moby-Dick*, and *The Adventures of Sherlock Holmes*; `narrator_seed42` on *Persuasion*).
- **Kokoro preset**: `bm_george` (British male narrator) on *The War of the Worlds*, *Moby-Dick*, and *Sherlock Holmes*; `af_heart` on *Persuasion*.
- **Automated Quality Metrics**:
  - **Mean WER & Bad Units**: Local `openai/whisper-large-v3-turbo` transcription against Whisper-normalized source text (`bad unit` = segment WER > 10%). Note: Whisper itself occasionally differs on hyphenation or homophones, so we manually inspect every flagged unit.
  - **Voice Sim (ref)**: CAM++ speaker-embedding cosine similarity against the reference narrator clip.
  - **Drift p10**: 10th-percentile cosine similarity of every synthesized unit to that engine's own chapter mean embedding (measures timbre consistency from start to finish).
  - **RTF (Real-Time Factor)**: `generation_time / audio_duration` (lower is faster; `< 1.0` means faster than real time).

---

## 1. Full-Chapter Sci-Fi Benchmark — *The War of the Worlds* (Book I, Ch. 1: "The Eve of the War")

- **Source**: H. G. Wells, *The War of the Worlds* (Standard Ebooks / Project Gutenberg `#36`)
- **Scale**: 100 units · 2,213 words · ~14.6 min full chapter · Loudness-matched (`-20.4 LUFS`)

| Engine | Units OK | Audio (min) | Gen (min) | RTF | Mean WER | Bad Units (>10%) | Words/s | Voice Sim (ref) | Drift p10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Kokoro-82M** (`bm_george`) | 100/100 | 14.7 | 0.2 | **0.01** | 0.8% | 1 (1%) | 2.51 | — | **0.96** |
| **Qwen3-TTS** (`Arthur`) | 100/100 | 12.2 | 20.9 | 1.71 | 1.3% | 3 (3%) | 3.04 | 0.87 | 0.87 |
| **Fish Audio Drama 3 FP8** (`Arthur`) | 100/100 | 14.6 | 11.3 | **0.78** | **0.6%** | **1 (1%)*** | 2.56 | **0.88** | 0.92 |

### Concrete Auto-QC Catches From This Chapter
- **Fish Audio Drama 3 FP8 (`u0087`)**: Its single unit above 10% WER was strictly a Whisper formatting difference (`seriocomic` transcribed as `serio-comic`) — **0 true misreads across all 100 units**.
- **Qwen3-TTS (`u0039`)**: `"the issue of Nature dated August 2."` -> misread as **`"dated August 2000."`**
- **Kokoro-82M (`u0087`)**: `"The seriocomic periodical Punch"` -> misread as **`"The Syria comic Periodical Punch"`**
- **Kokoro-82M (`u0077`)**: `"Ottershaw and Chertsey"` -> misread as **`"Ottoshore and Chertsey"`**

---

## 2. Full-Chapter Literary Benchmark — Jane Austen's *Persuasion* (Ch. 1)

- **Source**: Jane Austen, *Persuasion* (Project Gutenberg)
- **Scale**: 111 units · 2,611 words · ~15–17 min full chapter
- *Run prior to our Drama 3 KV-prefix caching fast runtime optimization (showing baseline vs. optimized speedup).*

| Engine | Units OK | Audio (min) | Gen (min) | RTF | Mean WER | Bad Units (>10%) | Words/s | Voice Sim (ref) | Drift p10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **Kokoro-82M** (`af_heart`) | 111/111 | 15.7 | 0.2 | **0.02** | 1.4% | 3 (3%) | 2.82 | — | 0.94 |
| **Qwen3-TTS** (`narrator_seed42`) | 111/111 | 14.8 | 26.1 | 1.76 | **1.0%** | **2 (2%)** | 2.99 | **0.90** | 0.90 |
| **Fish Audio Drama 3** *(baseline runtime)* | 111/111 | 17.5 | 45.9 | 2.63 | **1.0%** | 3 (3%) | 2.59 | 0.83 | 0.92 |

> **Runtime optimization delta**: Enabling KV-prefix caching on RTX 5070 Ti dropped Fish Audio Drama 3 FP8 from **2.63 RTF -> 0.78 RTF** (**3.37× speedup**, faster than real time).

---

## 3. Multi-Book Audition Excerpts (Playable on `bookspool.app`)

### Excerpt A — Everyday Literary Narration (*Moby-Dick*, Ch. 1: "Call me Ishmael...", 266 words / 14 units)
| Engine | Audio (min) | Gen (min) | RTF | Mean WER | Bad Units | Voice Sim (ref) | Drift p10 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Kokoro-82M (`bm_george`) | 1.7 | 0.1 | 0.08 | 1.7% | 0 (0%) | — | 0.93 |
| Qwen3-TTS (`Arthur`) | 1.5 | 2.8 | 1.89 | 1.5% | 1 (7%) | 0.84 | 0.87 |
| Fish Audio Drama 3 FP8 (`Arthur`) | 1.7 | 1.6 | **0.93** | **0.5%** | **0 (0%)** | **0.87** | 0.90 |

### Excerpt B — Rapid Single-Narrator Dialogue (*The Adventures of Sherlock Holmes*: "A Scandal in Bohemia", 447 words / 29 units)
| Engine | Audio (min) | Gen (min) | RTF | Mean WER | Bad Units | Voice Sim (ref) | Drift p10 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Kokoro-82M (`bm_george`) | 2.8 | 0.3 | 0.11 | **0.5%** | 0 (0%) | — | 0.88 |
| Qwen3-TTS (`Arthur`) | 2.4 | 4.4 | 1.85 | 0.6% | 1 (3%) | 0.83 | 0.82 |
| Fish Audio Drama 3 FP8 (`Arthur`) | 2.7 | 2.4 | **0.89** | 0.8% | 1 (3%) | **0.85** | 0.88 |

### Verified Auto-QC & Pronunciation Dictionary Before / After Pairs
| Case | Book & Engine | Raw TTS Error | Pronunciation Rule |
|---|---|---|---|
| **C1** | *Persuasion* (Kokoro-82M) | Spells out `"E-L-L-I-O-T of K-E-L-L-Y-N-C-H Hall"` + `"Charles eye-eye"` | `ELLIOT OF KELLYNCH HALL -> Elliot of Kellinch Hall`, `Charles II -> Charles the Second` |
| **C2** | *Moby-Dick* (Qwen3-TTS) | Misreads `Queequeg` as `"Quee-quee"` (flagged by Whisper) | `Queequeg -> Kwee-kweg` |
| **C3** | *Sherlock Holmes* (Qwen3-TTS) | Reads `brougham` as `"bro-um"` | `brougham -> broom` |

---

## Practical Takeaways

1. **No single model fits every machine — a 3-tier ladder works best**:
   - **Kokoro-82M (Free)**: ~10x–100x real time on GPU (and smooth on CPU / Apple Silicon), rock-solid timbre stability (`0.88–0.96` drift p10), ideal zero-friction default; benefits strongly from normalization and a pronunciation dictionary on ALL-CAPS, Roman numerals, and rare proper nouns.
   - **Qwen3-TTS (Pro Workhorse)**: Best fit for mainstream **8–12 GB VRAM** GPUs, adds plain-text Voice Design + Voice Cloning in English and Chinese; benefits from Whisper Auto-QC catching occasional date/number slips (`August 2` -> `"August 2000"`).
   - **Fish Audio Drama 3 FP8 (Pro Enthusiast)**: Closest to Audible-grade single-narrator cadence and dialogue timing, running faster than real time (`0.78–0.93 RTF`) on a 16 GB RTX 5070 Ti with KV-prefix caching, at the cost of ~48–64 GB RAM and ~50 GB disk.
2. **Automated QC + segment-level caching makes long-form workflows practical**:
   - Catching 1–3 bad units per 100 sentences automatically — and letting users fix edge cases via Audiobookshelf bookmarks without re-rendering untouched sentences — is the difference between a fun tech demo and a daily audiobook studio.
