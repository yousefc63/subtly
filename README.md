# Subtly — automatic Arabic captions for Premiere Pro | ترجمة عربية تلقائية لبريمير

**Website / الموقع:** https://yousefc63.github.io/subtly ·
**Guide / الدليل:** [ترجمة عربية تلقائية في Premiere Pro خطوة بخطوة](https://yousefc63.github.io/subtly/guide/) · [How to auto-generate Arabic captions in Premiere Pro](https://yousefc63.github.io/subtly/en/guide/)

Premiere Pro's built-in Speech to Text does not support Arabic. Subtly fills that gap: a free extension (CEP panel) that writes Arabic and English captions (subtitles, كابشن) automatically on the timeline.

**Local Whisper captions for Adobe Premiere Pro — Arabic + English.**
Transcribes the active sequence on your own computer and adds a synced captions track. No cloud, no per-minute cost.

**أداة تفريغ وترجمة نصية لبرنامج Adobe Premiere Pro.** تُفرّغ الكلام على جهازك بتقنية Whisper، وتضيف الترجمات متزامنة مع الصوت إلى الخط الزمني.

## Download / التنزيل

| | |
|---|---|
| **Windows (recommended)** | [Subtly-Setup-1.3.0.exe](releases/Subtly-Setup-1.3.0.exe) — everything included, no Python needed |
| macOS — Apple Silicon | [Subtly-1.3.0-mac-arm64.pkg](https://github.com/yousefc63/subtly/releases/download/v1.3.0/Subtly-1.3.0-mac-arm64.pkg) |
| macOS — Intel | [Subtly-1.3.0-mac-x86_64.pkg](https://github.com/yousefc63/subtly/releases/download/v1.3.0/Subtly-1.3.0-mac-x86_64.pkg) |
| Signed panel only (ZXP) | [Subtly-1.3.0.zxp](releases/Subtly-1.3.0.zxp) — requires Python 3.12 + `faster-whisper` |
| Update package | [Subtly-Update-1.3.0.zip](releases/Subtly-Update-1.3.0.zip) |
| دليل التشغيل (عربي) | [Subtly-Guide-AR.pdf](releases/Subtly-Guide-AR.pdf) |

After installing, restart Premiere Pro and open **Window › Extensions › Subtly**.

## Features
- Phrase-aware caption splitting (Auto), or a maximum number of words per line
- Arabic with English words kept in Latin letters; optional simplified spelling
- Recurring names & terms to improve accuracy, and a correction dictionary that learns from your edits
- Export SRT, VTT or TXT
- Arabic / English interface
- Built-in update check

## Updates
The panel reads [`latest.json`](latest.json) on launch and offers a one-click update when a newer version is published.

---
© Yousef Abokamar
