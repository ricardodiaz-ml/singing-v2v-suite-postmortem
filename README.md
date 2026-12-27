🎙️ Engineering Post-Mortem: Phoneme-Guided Singing V2V & Multi-Layer DSP Suite

This repository documents an empirical R&D retrospective on building a local 48 kHz / 24-bit Voice-to-Voice (V2V) & Automated Vocal Production Suite on consumer hardware (RTX 3060, 12 GB VRAM). After four iterative engineering rounds and controlled A/B testing, the project was concluded upon discovering a fundamental trade-off in Whisper-guided Flow Matching (Seed-VC): solving lyric intelligibility at the cost of sustained-note stability.

🎯 System Vision & Product Workflow

Traditional singing conversion frameworks like RVC / Applio (ContentVec) frequently suffer from phonetic slurring—mumbling consonants, losing diction, and making lyrics unintelligible.
The goal of this suite was to build an end-to-end studio workflow via Gradio that locked lyric articulation while automating multi-layer vocal arrangement and mixing from a single dry microphone take:
1. Pre-AI Ingestion (m1_ingest_clean): Guide track cleanup and dynamics preparation.
2. Lyric-Aware Conversion Core (m2_multimodal_brain): Timbre conversion anchored by Whisper linguistic representations so words remained crisp and intelligible without phonetic drift, backed by dynamic reference retrieval.
3. Customizable Vocal Layering & Diatonic Harmonizer (m4_diatonic_harmonizer): On-demand generation of scale-aware 7-degree harmonies plus customizable character layers (high/head-voice layers, low octave layers, nasal/formant-shifted textures, and doubles).
4. Automated Mixing & Flexible Stem Export (m5_stacking_dsp_engine): Automated multi-bus studio mixing powered by Spotify Pedalboard (EQ, compression, spatial routing across 4 buses) for radio-ready previews, while preserving the option to download individual dry/isolated vocal stems for external DAW mixing.

Dynamic Corpus Indexing

To match tonal color across high, low, and nasal registers, a curated 32-minute studio vocal corpus (436 lossless 48 kHz slices) was pre-indexed into a searchable tensor bank:
• Acoustic & Register Profiling (RMVPE): Median F₀, vocal range, voiced-to-unvoiced ratio, vocal fry presence, and breathiness metrics.
• Timbre Embeddings (CAMPPlus): 192-dimensional speaker embeddings dynamically selected to match the target register of each generated layer.

🔄 Architectural Choice: Why Plachta/Seed-VC + Whisper?

