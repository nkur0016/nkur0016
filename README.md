# Nehaal (`@nkur0016`)

**AI Video Engineering · Procedural 2D/3D Animation · Multimodal Agent Skills**

[![Open-Source Agent Skills](https://img.shields.io/badge/Agent_Skills-Antigravity_%26_Claude_Code-6D28D9?style=flat-square)](https://github.com/nkur0016?tab=repositories)
[![Python](https://img.shields.io/badge/Python-Skia_%7C_OpenCV_%7C_SciPy-3776AB?style=flat-square)](https://github.com/nkur0016/video-agent-critic)
[![TypeScript](https://img.shields.io/badge/TypeScript-Remotion_%7C_Three.js_%7C_Workers-3178C6?style=flat-square)](https://github.com/nkur0016/yt-retention-5niche)
[![Audio DSP](https://img.shields.io/badge/Audio_DSP-EBU_R128_%28--14_LUFS%29-059669?style=flat-square)](https://github.com/nkur0016/video-agent-critic)

Building deterministic, code-driven video production pipelines and verification runtimes where autonomous agents reverse-engineer viral pacing, synthesize multi-character animations, and audit every frame and waveform before shipping.

---

### Featured Open-Source Repositories

| Repository | Focus | Core Capabilities |
|---|---|---|
| **[`video-agent-critic`](https://github.com/nkur0016/video-agent-critic)** | Visual & Acoustic Agent QA | Gives AI agents machine-vision eyes (`4fps` hook strips, shot contact sheets, `1:1` crops, `vs_reference.jpg`) and acoustic ears (`4-panel` waveform/spectrogram/RMS/`F0` pitch dashboard + `-14 LUFS` EBU R128 gates). |
| **[`yt-retention-5niche`](https://github.com/nkur0016/yt-retention-5niche)** | Retention Architecture & Script Gate | Measured pacing rules across 5 faceless YouTube Shorts + Long-form niches with an executable script checker that enforces open-loop hooks, seamless replay bridges, and verified factual sources. |
| **[`vault`](https://github.com/nkur0016/vault)** | Creator Playbooks & Drops | Curated AI engineering workflows, resource drops, and automation guides. |

---

### Closed-Loop Video Agent Pipeline

```mermaid
flowchart LR
    R["1. Reference Forensics<br/>(Cut Cadence, F0 Pitch, Hook)"] --> S["2. Hook & Script Gate<br/>(SAY / WRITE / SHOW / ALIGN)"]
    S --> E["3. Procedural Render<br/>(Skia 2D Rig / Remotion / Three.js)"]
    E --> V["4. Self-Critique Loop<br/>(Visual Sheets + Audio Dashboard)"]
    V -->|"Fix defects & re-render"| E
    V -->|"All gates PASS"| M["5. Broadcast Master<br/>(-14 LUFS / -1.4 dBTP)"]
```

---

### Core Engineering Stack

- **Procedural Animation & Graphics:** `skia-python` boolean-unioned 2D character rigs, `Remotion`, `Three.js` / WebGL, `Canvas 2D`, `FFmpeg` rawvideo pipelines
- **Audio & Voice Systems:** Multi-speaker expressive synthesis, formant & EQ sculpting, two-pass `loudnorm` (`-14 LUFS` / `<= -1.0 dBTP`), autocorrelation `F0` expressiveness verification
- **Agent Infrastructure:** Custom skills & verification gates for Google Antigravity and Claude Code, Cloudflare Workers edge automation
