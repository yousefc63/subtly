# Subtly

**Website:** https://yousefc63.github.io/subtly

**Local Whisper captions for Adobe Premiere Pro — Arabic + English.**
Transcribes the active sequence on your own computer and adds a synced captions track. No cloud, no per-minute cost.

**أداة تفريغ وترجمة نصية لبرنامج Adobe Premiere Pro.** تُفرّغ الكلام على جهازك بتقنية Whisper، وتضيف الترجمات متزامنة مع الصوت إلى الخط الزمني.

## Download / التنزيل

| | |
|---|---|
| **Windows (recommended)** | [Subtly-Setup-1.1.3.exe](releases/Subtly-Setup-1.1.3.exe) — everything included, no Python needed |
| macOS (beta) | [Subtly-Mac-1.1.3.zip](releases/Subtly-Mac-1.1.3.zip) — needs Python 3.12 from python.org, then run `install.command` |
| Signed panel only (ZXP) | [Subtly-1.1.3.zxp](releases/Subtly-1.1.3.zxp) — requires Python 3.12 + `faster-whisper` |
| Update package | [Subtly-Update-1.1.3.zip](releases/Subtly-Update-1.1.3.zip) |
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
