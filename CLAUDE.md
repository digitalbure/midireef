# MidiReef

Online platform that turns audio stems (Suno, Udio, Lyria, own recordings) into an organised, editable multitrack MIDI session that producers drop into any DAW and finish with their own sounds. Domains: midireef.com, midireef.ai. Product spec lives in the "MidiReef product spec" doc (Claude Docs). Developed by Vibrant (SLEDIEN).

Positioning: "rebuild and own your production". Never market or build features as a way to evade AI detection. AI-originated composition still needs disclosure; the provenance report helps users disclose accurately.

## Current phase: v0.1 (drums only)

Build only this until its gate is met:

- Landing page + waitlist (Astro, Firebase Hosting)
- Sign-in (Firebase Auth), credits, payments
- Upload a drum stem → split into kick, snare, closed hat, open hat, clap, toms, cymbals → drum transcription with velocity
- Auto BPM (with half/double-time choice), tap tempo, fixed tempo, quantise strength 0–100%, swing
- Export one Type-1 MIDI file: one named track per drum piece, General MIDI notes, tempo and time signature

Gate to v0.2: drum MIDI opens correctly in Ableton Live and Logic Pro on 20 real Suno drum stems; first paying users.

Later releases (do not start without being asked): v0.2 bass/leads + key; v0.3 chords/pads, chord track, variable tempo map, in-browser editor (waveform + MIDI dual view, playhead, markers, mark in/out regions); v0.4 Gemini prompt control (including marker and region prompts with diff review: Gemini returns an edit plan of deterministic MIDI operations or an engine re-run, never raw note timings), instrument detection, auto-separation of mixed stems, multi-stem song projects, provenance report; v1.0 `.als` and DAWproject export, 3D layer view, own-model training.

## Stack

- `web/` — React + TypeScript + Vite. Audio UI: Web Audio API, wavesurfer.js, Tone.js, @tonejs/midi. In-browser AI with ONNX Runtime Web (tap tempo, first BPM guess). 3D (later): React Three Fiber + drei.
- `landing/` — Astro, Firebase Hosting. SEO pages ("Suno to MIDI", "drum stem to MIDI").
- `api/` — TypeScript (Hono) on Cloud Run. Auth, credits, job creation, signed upload URLs, exports.
- `engine/` — Python worker on Cloud Run GPU (L4). PyTorch models exported to ONNX where possible. One entry point per stage: `classify`, `separate`, `transcribe_drums`, `tempo`, `assemble_midi`.
- Firebase Auth, Firestore, Cloud Storage. Queue: Cloud Tasks.
- Gemini API (later, v0.4): prompt → job config, section labels, reports. Never use an LLM for note timing.
- Analytics: PostHog. Cost tracking: BigQuery. Errors: Sentry.

## Design

- Look: Pacific Night (`docs/design-direction.md`). Design system: "MidiReef" (Claude design system artifact, https://claude.ai/artifact/9RyRYsvLPoRnBepbCCZFbL).
- Use the tokens in `docs/design/tokens.json` / `docs/design/tokens.css` for every colour, font, spacing, radius and shadow. No hard-coded hex values in components except hero art that must stay dark in both themes.
- Night is the default theme for the app; Day is for marketing pages and print.
- Fonts: Space Grotesk (display), Inter (UI), JetBrains Mono (BPM, key, positions, timecode).
- Coral only ever means time or change (playhead, in/out, removed notes). Glow (teal) marks musical and active things.

## Rules

### Money and credits
- Credits are minutes of audio processed. The balance changes only through ledger entries written by the server inside a Firestore transaction (`credits/{uid}/ledger/{entryId}`). Never trust a balance, price or plan sent by the browser.
- A user's plan of record is server-only (`subscriptions/{uid}`), written only after a payment is verified on the server.
- Charge for a job when it starts, refund automatically if it fails.

### Jobs
- Every job is a Firestore doc (`jobs/{jobId}`) with status, progress, config, `costSec`. Workers update it; the browser listens live.
- Jobs must be idempotent (Cloud Tasks retries). A retried job never charges twice.
- Cache by `audioHash`: the same audio and engine version is processed once per user.
- Record GPU seconds per job; cost per audio minute is a core metric.

### Audio and privacy
- Uploads by signed URL only, straight from the browser to Cloud Storage.
- Audio auto-deletes after 24 hours unless the user keeps the project (then 30 days or on delete). Account deletion removes everything the user owns.
- Never use user audio for training without an explicit opt-in flag on the user.

### Model licences
- Ship only models whose code AND weights are MIT, Apache 2.0 or BSD, or that we have licensed. Record every model in `engine/LICENSES.md` (name, version, code licence, weights licence, source URL, commercial use yes/no) before it is used.
- Research-only or non-commercial weights (for example madmom's pretrained models) and AGPL code (for example Essentia without a commercial licence) must not ship.

### MIDI output
- Type-1 MIDI, PPQ 960. Track 0 holds tempo, time signature, key signature and markers.
- Drums on channel 10 with General MIDI notes: kick 36, snare 38, clap 39, closed hat 42, open hat 46, low tom 41, mid tom 45, high tom 48, crash 49, ride 51.
- Every track named by part ("Kick", "Snare", "Hats Closed"…).
- Test every change to MIDI output by parsing the file back and checking notes, timing and tempo.

### Code
- TypeScript strict mode in `web/` and `api/`. Python 3.11+ with type hints in `engine/`.
- New API routes need auth and a rate limit.
- Keep secrets in Secret Manager; never commit keys.

## Testing
- `engine/tests/fixtures/` holds short drum stems with known MIDI (render known MIDI through a drum kit to make them). Transcription tests compare against the known notes with a timing tolerance (±20 ms) and report precision/recall per drum piece.
- Before pushing: lint and type-check all packages, run engine tests, build web and landing.

## Changelog
- Every user-facing change gets an entry under `## [Unreleased]` in `CHANGELOG.md`, written for users.
