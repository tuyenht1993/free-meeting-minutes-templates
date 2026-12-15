# Media & Podcast Post-Production Cue Log & Caption Handoff Template

> **Template Type:** Podcast, Video Studio & Editorial Post-Production · **Capture Mode:** Android Audio Import (`.m4a` / `.mp3` / `.wav` / `.aac`) or 3-Hour Screen-Off Live Recording · **Cleanups:** Use the free browser [Transcript Speaker & Timestamp Cleaner](https://metra-transcripts-ai.web.app/speaker-diarization-transcript-cleaner?utm_source=github_template&utm_medium=podcast_cue_log) to bulk-rename speakers and export valid `.srt` captions.

## 1. Episode Metadata
- **Show / Project Name:** `______________________`
- **Episode # / Recording Date:** `EP ___ · YYYY-MM-DD`
- **Host(s) & Producer:** `______________________`
- **Guest(s) & Pronoun / Title Check:** `______________________`
- **Source Audio Files:** `Host_Mic.wav` + `Guest_Backup_Android.m4a` (`__ mins`, `__ MB`)
- **Offline Backup App Used:** METRA on Android (Screen-Off Backup · [Audio Import Benchmark](https://metra-transcripts-ai.web.app/metra-vs-notta-and-goodtape-audio-import?utm_source=github_template))

---

## 2. Speaker Diarization Map (Before Exporting `.srt` / Show Notes)
| Raw Label | Final Public Name / Role | Audio Track / Mic Notes |
| :--- | :--- | :--- |
| `Speaker 1` | `[Host Name — Host]` | Clean cardio / minimal room hum |
| `Speaker 2` | `[Guest Name — Title, Company]` | Watch slight cross-talk at `00:24:10` |
| `Speaker 3` | `[Producer Name — Editor]` | Trim intro mic check (`00:00:00–00:00:42`) |

---

## 3. Edit Decision & Cut Cue Log (Timecodes)
| Timecode (`HH:MM:SS`) | Action Type | Instruction for Audio / Video Editor | Status |
| :--- | :--- | :--- | :--- |
| `00:00:00 – 00:00:42` | `TRIM` | Remove pre-show mic levels & small talk before cold open | `[ ] Done` |
| `00:14:18 – 00:14:55` | `RETAKE / CUT` | Guest stumbled over Q3 figure; keep clean retake starting `00:14:56` | `[ ] Done` |
| `00:28:10 – 00:28:40` | `INSERT B-ROLL / AD` | Insert mid-roll sponsor read / product visual card | `[ ] Done` |
| `00:41:05 – 00:42:12` | `HIGHLIGHT CLIP` | Pull 60-second vertical Reels / Shorts clip + `.srt` captions | `[ ] Done` |
| `00:54:20 – 00:54:35` | `FACT CHECK / BEEP` | Verify exact dollar figure & company spelling in show notes | `[ ] Done` |

---

## 4. Key Quotes, Sponsor Reads & Chapter Markers
- **00:00:43** — Cold Open Hook: *"[Verbatim quote cleaned via Transcript Cleaner]"*
- **00:11:30** — Core Framework Discussion: `[Bullet summary]`
- **00:28:10** — Mid-Roll Read / Sponsor CTA: `[Exact URL & Promo Code check]`
- **00:39:15** — Practical Contrarian Take: `[Timestamped quote]`

---

## 5. Post-Production & Distribution Checklist
- [ ] Run raw interview transcript through [METRA Speaker & Timestamp Cleaner](https://metra-transcripts-ai.web.app/speaker-diarization-transcript-cleaner?utm_source=github_template) (rename speakers, remove fillers, export `.srt` + Word `.doc`).
- [ ] Track post-production edit owners and due dates in [Action Item & Excel Tracker](https://metra-transcripts-ai.web.app/meeting-action-item-tracker?utm_source=github_template).
- [ ] Check size limits & Android recording tips in [METRA vs Notta & Good Tape](https://metra-transcripts-ai.web.app/metra-vs-notta-and-goodtape-audio-import?utm_source=github_template) · Powered by [METRA on Android](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtemplate_podcast).
