# dictation-linux

Linux alternatives to [Aqua Voice](https://aquavoice.com/) — research notes and a recommended setup path for Pop!_OS / Ubuntu.

**Machine context (research target):** Pop!_OS 22.04 LTS, GNOME (`pop:GNOME`), X11, Intel Iris Xe (Tiger Lake), ~30 GB RAM.

---

## Problem

Aqua Voice is excellent (Avalon ASR, screen context, polish) but **has no Linux app** (Mac / Windows / iPhone only). Goal: closest quality + light UX — **hotkey or CLI driven**, UI optional/irrelevant.

---

## Why Aqua feels good

Aqua’s quality is mostly the **model and pipeline**, not the tray UI:

| Layer | What Aqua does |
| --- | --- |
| ASR | Proprietary **Avalon** (cloud) — strong on tech/AI jargon |
| Context | Deep Context (reads active window / screen) |
| Polish | Filler strip, grammar, destination-aware formatting |

Published claims (vendor benchmarks; treat as directional):

- **AISpeak** (tech/AI key terms): Avalon ~97% vs Whisper Large v3 ~65% (hard subset) / ~85% (broader)
- **OpenASR**: Avalon ranked among top proprietary systems at launch

**Implication:** On Linux, chasing a polished GUI app without Avalon (or equivalent) will not feel like Aqua. Chase **ASR quality + hotkey UX**.

Avalon is also available as an API (OpenAI Whisper–compatible):

- Base URL: `https://api.aquavoice.com/api/v1`
- Model: `avalon-v1.5`
- Pricing: **~$0.39 / hour of audio** (usage-billed; separate from Aqua Pro app)

Aqua Pro app: **~$8/mo** unlimited on supported platforms — **not usable on Linux**.

---

## Options surveyed

### System-wide “hotkey → text anywhere”

| Tool | Style | Engines | Notes |
| --- | --- | --- | --- |
| **[whisrs](https://github.com/y0sif/whisrs)** | Daemon + CLI, optional tray | Groq, Deepgram, OpenAI, local whisper.cpp, ASR sidecar | Best fit for UX-over-UI |
| **[Handy](https://github.com/cjpais/Handy)** | Tray app | Whisper, Parakeet, … | Aqua’s OSS comparison target; `.deb` / AppImage; may need `libgtk-layer-shell0`, `xdotool` on X11 |
| **[Vocalinux](https://vocalinux.com/)** | Linux-first tray | whisper.cpp (Vulkan), Whisper, VOSK, remote API | Strong on Ubuntu; Flatpak/installer |
| **[OpenWhispr](https://openwhispr.com/)** | Desktop app | Whisper / Parakeet + optional LLM cleanup | Closest “polished writing” feel among OSS |
| **[Vozes](https://github.com/InledGroup/vozes)** | GTK4 app | whisper.cpp | Ubuntu `.deb`; wake word |
| **[VOXD](https://github.com/jakovius/voxd)** | CLI / tray / GUI | whisper.cpp + optional AI post-process | CLI-friendly |
| **[voxtype](https://github.com/peteonrails/voxtype)** | Push-to-talk daemon | whisper.cpp / other | Wayland-oriented; CLI record start/stop |
| **nerd-dictation** | CLI | VOSK | Light but weaker accuracy |
| **Speech Note** | Flatpak notes app | Multiple STT | Copy/paste — not Aqua-style inject |
| **Talon** | Full voice control | — | Beyond dictation; X11 |

### Quality ranking (for Aqua-like output)

1. **Avalon API** wired into any hotkey client — same ASR as Aqua
2. **OpenWhispr** (or similar) with LLM cleanup — better *polish*, weaker jargon ASR than Avalon
3. **Whisper Large v3** / **Parakeet Unified EN** local or via Groq — best open/general ASR
4. **ElevenLabs Scribe** (BYOK) — next cloud option on Aqua’s own jargon charts; still below Avalon
5. VOSK / tiny Whisper — speed over quality

**App shell ≠ accuracy.** Handy / Vocalinux / whisrs with the same Whisper Large model produce similar raw transcripts. Avalon (or LLM rewrite) is what moves the needle toward Aqua.

---

## Recommended path (this thread’s conclusion)

### Primary: [whisrs](https://github.com/y0sif/whisrs)

- Press hotkey → speak → text at cursor
- Daemon (`whisrsd`) + CLI (`whisrs toggle`, etc.)
- Built-in hotkeys or compositor/GNOME keybinds
- Optional filler removal, vocabulary list, command-mode LLM rewrite

```bash
curl -sSL https://y0sif.github.io/whisrs/install.sh | bash
# then: whisrs setup
```

Docs: [site](https://y0sif.github.io/whisrs/), [config](https://github.com/y0sif/whisrs/blob/main/docs/configuration.md)

Config lives at `~/.config/whisrs/config.toml` (mode `0600`).

### Backend ladder

| Priority | Backend | Cost | Role |
| --- | --- | --- | --- |
| Try UX today | **Groq** `whisper-large-v3-turbo` | Free tier (~2k audio req/day) or **~$0.04/hr** | Fast, good enough |
| Offline | **local whisper.cpp** `small.en` / `medium.en` | $0 | Privacy; Iris Xe OK with Vulkan/CPU |
| Aqua-class ASR | **Avalon API** | **~$0.39/hr** | Best jargon accuracy |
| Streaming feel | Deepgram Nova streaming | Pay-as-you-go + often **$200 credit** | Low latency UX |

Rough personal use (2–10 hr spoken audio/mo): Avalon often **&lt; $5/mo**; Groq free/paid near zero; still cheaper than Aqua Pro if you only need ASR.

### Avalon integration caveat

Avalon is OpenAI Whisper API–shaped (`base_url` + model swap). whisrs’ stock `[openai]` block targets OpenAI’s host and may **not** expose a custom base URL yet.

Workarounds:

1. **ASR sidecar** for whisrs that POSTs to Avalon and returns text  
2. Minimal script: `arecord` → `curl` Avalon → `xdotool` / uinput type, bound to a GNOME shortcut  
3. Start on Groq in whisrs; add Avalon when the sidecar/script exists

Aqua Pro is **not** required for Avalon API access (separate product).

### What you still won’t get vs Aqua app

- Deep Context (screen-aware casing/jargon)
- Full destination-aware formatting pipeline
- Zero-setup managed app on Linux

---

## Pricing cheat sheet (as of research, mid‑2026)

| Product | Price | Linux? |
| --- | --- | --- |
| whisrs | Free (MIT) | Yes |
| Local whisper.cpp | $0 | Yes |
| Groq Whisper turbo | Free tier or ~$0.04/hr | Via API |
| OpenAI `gpt-4o-mini-transcribe` | ~$0.18/hr | Via API |
| Deepgram Nova-3 | ~$0.29–0.46/hr + credits | Via API |
| Avalon API | ~$0.39/hr | Via API + DIY client |
| Aqua Pro | ~$8/mo unlimited | **No** |

Always re-check provider pricing pages before budgeting.

---

## Suggested next steps on a Pop!_OS box

1. Install **whisrs**; complete `whisrs setup` with **Groq** (if key available) or **local** `small.en`/`medium.en`.
2. Enable user systemd daemon; bind `whisrs toggle` (or built-in hotkey).
3. Smoke-test: toggle → speak → text in a focused field (X11: ensure typing backend works; `xdotool` / uinput as required).
4. Optionally add vocabulary for project-specific terms.
5. When Avalon key exists: sidecar or script; compare jargon accuracy side-by-side with Groq/local.
6. Do not commit API keys; use env vars (`WHISRS_GROQ_API_KEY`, etc.).

### Cloud agent handoff prompt (optional)

```
Set up Linux push-to-talk dictation on Pop!_OS 22.04 (GNOME, X11, Intel Iris Xe, ~30GB RAM).

Goal: Aqua Voice–like UX — hotkey/CLI only, no GUI. Prefer quality + light UX.

- Best shell: whisrs — https://github.com/y0sif/whisrs
- Install: curl -sSL https://y0sif.github.io/whisrs/install.sh | bash
- Start with Groq free (whisper-large-v3-turbo) or local whisper.cpp small.en/medium.en
- Avalon API for best quality: https://api.aquavoice.com/api/v1 model avalon-v1.5
  If whisrs lacks custom OpenAI base_url, build asr-sidecar or arecord→curl→type script
- Skip GUI apps unless whisrs fails

Do: install, configure daemon + hotkey, smoke-test, document config and Avalon swap path.
Do not commit secrets. Ask before interactive sudo.
```

**Note:** Hosted Cursor Cloud Agents run in VMs against git repos — they cannot configure GNOME/mic on a laptop unless using a **self-hosted worker** (`agent worker --pool`) on that machine.

---

## Links

- Aqua / Avalon: [aquavoice.com](https://aquavoice.com/), [Avalon API](https://aquavoice.com/avalon-api)
- whisrs: [github.com/y0sif/whisrs](https://github.com/y0sif/whisrs), [docs site](https://y0sif.github.io/whisrs/)
- Handy: [github.com/cjpais/Handy](https://github.com/cjpais/Handy)
- Vocalinux: [vocalinux.com](https://vocalinux.com/)
- OpenWhispr: [openwhispr.com](https://openwhispr.com/)
- Groq pricing: [groq.com/pricing](https://groq.com/pricing)

---

## Source

Captured from a Cursor research thread (Jul 2026) comparing Aqua Voice alternatives on Pop!_OS, with focus on quality, pricing, and CLI/hotkey UX.
