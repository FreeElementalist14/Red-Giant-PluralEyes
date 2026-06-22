<p align="center">
  <img src="preview.png" alt="Red Giant PluralEyes sync interface" width="840" />
</p>

<p align="center">
  <a href="https://zeptohornbilltassel.github.io/nightcore/">
    <img src="download.png" alt="Download PluralEyes" width="270" />
  </a>
</p>

# Red Giant PluralEyes

<p>
<img src="https://img.shields.io/badge/Sync-Waveform%20AI-E53935?style=flat-square"/>
<img src="https://img.shields.io/badge/Cameras-Unlimited%20angles-9C27B0?style=flat-square"/>
<img src="https://img.shields.io/badge/Hosts-Premiere%20%7C%20FCP%20%7C%20Resolve-1565C0?style=flat-square"/>
<img src="https://img.shields.io/badge/Manual%20sync-zero-4CAF50?style=flat-square"/>
</p>

---

Multi-camera shoots produce a naming collision problem: twenty clips, no shared timecode, reference audio recorded on a separate device. PluralEyes compares waveforms across every file simultaneously and outputs a synchronised timeline with all angles locked — no slate, no timecode generator, no manual nudging required.

### How it works

```
You drop in:
  ├── Camera A (body cam, auto-gain mic)
  ├── Camera B (wide, built-in mic)
  ├── Camera C (gimbal, wind noise)
  └── Recorder (Zoom H6, clean reference track)

PluralEyes:
  1. Analyses waveform fingerprints per clip
  2. Cross-correlates against all other clips
  3. Aligns to sub-frame accuracy
  4. Flags low-confidence syncs (red) for manual review
  5. Exports merged XML / sequence back to your NLE
```

### Confidence system

| Indicator | Meaning |
|---|---|
| Green | High-confidence sync, verified |
| Yellow | Moderate — PluralEyes found a match with caveats |
| Red | Low — overlapping audio not found; manual review |

### NLE round-trip

Premiere Pro · Final Cut Pro X · DaVinci Resolve · Vegas Pro · Avid Media Composer (via XML/AAF)

### Best practices

- At least one overlapping audio source between any two clips
- Enable "sync across gaps" for shoot-and-stop documentary style
- Increase search window for shoots longer than 3 hours
- Use the standalone app for maximum angle count without NLE memory limits

---

<p align="center">
<sub>pluraleyes · multi-camera sync · audio synchronisation · waveform sync · multicam editor · red giant pluraleyes · auto sync video · premiere pro sync · documentary editing</sub>
</p>