An initial custom baseline trained from scratch yielded robotic phrasing. Rather than falling back to ContentVec (and suffering from Applio's typical lyric mumbling), the core engine was built around Plachta/Seed-VC:
• Backbone: Diffusion Transformer (DiT) with Conditional Flow Matching (CFM)
• Linguistic / Phonetic Anchor: whisper-base (chosen specifically to enforce clear pronunciation and prevent lyric drift)
• Pitch Extractor: RMVPE
• Vocoder: BigVGAN-v2
A custom wrapper handled 9–16 second phrase chunking with crossfading for full-song processing within 12 GB VRAM, alongside upstream configuration patches (hop_length vs. hop_size).

⚠️ The Core Paradox: Clear Consonants vs. Sustained-Note Tremor

While Whisper successfully kept lyrics intelligible, testing on real sung passages revealed a severe acoustic trade-off: a persistent micro-stutter / amplitude-pitch flutter ("a-a-a-h" warble), comparable to "drawing accurately, but with a trembling hand."
The artifact consistently appeared on:
• Long sustained vowels (e.g., "aaaashes", "liiight")
• English liquid and rhotic transitions (e.g., "bur-", "bri-", "matches")
When stacked across harmonies, high/low octaves, and nasal layers inside the Spotify Pedalboard mixer, these micro-fluctuations compounded across buses.

🔬 Root-Cause Investigation (4 Engineering Rounds)

Four systematic isolation rounds were executed to determine whether the tremor came from the Pedalboard DSP mixer, tensor scaling, pitch extraction, or the diffusion backbone itself.

Round 1 — Pedalboard DSP De-Coupling & length_regulator Patching

• Hypothesis: Fast dynamics processing, phase rotation in the multi-bus mixer, or nearest-neighbor frame stepping was modulating sustained notes.
• Interventions:
	• Removed fast Pre-AI compression (15 ms / 100 ms) to stop sustain pumping.
	• Replaced an IIR crossover De-Esser in the DSP mixer (which caused phase rotation at 6 kHz and ~25 ms tremolo modulation) with a static 7.2 kHz PeakFilter; relaxed sidechain ducking release from 35 ms to 280 ms.
	• Patched Seed-VC's regulator from F.interpolate(mode='nearest') to mode='linear' to remove 20 ms stepping, and bridged short unvoiced micro-gaps (≤ 70 ms) on English "r" sounds.
• Outcome: Hard stuttering softened, but the vocals turned dark, muffled, and lost all high-end air.

Round 2 — Restoring High-End Air, L2 Norm & Native Tensor Order

• Diagnosis of Muffled Audio: Cumulative temporal smoothing (~240 ms) erased consonant transients; RMS reference normalization (0.14–0.16) under-drove the reference mel-spectrogram by ~10 dB; averaging 15 CAMPPlus vectors shrank the style embedding's L2 norm; and post-model f0_embedding injection broke layer ordering.
• Interventions:
	• Reverted to clean forward hooks strictly on F.interpolate.
	• Restored peak normalization (0.90–0.92) and preserved exact CAMPPlus L2 norm scaling.
• Outcome: Crisp diction, brightness, and vocal air returned—yet the fine tremor on sustained notes remained.

Round 3 — Zero-Phase F₀ Filtering & Isolated Stem Diagnostics

• Hypothesis: Micro-jitter in RMVPE pitch curves or tonal conflict between f0_ref and mel_ref was shaking the vocoder.
• Interventions:
	• Removed custom f0_ref shifts and applied a zero-phase Butterworth low-pass filter (scipy.signal.filtfilt) over the semitone F₀ trajectory.
	• Exported isolated mono stems (completely bypassing the harmony/nasal layering engine and Spotify Pedalboard buses) across three A/B conditions: Unfiltered, 6.5 Hz cutoff, and 4.0 Hz cutoff.
• Outcome: All three raw stems exhibited the exact same warble on "liiight" and "matches".
• Key Finding: Pitch extraction (RMVPE) and the Spotify Pedalboard mixing console were 100% cleared.

Round 4 — Upstream Control Test & Corpus Fine-Tuning

• Control Test: Ran official Seed-VC inference.py outside the suite. The sustained tremor persisted identically, and zero-shot timbre accuracy lacked studio punch.
• Fine-Tuning: Executed official train.py on the 436-clip corpus (batch_size=2, 1,000 steps on RTX 3060 with OpenVoiceV2 timbre perturbation). Loss plateaued (0.631 → 0.621), and lowering diffusion aggressiveness (--inference-cfg-rate 0.3) left the warble intact.

🏁 Final Diagnosis: The Diction-vs-Sustain Trade-Off


Subsystem Tested	Verdict	Technical Explanation
Spotify Pedalboard Multi-Bus Mixer
	✅ Cleared	Isolated dry stem exports proved the tremor existed prior to multi-layer DSP mixing.
RMVPE Pitch Curve (F₀)
	✅ Cleared	Zero-phase 4.0 Hz Butterworth smoothing left the sustained flutter completely unchanged.
CAMPPlus & Dynamic Layer Retrieval
	✅ Cleared	L2 norm preservation restored high-end air without causing temporal oscillation.
whisper-base + DiT Flow Matching
	❌ Root Cause	Enforces clear lyric diction, but ASR frame instability causes warble on sung sustains.

🏁 Final Diagnosis: The Diction-vs-Sustain Trade-OffExportar a Hojas de cálculo

1. The Irony of Using Whisper for Singing

Integrating whisper-base solved the original frustration with Applio/RVC: it prevented phonetic drift and kept lyrics understandable. However, because Whisper is an Automatic Speech Recognition (ASR) encoder trained on spoken cadence—not held musical notes—holding a long vowel causes its latent representations to oscillate slightly from frame to frame. The Conditional Flow Matching (DiT) decoder faithfully translates that latent uncertainty into audible vocal tremor.

2. Architectural Takeaway (Diction vs. Phase Lock)

• ASR + Flow Matching (Seed-VC): Superior phonetic anchoring on fast lyrics, but structurally unstable on long sustained singing notes.
• Harmonic Source-Filter (ContentVec + NSF-HiFiGAN in Applio/RVC): Prone to slurring unclear consonants because it lacks explicit text/ASR conditioning, but rock-solid on sustained notes because its sine-excitation generator locks harmonic phase continuously to F₀.

3. Project Sunset Decision

Rather than rebuilding the entire backend around RVC—which would sacrifice the very lyric clarity the suite was created to achieve—the Seed-VC weights and engine modules were cleanly deprecated. The R&D cycle successfully validated the dynamic 48 kHz register indexing, multi-texture vocal layering (high, low, nasal, diatonic harmonies), dual export workflow (Spotify Pedalboard master vs. individual stems), and zero-phase DSP diagnostics.

🛠️ Tech Stack & Concepts Explored

PyTorch • Diffusion Transformers (CFM) • Whisper • BigVGAN-v2 • RMVPE • CAMPPlus • SciPy (Zero-Phase DSP) • Spotify Pedalboard • Gradio
