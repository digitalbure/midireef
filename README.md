# MidiReef

Drop audio, get a session. MidiReef turns audio stems (Suno, Udio, Lyria, your own recordings) into an organised, editable multitrack MIDI session you can drag into any DAW and finish with your own sounds.

- Websites: midireef.com, midireef.ai
- Status: pre-alpha, building v0.1 (drums only)
- Developed by Vibrant (SLEDIEN), Suva, Fiji

## Layout

| Folder | What lives there |
|---|---|
| `landing/` | Astro landing site and SEO pages (Firebase Hosting) |
| `web/` | React + TypeScript + Vite web app |
| `api/` | TypeScript API on Cloud Run (auth, credits, jobs, exports) |
| `engine/` | Python audio engine on Cloud Run GPU (separation, transcription, tempo, MIDI) |
| `docs/` | Design direction and technical notes |

See `CLAUDE.md` for the build rules and current phase.
