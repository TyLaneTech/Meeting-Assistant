# Meeting Assistant: Developer Agent Guide

This document is the authoritative reference for AI agents working on this codebase. Read it before making changes.

---

## Repository & Git Workflow

**Read this before your first commit.** Full detail lives in [CONTRIBUTING.md](CONTRIBUTING.md).

The project lives in two repos and they are not equal:

| | Azure DevOps | GitHub |
|---|---|---|
| Repo | `HiggDAC/Meeting-Assistant` | `TyLaneTech/Meeting-Assistant` |
| Role | Source of truth, all development | Read-only public mirror, distribution only |
| Branches | `main` plus short-lived work branches | `main` only |
| Push to it? | Yes, via pull request | **Never** |

`origin` in a dev checkout is Azure DevOps. Merging to `main` fires the
`mirror-to-github` pipeline (`.azuredevops/mirror-to-github.yml`), which
force-pushes `main` and tags to GitHub. GitHub is what `install.sh` / `install.ps1`
clone and what `/api/update/check` pulls from, so an *installed* copy has GitHub as
its `origin` while a *dev* checkout has Azure DevOps. `_UPDATE_REMOTES` in `app.py`
tries `origin` first and falls back to the GitHub URL, which is why both work.

### Hard rules

1. **Never push to the GitHub remote.** The mirror force-pushes, so anything landed
   there directly is erased on the next merge to `main`.
2. **Do not push straight to `main`.** Branch policy requires a pull request and is
   enforced for every contributor. The repo owner holds the `PolicyExempt` permission
   ("Bypass policies when pushing") and is the sole exception. Branch, push, then open a
   pull request in Azure DevOps. Do this even when working as the owner, unless explicitly
   told to push directly.
3. **Squash merge only.** Enforced by policy: one pull request, one commit on `main`.
   Release notes live in `CHANGELOG.md`, not in commit messages; see
   [Release Notes and Commit Messages](#release-notes-and-commit-messages) below.
4. **Never commit `.env`, API keys, or anything under `storage/`.** All gitignored.
5. **Do not remove the bundled HuggingFace token** from `core/config.py`. It is
   deliberate and the app depends on it.

### Branch naming

`feature/<short-name>` or `fix/<short-name>`, branched off `main`, deleted when the
pull request completes.

---

## Architecture Overview

Meeting Assistant is a **Flask web app** that runs locally on Windows and macOS (Apple Silicon). It captures system audio and microphone input, transcribes speech using Whisper (faster-whisper on Windows/CUDA, mlx-whisper on macOS/Metal), performs speaker diarization with pyannote, and uses Claude (via the Anthropic API) or OpenAI for live summarization and Q&A.

The app is a **single-page application**. Flask serves an HTML template; all subsequent communication is via REST API calls and **Server-Sent Events (SSE)** for real-time streaming.

```
Browser (3-column SPA)
    │  REST + SSE
    ▼
Flask (app.py) ──► core/ (log, config, paths, settings, network, compute_device, storage)
    │
    ├── ml.transcriber              ──► ml.transcriber_engine (faster-whisper / mlx-whisper)
    │       └── ml.diarizer          (streaming pyannote)
    ├── ml.batch_transcriber         (full-file reanalysis pipeline)
    ├── ml.speaker_db                (cross-session voice library)
    ├── capture_audio                ──► capture_audio.windows | capture_audio.mac
    │       └── capture_audio.wav_writer
    ├── capture_video                ──► capture_video.windows | capture_video.mac
    │       └── capture_video.ffmpeg_util
    ├── ai.assistant                 (Anthropic / OpenAI streaming summary + chat)
    └── ui_desktop.tray              (main thread only)
            └── ui_desktop.notifications
```

Platform-specific backends live behind the `capture_audio` and `capture_video` package dispatchers (`__init__.py`). Callers always do `from capture_audio import AudioCapture` and stay platform-agnostic.

---

## File Map

Code is organized into seven packages plus root-level entry points (`app.py`, `launch.py`).

### Entry points (root)

| File | Responsibility |
|---|---|
| `app.py` | Flask server, all API routes, session orchestration, SSE dispatch. Configured with `template_folder="ui_web/templates"`, `static_folder="ui_web/static"`. |
| `launch.py` | Setup automation: venv creation, GPU/Metal probe, dependency install (picks `requirements-macos.txt` on darwin), model predownload, app launch. |
| `launch.bat` / `launch.command` | OS-specific shells that invoke `launch.py`. |
| `mcp_server.py` | Stdio MCP server for external AI agents (Claude Desktop/Code, Codex). Pure stdlib, zero project imports: proxies to the Agent REST API over localhost HTTP, so it works with any Python and never loads app modules. |
| `watchdog.py` | External freeze watchdog, opt-in via `freeze_watchdog_enabled`. Polls `/api/status` from outside the process and reads `<data>/heartbeat.json` to tell a frozen or crashed app (restart) from a clean quit (leave alone). Started by `launch.py`, never by the app. Every in-app exit, restarts included, calls `_stop_heartbeat()` before it relaunches, so the watchdog never mistakes the relaunch gap for a crash. |
| `launch_hidden.vbs` | Tray-only Windows start: runs `launch.bat --hidden` with no console and sends the startup output to `storage/logs/launch-startup-<stamp>.log`, one file per launch, pruned after a week. `_relaunch_app()` prefers it for restarts and updates; the sign-in shortcut runs it. |
| `app_launcher.vbs` | What the Start Menu shortcut runs. Server up: asks it to open the app window (`POST /api/window/open`, so the PWA / app-window / browser choice lives in `core/browser.py`). Server down: starts it through `launch_hidden.vbs`, waits up to three minutes, then asks the same with `cold_start` set, so the app can keep the window closed (`open_window_from_start_menu` off, or `open_window_on_launch` / first-run setup already opening one from `main()`). No `.venv` yet: runs `launch.bat` in a visible console so the first-run install shows its progress. |
| `CHANGELOG.md` | The release notes users read (Settings → Changelog, What's new card). Parsed by `core/changelog.py`; see Release Notes below. |
| `tests/` | pytest suite, no hardware needed: unit tests for the pure modules plus static assertions over the templates, scripts and stylesheets. `python -m pytest tests -q` runs in about ten seconds. See CONTRIBUTING.md. |

### `core/`: foundational utilities

| File | Responsibility |
|---|---|
| `core/log.py` | Structured console logging + capture: ring buffer and rotating `<data>/logs/app.log`, queryable via `log.recent()` and the Agent API |
| `core/config.py` | `.env` file management, bundled HF token, API key status |
| `core/paths.py` | Data directory resolution (configurable via `.data_location` pointer) |
| `core/settings.py` | JSON user preferences (device selections, model choices, UI prefs) |
| `core/network.py` | HuggingFace token + pipeline download helpers |
| `core/compute_device.py` | `best_torch_device()`: single source of truth for CUDA/MPS/CPU choice; `plan_batch_devices()`: the reanalysis device plan (settings + power source) |
| `core/gpu_probe.py` | Answers "which accelerators exist" from a short-lived child (`python -m core.gpu_probe`), cached, so the app process never initializes CUDA just by asking; `load_cublas()` loads cuBLAS into the app process before Whisper's first GPU call |
| `core/power.py` | Charger or battery (`GetSystemPowerStatus`), the `MA_FORCE_POWER` / `<data>/force_power` test override, and `ChargerGate` (once-a-minute recheck while a GPU job waits) |
| `core/storage.py` | SQLite CRUD: sessions, segments, summaries, chat, speaker labels, calendar matches, expected speaker counts, the `media_encodes` ledger |
| `core/media.py` | Where a meeting's media is, in either format: `audio_path()` (Opus or WAV), `pcm_wav_path()` (the WAV, or a cached decode of the Opus in `tmp/pcm/` for `wave`-based readers), `replace_audio()`, `delete_session_media()` (every file a session owns, leftovers found by `{sid}.*` / `{sid}_*`; it refuses an id that is not a UUID, see `is_session_id()`, since `*` as an id matched every recording and `..\` reached outside the folder). Every reader of a recording's audio goes through it; only writers name `{sid}.wav` |
| `core/disk_usage.py` | The Storage card's scan: bytes per kind, per meeting, per backup folder, plus orphans and encoder leftovers with their age. Pure filesystem over the metadata the route hands in |
| `core/media_compress.py` | The Free up space engine: audio and video presets, encoder discovery (NVENC probed by a test encode), `plan()` pricing, the one-at-a-time `Job` (WAV to Opus with the per-source tracks, MP4 re-encode, backup WAVs, orphan removal), the ledger writes |
| `core/storage_api.py` | `/api/storage/*` blueprint: price a plan, start it, read the job, cancel it |
| `core/attention.py` | The Needs attention queue: recordings whose speakers are still unnamed, against the calendar's expected count |
| `core/reanalysis_guard.py` | Crash safety for the one operation that deletes a transcript before it has a replacement: writes `backups/{sid}/reanalysis-in-progress.json` before the clear, removes it on success, and `pending_session_ids()` is what the startup sweep rolls back. Separate from the trim/split snapshot on purpose |
| `core/browser.py` | Opens the UI as an app window (Chrome/Edge `--app=` or the installed PWA) instead of a browser tab; `open_hidden_page()` loads a page in a headless, muted Chrome/Edge for the tray's windowless start |
| `core/app_window.py` | One app window. Every click that means "show me the app" (tray, toast, Start Menu) raises the window that is already open and sends it where the click was going over the `navigate` SSE; only when there is nothing to raise does it call `core/browser.py`. Unconfigured it opens a window as before, so `app_window.configure()` in app.py is what puts it in charge |
| `core/window_focus.py` | Finds that window and raises it: on Windows a visible Chromium-class window, owned by a browser process, whose caption ENDS with `Meeting Assistant` (an ordinary browser window and an Electron editor both append their own name, so they are skipped); on macOS the same match through AppleScript. Best effort, never raises |
| `core/calendar_feed.py` | Published-calendar (ICS) download, RRULE expansion, time zones, attendee parsing, URL masking |
| `core/calendar_sync.py` | Matches recordings to calendar instances, stores the match and expected speaker count, feeds attendee candidates to the Speakers dialog's picker, runs the hourly refresh, and answers `title_for_start()` for the opt-in calendar naming of a new recording |
| `core/calendar_events_api.py` | `/api/calendar/events` blueprint behind the Calendar view; `event_key` / `find_instance` turn one opaque key back into its cached occurrence |
| `core/mac_calendar.py` | macOS only: reads the Calendar app through EventKit for a `macos-calendar://` link and writes the events as ICS, so the published feed's parse, expand and match path runs unchanged (see Platform Notes) |
| `core/meeting_links.py` | Finds a Teams/Zoom/Meet/Webex join link in a calendar event and hands it to the OS, preferring the desktop client's own URL scheme. The link is a credential and never reaches the browser |
| `core/meeting_reminders.py` | Meeting reminders (opt-in): `due()` decides from the cached calendar which reminder shows now (pure, a fixed clock in tests), and `ReminderBook` keeps what was shown and which meetings were silenced in `<data>/meeting_reminders.json` |
| `core/changelog.py` | Parses `CHANGELOG.md` into the entries the Changelog tab and What's new card show |
| `core/updater.py` | Installs an update for `/api/update/apply`: stashes local edits, fast-forwards to the fetched `main`, pops them back on top; on a clash or any failure it restores the checkout exactly and says why |
| `core/dashboard_api.py` | `/api/dashboard` blueprint: the Home dashboard's stats, charts and people queries; `/api/dashboard/storage` and `storage_report()`, the disk scan joined to the sessions table |
| `core/heartbeat.py` | `<data>/heartbeat.json`, refreshed while alive (from `main()`, once the port is bound) and removed on a clean quit; read by `watchdog.py` and by a launch judging a silent instance |
| `core/frozen_instance.py` | Startup's evidence that the process holding the port is a frozen instance of this app (its heartbeat names the listener and is 30 s old), and ending it with its children. Used by `_settle_silent_port()` |
| `core/icons.py`, `core/icons_api.py` | Icon sets (Settings > Icons): per-state slots, tinting, PNG/ICO rendering, custom uploads, the tray and shortcut icons; `/api/icons/*` and the web manifest |
| `core/obsidian_export.py` | Optional Markdown export of finished meetings into an Obsidian vault |
| `core/speaker_journal.py` | The record of AI speaker changes (`speaker_changes`): before and after snapshots of the label rows and line overrides each touched, the voice samples and profiles it added, suggestions waiting to be accepted, and exact undo with a conflict check |
| `core/recording_request.py` | Start-recording coordinator: offers the start to an already-open window over SSE, then (for the tray's windowless start) a hidden `?autostart=1` page, then the installed PWA, then a fresh `?autostart=1` window |
| `core/shortcut.py` | Windows `.lnk` helpers shared by the launcher and the icon sync; only ever touches shortcuts that launch this checkout |

### `capture_audio/`: audio input

| File | Responsibility |
|---|---|
| `capture_audio/__init__.py` | Platform dispatcher: re-exports `AudioCapture`, `enumerate_audio_devices`, `auto_detect_devices` based on `sys.platform`. |
| `capture_audio/windows.py` | WASAPI loopback + microphone capture, mixer, RMS levels, AGC, FFmpeg mic ingestion. |
| `capture_audio/loopback_child.py` | Helper process that scans the audio devices fresh and captures one WASAPI loopback stream, piping PCM to the app. Every recording and device switch starts one. |
| `capture_audio/mac.py` | ScreenCaptureKit loopback (system audio) + CoreAudio mic capture via sounddevice. |
| `capture_audio/mac_bootstrap.py` | Retired no-op shim. ScreenCaptureKit needs no virtual driver, aggregate device, or output reroute, so the BlackHole machinery this held is gone. Kept only so a stale import gets no-ops instead of an `ImportError`. |
| `capture_audio/wav_writer.py` | Minimal WAV file writer with sample-offset tracking; append mode walks the RIFF chunks so an ffmpeg-written header survives |
| `capture_audio/render_probe.py` | Out-of-process Core Audio probe (pycaw/comtypes, run only as a subprocess) reporting which output endpoint is actually playing; used by the opt-in follow-output watchdog |
| `capture_audio/params.py` | Default audio parameters, AGC settings, recording presets |
| `capture_audio/audio/test_sample.mp3` | Tone played during input-device auto-detection (read directly off disk by `windows.py`/`mac.py`) |
| `capture_audio/audio/complete.mp3` | Recording-complete chime |

### `capture_video/`: screen recording + media editing

| File | Responsibility |
|---|---|
| `capture_video/__init__.py` | Platform dispatcher. Also home of `PRESETS`, `H264_PRESETS`, `extract_frame()` (cross-platform). |
| `capture_video/windows.py` | gdigrab capture, DPI-aware `EnumDisplayMonitors`, kill_stale_ffmpeg |
| `capture_video/mac.py` | AVFoundation screen capture |
| `capture_video/ffmpeg_util.py` | `find_ffmpeg()`, `download_ffmpeg()`, `_LOCAL_FFMPEG` constants |
| `capture_video/frames.py` | A meeting's frame at a transcript moment: finds the source (resume parts at their stored offsets, the live file only for the meeting being recorded, the final MP4), decodes with PyAV on thread-local containers (swscale resize, in-memory JPEG), ffmpeg as the fallback; `grab_many()` decodes a batch in parallel. Chat screenshots, the Agent API's frames and speaker detection all read through it |
| `capture_video/media_edit.py` | Trim, split, waveform profile and the trim/split backups. Reads PCM through `core/media.py`, so an Opus session trims, profiles and restores like a WAV one; a trim writes a WAV that retires the Opus |

### `ml/`: transcription, diarization, speakers

| File | Responsibility |
|---|---|
| `ml/transcriber.py` | Streaming Whisper: model management, audio queue consumer, pause-based flush. `WHISPER_PRESETS` filtered by `sys.platform`. |
| `ml/transcriber_engine.py` | Engine factory: `make_engine()` returns `FasterWhisperEngine` (CUDA) or `MLXWhisperEngine` (Metal). |
| `ml/batch_transcriber.py` | Reanalysis pipeline: full-file pyannote diarization + batched Whisper transcription. |
| `ml/batch_worker.py` | Runs the reanalysis pipeline in a child process (`python -m ml.batch_worker`) that exits when the job ends; streams segments, fingerprint audio, progress and log lines back as pickled frames |
| `ml/diarizer.py` | pyannote streaming diarization, speaker profile tracking, embedding merges |
| `ml/speaker_db.py` | Voice library: embeddings, centroids, cross-session speaker matching |
| `ml/text_embeddings.py` | Text embedding helpers (chat memory / RAG) |
| `ml/eval_diarization.py` | Standalone diarization evaluation script |
| `ml/optimize_diarization.py` | Hyperparameter tuning script |

### `ai/`: LLM assistant

| File | Responsibility |
|---|---|
| `ai/assistant.py` | Anthropic/OpenAI integration: streaming summary, incremental patch, Q&A, title generation. Per-tool model selection and prompt caching. |
| `ai/speaker_relabel.py` | Bulk speaker relabel agent for the global chat: plans, confirms and applies speaker reassignments (`plan_speaker_relabel`, `apply_speaker_relabel`, `cancel_speaker_relabel`). |
| `ai/speaker_detect/` | AI speaker detection (see Key Behaviors). `prompts.py` what the vision model is asked and the answer schema (`PROMPT_VERSION`); `vision.py` batched, cached, structured requests to Anthropic or OpenAI behind an adaptive `Gate`; `planner.py` which moments to read (turns, breadth-first anchors, audits, scouts, fragment looks); `observations.py` the visual timeline in `speaker_observations`, kept against meeting time; `names.py` name labels to known people; `voices.py` the voice library's side (key matches, per-turn vectors); `resolver.py` evidence to decisions and changes; `runs.py` the `Detector`, the run policy, applying through `Deps`, and the `FrameStore` previews of what a run sends; `instructions.py` the user's words to a run spec (and `cap()` for agents); `routes.py` the meeting page's blueprint; `tools.py` the chat tools. |

### `agent_api/`: external agent interface (REST)

| File | Responsibility |
|---|---|
| `agent_api/rest.py` | Flask blueprint mounted at `/api/agent/v1`: meetings, transcripts (5 formats), frames, audio clips, hybrid search, folders (create, rename, move), bulk meeting moves, speakers (the work queue, the per-meeting evidence pack, frames while a speaker talks, labelling, per-line reattribution, profile detail / rename / confirmed merge / health, plan-confirm-apply relabel), AI speaker detection (identify, insights, run status, accept or dismiss suggestions, undo; an agent's run never does more on its own than the user's Settings allow), settings, logs, live tail, opt-in recording control. Auth gate (`agent_api_enabled` / `agent_api_token` settings). |
| `agent_api/helpers.py` | Pure converters: timestamp parsing, transcript renderers (json/text/markdown/srt/vtt), Quill Delta → markdown/text, note-append ops, media probing, settings schema/validation. |
| `agent_api/speakers.py` | Read-only speaker identification evidence: the per-key inventory with a status, identifying quotes and self-introductions, "thanks, Name" hints, frame moments, voice centroids, library matches with the margin verdict, in-meeting proximity, calendar attendees against assigned names, and the disclosures. Duck-typed over the voice library so tests pass a fake. |
| `agent_api/context.py` | `AgentContext`: callables injected by app.py (status payload, `_scope_filters`, `_describe_session`, model/AI snapshots, SSE push, and the speaker write paths: `label_speaker` = `_patch_session_speakers`, `apply_speaker_corrections`, `relabel_segment`, `rename_profile`, `merge_profiles`, `relabel_deps`; `speaker_ai`, the speaker detection hooks) so the blueprint never imports app.py. |
| `agent_api/openapi.py` | OpenAPI 3.1 spec builder, served at `/api/agent/v1/openapi.json`. |
| `docs/AGENT_API.md` | The agent-facing guide; served live (base URL substituted) at `GET /api/agent/v1/docs`. Keep it in sync when adding endpoints/tools. |

### `ui_desktop/`: OS integration

| File | Responsibility |
|---|---|
| `ui_desktop/tray.py` | System tray icon (pystray + Pillow), dynamic menu, status indicators. Loads icons from `ui_web/static/images/`. |
| `ui_desktop/notifications.py` | Every desktop notification the app sends (meeting detected, auto-started, quiet recording, capture alarm, start failed, meeting reminder, join failed, test), each tagged so the app can replace or withdraw it. The app's own toast on Windows, `osascript` on macOS. |
| `ui_desktop/toast/` | The notification widget (Windows). `spec.py`: what a toast is (kinds, icons, buttons). `theme.py`: the palette, read from `style.css`'s theme blocks and the saved theme. `paint.py`: the card as an RGBA image (Pillow, Segoe UI, the bundled Font Awesome). `sounds.py`: the synthesised cues and `PlaySound`. `manager.py`: stacking, timing, hover, clicks, animation. `win32.py`: the layered windows and their thread. `python -m ui_desktop.toast` shows every kind. |

### `ui_web/`: Flask web UI assets

| File | Responsibility |
|---|---|
| `ui_web/templates/index.html` | The one app shell: header, sidebar, the view containers and every dialog. Served for `/`, `/session/<id>`, `/calendar`, `/attention` and `/speakers`; the client router picks the view. |
| `ui_web/templates/_header.html`, `_sidebar.html`, `_settings.html`, `_ask_rail.html` | Shell partials: header controls, the sidebar (page links, recordings, footer), the Settings dialog, the global "Ask your meetings" rail |
| `ui_web/templates/_view_home.html`, `_view_calendar.html`, `_view_attention.html`, `_view_speakers.html` | The view bodies the router swaps between without a reload |
| `ui_web/static/app.js` | Router (`Views`, `navigateTo`), the `AppData` cache, SSE handling, the session view, Settings, preferences |
| `ui_web/static/home.js`, `calendar.js`, `attention.js` | Renderers for the Home dashboard, the Calendar view and the Needs attention view |
| `ui_web/static/speakers_ai.js`, `speakers_ai.css` | AI speaker detection on the meeting page: the Speakers dialog's Identify tab (the composer, whose setting menus save to Settings > Speakers; a running run's steps and every frame it sends, boxed where it read the speaker; the run's summary with Apply all and Undo all; Who's who, every speaker grouped by person like Cleanup, with suggestions in place, quick fixes for the unnamed, and play buttons that bring the screen recording up beside the speaker unless its header says audio only; history with undo; the frame lightbox), Settings > Speakers, and the amber dot on the Speakers button when suggestions wait |
| `ui_web/static/ui-dialog.js`, `ui-combobox.js` | `uiToast`, `uiConfirm`, `uiAlert`, `uiPrompt` (native dialogs are not used anywhere) and the combobox widget |
| `ui_web/static/style.css`, `home.css`, `calendar.css` | Styles; the two view sheets belong to their views |
| `ui_web/static/images/` | Logo, the bundled icon set under `sets/wave/`, fontAwesome assets. Custom sets live under `<data>/icons/`. |

### `storage/`: runtime data and bundled binaries (not a Python package)

`storage/` is fully gitignored (`**/storage/` in `.gitignore`) and auto-created by its consumers on first use: it does not need to exist at checkout. Files inside are runtime/cache, not code.

**Auto-migration on update:** `launch.py` runs `_migrate_legacy_layout()` early in `main()` (right after `_ensure_venv()`). On users who pull a version with the storage/ layout, any pre-existing `<project>/{tools,models}/` get moved into `storage/` automatically. `<project>/data/` is moved as well **only if it's still at the default location** (no `.data_location` pointer, or pointer points exactly at `<project>/data/`). After moving the default-located data folder, the pointer file is deleted since the new default IS `storage/data/`. If the pointer redirects to a relocated custom dir, both the data folder and the pointer are left alone. Migration is idempotent and silent on no-op runs; collisions (target already exists) are skipped without clobber.

| Path | Responsibility |
|---|---|
| `storage/data/` | SQLite DB, `settings.json`, recorded WAV/video files, attachments, screenshots, voice profiles, backups, tmp. **Location is overridable**: the `.data_location` pointer file at the project root can redirect this to any absolute path (see `core/paths.py`). |
| `storage/models/` | HuggingFace model cache (`HF_HOME` is pointed here at import time by `core/config.py`). |
| `storage/tools/` | Bundled binaries: currently just `ffmpeg(.exe)`, auto-downloaded by `launch.py` if not on PATH. |

### Import conventions

- Always import packages via their qualified path: `from core import log`, `from ml.transcriber import Transcriber`, `from capture_audio import AudioCapture`.
- Never reach into a platform backend directly (`from capture_audio.windows import ...`) from app code; go through the dispatcher so macOS/Windows behavior stays symmetric.
- New shared utilities default to `core/`. New ML/AI features split between `ml/` (models, embeddings) and `ai/` (LLM-facing prompts, summarization, chat).

---

## Threading Model

**Critical:** pystray requires the Win32 message pump on the **main thread**. Everything else is a daemon thread.

```
Main thread:    MeetingTray.run()  →  blocks until quit
Daemon threads: Flask server (127.0.0.1, bound on the main thread by main()), and the same app on [::1] (_serve_ipv6_loopback)
                _heartbeat_loop() (started by main() once the port is bound)
                Transcriber._loop()
                AudioCapture mixer loop
                _level_push_loop()  (12 fps SSE push)
                Model/diarizer loading (on startup, on change)
                Chat/summary generation
                Recording cleanup
                _meeting_reminder_loop() (opt-in reminders; looks every 10 s)
                toast-ui: the notification windows and their message loop (ui_desktop/toast/win32.py)
```

**Thread safety rules:**
- All `_state` reads/writes → acquire `_state_lock`
- All `_client_queues` reads/writes → acquire `_cq_lock`
- `core/settings.py` → has its own internal `_lock`
- `core/storage.py` → uses thread-local SQLite connections via `_conn()` context manager
- Tray refresh (`_refresh_tray()`) is safe to call from any thread (wrapped in try/except)

Never call `_state` without the lock. Never do slow I/O (model loading, DB writes, HTTP) while holding the lock: snapshot the values you need first, release the lock, then do the work.

---

## State Management

### Server state (`_state` in app.py)

In-memory, protected by `_state_lock`. Holds the **current live session** only.

```python
_state = {
    "session_id": str | None,
    "is_recording": bool,
    "segments": list[dict],        # {text, source, start_time, end_time}
    "summary": str,
    "chat_history": list[dict],    # {role, content}
    "pending_segments": int,       # since last auto-summary
    "summarized_seg_count": int,   # segments included in current summary
    "audio_capture": AudioCapture | None,
    "test_capture": AudioCapture | None,
    "is_testing": bool,
    "test_start": dict | None,     # {"at": monotonic} while an audio test start is in progress
    "model_ready": bool,
    "model_info": str,
    "diarizer_ready": bool,
    "ml_sleeping": bool,           # idle sweep unloaded the models (not a load error)
    "speaker_labels": dict,        # speaker_key → display name
    "custom_prompt": str,
}
```

Past sessions are stored in SQLite and loaded on demand by the frontend.

### Client state (`state` in app.js)

```javascript
const state = {
  sessionId, liveSessionId, isRecording, isTesting, isViewingPast,
  aiChatBusy, modelInfo, chatCursor, chatBuffer,
  summaryBuffer, summaryCursor, sidebarOpen
}
```

`sessionId` is the meeting on screen; `liveSessionId` is the meeting that is recording. They differ whenever the user opens another meeting during a recording (see "Browsing while a meeting records"). `isViewingPast` is critical: when `true`, live transcript appends are suppressed so loading a past session doesn't get polluted by ongoing transcription.

### User preferences (`_prefs` in app.js, `data/settings.json` on server)

Loaded from `GET /api/preferences` on page load. Writes are debounced 400ms via `savePref(key, value)`, which sends only the keys changed since the last flush and flushes on `pagehide`. It must never send the whole `_prefs` object: every open page holds the copy it loaded, and an older copy written back undoes changes made elsewhere (enabling the calendar in one tab and resizing the sidebar in another switched the calendar off again, 2026-09-05). The server-side module is `core/settings.py`; `PUT /api/preferences` merges. `calendar_ics_url` is a credential with its own route (`POST /api/calendar/link`) and is stripped from every preferences write.

---

## SSE Event System

The browser connects to `GET /api/events` and receives a stream. All real-time updates flow through here.

**Pushing an event (server):**
```python
_push("event_name", {"key": "value"})
```

**Receiving an event (browser):**
```javascript
es.addEventListener("event_name", e => {
    const data = JSON.parse(e.data);
    // handle it
});
```

**A client that falls behind has its stream ended, never left open:** `_push` drops a client whose 200-item queue is full and calls `_end_sse_stream()`, which clears the queue and queues the `None` end marker that makes `_sse_messages()` return. Left open, the stream sends heartbeats forever, `EventSource` never reports an error, and the page sits on flat meters and a blank transcript while the recording carries on. The whole queue goes because the page replays from the last line it saw: a later line sent after a dropped one would leave a hole. `GET /api/events` queues its handshake with `_queue_for_client()`, because a blocking put before the stream starts could hang the request.

### Event catalog

| Event | Payload | Meaning |
|---|---|---|
| `status` | `recording`, `session_id`, `model_ready`, `model_info`, `diarizer_ready` | Any state change |
| `transcript` | `text`, `source`, `session_id`, `start_time`, `end_time`, `seg_id` | New segment transcribed |
| `summary_start` | `session_id` | First summary beginning to stream |
| `summary_chunk` | `text` | Token from first summary stream |
| `summary_done` | _(empty)_ | First summary complete |
| `summary_replace` | `content`, `session_id` | Incremental patch complete (full replacement) |
| `chat_start` | `request_id`, `question`, `session_id` | Chat response starting |
| `chat_chunk` | `request_id`, `text`, `session_id` | Chat response token |
| `chat_done` | `request_id`, `session_id` | Chat response complete |
| `audio_level` | `loopback`, `mic`, `has_mic` | RMS levels for visualizer |
| `audio_test_status` | `testing` | Test mode toggled |
| `session_title` | `session_id`, `title` | Auto-generated title ready |
| `speaker_label` | `session_id`, `speaker_key`, `name` | Speaker rename broadcast |
| `chapters_updated` | `session_id`, `chapters` | Chapter list changed (generated, edited, added, or deleted) |
| `chapters_busy` | `busy`, `session_id` | Chapter generation started/finished |
| `calendar_refresh_done` | refresh summary (`matched`, `cleared`, `updated`, ...) | The published calendar was re-read and recordings re-matched |
| `calendar_match_changed` | `session_id`, `confirmed` | A recording's calendar match was confirmed or cleared |
| `attention_changed` | `session_id` | The Needs attention queue changed for a recording |
| `library_changed` | `reason`, ... | The Agent API renamed or moved folders or meetings, or applied a bulk relabel; the UI runs `refreshSidebar()` and invalidates analytics and attention |
| `capture_alert` | `kind`, `message`, ... | The desktop capture has produced no signal (loopback silence watchdog) |
| `transcription_backlog` | `session_id`, `pending_sec`, `draining`, `dropped_chunks?` | Live transcription is behind the recording (`draining: false`) or is finishing the backlog after a stop (`draining: true`). Drives the header pill `#transcript-lag`; `pending_sec: 0` takes it down |
| `reanalysis_rolled_back` | `session_id`, `segments`, `reason` | A reanalysis was interrupted and the previous transcript has been put back |
| `storage_job` | job snapshot (`id`, `state`, `done`, `total`, `saved`, `current`) | The Free up space job progressed (throttled to twice a second) or finished; the dialog follows it and Home invalidates the `storage` slice when it ends |
| `smart_cleanup_done` | `session_id`, ... | A smart cleanup reanalysis finished |
| `recording_command` | `nonce`, `source`, `reason` | A start-recording request offered to open windows; one acks it via `/api/recording/ack_command` (`core/recording_request.py`) |
| `navigate` | `url` (a path and query) | The desktop is sending the open window somewhere, so a tray item or a toast with a destination raises that window instead of opening a second one to show it. The listener hands the URL to `navigateTo()` (`core/app_window.py`) |
| `speaker_run_start` | `run_id`, `sessions`, `trigger`, `spec`, `chips` | An AI speaker detection run started |
| `speaker_run_progress` | `run_id`, `session_id`, `stage` (`reading`, `voices`, `deciding`), `frames_done`, `frames_sent`, `frames_cached`, `label` | A run's stage and frames read so far (`label` is shown as is) |
| `speaker_run_frames` | `run_id`, `session_id`, `frames[]` (`id`, `t`, `kind`, `state` `looking`/`read`/`failed`, `w`, `h`, and once read `speaking[]` with `name`, `box` as fractions of the picture, `cue`, `confidence`, `self`, plus `visible`, `obs`) | Frames a run sent to the model, then what each read as; the previews are at `/api/speaker-runs/<run_id>/frames/<id>.jpg` |
| `speaker_run_done` | `run_id`, `status`, `error`, `report`, `stats`, `sessions` | A run finished; `report.sessions[]` lists what was applied, suggested and flagged per meeting, and `decisions` per speaker key (person, confidence, reason, evidence, `tentative`) |
| `speakers_updated` | `session_id`, `segments[]` (`id`, `key`, `label`, `source`) | AI speaker detection (or an undo of it) changed a meeting's speakers or moved lines; the open meeting repaints those lines in place (`applySpeakerSegments`), never reloads (that closed the Speakers dialog), and never during a recording |

**Adding a new event:** Call `_push("new_event", {...})` anywhere in app.py. Add an `es.addEventListener("new_event", ...)` in app.js.

---

## API Design Patterns

All API routes follow these conventions:

- `GET` routes return `jsonify(data)`: never raise, return error dict with 4xx status
- `POST`/`PATCH` routes accept `request.get_json(silent=True) or {}`: never crash on missing body
- Error responses: `return jsonify({"error": "message"}), 4xx`
- Success responses: `return jsonify({"ok": True, ...})`
- Slow operations (model loading, AI calls) always dispatched to a `daemon=True` thread; routes return immediately
- Routes that must not run during recording check `_state["is_recording"]` under lock first

### Existing route groups

| Prefix | Purpose |
|---|---|
| `/api/events` | SSE stream |
| `/api/status` | Current app state |
| `/api/audio/*` | Device enumeration, test start/stop, mic chunk injection |
| `/api/recording/*` | Start/stop recording |
| `/api/sessions/*` | CRUD + audio playback |
| `/api/segments/*` | Per-segment label overrides |
| `/api/summarize` | Manual summary trigger |
| `/api/custom-prompt` | Session-level summary context |
| `/api/chapters/*` | Chapter generation + built-in default prompt |
| `/api/sessions/<id>/chapters*` | Chapter CRUD + per-session chapters prompt |
| `/api/chat` | Q&A streaming |
| `/api/models` | Whisper/diarizer config |
| `/api/models/whisper` | Change Whisper preset |
| `/api/models/diarizer` | Change diarizer device |
| `/api/settings/keys` | API key management |
| `/api/settings/status` | Combined setup status |
| `/api/preferences` | User preferences (JSON settings) |
| `/api/shutdown` | Graceful exit |
| `/api/restart` | Graceful stop, then relaunch through the launcher (`_relaunch_app()`) |
| `/api/window/open` | Show the app window (`core/app_window.py`): raise the open one, else open one; called by `app_launcher.vbs`. With `cold_start` true the app decides: nothing opens when `open_window_from_start_menu` is off, or when `open_window_on_launch` or first-run setup is already opening a window from `main()`. Always 200 |
| `/api/changelog` | `CHANGELOG.md` parsed into entries (`core/changelog.py`); `?refresh=1` re-reads |
| `/api/update/check`, `/api/update/apply` | Self-update: fetch `main`, compare, fast-forward keeping local edits (`core/updater.py`), relaunch |
| `/`, `/session/<id>`, `/calendar`, `/attention`, `/speakers` | The one app shell (`index.html`); the client router picks the view |
| `/api/dashboard` | Home dashboard data (`core/dashboard_api.py`) |
| `/api/dashboard/storage` | Disk use per kind, per meeting, per backup folder, orphans and leftovers (`core/disk_usage.py`); the Home `storage` slice |
| `/api/storage/plan` | POST: price a Free up space run (scope, audio, video, backups, orphans) without touching anything |
| `/api/storage/compress` | GET the current or last job with every item; POST starts the run the plan described (409 while one runs) |
| `/api/storage/compress/cancel` | Stop after the current file |
| `/api/calendar/*`, `/api/sessions/<id>/calendar_match` | Published-calendar status, link, test, refresh, events, join; the per-recording match |
| `/api/attention/summary`, `/api/sessions/<id>/expected_speakers` | Needs attention queue; the expected speaker count |
| `/api/sessions/<id>/resolution_candidates`, `/api/sessions/<id>/smart_cleanup` | Calendar attendees offered in the Cleanup picker; the smart cleanup reanalysis |
| `/api/speakers/relabel/*`, `PATCH /api/sessions/<id>/speakers` | Bulk relabel agent confirm/cancel; speaker reassignment |
| `/api/recording/request_start`, `/api/recording/ack_command` | Start coordinator (`core/recording_request.py`) |
| `/api/icons/*`, `/manifest.webmanifest` | Icon sets (`core/icons_api.py`) |
| `/api/obsidian/*` | Optional Obsidian export |
| `/api/agent/v1/*` | Agent API blueprint (`agent_api/rest.py`): REST interface for external AI agents; self-documenting via `/docs` + `/openapi.json` |

---

## Adding Features

### New user preference

1. Add the key + default to `DEFAULTS` in `core/settings.py`
2. Save it from JS: `savePref('my_pref', value)`; this debounces and PUTs to `/api/preferences`
3. Read it from JS: `_prefs.my_pref` (available after `loadPreferences()` resolves)
4. If it needs to be restored on startup, read it in `loadPreferences().then(...)` in the init block

### New API endpoint

```python
@app.route("/api/my-feature", methods=["POST"])
def my_feature():
    data = request.get_json(silent=True) or {}
    with _state_lock:
        if _state["is_recording"]:
            return jsonify({"error": "Not allowed while recording"}), 400
    # ... do work ...
    return jsonify({"ok": True})
```

### New SSE event (server → browser)

1. In app.py: `_push("my_event", {"field": value})`
2. In app.js: Add `es.addEventListener("my_event", e => { ... })`

### New storage (persistent data)

Add to `core/storage.py`. Use the `_conn()` context manager: it auto-commits on exit and handles rollback on error. SQLite is thread-safe here because each thread gets its own connection via `threading.local()`.

### New model configuration option

1. Add a new preset dict to `WHISPER_PRESETS` or `DIARIZER_OPTIONS` in `ml/transcriber.py`. Whisper presets carry a `platforms` tuple (e.g. `("win32", "linux")` or `("darwin",)`) so each OS only sees backends it can actually run.
2. The `/api/models` endpoint returns these automatically
3. The frontend renders them automatically in the model config dropdowns

### New Agent API endpoint + MCP tool

1. Add the route to `agent_api/rest.py`. Storage/paths/settings are imported directly; anything app-owned (live `_state`, shared search helpers) goes through `AgentContext`, extend the dataclass in `agent_api/context.py` and the `register_agent_api(...)` call near the bottom of app.py if you need a new capability.
2. Register the path in `agent_api/openapi.py` (`build_spec`).
3. Mirror it as a tool in `mcp_server.py`: add a `_tool(...)` entry to `TOOLS` and a dispatch branch in `call_tool()`. Keep `mcp_server.py` stdlib-only: it must never import project modules (it runs under whatever Python the MCP client spawns).
4. Document it in `docs/AGENT_API.md` (served at `/api/agent/v1/docs`).
5. Conventions: JSON errors as `{"error": ...}` with 4xx status; timestamps through `helpers.parse_timestamp` (accepts seconds or `M:SS`); meeting-scoped listings accept the shared folder/date/speaker filters via `_filters_input` + `ctx.scope_filters`; nothing in the Agent API may delete user data (the one irreversible operation, a voice-profile merge, requires `confirm: true` and refuses the Me profile).
6. A write that the UI also performs goes through the UI's function, injected via `AgentContext`, never a re-implementation: speaker labels through `_patch_session_speakers`, cleanup decisions through `_apply_speaker_corrections`, line reattribution through `_relabel_segment`, profile renames through `_rename_profile`. If the UI path grows a side effect, the agent path gets it for free.

### Log capture (core/log.py)

`log.info/warn/error` still print to the console, but every line is also kept in an in-memory ring buffer (4000 entries) and appended to `<data>/logs/app.log` (5 MB rotation, 3 files kept). `GET /api/agent/v1/system/logs` reads the ring; use `log.recent()` / `log.log_files()` / `log.read_log_file()` from code. File-write failures are swallowed, logging must never crash the app.

---

## Key Behaviors to Preserve

**Pause-based Whisper flushing:** The transcriber uses RMS energy to detect pauses. Flush occurs when: `(buffer ≥ 0.5s AND silence ≥ 0.4s) OR buffer ≥ 8s`. The 8s hard cap is intentionally short to prevent large audio chunks from causing Whisper inference spikes that compete with system audio playback. Do not raise `MAX_BUFFER_SECONDS` significantly: 30s chunks were the original value and caused audio buffering issues under load. `beam_size=2` is also intentional for speed; do not raise it to 5.

**Incremental summary patching:** After the first summary, `ai.patch_summary()` sends only the `new_transcript` (segments since last summary) and asks Claude to return a JSON patch of only changed sections. This avoids rewriting the whole summary and keeps it stable. The `summarized_seg_count` tracks the split point.

**Auto-chapters cadence (full replace):** Chapters are regenerated wholesale via `storage.replace_chapters()`, not patched. During a live recording `_run_chapters(is_auto=True)` fires only when BOTH `pending_chapter_segments >= AUTO_CHAPTERS_EVERY` (12) AND `AUTO_CHAPTERS_MIN_GAP_SEC` (90s) have elapsed; this dual gate is what keeps chapters from being added too often. Auto-runs pass the existing chapters to the model to keep early ones stable and never wipe to an empty list; the manual `/api/chapters/generate` regenerate is authoritative and may clear. AI timestamps are snapped to the nearest transcript segment start (`_prepare_chapters`), and chapters feed the summary + chat via `meta["chapters"]` rendered in `_format_meta_block`. Serialized by `_chapters_lock`.

**AI speaker detection (opt-in, `speaker_ai_enabled`, off by default):** `ai/speaker_detect` reads who the meeting app showed as speaking from the screen recording and corrects the meeting's speakers. Frames go to the user's AI provider only while it is on. The rules that hold it up:
- *The screen names voices; the voices sort the lines.* Every reading counts for the turn that was speaking when it was taken (`planner.Timeline.turn_at`), never for a speaker key. Each looked-at turn also gets its own voice vector (`SpeakerFingerprintDB.embed_spans`, on a background thread while frames are read). `resolver.voice_model()` checks each person's sightings against those voices: a sighting in someone else's voice is a misread and is set aside, and a tile shown for several voices with none dominant (a pinned or stuck tile) is not believed at all. People the screen showed get a voice from those turns; `attribute()` then gives a turn to a person only above `ATTRIBUTE_FLOOR` (0.65) and `ATTRIBUTE_MARGIN` (0.15) ahead of the next, and only when the meeting's voices separate (`MIN_RELIABILITY`, leave-one-out). That floor is what keeps a voice the screen never showed from going to whoever sounds least unlike it; a key is named by voice alone only when `VOICE_COVERAGE` of its speech could be told. Lines in another person's voice move to that person's key (`move`), or to a new key (`split`) when they have none. Measured on 26 of the owner's meetings, every disputed decision checked against frames and turn voices was the screen's call, not the existing label's: the diarizer merges people into one key far more often in Teams calls than anyone had seen.
- *Voice profiles learn only from lines that sound like the person.* A name op on a key heard turn by turn carries `train_segments` (`_sync_voice_profile` reads `train_segment_ids`); a key the screen saw two people in but the voices could not sort out teaches nothing. Training a mixed key from its first five long lines would put the other person's voice in the profile.
- *Autonomy is the user's to grant.* A run's spec comes from Settings adjusted by the user's own words (`instructions.compile_spec`): the meeting page's box, or the user's chat message, which app.py passes in. Never the chat model's tool input, a transcript, or anything read off the screen. An Agent API run is capped at Settings (`instructions.cap`): an agent can ask for less, never more. User-set labels (`set_by='user'`) are questioned in a finding, never changed, unless the user's words say to recheck them.
- *Every write goes through the UI's own functions and is journaled.* Names through `_patch_session_speakers(..., set_by='ai', effects=...)`, lines through `_relabel_segment`. `core.speaker_journal` keeps the before and after rows and the voice samples and profiles each change added, so `undo` is exact and refuses (409) when those rows changed again since. Accepting a suggestion journals it the same way with `set_by='user'`.
- *Readings are kept against meeting time* (`speaker_observations`, per `PROMPT_VERSION`), so a rerun, a correction or a reanalysis (which reruns it when `speaker_ai_after_meeting` is on) reads only what is new. Bump `PROMPT_VERSION` whenever the prompt or schema changes meaning.
- *After a meeting it waits for the voice library's own matches* (`_wait_voice_matches`), or a late match would overwrite a name it set, and for any recording or reanalysis to end. It never runs on the Me key, and the owner's tile is never a name for a desktop speaker (an `echo` finding instead).
- *Nothing changes a meeting's speakers under it.* No run, accept or undo while that meeting records or reanalyzes (`_speaker_ai_busy`): a split's new key would collide with the live diarizer's next one and a moved line would redirect its live speaker. One run per meeting at a time (`Detector.start` refuses a second). A run applies under the meeting's lock (`Deps.lock_for`), skips any change whose rows or lines someone edited while it read the screen (an `edited_meanwhile` finding), stops without deciding anything when cancelled, and replaces the suggestions earlier runs left (`supersede_suggestions`). A move applies only into a key that already carries the person's name, else it waits as a suggestion. Accepting is an atomic claim (`speaker_journal.claim`), so two accepts apply once. A reanalysis or a restore expires the meeting's changes and suggestions and drops key-based hints (`storage._speaker_ai_outdated`); a trim shifts the cached readings with the lines; deleting a meeting deletes all of its AI rows.
- *Agents and the chat get no more than the user granted.* The `speaker_ai_*` settings are on the Agent API's write denylist, `cap()` also clears `trust_screen`, accepts by an agent or the chat record their actor (`set_by` agent or chat) and never train, and the chat cannot accept a suggestion from a run it started in the same reply. Names read off the screen are stripped of markup and capped (`names.normalize`), since a participant picks their own display name.
- *Every speaker gets a look, and one-line speakers are named liberally.* A key with no anchor (every turn under `MIN_TURN`, or always talked over) gets fragment looks in and just after its longest turns, down to `FRAGMENT_MIN` (0.3 s), a second earlier look when it has one turn (`planner.fragments`, up to `MAX_FRAGMENT_LOOKS` a meeting, nameless keys first). With no clean moment it takes a loose one (`planner.loose_fits`): `resolver._fragment_decisions` then sets aside whoever talked just before (`planner.stale_turns`, their highlight may still be up) unless the line's own voice says it is them, and drops the look when that speaker has no name. One clear look naming one person is enough (`Decision.fragment`): `FRAGMENT_PRESENT` (0.86, applied under `apply_confident`) when they speak elsewhere in the meeting, `FRAGMENT_KNOWN` (0.78, applied under `act_fully`) when the library or invite knows them, else a guess. A fragment never trains, links only an existing profile and never creates one, and is its own change. A nameless key the evidence cannot decide still gets the screen's best guess (`Decision.tentative`), as its own change capped at `GUESS_CEILING` (0.69, under every autonomy's apply threshold), never training, and never when the turn's own voice or a strong library match says someone else. `policy()` offers a name for blank speakers from 0.5 under `apply_confident` too: a suggestion for a speaker nobody named can only help. Every change carries a `reason` the page shows.
- *The page watches a run work.* Each frame sent goes into the run's `FrameStore` (small JPEGs, in memory, the last `KEEP_RUNS` runs) and out over `speaker_run_frames`, then again once read, with each speaking tile's box as fractions of the picture. Readings are stored (observations); previews are not, so after a restart the page falls back to the evidence frames.
- *Nothing reloads the meeting under the Speakers dialog.* `speakers_updated` carries the lines that moved as they are now, and app.js repaints them where they are (`applySpeakerSegments`, `onSpeakersChangedElsewhere`, which also has Cleanup reread its groups when nothing is staged). Calling `reloadSession` there ran `clearAll`, which closed the dialog the change was made from.
Tests: `tests/test_speaker_detect.py`. The evaluation harness lives outside the repo.

**One person, one voice profile:** a profile is found or made by name only through `SpeakerFingerprintDB.find_or_create`, which holds `_PROFILE_LOCK` across the look and the make. Naming a new person used to start the rename's profile sync and each moved line's training on two `_fp_executor` workers at once; both looked, neither found, and each made a profile, so Cleanup (one group per profile) showed the person twice (2026-10-09, two "Jorge Remirez" profiles made 3 ms apart). A name typed into Cleanup reuses the profile that has it. Profiles that already share a name are folded into the one with the most voice samples by `_merge_same_name_profiles()`, at startup and when a profile is renamed to a name another has; the Me profile is never folded either way. The Agent API still refuses a rename onto an existing name (409) and points at the confirmed merge. Covered by `tests/test_voice_profile_names.py`.

**Speaker label merging:** When a user renames two speakers to the same display name, `_state["speaker_labels"]` is checked for collision and `diarizer.merge_speakers(keep, merge)` is called to combine their embedding pools. This should always happen atomically under `_state_lock`.

**The MCP server dies with its client:** `serve()` exits on stdin EOF, which covers a clean client shutdown, and that alone is not enough on Windows. When an MCP client is force-killed, a sibling process that inherited the write end of the server's stdin pipe holds it open, the pipe never breaks, `readline()` blocks forever, and `mcp_server.py` survives with a dead parent until reboot; they accumulated across days of editor and terminal sessions before 2026-09-10. `_start_client_watchdog()` waits on the client's process handle in a daemon thread and calls `os._exit(0)` when it is signalled. Two details are load-bearing: a uv venv on Windows makes `.venv\Scripts\python.exe` a *trampoline* that runs the real interpreter as a child, so the client is the **grandparent** (detected exactly, via `sys.executable != sys._base_executable`, rather than by walking up anything Python-shaped: an MCP client that is itself Python must be watched, not walked through); and the watchdog must never be able to take down a healthy server, so every failure inside it is logged and swallowed. Covered by `tests/test_mcp_server_lifecycle.py`, which reproduces the inherited-pipe leak. Keep the watchdog stdlib-only like the rest of the file (`ctypes`, no `psutil`).

**Chapters get one authoritative pass after the stop:** a live auto-run is handed the chapters already placed and told to keep them (`is_auto=True`), by design, so nothing renames a chapter under the user mid-meeting; the cost is that the opening chapters were chosen from a fraction of the transcript. `_final_chapters_pass()` runs the manual path once the recording stops, so the list describes the meeting rather than its first few minutes. Opt-in through `chapters_regen_after_meeting` (default on), read when it runs so a toggle during a meeting still decides that meeting's ending. It is **last** in the stop tail: the only thing there that waits on a model with no deadline, and the tail already sits behind the gate that lets a new recording start. Both it and `/api/chapters/generate` build their input through `_chapters_args_from_storage()`, or the button and the automatic run drift apart.

**Recording cleanup is always async:** `stop_recording()` returns immediately and dispatches `_cleanup()` to a daemon thread. This thread stops streams, finalizes WAV, ends the DB session, and runs auto-title. Never move this back to the request handler: the operations can take up to 12s (thread join timeout).

**Stop drains the transcription backlog, it does not discard it:** the feed is a producer/consumer queue and the consumer can be slower than real time (large-v3 with the streaming diarizer on CPU measured at 0.56x on an RTX 2070 SUPER). `stop()` clearing `is_running` made the loop exit and take everything still queued with it, which on a 74-minute meeting deleted the last 32 minutes while the log reported a healthy segment count. `_cleanup()` now calls `begin_drain()` once `capture.stop()` has halted the producers, so the queue is finite and runs dry; both loops continue `while self.is_running or self._draining` and break on the `queue.Empty` branch only when draining. Three things are load-bearing. `begin_drain()` **must not block**: the backlog can outlast the meeting (32 minutes at 0.56x is another 57), and the Stop button, `end_session()` and `_recording_cleanup_done` all sit in front of it; `await_drain()` is called at the top of the deferred tail instead, which is what makes the title, the vault export and `_final_chapters_pass` describe the whole meeting (the title is rebuilt from storage when the drain added segments, since its snapshot was taken at Stop). `stop()` stays immediate and lossy, because `_force_quit` and the takeover path cannot hang. And a new recording wins: `start_recording()` calls `cancel_drain()` **before** it empties the queue, or the warning that says what the tail cost reads zero. The feed is bounded now (`make_audio_queue()`, `MAX_QUEUE_SECONDS`) and `TranscriptionQueue` counts what the capture could not hand over; the WAV is written before the queue is fed, so a drop costs the live transcript, never the recording. `_backlog_push_loop()` pushes `transcription_backlog` while it is falling behind. Covered by `tests/test_transcriber_drain.py`.

**Reanalysis is reversible:** `_run_reanalysis` clears the transcript before it has a replacement and the worker is a daemon thread, so anything that interrupted the rebuild left the meeting empty, permanently, with no snapshot and no restore path. `core/reanalysis_guard.py` writes `backups/{sid}/reanalysis-in-progress.json` before `reset_session_transcript` and deletes it the moment the batch pipeline returns, so the file's presence means exactly one thing: a pass started and did not finish. `_rollback_reanalysis()` restores it on the exception path, on `_force_quit` and on both restart paths; `_rollback_interrupted_reanalyses()` sweeps leftovers at startup, ahead of the model threads. The bias is towards restoring (a spurious rollback costs a rebuild the user can re-run; a missed one is unrecoverable), and the one snapshot never restored is an empty one. `storage.restore_session_transcript()` is the exact inverse of `reset_session_transcript`, **including the FTS rows and `global_id`**, and deliberately narrower than `restore_session_snapshot`, because restoring the summary or chat would undo edits made while the pass ran. Keep it off `session-original.json`: that file backs the user-visible trim/split "restore original" and must never be consumed, overwritten or deleted here. Covered by `tests/test_reanalysis_rollback.py`.

**A reanalysis counts as busy:** `/api/instance-handshake` read `is_recording` alone, so launching the app again during a reanalysis made the busy instance answer "idle", accept `/api/shutdown` and hard exit through `os._exit(0)`, mid-rebuild, with the transcript already deleted. It happened twice on the same meeting. `_busy_reason()` is the single decision (`"recording"` | `"reanalyzing"` | `""`) and both the handshake and `shutdown` read it. The reply still carries `recording` as true-for-recording-only, because an instance built before this change reads that key and would otherwise print the wrong reason; `busy`/`reason` are what a current build reads. `/api/shutdown` answers 409 during a reanalysis unless the caller passes `force`, which the UI does after confirming. Covered by `tests/test_instance_handshake_busy.py`.

**A frozen instance is replaced, a live one never is:** on 2026-11-02 a GPU driver update installed under a running instance, the first GPU work of its next recording wedged it (one thread left, spinning in its exit), and it kept 6969 listening. Every launch then met a port that accepted connections and never answered: the handshake read the timeout as "nothing is running", Werkzeug's `SO_REUSEADDR` let the new server bind beside the dead one (Windows allows that when both sockets set the flag), and `app_launcher.vbs` gave up after three minutes. The handshake's no-answer path now goes through `_settle_silent_port()`. A free port is a cold start, judged by a bind probe rather than a connect, since a frozen listener with a full backlog refuses connections like an empty port. Otherwise it waits up to `FROZEN_AFTER_SEC + 15` and ends the holder only when `frozen_instance.frozen_holder()` finds a heartbeat that names the pid listening on the port and is 30 s old. An instance whose heartbeat still advances may be recording, so it is waited on and then left alone (the launch aborts). A pid that does not hold the port is never ended, because a crash leaves a heartbeat naming a pid Windows may hand out again. `end()` is `taskkill /F /T`: the frozen process could not be terminated directly and finished exiting once its children were gone. The heartbeat is cleared after, or the watchdog counts the dead pid as a crash and relaunches. `main()` binds `_LocalServer` (Werkzeug's threaded server, without `SO_REUSEADDR` on Windows) on the main thread, so a port it cannot have ends the process instead of only the server thread, and nothing can bind beside it afterwards; Windows needs no help past TIME_WAIT (measured). The heartbeat writer starts in `main()` once the port is bound, not at import, so a launch never overwrites the heartbeat it is about to judge. On a Mac, `lsof` and `pkill` are looked for in the system folders as well as on PATH, because an app opened from Finder can have a PATH without `/usr/sbin`, and a failed lookup reads as "no listener", so the frozen instance is never replaced. `end()` sends the SIGKILL even when `pkill` fails. Covered by `tests/test_frozen_instance.py`, including a real frozen process found and ended end to end.

**A stream is never closed under a reader, and a stopped capture releases PortAudio:** closing a PortAudio stream while another thread is inside `read()` on it frees the stream under that read, and the process dies with an access violation (0xC0000005). A WASAPI loopback read waits for as long as its output is silent, which is how this first showed up (as the process exiting when a loopback stream was closed) and why every stopped capture used to be parked in `_stream_graveyard` for the life of the process. The parking froze the device list: PortAudio enumerates devices only on the `Pa_Initialize()` that takes its reference count from zero, and every later `PyAudio()` just adds a reference. A device removed after the first recording (a headset unplugged, Bluetooth off, an undock) then failed to open with `[Errno -9992] Insufficient memory`, which is how PortAudio's WASAPI host reports a failed `IMMDevice::Activate`, until the app restarted (2026-09-24). Three things hold the fix up, and each will bring the crash or the frozen list back if reverted. The capture loops (`_capture_loop`, auto-detect's `_lb_reader`) poll `get_read_available()` and never ask `read()` for more than is buffered, so a reader leaves within a poll of being told to. `_retire_stream()` closes a stream only once its reader thread is confirmed gone, and otherwise parks it together with the PyAudio that owns it, because `terminate()` closes every stream its instance opened. And `stop()`, a failed `start()` (`_undo_open()`) and a device switch terminate their PyAudio (`_terminate_quietly()` skips a parked owner), so between recordings nothing holds PortAudio and the next start enumerates the devices as they are then. During a recording the main PyAudio keeps PortAudio initialised, which is why the desktop (loopback) stream runs in a helper process (see below). Covered by `tests/test_capture_stream_lifecycle.py`.

**Notifications are the app's own windows (Windows):** `ui_desktop/toast/` draws every desktop notification. Windows' toasts were dropped silently under Focus Assist, which is on during most calls, and whether one appeared at all depended on an AppUserModelID registration, so `windows-toasts` and `winotify` are gone; do not bring either back as a fallback, since a notification that sometimes does not appear is the bug this replaced. The pieces: `paint.py` renders the card as an RGBA image with Pillow (Segoe UI and the bundled Font Awesome woff2, anti-aliased corners from a 4x mask, the shadow blurred in), `win32.py` shows it with `UpdateLayeredWindow` on a daemon thread that runs its own message loop and sets per-monitor DPI awareness for itself, `manager.py` stacks, times, hovers, clicks and animates through a `Host` protocol, and `sounds.py` synthesises the cues with numpy and plays them through `PlaySound`. Things that must stay: the window styles `WS_EX_TOPMOST | WS_EX_TOOLWINDOW | WS_EX_NOACTIVATE` and `MA_NOACTIVATE`, so a click never takes focus from the meeting; every caller callback runs off the UI thread (`_run_callback`), because handlers POST to the server and the UI thread must never wait; colours come from `style.css`'s `:root[...]` theme blocks through `theme.py` (the custom accent is `_deriveCustomPalette` ported), so there is no second palette to keep in step; `ImageDraw` writes alpha literally, so any translucent fill is composited with `theme.over()` before it is drawn (the first build's solid white line along the top edge was this); and every notification `notifications.py` sends carries a tag, which is how the app replaces or withdraws it (`recording_started`, `recording_stopped`, `meeting_ended`, `capture_recovered`). The watchdog uses the same widget from its own process and, in `--once` mode, waits for the toast before exiting. Covered by `tests/test_desktop_toast.py`, which drives the manager through a fake host and checks the picture, the palette and the cues.

**Idle model unload (opt-in):** `_idle_unload_loop()` drops Whisper, the diarizer and the fingerprint embedder after `ml_idle_unload_minutes` with nothing recording, testing, reanalyzing or summarizing, because under WDDM their VRAM is charged to process commit (8.6 GB idle before this, 2026-09-05). The default is 0, which keeps them loaded: a start waits for the reload and the capture opens only once the models are back, so those seconds of the meeting are not recorded. That is the price of opting in, and the reason it is not on for everyone. Sleeping is not "not ready": `_recording_prereqs_locked()` keeps `recording_ready` true, `start_recording()` calls `_wake_ml_and_wait()` and blocks until the reload lands (at most `_ML_WAKE_TIMEOUT_SEC`, 40 s, under the start coordinator's 45 s grace and the browser's 60 s patience), and the meeting-detect loop wakes the models on the first positive poll of a meeting, never on every poll. A wake that fails leaves the models asleep with the error in the status, so the next press of Record tries again; latching the error disabled Record until a restart. The sweep re-checks the idle clock under `_state_lock` before it flips the flags, which is what closes the race with a press landing at the idle boundary. A wake reloads the Whisper preset saved now (`settings.get("whisper_preset")` in `_load_model()`), not the one the app started with. While the diarizer is unloaded, Settings (`GET /api/models`) shows the device it reloads on, from `_saved_diarizer_device()`, the same choice `_load_diarizer()` makes; showing the best device there displayed "GPU" to a user who had picked the CPU. `Transcriber.load_model()` never deletes the model cache for an out-of-memory or CUDA/Metal error (`_is_resource_error()`): the files are fine, the app runs offline, and the deletion turned one failed wake into a missing model. `SpeakerFingerprintDB` stays `ready` while asleep and reloads its model on demand, so nothing that gates on `fingerprint_db.ready` may be changed to gate on the model being loaded. `OPENBLAS_NUM_THREADS` is capped at the top of app.py before numpy imports; keep it ahead of every numpy or scipy import.

**CUDA DLL registration:** `ml/transcriber.py` registers nvidia pip-package DLL directories at import time (before ctranslate2 loads). This must happen before any CUDA library is imported. Do not move this code.

**cuBLAS is loaded before Whisper's first GPU call:** registering the folders is not enough for CTranslate2. It loads `cublas64_12.dll` itself on its first GPU call, with a search that skips those folders, and once that load fails every later Whisper call on the GPU in the process hangs, even on a new model. On 2026-10-07 that stopped live transcription with no error while the mic recorded and metered normally. `FasterWhisperEngine` calls `core.gpu_probe.load_cublas()` before it builds a GPU model, and raises if cuBLAS cannot be loaded (a library already in the process is found by name, and ctypes searches the registered folders). The in-process GPU check used to load it as a side effect; with the check in a child process nothing else does, so keep this call. If the warm-up in `Transcriber.load_model()` fails on the GPU anyway, Whisper moves to the CPU (`_switch_to_cpu()`) and stays there until the app restarts (`_GPU_FAILED`), rather than swallowing the error and hanging on the first real call. `_switch_to_cpu()` tries `small`, then the size that was on the GPU, because the launcher downloads only large-v3 and the runtime is offline. Tests: `tests/test_whisper_gpu_start.py`; its last test loads Whisper on the real GPU in a fresh process, the way the app starts.

**macOS loopback watchdog:** `_sck_watchdog_loop()` supervises the ScreenCaptureKit stream and restarts it through `_restart_sck_loopback()` if it dies mid-recording. SCK delivers sample buffers continuously even during silence, so a gap longer than `_SCK_WATCHDOG_TIMEOUT` (5 s) means a dead stream (TCC permission revoked, display reconfigured), not a quiet room. Do not "optimize" that check away by treating silence as normal. Restart backoff is `_SCK_RESTART_BACKOFF` = (0.5, 1.0, 2.0) seconds; if all three attempts fail, `loopback_error` is set and the recording continues mic-only rather than dying.

**Desktop capture runs in a helper process (Windows):** the loopback stream is captured by `capture_audio/loopback_child.py`, wrapped in `_LoopbackChild`, not by the app's own PortAudio. While any in-process PyAudio is alive a new one only adds a reference, so an in-process switch sees the device list from when the recording started: on 2026-10-06 the render probe heard a Teams call on `Headphones (Realtek(R) Audio)`, the switch found no such device, and the whole call was recorded mic-only. `_open_start_loopback()` and every `restart_loopback()` take a helper, resolve the device against its fresh scan (`_DeviceSnapshot`, the same query methods as PyAudio, so `_resolve_loopback()` is unchanged) and open it there. The helper's `get_read_available()` reports the frames waiting in its pipe (`PeekNamedPipe`), so the polling capture loops work unchanged and never block. Retiring a helper stream is killing the helper (`_retire_stream()` and `_park()` never park one); the watchdog reopens a helper that died (see Desktop device choice for where it reopens). No helper may outlive its capture: a start that fails to resolve a device closes the helper it took, and a switch whose helper finishes starting after `stop()` closes it instead of publishing it. The pipe holds one pending write at a time, so the helper sends a backlog as one write; with chunk-sized writes an 8-channel 96 kHz output drained at barely over real time and a one second stall in the app left it behind the mic for many seconds. A new Python process takes 3 to 5 s on Pat's machine, so one idle spare is kept (`prewarm_loopback_helper()` in `main()`, refilled after every take) and rescans on `{"scan": true}` by terminating and re-initialising its own PortAudio, about 20 ms. The device menu (`enumerate_audio_devices()`) and Auto-detect scan in helpers too; Auto-detect starts one helper per output side by side, not one after another. In-process capture on `self._pa` is only the fallback when a helper cannot start. Tests: `tests/test_loopback_helper.py` (the catch-up test runs the real helper against `tests/fake_portaudio/`). Do not move loopback capture back in-process.

**Loopback ring buffer (Windows):** every loopback `open()` (the helper process at start and on the mid-recording switch in `restart_loopback()`, and the in-process fallback) passes `frames_per_buffer=_compute_loopback_buffer_size(info)`, at least 2048 frames, never `CHUNK_SIZE`. The reader polls availability before `stream.read(512)` so it can exit safely; historically, PortAudio's blocking WASAPI read could wait about 47 ms between returns, and with a 512-frame ring buffer the overflow is dropped silently (no exception even with `exception_on_overflow=True`). That lost about 3 percent of the far end on the Creative BT-W6 and the Realtek speakers, and the wall-clock mixer padded every missing chunk with 10.7 ms of digital silence: popping and crackling whenever the other side talked (2026-09-21, `tests/test_loopback_ring_buffer.py`). The read chunk stays `CHUNK_SIZE`; only the ring buffer is larger, exactly as `_compute_mic_buffer_size()` already does for a WASAPI mic.

**Device selection changes are opt-in:** the owner's rule for every change to how the app picks or moves a capture device (desktop or mic): the device the user selected is the device recorded, and a change to that behavior ships behind a setting that is off by default. Use an existing opt-in setting when the change fits what it already means; anything that follows audio to another output belongs behind `loopback_follow_output` ("Follow call audio to its output device"), as the communications-device hold and return in `follow_decision()` do. Otherwise add a new setting, default off. The one behavior that needs no setting is the baseline below, the same for the desktop output and the mic: when the selected device is unavailable the Windows default device stands in (the default output, the default recording device), and the capture goes back to the selected device as soon as it returns. A pull request that changes device selection without an opt-in should be sent back. This applies to every contributor and every agent.

**Desktop device choice (Windows):** `_resolve_loopback()` uses the device the user selected: the saved index when it still carries the saved name, otherwise the live device with that name, and the default output only when the saved device is gone. It also records the selection in `_selected_loopback_name`: the name the device carries now, or the saved name when it is missing or was only matched by the loose name tiers (a missing "Headphones (Realtek(R) Audio)" matches "Speakers (Realtek(R) Audio)" on the word "Audio)"). The stand-in is temporary in both directions: when the device being recorded disappears mid-recording its helper exits, and the watchdog reopens the same device if it still exists or else moves to the current default output; and while the capture is on anything but the selected device, the watchdog rescans through the spare helper (`_return_to_selected_device()`, every 10 s easing off to 30 s) and switches back the moment it is there (2026-10-07; before, the stand-in was kept for the rest of the recording). Following the default output, at start and mid-recording through `render_probe.py`, is behind `loopback_follow_output` (default off), and with it on `_selected_loopback_name` is None, so following decides alone. Windows keeps two output roles and PortAudio reports only one, so "the default output" is routinely not the device the user hears; following it captured an idle endpoint for a whole call (2026-09-05). The word-level name tier ignores the `[Loopback]` suffix, which every loopback device carries. Tests: `tests/test_loopback_helper.py`.

**Microphone choice (Windows):** the mic menu offers DirectShow devices only (`ffmpeg:<name>`), captured by an ffmpeg subprocess. `_open_devices()` records the saved name in `_selected_mic_name`; when it does not resolve at start, the default recording device stands in (in-process WASAPI, as before). The watchdog applies the baseline rule from then on (`_check_selected_mic()`): whenever the selected mic is not the live source it lists the DirectShow devices (every 10 s easing to 30 s) and switches back the moment the mic is there; when the selected mic is lost mid-recording (its ffmpeg exits, or no data for `MIC_DEAD_AFTER_SEC`, 5 s, since a live mic sends samples continuously, silence included) the default recording device stands in within seconds, found by name through the spare helper's fresh scan and opened through ffmpeg too (this process's PortAudio list is frozen at the start). Before 2026-10-07 a start-time stand-in was kept for the whole recording and a mic lost mid-recording stayed silent. `_switch_mic_to_dshow()` starts the new ffmpeg with its reader draining and dropping output (`live` in `_ffmpeg_capture_loop()`), so no backlog lands late; only once that ffmpeg is still running after `MIC_OPEN_CHECK_SEC` does it retire the old source, let the mixer take the old source's last chunks in their own format, set the new format (`_set_mic_format()`) and go live. A WASAPI mic reader leaves when `_mic_stream` stops being its stream, like the loopback reader, and `stop()` takes `_mic_switch_lock` so a switch under way cannot publish an ffmpeg after the capture stopped. Tests: `tests/test_mic_return.py` (a fake ffmpeg streams silence).

**Agent speaker labels are the UI's labels, with training opt-in:** `POST /api/agent/v1/meetings/<id>/speakers/label` calls `_patch_session_speakers(..., global_id=, train_profile=)`, so an agent's label carries the live merge detection, the SSE pushes, the summary refresh and the profile link exactly as a rename typed into the Speakers dialog does. Two differences are deliberate: the agent passes the exact `global_id` it resolved (so a duplicate-named profile is never picked up by name), and `train_profile` is False unless the request says `reinforce: true`, because a wrong label that trains a centroid is how "magnet" profiles form. The evidence pack behind the decision lives in `agent_api/speakers.py` and reports the library's own thresholds (`AUTO_APPLY_THRESHOLD`, `MARGIN_FLOOR`, `MARGIN_GAP`, `SUGGEST_THRESHOLD`) as verdicts, so the agent is told what the app itself would have done live. The owner's microphone key (`me`) and the Me profile are refused on every speaker write (label, same_as target, segment key, profile rename, merge), matching `ai/speaker_relabel.py`. Noise and reset go through `apply_cluster_corrections`, the Speakers dialog's Apply.

**A meeting's audio is resolved, never assumed:** a session's mixed track is `audio/{sid}.wav` as recorded or `audio/{sid}.opus` once Free up space has been over it, and `core/media.py` is the only code that knows. Readers ask `media.audio_path()` for the file to serve or copy and `media.pcm_wav_path()` for a WAV to open with `wave` (the recorder's own, or a cached decode in `tmp/pcm/` that lives until the Opus changes). The player, reanalysis (which resolves PCM on its worker before it clears the transcript), the fingerprint extractor, the waveform profile, trim and split, export and the agent API's media, audio and clip routes all go through it; only the recorder and the two importers may write a `{sid}.wav` path, and `tests/test_storage_tool.py::test_only_writers_still_build_a_wav_path` fails the moment a reader does. The per-source tracks are found by session (`media.tracks_root()`), not beside the WAV, because the WAV may be a decode in tmp/.

**Free up space never touches a file it has not checked:** every re-encode lands in `tmp/compress/`, is checked (exists, not tiny, duration within a second or half a percent of the source) and only then replaces the original with `os.replace`, the old file going after the new one is in place. A meeting that is recording or being reanalysed is skipped (`_busy_session_ids()`), a file the browser is streaming is reported in use and left alone, a video whose re-encode was not smaller keeps its original, and orphan removal is a separate switch that is never remembered as on, only touches files older than six hours, and re-checks at the moment of deletion that no meeting with that id exists. Every replacement is written to the `media_encodes` ledger, which `core/disk_usage.py` trusts only while the file on disk still matches it (a trim that wrote a fresh WAV over an Opus session makes that meeting uncompressed again). One job, one worker thread, one ffmpeg at a time.

**Home's charts are two, with remembered knobs:** Activity (measure, span, grouping) and Storage (view, span, top-N, details) keep their choices in localStorage (`home-activity-v1`, `home-storage-v1`; the tool's format choices in `home-storage-tool-v1`), validated against the allowed values on load so a stale entry can never wedge a card. Both derive everything from slices (Activity from `sessions`, Storage from `storage`); turning a knob never fetches. The `storage` slice is view-only: it is invalidated by `refreshSidebar()` (a list change is usually a media change), `recording_stop`, the reconnect reconciliation and `storage_job` finishing, and reloads when Home is on screen.

**Record now, transcribe after (`transcribe_after_meeting`):** when the setting is on, `start_recording()` skips the model wake and `_transcriber.start()`, marks `_state["transcribe_after"]`, and runs `_drain_audio_queue()` for the session (the mixer keeps feeding the bounded `_audio_queue`; nothing else consumes it). `_recording_prereqs_locked()` reports ready regardless of model state. The session joins `_post_meeting` (`_PostMeetingTranscription`) when the recording starts, held (`hold()`), and the stop releases it in its tail's `finally`, after `finalize_per_source_tracks()` (`release()`); held sessions are persisted but never picked, and the held set is in memory only, so after a quit, restart, update or crash the next run transcribes what was recorded (queued only at the end of the stop, such a session was lost). The worker runs `_run_reanalysis(..., cancel_event, post_meeting=True)` only while nothing records, capped by the calendar's `expected_speaker_count`, then title, `_run_summary(force_full=True, export_after=True)`, `_run_chapters`, and `update_session_embedding` from the database rows. A recording that starts mid-pass calls `cancel_for_recording()`; `BatchTranscriber` raises `ReanalysisCancelled` at its next progress checkpoint or emitted segment (`tests/test_batch_cancel.py`), and the session goes back to the front of the queue, which is persisted in `post_meeting_pending` and restored at startup. A cancelled pass on a record-only meeting clears what it wrote (the rollback never restores an empty snapshot, so it would otherwise leave half a transcript that looks finished), and a pass that finished just as the cancel came in is kept rather than run again. `_recording_prereqs_locked()` lets Record through a reanalysis only when the session being rebuilt is the post-meeting pass's own: a manual reanalysis has no cancel. The page follows the same rule: `reanalysis_start` carries `post_meeting`, and `_reanalysisHoldsRecord()` in app.js holds Record only for a manual reanalysis (holding it for the pass too left Record disabled on that meeting's own page; `tests/test_post_meeting_record_button.py`). The queue is machine-managed, so the Agent API refuses writes to `post_meeting_pending` (`SETTINGS_WRITE_DENYLIST`). Every delete path (`/api/sessions/<id>`, bulk delete, a folder deleted with its meetings) calls `forget()` first, which drops the session and, when its pass is running, cancels it and waits for it to end, so nothing is written for the deleted id; a successful manual reanalysis calls `discard()`, so the queue does not redo it later over the user's speaker names. Both mark the session settled, and a settled session is never queued again in that run unless a resumed record-only recording holds it anew. Tests: `tests/test_post_meeting_queue.py` (runs the real class against stand-ins). `_audio_growth_loop()` raises `capture_alert` kind `stalled` when the session WAV, having grown, then stops growing for 45 s, and clears it when it grows again.

**Short-reply folding is opt-in:** `absorb_short_replies()` (`reanalysis_absorb_short_replies`, `Fold Short Replies Into Speakers`, default off) folds "mm-hmm" speakers into the closest real one during reanalysis. It never folds a voice whose centroid is less similar than `SHORT_REPLY_MIN_SIMILARITY` to every real speaker (that is somebody else who spoke briefly), never below the user's Min Speakers, and is skipped for a forced exact count. On by default it credited a real participant's one remark to someone else.

**Mic stretches without speech are not transcribed:** on the source-aware path the mic track is cut by energy (`_energy_segments`), and with `reanalysis_mic_speech_check` (`Skip Silent Mic Stretches`, default on) each stretch is then checked with faster-whisper's bundled Silero detector (`_keep_spoken`); a stretch with speech in under 10% of it is dropped. Whisper fills a speechless stretch with stock lines ("Thank you.", "I'll see you next time."): on a muted mic 180 of 182 such lines were in stretches with no speech, and none of the owner's 41 real lines was lost (`tests/test_mic_speech_check.py`).

**The status line names the step and device of a batch pass:** `_state["reanalysis_job"]` holds the devices the child resolved (`("devices", ...)`) and the progress; `_status_payload()` adds `reanalysis_label` and every `reanalysis_progress` event carries `label` ("Detecting speakers on GPU · 5%", "Transcribing on GPU · 63%", from `core.compute_device.batch_progress_label`, which reads the step from the progress: diarization ends at `BATCH_SPEAKERS_DONE`). The page shows it in the status line and the transcript placeholder (with a note that the Models panel's Whisper and Diarizer apply to live transcription only); the tray shows it in its tooltip.

**Moving one line trains the speaker it moved to:** `_relabel_segment(seg_id, label, source_override, train=...)` adds the line's embedding to, and links, the key the line moved to (keeping that key's existing profile); a one-off name with no key links nothing. It used to link `seg["source"]`, the key the line was taken from, which pointed the rest of that speaker at the new person's profile (`tests/test_segment_move_training.py`).

**A name given to single lines is a speaker of the meeting:** rosters are built from what each line shows (`label_override`, then the label of `source_override` or `source`), never from the raw `source` keys: the chat and summary roster (`_build_session_meta`, through `_segment_speaker`, shared with `_fmt_segment`), the meeting lists' `speakers` (`storage.get_sessions_meta`), the participant filter and search (`list_session_ids`, `search_speakers`), and the Agent API bundle's speakers (`speaker_time_stats(per_line=True)`: such a name gets its own row, `per_line: true`). And the active meeting's AI context reads its lines from `_state`, which keeps them as transcribed, so chat, summaries and chapters lay the saved speakers over them (`_saved_speakers_if_active` + `_live_lines`); without that the last meeting recorded or reanalysed kept its old speakers until a restart (`tests/test_line_speakers.py`).

**Meeting titles: calendar first, then the content:** the stop tail and the post-meeting follow-up name a meeting through `_meeting_title()`: `calendar_sync.title_for_start(started_at, ended_at)` (the `calendar_title_from_event` opt-in, `Name recordings after the meeting`; confident, non-private matches only) checked with the real start and end, so a recording started early or late still finds its event, and kept only when `ai.calendar_fits()` does not say the conversation is something else (a call taken during a scheduled slot matches it by time alone; on 17 recent matches it rejected 4 such calls; None, when the AI cannot judge, keeps the calendar name), saved as user-set; otherwise `ai.generate_title()`. The title model reads `_title_excerpt()`: the opening 1,500 characters and ten 500-character windows spread over the rest (it used to read the first 1,000 characters, the small talk). `get_title_generation_context()` offers only past titles the user chose (`title_user_set = 1`) as naming style: an AI title offered that way was copied onto later meetings with the same people (2026-10-07: a leadership update titled after an AI-named "PMO Planning Session" from August). Titles are 2 to 6 words. Bulk retitle stays AI-only (`tests/test_meeting_titles.py`).

**Batch GPU work runs in a child process:** the app process touches CUDA only for what it runs itself, live Whisper and the live diarizer when the settings put them on the GPU. Nothing else may: device questions go through `core.gpu_probe` (a child that exits; if that child fails or times out the check runs in-process instead, because a cached "cpu" would put live Whisper on the processor for the whole session), the search-embeddings model is pinned to `device="cpu"` (with no device, sentence-transformers picks CUDA and kept the app listed in nvidia-smi all day), and `empty_cache` checks `torch.cuda.is_initialized()`, never `is_available()`. Every reanalysis and post-meeting pass runs through `ml.batch_worker.run_in_child()`: cancelling kills the child and everything it started (`_kill_tree()`, `taskkill /T` on Windows, so the ffmpeg decoding a per-source track goes too), so no segment lands after the cancel and the card is released at once (`empty_cache()` never released it; only the process exiting does). A cancel that arrives after the child reported done does not undo the pass. `os._exit` ends the app's threads but not that child, so every exit path (`_force_quit`, `/api/restart`, the updater) calls `_end_batch_workers()` before it rolls the reanalysis back. The child calls `prepare_pipeline_env()` first, because pyannote only imports after `ml.diarizer`'s torchaudio shims (a fresh child died on `torchaudio.AudioMetaData` without them). A job planned entirely on the CPU runs with `CUDA_VISIBLE_DEVICES=-1`: importing pyannote and transformers otherwise wakes the card for about 10 s, and the exit wakes it again. Devices come from `_plan_reanalysis_devices()`: the Reanalysis "Device" setting picks Whisper's device and `reanalysis_diarization_device` ("Speaker Detection Device") picks diarization's ("auto" follows Whisper). On battery an automatic post-meeting pass that would use CUDA stays queued (`post_meeting_pending`, so a restart keeps it) while `ChargerGate` re-reads power at most once a minute. A reanalysis the user starts ignores the power source and runs on the device the settings pick: moving it to the CPU on battery overrode an explicit GPU choice, and with Record locked out during a reanalysis an hour-long meeting kept the user from recording for most of an hour. To verify without unplugging, write `battery` or `ac` to `<data>/force_power` (a running app picks it up) or set `MA_FORCE_POWER`; every forced answer is logged. Read the card's real power state with `DEVPKEY_Device_PowerData` (bytes 4 to 7, 4 = D3); `nvidia-smi` wakes the card, so it cannot judge power (`tests/test_battery_gpu.py`, 2026-10-01).

**Loopback silence watchdog:** `_loopback_silence_watchdog()` raises `capture_alert` when the desktop capture never produces signal or drops out. It only ever switches devices when following is on and the probe shows a different endpoint actually playing; silence alone never moves the capture. The Communications-role device is sticky only while it is plausibly mid-call: it produced signal before and went quiet less than `STICKY_COMMS_HOLD_SEC` (90 s) ago. A comms device that never produced signal, or has been silent past the hold while another output is playing, is left for that output (`follow_decision()`, pure, tested in `tests/test_follow_decision.py`); after leaving it the watchdog re-probes every 45 s and returns once two consecutive probes hear the comms device playing. 2026-09-15: an unconditional hold kept the capture on the silent Shure (Windows' comms default) for three whole calls while Teams played on the Realtek jack. The alert path is the SSE banner, a toast, a taskbar flash of the app window (`notifications.flash_app_window()`, immune to toasts being off or Do not disturb), and, when no app window exists, opening one once per recording. The flash finds the app's windows with `core.window_focus.app_windows()`, never by caption alone: the app's own notification windows are captioned "Meeting Assistant notification", and counting one of them as the app window meant the app was never opened. Opening a window is Windows only, where "no app window" can be known. The banner and the notification are shared between alarms, so `_capture_alert_kind` keeps a clear for one fault from taking down a warning about another: the "stalled" warning (the recording file stopped growing) ends only when the file grows again (`_alert_capture_stall_cleared()`) or the recording stops, never on desktop audio in the meters.

**The watchdog measures a window's peak, never a spot reading:** it polls every two seconds, and reading `loopback_level` (the latest chunk's RMS) at that cadence samples the gaps between words, so it called a live two-way call silent and fired the alarm through ordinary conversation (2026-09-08). `take_peaks()` returns and resets the loudest RMS since the last call, which partitions the timeline into windows with nothing falling through the gap. The thresholds go with it: `SILENT_FLOOR` (0.0008) is far below the speech level the meters use, because a dead loopback delivers digital silence while a live but quiet call does not, and the "dropped" alarm now needs 90 s of that silence *plus* 45 s of mic activity inside it, so an idle desk or a recording left running is not mistaken for a one-sided call. Measured numbers are in the constants' comment and replayed in `tests/test_capture_silence_alarm.py`; do not raise the floor back toward the speech threshold.

**A capture warning never outlives its fault:** the loopback fires `on_loopback_recovered` the first time it produces signal after an alarm, `_alert_loopback_recovered()` pushes `capture_alert` with `cleared: true`, and the banner also takes itself down when desktop audio shows up in the level meters or the recording stops. A banner that has to be dismissed by hand teaches the user to dismiss it without reading it, which is worse than no banner.

**A notice never covers the page, and its x holds:** the transcription backlog is a pill in the header (`#transcript-lag`, which ellipsizes before Record moves) and the capture alert is inserted after `#app-header` in `.main-area`'s flow, so it pushes the view down. Both used to be `position: fixed` bars: the backlog bar sat on the chat input, the capture alert on the header's Stop button. And because `_backlog_push_loop()` re-pushes every five seconds, each push put the backlog bar back seconds after the user closed it. `_backlogDismissed` records, per session, the highest severity the user closed (1: behind, or draining after Stop; 2: dropping audio), and only a higher one shows again. `state.isDrainingBacklog` is set before any early return, because live segments during a drain depend on it whether or not the pill is showing. Covered by `tests/test_navigation_and_dashboard.py`.

**The elapsed clock belongs to the server:** `_status_payload()` carries `elapsed_sec` (the WAV writer's clock, which is the timeline the transcript is stamped against, with the monotonic start as the fallback) and `startDurationCounter(elapsedSec)` anchors to it. The browser used to start its own clock at zero, so a reload mid-meeting showed `Stop - 0:00` on an hour-old recording. `_syncDurationCounter()` re-anchors only on a gap over two seconds, so a reconnect or a slept machine snaps back without the readout jittering.

**Record answers the press, not the server:** a start pushes `recording: true` only once the capture is open, which comes after waiting on `_recording_cleanup_done` (up to 15 s) and the device and ffmpeg opens, so on a slow machine the button sat on Record for seconds after the click (reported 2026-10-01). People pressed again, and a press that landed after the start went in as a Stop. `toggleRecording()` now calls `_setRecordStarting(true)` before it sends the request, and `updateRecordBtn()` draws `state.isStartingRecording` as a disabled red `Starting…`. Three things hold it up. Every status push says `recording: false` until the start is done, so `onStatus` ends the state only on `recording: true`, never on a false. The request's own answer settles it as well, because the status event can be late or lost: success is applied as the status the server pushed for it (`resumed` included, since `onStatus` reads it), a refusal puts Record back with the reason, and `_recordStartId` stops a late answer from settling a newer press. A request that never answers waits `RECORD_START_PATIENCE_MS`, the server's own stale-reservation age, then `_reconcileRecordStart()` asks `/api/status`. The starts that do not press the button (`startNewRecording`, `resumeRecording`, the tray's `recording_command`) stand down while one is out. Covered by `tests/test_navigation_and_dashboard.py`.

**A status push never restarts playback:** `onStatus()` runs for far more than recording starts and stops. The SSE stream replays the status snapshot on every (re)connect, `_reconcileAfterGap()` fetches it when the window comes back into focus after a minute away, and settings changes push it. Its not-recording branch used to call `initPlayback()` and `initVideo()` on every one of those while a past meeting was open, so switching to another app mid-playback and coming back sent the audio and video to 0:00 (2026-10-02). It now loads playback only for a meeting that has just stopped on this page: on the push `_cleanup()` sends once the WAV and video are final (`media_ready: True`, for the meeting on screen), or on a push that names that meeting while `_playbackActive` is still false, which covers a stop whose push was missed. Anything that reacts to status must assume it fires repeatedly while idle. Covered by `tests/test_playback_status.py`, which runs the real `onStatus` under node.

**The workspace title renames in place, optimistically:** a double-click on `#topbar-session-title` makes the heading itself editable (`startTitleRename`; `contenteditable="plaintext-only"`, so the type and position do not move). Enter or blur saves and Escape cancels. `_renameSession` writes the new name into the sessions slice first (`_setSessionTitleLocally`, the same patch the `session_title` event makes, whose subscribers repaint the sidebar and the header), then sends the sidebar Rename's `PATCH /api/sessions/<id>`, which locks the title against auto-titling. A failed write restores the old name and says so, unless a newer rename of the same meeting has replaced it (`_titleSaves` counts per meeting). `Views.applyTitle` skips a title carrying `is-editing`: status pushes refresh the title constantly (`updateRecordBtn` calls `updateTopbarSessionTitle`), and without the guard they replaced what was being typed. Covered by `tests/test_title_rename.py`.

**Preference writes are partial:** `savePref()` sends only the changed keys (see User preferences). Do not reintroduce a whole-object `PUT`.

**WAV append walks the RIFF chunks:** `WavWriter(append=True)` locates the data chunk instead of patching offset 40, and the resume path decodes Opus parts with `-fflags +bitexact`. Pause/resume with per-source tracks corrupted both tracks without this.

**In-app restarts are clean quits:** `_stop_heartbeat()` stops the heartbeat writer and removes `heartbeat.json` before `_relaunch_app()` in every exit path (`_force_quit`, `/api/restart`, the updater). The relaunch chain takes about 20 s to answer HTTP and the watchdog polls every 20 s; without the clear, a poll in that gap read a dead pid with the heartbeat present, logged a crash, toasted, and launched a second chain that then had to back out (2026-09-05). The watchdog also never runs `taskkill` on a pid that is already dead (Windows reuses pids; `/T` would kill an unrelated tree).

**Console logging never raises:** `core/log.py` reconfigures stdout/stderr with `errors="replace"` and echoes through `_echo()`. Under `launch_hidden.vbs` stdout is a cp1252 file, and a `→` in a log line used to raise inside the screen recorder at record start. `launch.py` does the same for its own output.

**Launch at Startup is two things, not one:** a shortcut in the Startup folder *and* Windows' own approval flag for it (`HKCU\...\Explorer\StartupApproved\StartupFolder`, first byte, bit 0 set means disabled). Task Manager's Startup apps tab, Settings > Apps > Startup and every tune-up utility write that flag, and Windows then ignores the shortcut. `get_startup` reported only whether the .lnk existed, so the toggle sat on while nothing launched at sign-in (2026-09-08, found set to `03` on the owner's machine). It now reports `blocked` and the UI says so; `set_startup` clears the flag with `shortcut.approve_startup()` and re-reads it, because writing the shortcut alone does not make it run. Clearing happens **only** when the user turns the toggle on: doing it at startup would silently undo a choice they made in Task Manager.

**One app window:** every click that means "show me the app" goes through `core/app_window.py`, which raises the window that is already open and only opens one when there is nothing to raise. Chromium is the reason it takes a window manager to do this: `--app=<url>` makes a new window every time, and only an installed PWA (`--app-id`) focuses the window it has, so a user without the PWA collected a window per toast. `core/window_focus.py` does the finding, and its match is deliberately narrow: a visible Chromium-class window, owned by a browser process, whose caption **ends** with `Meeting Assistant`. All three are load-bearing. The caption alone matches a browser tab, the class alone matches every Electron app on the machine (an editor open in a folder of this name is the false positive that motivated the process check), and an ordinary browser window appends the browser's own name to the title, which is what the suffix rule uses to skip it. A click that carries a destination (Settings, a meeting) sends the raised window there over the `navigate` SSE and needs a client connected to do it, so `client_count() > 0` gates that case; a click with no destination (`navigate=False`: the tray icon, an autostart toast) raises the window where it stands, because sending a window watching a live recording back to Home is worse than the second window ever was. Unconfigured, `app_window.show()` opens a window exactly as before, which keeps a unit test that imports the tray from grabbing the developer's desktop.

**Browsing while a meeting records:** a recording never needs its meeting on screen, and opening another meeting never stops it. The page keeps the live meeting (`state.liveSessionId`) apart from the one on screen (`state.sessionId`); `onStatus()` binds the workspace to the recording only when it already shows it, is empty, or this window just started it, because status arrives all through a recording (reconnects, refocus, settings changes) and used to drag the user back. `loadSession(id)` opens any meeting during a recording; the live meeting opens through `showLiveMeeting()`, which loads it from the database like any meeting and holds the live `transcript`/`transcript_update` events that arrive meanwhile in `_liveCatchup`, replaying them once the transcript has rendered (skipping ids the read already had), so no line is lost or doubled. The header's `#live-return-btn` ("Back to live") shows whenever a recording runs and its meeting is not on screen. The end of a recording acts on the meeting that ended (`endedId` in `onStatus`), never on the meeting being read. Three shared pieces had to become per meeting for this: chat events carry `session_id` and the page drops replies for another meeting; the summary instructions box is kept per meeting on the server (`_custom_prompts`, `_custom_prompt_for()`), since opening a meeting posts its instructions and used to change what the live summary was told; and the sidebar's live dot, In progress label and filter use `liveSessionId`. Sound played during a recording (playback, Cleanup previews, voice samples) is captured by the desktop loopback and transcribed into the live meeting, so `_guardSoundWhileRecording()` pauses the first sound of each recording and asks. Tested in `tests/test_browse_during_recording.py`.

**Open in new window:** a meeting row's right-click menu opens the meeting in a window of its own (`openMeetingInNewWindow`, URL `?window=viewer`, flag kept in `sessionStorage`). While an app window is open, such a viewer leaves the app's jobs to it: its title ends in "(new window)" so `core/window_focus.py` never raises it, and it ignores `navigate` pushes and `recording_command` (no ack). App windows answer a viewer's `who-is-there` on the `ma-windows` BroadcastChannel; after two unanswered asks (about 6 s, or at once on an `app-window-gone` from a closing app window) the viewer drops the flag and becomes an ordinary app window, so closing the main window never leaves the app without one.

**The tray icon comes up before the model stack:** headless it is the only sign the app is alive, and it used to appear about 6.7 s in, which reads as hung. It is now started from the middle of app.py's imports (see "The tray icon, before the model stack"), before the ai/ml block, and lands at about 0.65 s. Three things made that possible and each will undo it if reverted: `core/config.py`'s pyannote shim is a function (`apply_torchaudio_shims()`) instead of an import-time `import torchaudio`, which was pulling all of PyTorch into every consumer including the tray; `_port_is_busy()` uses a socket, because the first `urlopen()` in a process asks Windows for the system proxy configuration and on a machine running a VPN client that took 2.03 s to answer a question about 127.0.0.1 (`_local_opener()` keeps the rest of the self-calls off it); and `MeetingTray.refresh()` coalesces, since it is called on every status push and model loading pushes a dozen, each of which rebuilt the native menu to keep saying "Loading models...". `_start_tray(url, wait=True)` deliberately blocks the imports until the icon is painted: 0.12 s, and it keeps the two off each other's GIL. Any pyannote import added anywhere must call `apply_torchaudio_shims()` first.

**PyTorch is imported once, on the main thread, before the server or any loader thread exists** (`_preload_torch()` in `main()`, after the second-instance handshake and before Flask starts; `_start_background_initializers()` calls it again as a free guard). The eager `import torchaudio` in `core/config.py` had been guaranteeing this for years without anyone knowing. The first launch after it went lazy (0f470a4, 2026-09-08) had the four model loaders take the first `import torch` together: the diarizer was handed the half-built module object (`module 'torch' has no attribute 'cuda'`, logged before whisper had even printed `CUDA OK`), the fingerprint DB and text embeddings got `WinError 1114` on `c10.dll`, and the process died with an access violation (exit 3221225477), twice in a row. CPython's per-module import lock hands a waiting thread the in-progress module when its deadlock detector fires, and four threads importing overlapping ML graphs at once is exactly the shape that trips it. The preload costs about 1.2 s on the main thread, which is where that time was spent before the tray moved ahead of the imports. Do not move it onto a background thread to get the server up sooner, do not start a loader thread before it, and do not import torch from any thread that can run before `main()` reaches it.

**Silent shortcuts:** `launch.py` points the Start Menu shortcut at `app_launcher.vbs` and migrates a sign-in shortcut that still runs `cmd /c launch.bat` onto `launch_hidden.vbs`, so neither leaves a console window open. `launch.bat --hidden` shows a message box on failure instead of `pause`, which a hidden console can never answer. A first run (no `.venv`) still gets a visible console for the install. The Start Menu entry opens the window by default; `open_window_from_start_menu` (Settings > System, on by default, Windows only) turns that off for the cold-start case only, because a click on an already-running app can only mean "show it". The decision is the app's (`/api/window/open`), not the VBScript's: the launcher just says whether it started the server.

**Shortcut ownership:** `launch.py` only rewrites a Start Menu shortcut that already launches this checkout (or when none exists), and `core/icons.py` only re-icons shortcuts that do. A second clone or a git worktree must never take over the user's shortcut while the other checkout still exists.

**One launcher log per launch:** `launch_hidden.vbs` names its redirect target with a timestamp. `cmd` opens a redirect target without write sharing, so a fixed name could not be reopened while the chain being replaced (an in-app restart or update) still held it, and the second launcher died before running anything: every restart from a hidden-launched app silently never came back (2026-09-05). `launch.py` always prints how the app exited so a quiet exit leaves a trace.

**The Speakers dialog is one surface, Cleanup:** Resolve was folded into it (2026-09-04) and Manage followed (2026-09-17), so there is no tab strip, no `switchSpeakerManagerTab` and no second commit model. Manage's only job Cleanup could not already do was picking a speaker's colour; that is now the colour square in each group header, which opens a palette popover through the one `_cleanupPicker` slot (so Escape and outside-click are already handled). The colour is **staged** like every other Cleanup edit: `_cleanupSetClusterColor` sets `cluster.color`, marks the state dirty and repaints, and `Apply` is what writes it. `apply_cluster_corrections` used to read the colour back out of the profile row, which silently dropped a staged recolour, so pass 1b calls `rename_global_speaker(gid, color=)` first: the colour belongs to the Voice Library profile and follows the person into every meeting, matching what the Voice Library's own colour grid already did. A group with neither a profile nor a typed name has nothing to hang a colour on, so its swatch is disabled rather than offering a pick that Apply would drop.

**The selection bar is anchored to the scroll area, not the pane:** it was absolutely positioned against `.speaker-cleanup-body`, so selecting a speaker put it on top of the Apply footer and people reported Apply as missing (2026-09-17). `.cleanup-scroll-wrap` is its positioning context now and ends above the help text, so the bar floats over the cards and never over the commit row. Keep any new floating affordance inside that wrapper. `#cleanup-scroll` reserves the bar's room (64px of bottom padding) whether or not anything is selected: reserving it only on a selection grew a short, centred dialog by 56px on the first click, which moved the pill under the pointer up 28px, so the press that should have started a drag missed it (2026-10-02). Nothing in the layout may key on a selection.

**A group peeks, and the grid is packed by hand:** a 68-voice meeting rendered every pill at once, so a single group could be taller than the dialog and everything after it sat below the fold (2026-09-22). A group has three states and two controls: it opens at the peek (`_CLEANUP_PEEK_MEMBERS`, the rest carry `.is-overflow` and are hidden until `Show all N`), the header chevron folds it down to one line, and the toolbar button walks every group through all three (`cycleCleanupGroupView`). That button cycles rather than toggling because a two-ended toggle cannot reach the peek, which is the state the window opens in; it derives the current view from the groups instead of holding a counter that could disagree with them, and reads anything mixed as the peek so the next press is the one that shows everything. Two sets hold it, both emptied by `_cleanupBuildState`: `_cleanupClosedClusters` (folded) and `_cleanupFullClusters` (past the peek), so the default state is the empty one and a load always lands on the peek. `_cleanupPaintCard()` writes both onto a card that is already built, which is what lets a toggle repaint in place instead of re-rendering the grid and losing the open picker and the scroll position. `_cleanupRevealCluster()` opens a group all the way when it receives a drop, when it is created (`_cleanupBlankCluster`) and when the heatmap sends the selection at it, because a move you cannot see reads as a move that did not happen. Every pill is rendered whatever the state: selection, playback and the Shift-range `_cleanupKeyOrder` all index them, `display: none` keeps the hidden ones out of the tab order, and a card holding a selection it is not showing says so (`has-hidden-selected`). Separately, a plain CSS grid made every card in a row as tall as the tallest one, which padded short groups with empty space, so `.cleanup-grid` is laid on a 4px row unit and `_cleanupRelayoutGrid()` spans each card over its measured height, which is what lets auto-placement drop the next card into whichever column ran out first. Three things hold that up and each will undo it if reverted: `align-items: start`, so a card is its content height and not its row's; a **zero** `row-gap`, because a spanned card collects one gap per row it covers (the gutter is the card's own `margin-bottom`, and `_CLEANUP_CARD_GUTTER` has to match it); and a `ResizeObserver` on the cards rather than on the grid, since a card's height is the packing's input and the grid's height is its output. Covered by `tests/test_speaker_modal.py`.

Every entry point (post-recording auto-open, `?speakers=cleanup`, the Home, Needs attention and Calendar buttons) opens the same surface; `openSpeakerManager()` still tolerates a tab argument and ignores it.

**A successful Apply closes the Speakers dialog:** Apply is the commit, so `applySpeakerCleanup()` closes the dialog once the server accepts the write, whichever entry point opened it (2026-10-01). It drops `_cleanupState` **before** calling `closeSpeakerManager()`, so the wrapped close's dirty guard has nothing to ask about, and the next open reloads the groups from disk with the canonical names. A refused or failed apply returns before that point and leaves the dialog open with the edits staged; keep it that way, since closing on failure throws away work the user can retry. Nothing reloads the groups into the closed dialog, and the meeting behind it is renamed by the `speaker_label` events `_apply_speaker_corrections()` pushes for every speaker (`applySpeakerProfileUpdate`). Do not reach for `loadSession()` to refresh it: it returns early for the meeting already open, which is why the call that used to sit here never did anything. Covered by `tests/test_speaker_modal.py`.

**The app answers on both loopbacks:** the page lives at `http://localhost`, which Windows resolves to `::1` first, and Werkzeug sends `Connection: close` on every response, so every request opens a new connection. With nothing on `::1`, Chromium waited out its 300 ms fallback to 127.0.0.1 on each one: 301 ms to connect against 3 ms to answer, on every click in the app (measured 2026-10-30). `_serve_ipv6_loopback()` runs the same app on `[::1]` in its own daemon thread, started right after the IPv4 server. Keep both binds loopback only (never `::` or `0.0.0.0`). `make_server()` reports a failed bind with `sys.exit(1)`, so the function probes the address with a bare socket first and treats any failure as "not served": the browser still reaches 127.0.0.1 the slow way. Do not reach for a fix in the page's URL: the origin `localhost:6969` holds the PWA, the prefs and every bookmark. Covered by `tests/test_ipv6_loopback.py`.

**A combobox list floats on `<body>`:** inside the field's own box it was clipped by any scrolling ancestor, so the Identify tab's name field near the bottom of the dialog showed one option (2026-10-30). `uiCombobox` moves the list to `<body>` while it is open, fixed to the field (`place()`, run again on any scroll but the list's own and on resize), opening upward when there is more room above, and puts it back in the field on close; `destroy()` removes it. A caller that redraws the field must destroy the combobox first (`dropNameField()` in speakers_ai.js), or the open list stays behind on `<body>`.

**The Identify tab draws first and writes after:** `Name…` opens the field in place (`setNaming`, which redraws only the rows it opens and closes) and focuses it before anything is fetched; the Voice Library list for it is read when the tab loads (`refreshLibrary`). Save, `Noise`, `Apply` and `Dismiss` change `S.insights` and redraw at once, then write, then reload, so a refused write reloads the change back off. `_markSpeakerAsNoise()` resolves once every line's override is written; the tab used to reload 400 ms after starting those writes and could read the speaker back before it was noise. A reload that arrives while the name field is open waits (`render()` skips it) and is drawn when the field closes. `Look again` sends its `targets` and `depth`; `identify()` used to drop them, so a closer look at one speaker read the whole meeting at the usual depth. Covered by `tests/test_speaker_modal.py`.

**The Speakers recording preview follows the shared audio:** the floating video (`#cleanup-video`) mirrors `playback-audio`, whoever is driving it: a Cleanup segment queue, the transcript player, or Space. It uses the main viewer's soft-sync rules (`_VS`: rate nudge for drift, throttled hard seeks with a watchdog, no `play()` during a seek) and holds the frame at the playhead while paused (`_cvSyncOnce`, run by `_cvKick` from the audio's `play`/`pause`/`seeked`/`ended`, bound once in `_cvBindAudio`). It used to follow only a segment preview it had started itself, so opening it while the transcript played showed a frozen frame (2026-10-01). Separately, the segment queue's safety timer in `_cleanupPlayCurrent` only runs while the audio plays: a pause clears it and a play re-arms it for what is left of the segment. The timer used to run through a Space pause and start the next segment by itself. Both are covered by a node harness in `tests/test_speaker_modal.py` that runs the real functions against fake media elements and a fake clock.

The popup follows whichever audio played last (`_cvFollow`, `_cvFollowEl`): `playback-audio`, or the voice sample's own `<audio>` (`playSpeakerVoice`), which it did not follow before. Only the followed element's pause, seek and end move it. **The Identify tab docks it:** with `Video` on in the Who's who header (`identify_video_preview`, default on), a play button calls `showIdentifyVideoPreview(row)` right after `playSpeakerVoice()`. The popup opens only when that sample plays (`_cvOnVoicePlay`, keyed on the sample's `_voicePlayToken`, so a stop or another sample first opens nothing), right of the dialog, as wide as the room there allows at the recording's shape and centred on the row (`_cvDockBeside`). It goes left of the dialog when only the left has room. With no room on either side, it overlaps the dialog's right edge above or below the row. Each next row played moves it there (`is-gliding`). Once dragged or resized by hand (`_cleanupVideoPlacedByHand`) it stays put until closed, and a docked popup never writes Cleanup's `cleanup_video_pos`. It refits when the recording's metadata lands and on window resize. The toggle never opens the preview; turning it off closes one. Cleanup's own toggle opens it undocked at the saved place (`_cvUndock`). Covered by a second node harness in the same file.

**One bar while recording, not two:** the capture strip under the header is
gone. The header itself turns red (`body.is-recording`, set by
`_syncCaptureMeters()`) and shows the Desktop/Mic meters beside the view title;
everything else the strip carried was already on screen twice (the title is the
header title, the clock and Stop are the Record button, "Recording" is the
subtitle plus that button's pulsing dot). `.app-header-title` is `flex: 0 1 auto`
and `.app-header-actions` takes `margin-left: auto`, which is what keeps the
meters next to the title instead of stranding them beside the actions. Every
accent inside the row is re-mixed red for the duration; a blue glyph on a red
band reads as a second theme. Record still never collapses, so below 1100 px of
main column the meters are what goes.

**Next on Home keeps a clock:** the focus strip's countdown, its live flag and
today's now line all move on their own, so `_homeStartNextClock()` repaints the
section every 30 s and `_homeStopNextClock()` drops the interval the moment Home
stops being the visible view. The repaint goes through `_dashMorph`, not
`innerHTML`, or a tab landing on a Join button would lose it twice a minute. The
tick also re-`load`s the calendarEvents range: past midnight the three days, and
so the cache key, are different ones, and without that the section would sit on
skeletons until the view was reactivated. The focus strip never features an
all-day item or anything four hours or longer: a "Focus time" block spanning the
afternoon would hold the strip all afternoon and hide the meeting to join.

**A join link never reaches the browser:** anyone holding one can walk into the
meeting, exactly like the feed URL. `/api/calendar/events` returns only a
provider slug (`join`) and its label, and only while the meeting has not ended
more than 15 minutes ago; the button POSTs the opaque event key to
`/api/calendar/join`, which resolves the URL out of the cache server-side and
launches it. `core/meeting_links.py` matches a host *and* a join path, because an
Outlook invite is full of same-host links that are not the meeting (Meeting
options, `aka.ms` help, Zoom's download and SIP lines).

**Joining can record, the page's way:** the page's Join and a reminder's Join
both go through `_join_calendar_event()` in app.py. Once the link opens, it
silences the rest of that meeting's reminders, and with
`calendar_join_autostart` on (`Settings > Calendar`, off by default) it calls
`recording_request.request_start_async("join:<page|reminder>")`, so the open
window takes the `recording_command` and starts through `startNewRecording()`,
the same start Record makes. Never start a capture from the join path itself:
that is the `?autostart` rule. A recording already running is left alone
(`recording: "already"` in the answer, which the page's toast reports); it is
not stopped to make room for the meeting being joined.

**Meeting reminders:** opt-in (`meeting_reminders_enabled`, and only while the
calendar is on). `_meeting_reminder_loop()` looks every 10 s, re-parsing the
calendar cache only when its file changes, and `ReminderBook.take_due()` answers
from `core/meeting_reminders.py`. `meeting_reminder_minutes` is any mix of
`CHOICES` (minutes before the start, 0 is the start). Every reminder for one
meeting shares the tag `meeting-reminder:<event key>`, so the next replaces the
last. A moment missed by more than `LATE_GRACE` (asleep, not running) is
settled without being shown, and when several are due together only the latest
shows. `Silence this meeting` appears only while another reminder is still to
come, and silencing is per occurrence (the event key), never the series.
Shown and silenced marks live in `<data>/meeting_reminders.json`, not
settings, so a restart repeats nothing and no preferences write can clobber
them; they are dropped a day after the meeting ends. The log line carries the
time, never the subject.

**A stop from outside the page stays put:** the tray's `Stop Recording` and the
`Still in the meeting?` notification's `Stop recording` only POST
`/api/recording/stop` (with a `source` the stop log line names); neither raises
or opens the app window. The notification's body is still how to open the
meeting.

**The tray's Start opens no window either:** it asks the coordinator with
`show_window=False`. An open window still takes it at tier 1. With none
answering, `_start_hidden()` loads the same `/session?autostart=1` page in a
headless Chrome or Edge (`browser.open_hidden_page()`), so the page does the
start exactly as it does on screen and the DirectShow rule holds. The hidden
browser runs muted under a throwaway profile in `storage/hidden-browser/`
(headless Chrome cannot share the user's profile; the page reads devices and
settings from the server, so it needs nothing from one), and is closed
`hidden_linger` seconds after the recording runs. It is closed *before* any
visible tier opens, so it can never start a second recording beside one. No
Chromium, a launch failure, or no answer falls through to tiers 2 and 3: a
window appearing is better than a meeting going unrecorded. Other sources
(meeting detect, joins, the Agent API) still open a window.

**A calendar name is a chosen name:** with `calendar_title_from_event` on, a
recording that starts inside a calendar meeting takes that meeting's subject and
`title_user_set` is set, so the post-stop AI auto-title leaves it alone. Private
appointments are skipped: their subject is redacted everywhere else, and naming
a recording after one would leak it into the sidebar, exports and the vault.
`title_for_start()` reads the cache only and returns `""` on anything unclear,
because pressing Record must never wait on a fetch or fail on a bad feed.

**Sidebar page links are preferences:** `sidebar_nav_items` and `sidebar_nav_compact` drive `applySidebarNavPrefs()`, which moves the nav anchors (not copies) into the brand row when folded, so ids and the router's current-page marking keep working. The collapsed rail always shows the icons and pins Settings and the status dot to its bottom.

**An update installs over local edits, or changes nothing:** `/api/update/apply` fetches, then `updater.install()` fast-forwards to the fetched `main`. It used to run a bare `git pull`, which will not overwrite a file with uncommitted edits, so one edited file blocked every update that touched it (reported from a Mac, 2026-10-02). `install()` stashes the edits under `STASH_MESSAGE`, fast-forwards, and pops them back on top. When they clash, it resets to the commit it started from and pops them there, so the checkout is exactly as it was, and the answer names the files. Never leave conflict markers or a half-applied update behind: the app restarts straight into this tree, and a broken file stops it starting, taking the Update button with it. A copy with commits of its own is refused (`merge-base --is-ancestor`), never merged or rebased, and a lock turns away a second install while one runs. Every failure answers JSON with the reason. Both buttons go through `_installUpdate()` in app.js, which keeps the page until the server has the update, so a refusal is a toast (App menu) or the status line (Settings), not a dead-end screen. Covered by `tests/test_updater.py` (real repositories, no git identity) and `tests/test_update_button.py`.

---

## Platform Notes

The app supports Windows (CUDA) and macOS Apple Silicon (Metal/MPS). Platform branches live behind the `capture_audio` and `capture_video` package dispatchers and behind `core.compute_device.best_torch_device()`. Linux is not officially supported but is unblocked at the import level (CPU-only).

### Device selection

`core.compute_device.best_torch_device()` is the single source of truth for accelerator choice and returns `"cuda"`, `"mps"`, or `"cpu"`. Every component (transcriber, diarizer, batch transcriber, app settings layer) consults it. User-saved device strings from another machine are revalidated and auto-fall-back through this same probe, never trust a raw string from `settings.json`. In the app process the answer comes from `core.gpu_probe`'s child process (started at startup, cached); processes started with `MA_GPU_PROBE_INPROCESS=1` (the batch worker) and macOS check in-process.

### Whisper backends

| Platform | Backend | Engine class | Models |
|---|---|---|---|
| Windows / Linux + CUDA | `faster-whisper` (CTranslate2) | `FasterWhisperEngine` | Systran/`faster-whisper-*` |
| macOS Apple Silicon | `mlx-whisper` (Metal) | `MLXWhisperEngine` | `mlx-community/whisper-*-mlx` |

`ml.transcriber_engine.make_engine()` is the factory. `WHISPER_PRESETS` rows in `ml/transcriber.py` carry a `platforms` tuple so the model picker UI only shows backends the current OS can actually run.

### macOS audio architecture

macOS has no WASAPI-style loopback. System audio comes from Apple's
**ScreenCaptureKit** (macOS 13+), the same API Zoom, Loom, and OBS use. SCK captures the
system audio mix directly, so there is no virtual audio driver, no aggregate device, and no
system-output reroute:

```
                 ┌────────────────────────────────┐
System audio ───►│ ScreenCaptureKit SCStream      │──► _loopback_q ──┐
                 │ 48 kHz stereo, always emitting │                  │
                 └────────────────────────────────┘                  ├─► _mixer_loop
                                                                     │   (mono downmix,
Microphone ─────► sounddevice / CoreAudio input ────► _mic_q ────────┘    always sums)
```

`_SCKLoopbackStream` wraps the stream. PyObjC imports are deferred into `start()` so the
module still imports on a machine without ScreenCaptureKit. The stream runs at
`_SCK_SAMPLE_RATE` (48 kHz) and `_SCK_CHANNELS` (2), downmixed to mono in `_mixer_loop`.

The only setup requirement is the **Screen & System Audio Recording** permission under
System Settings > Privacy & Security. Both failure paths in `_SCKLoopbackStream.start()` (a
10 s timeout enumerating shareable content, or an explicit denial) raise with that
instruction.

The BlackHole implementation this replaced is still in git history if it is ever needed.

### macOS calendar source

A published Outlook link has no login: anyone holding it reads every meeting. On a Mac, `calendar_ics_url` can instead hold `macos-calendar://exchange` (what `Use Mac Calendar` saves: Exchange calendars only), `macos-calendar://all`, or `macos-calendar://<text>` (calendars whose name or account contains it). `load_feed()` hands those to `core/mac_calendar.py`, which reads the window through EventKit and writes ICS, so parsing, expansion, matching and attendee candidates are the published feed's own code. EventKit has already expanded recurrences, so each occurrence is written with its own UID. The pseudo-URL is not a credential, and `mask_url` shows it whole. macOS asks once for Calendar access on behalf of the launcher bundle, whose Info.plist must carry `NSCalendarsFullAccessUsageDescription` (macOS 14 and later) and `NSCalendarsUsageDescription`; without a usage string the request is denied outright. `status()` reports `mac_calendar_available`, and Settings shows the button and its note only then. Contributed 2026-10-02; covered by `tests/test_mac_calendar.py`.

### macOS gotchas (do not regress)

- **The launcher bundle re-signs only when it changes:** `_create_macos_app_shortcut()` rewrites `Meeting Assistant.app` and ad-hoc signs it again only when its script or Info.plist differs from what this version writes, because each re-sign can drop the Microphone and Screen Recording grants. `root` is `Path(__file__).resolve()`, so a symlinked checkout no longer alternates paths between the bundle launch and the in-app restart, and `_macos_plist_text()` keeps the existing icon line so the comparison is like for like. Adding a key to the plist costs every Mac one re-sign. `tests/test_launchers.py` checks that the plist settles after one rewrite.
- **Both audio backends take the same calls:** app.py calls whichever `AudioCapture` the dispatcher picked, so a parameter added to one backend's public method alone is a `TypeError` on the other platform. `loopback_name` went into the Windows `start()` on 2026-07-19, and Record and the audio test crashed on every Mac until 2026-10-02. Add it to both, even where the Mac ignores it. `tests/test_capture_parity.py` compares the signatures from source, since neither backend imports on the other OS.
- **Screen recording permission is cached per process:** macOS grants Screen & System Audio Recording to the running binary. After the user grants it, the app must be restarted once before SCK returns audio. Do not treat the first post-grant failure as a bug.
- **PyObjC imports must stay inside `_SCKLoopbackStream.start()`:** importing `ScreenCaptureKit` at module scope breaks `import capture_audio` on any machine without it. The deferred import is what lets the dispatcher load on older macOS.
- **Loopback is not a CoreAudio device on macOS:** `enumerate_audio_devices()` returns a single synthetic loopback entry, and `auto_detect_devices()` never probes it. Code that assumes loopback has a real device index is Windows-only thinking.
- **Virtual sinks must stay hidden from the mic list:** `_HIDDEN_INPUT_NAME_PARTS` filters BlackHole, Teams, and Zoom virtual devices out of input selection, because picking one feeds system audio back in labelled as mic and corrupts speaker attribution. `aggregate` is deliberately not in that list, since user-built aggregates often wrap a real microphone.
- **ffmpeg arch:** `evermeet.cx/ffmpeg/getrelease/zip` serves x86_64, which runs through Rosetta on Apple Silicon. `download_ffmpeg()` therefore refuses to auto-download on Apple Silicon and raises with a `brew install ffmpeg` instruction instead. `find_ffmpeg()` prefers the project-local copy in `storage/tools/` and otherwise falls back to PATH, so the native arm64 brew binary is picked up on the next launch.

---

## Data Files

```
storage/data/
├── meetings.db       # SQLite: sessions, segments, summaries, chat, speaker labels
├── settings.json     # User preferences (auto-created, human-readable JSON)
├── meeting_reminders.json  # Which meeting reminders were shown or silenced (core/meeting_reminders.py)
├── audio/
│   └── <session_id>.wav    # Recorded audio per session
├── video/
│   └── <session_id>.mp4    # Recorded screen captures per session
├── attachments/             # User-uploaded files attached to sessions
├── screenshots/             # Captured frames pushed to chat context
├── audio_profiles/          # Voice library: per-speaker centroids and embeddings
├── backups/                 # Automatic DB backups
└── tmp/                     # Scratch directory for in-progress work
```

All data files are created automatically. `meetings.db` is initialized by `core.storage.init_db()` on startup; the rest are created on first use. The data root itself is configurable via `.data_location` (see `core/paths.py`); it defaults to `storage/data/` next to `app.py`.

### SQLite schema

```sql
sessions (id TEXT PK, title TEXT, started_at TEXT, ended_at TEXT)
transcript_segments (id INT PK, session_id TEXT, text TEXT, source TEXT,
                     start_time REAL, end_time REAL, created_at TEXT, label_override TEXT)
summaries (id INT PK, session_id TEXT, content TEXT, created_at TEXT)
chapters (id INT PK, session_id TEXT, start_time REAL, title TEXT, created_at TEXT)
chat_messages (id INT PK, session_id TEXT, role TEXT, content TEXT, created_at TEXT)
speaker_labels (session_id TEXT, speaker_key TEXT, name TEXT, ..., set_by TEXT,
                PRIMARY KEY (session_id, speaker_key))   -- set_by: user, voice_auto, agent, chat, ai
-- AI speaker detection (ai/speaker_detect, core/speaker_journal.py)
speaker_ai_runs (id TEXT PK, trigger, scope, instructions, spec, status, progress, stats,
                 report, error, created_at, started_at, finished_at)
speaker_observations (id INT PK, session_id, t_audio REAL, t_video REAL, kind, crop, model,
                      prompt_version, meeting_visible, app, layout, speaking, roster, flags,
                      run_id, created_at)        -- what the screen showed, by meeting time
speaker_changes (id INT PK, run_id, session_id, seq, actor, op, risk, confidence, evidence,
                 summary, state, before, after, effects, created_at, applied_at, undone_at)
speaker_constraints (id INT PK, session_id, kind, subject, value, source, run_id,
                     created_at, revoked_at)     -- is, is_not, protect
-- speaker_embeddings gained origin and change_id: which change added a voice sample
```

**Live migrations** run at startup: missing columns are added automatically. When extending the schema, add a migration in `storage.init_db()` using the existing `_add_column_if_missing()` pattern.

---

## Frontend Conventions

**Markdown rendering pipeline** (for summary and chat):
1. `renderMd(text)` → marked.js (gfm + breaks)
2. `highlightCode(container)` → highlight.js on code blocks
3. `linkifyTimestamps(container)` → wraps `[M:SS]` in clickable links

Always apply all three steps when rendering AI-generated content. Do not skip linkification: users rely on timestamp links to navigate audio playback.

**Escaping:** Always use `escapeHtml()` before inserting user-provided strings into innerHTML. Speaker names, session titles, and chat questions all need escaping.

**`isViewingPast` guard:** Before appending live data to the transcript, check the event's `session_id` against `state.sessionId` and check `state.isViewingPast`. When `true`, the workspace shows a meeting other than the live one (possibly while a recording runs); suppress live appends to avoid corrupting the view. "Is a recording running" is `state.isRecording`; "is the live meeting on screen" is `_showingLiveMeeting()`; "which meeting is recording" is `state.liveSessionId`. Never use `state.sessionId` as the live meeting.

**Preferences loading order:** `loadPreferences()` must resolve before calling `loadAudioDevices()` or `loadModelConfig()`, because those functions read `_prefs` to restore saved selections. This is enforced in the init block:

```javascript
loadPreferences().then(() => {
    loadAudioDevices();
    loadModelConfig();
});
```

**Debounced saves:** Use the 400ms debounce in `savePref()` for any preference that changes frequently (device selection, playback speed). Do not call `PUT /api/preferences` directly from event handlers. A handler that saves several related keys at once (`saveCalendarSettings()`, `saveObsidianSettings()`) sends exactly those keys.

**Dialogs and toasts:** use `uiToast({ message, kind })`, `uiConfirm({...})`, `uiAlert`, `uiPrompt` from `ui-dialog.js`. The static tests fail on any native `alert`, `confirm` or `prompt`.

**Views:** each view has a renderer (`home.js`, `calendar.js`, `attention.js`) that reads through `AppData` (a cache invalidated by the SSE events above) and sizes its layout with container queries (`@container view (...)`), never viewport media queries, because the view can be narrower than the window when the Ask rail is docked. Charts are painted at pixel size from the box they sit in and repainted by a `ResizeObserver`.

**Opacity:** the static tests forbid `opacity` outside `:disabled` rules and keyframes. Hide with `hidden`, `visibility`, or `.visually-hidden-input`.

**Animations always play:** nothing waits on the OS's reduced-motion setting (the owner's call, 2026-10-09). No `@media (prefers-reduced-motion: ...)` blocks, no `matchMedia` check for it, and the desktop toasts do not read Windows' "Show animations" (`win32.py` `animations()` returns True). The bundled Font Awesome's own reduced-motion block was deleted as well, or `fa-spin` stops under that setting; delete it again after updating Font Awesome. `test_animations_never_wait_on_the_reduced_motion_setting` enforces it.

---

## Environment & Configuration

### Required
- `ANTHROPIC_API_KEY`: Claude API key. Validated at startup; app enters setup mode if missing.

### Optional
- `HUGGING_FACE_KEY`: Enables speaker diarization (pyannote models from HuggingFace Hub)
- `PORT`: HTTP server port (default: `6969`)

Keys are stored in `.env` and hot-reloadable: `POST /api/settings/keys` calls `config.save_key()` which writes to `.env` and updates `os.environ`, then `ai.reload_client()` re-instantiates the Anthropic client.

### First-run detection
`config.needs_setup()` returns `True` if `ANTHROPIC_API_KEY` is unset. On first run, the browser opens to `?settings=1` which auto-triggers the settings modal.

---

## Performance Architecture

The audio pipeline is designed to avoid progressive slowdown during long sessions. These patterns exist for specific performance reasons; do not regress them.

**Pre-allocated diarization ring buffer:** `ml/transcriber.py` uses a fixed-size numpy array (`_diar_buf`) for the rolling diarization window instead of `np.concatenate()`. The old approach allocated a new 30-second array (~1.9 MB) on every flush cycle (~62 times/sec), causing severe GC pressure and memory fragmentation over time. The ring buffer writes in-place with zero allocations.

**List-based mixer accumulation:** `capture_audio/windows.py`'s `_mixer_loop()` collects chunks in a Python list (`lb_parts`, `mic_parts`) and only calls `np.concatenate()` once per emit cycle (bounded to a few chunks). The old approach called `np.concatenate()` inside the drain loop: O(n²) copies over many iterations. The mixer also caps internal buffers at 3 seconds to prevent unbounded growth when the downstream transcriber is slow.

**Speaker profile cap and garbage collection:** `ml/diarizer.py` limits speaker profiles to `_MAX_SPEAKERS = 12`. Without this, acoustic noise (coughing, laughter, environmental sounds) gradually creates dozens of phantom speaker profiles, and every new embedding requires an O(n_profiles) cosine similarity scan. Immature profiles (< 5 embeddings) not seen in 5 minutes are automatically pruned by `_cleanup_stale_profiles()`.

**Pre-normalized centroids:** `_SpeakerProfile` stores centroids as unit-normalized vectors. The query embedding is also normalized once per `_resolve()` call. Cosine similarity then reduces to a single `np.dot()` instead of two `np.linalg.norm()` calls plus a division, roughly 3x faster per comparison.

**Backpressure-aware transcription:** When `audio_queue.qsize() > 50` (~1.6s backed up), the transcriber skips diarization for that cycle and falls through to plain Whisper. This circuit-breaker prevents the cascade failure where a slow diarizer causes queue buildup → chunk drops → "no new speech" → apparent freeze. Diarization resumes automatically when the queue drains.

**Do not introduce `np.concatenate()` in hot loops.** If you need to accumulate numpy arrays, use a list of arrays and concatenate once at the end, or use a pre-allocated buffer with index tracking.

### Transcript UI on long meetings

A long meeting holds thousands of `.transcript-segment` elements, so anything that walks them per speaker, per comparison or per frame shows up as click lag. Measured 2026-11-13 on a 2,613-line meeting with 117 speaker keys (headless Chrome driving real clicks against a read-only proxy of the app, click to next paint, medians of three alternating runs): Filter 648 ms, Analytics 664 ms, the rename picker 584 ms and the first Ctrl+click 1,000 ms; afterwards 128, 168, 80 and 32 ms. `tests/test_transcript_toolbar_speed.py` holds these rules.

- **Count speaker lines once.** `_speakerBadgeCounts()` returns a `Map` from one pass; `_getSortedSpeakerProfiles(counts)` and `_speakerSimScorers(..., counts)` take it. Never call `_speakerBadgeCount()` inside a sort comparator or a per-group loop: that was the 400 ms.
- **Pills and analytics redraw at most once a frame.** `_tnRefreshSpeakerPills()` schedules; it draws the pills only while the filter panel is open (`openTranscriptFilter` draws them with `_tnRenderSpeakerPills()` before showing the panel) and refreshes analytics only while that panel is open.
- **Burst events coalesce the recordings refetch.** `speaker_label`, `speaker_linked` and `fingerprint_auto_applied` call `AppData.invalidateSoon()`: a Cleanup apply sends one event per speaker, a multi-line reassignment one per line, and each used to refetch `/api/sessions` (about 400 KB, half a second of server time) and redraw the sidebar.
- **Slide panels never animate their height.** The filter, analytics and suggestion panels toggle `display` (`.collapsed`). The filter and suggestion panels fade on opacity and transform; analytics shows at once and its charts animate in, because fading the whole panel made the browser rasterize all of it before the first frame. A `max-height` transition resized the transcript every frame, and each resize relaid out every line.
- **`#transcript` keeps `scrollbar-gutter: stable`.** Without it every layout of the column ran the transcript's layout again after re-deciding the scrollbar ("Scrollbar changed" in a trace), two or three full passes instead of one.
- **A filter change only hides and shows.** `applyTranscriptFilter` writes `display` only where it changes, re-places chapter headings only when the chapters or the lines changed (`_refreshTranscriptChapterHeadings`), and a line shown again gets `.is-reshown` so it does not replay its entrance fade.
- **Selection paints the difference.** `_updateTranscriptSelectionUI` touches only lines whose selected state changed (`_transcriptSelPainted`).
- **The pickers draw in their first frame.** The Voice Library list is kept between opens (`_pickerLibrary`, refreshed in the background, redrawn only if it changed) and the similarity order is applied at once when the index for the meeting is loaded.
- **Analytics animates on transforms.** Bars have their final width and grow on `transform: scaleX`; each timeline track grows as one element (no timer per segment) and rests at `scaleX(1)`, because going between no transform and a transform asks for a layout.

---

## Release Notes and Commit Messages

**Users read `CHANGELOG.md`, nothing else.** The Settings → Changelog tab and the What's new card after an update come from `core/changelog.py` parsing that file (`GET /api/changelog`, cached in memory on the file's size and mtime). Git history is not consulted, so commit messages and pull request text are for developers.

### CHANGELOG.md

- Every `## ` heading (exactly two hashes) opens one entry: `## <Title> (YYYY-MM-DD)`. Newest first. The date may also lead the heading (`## 2026-09-05 Title`).
- Everything until the next `## ` is the entry's notes, rendered as markdown by `_renderChangelogBody()` in `app.js`: `### ` sub-headings for areas, `- ` bullets, links (opened in a new tab). It goes through `renderMd()`, and `marked` runs with `breaks: true` (set once at the top of `app.js`, which chat and summaries rely on), so **every newline in an entry is a visible line break**. A bullet hard-wrapped at 90 columns showed in the What's new card broken mid-sentence; write one line per bullet and let the card wrap it.
- **Tight, one entry per update.** The What's new card shows only `entries[0]`, so everything that ships in one push is one entry. On 2026-10-01 the file had grown to 173 entries and about 19,800 words of commit-style prose; it was cut to 40 entries (one per update day, developer-only notes dropped) and about 3,900 words. `tests/test_changelog.py` holds the line: no hard-wrapped line in any entry, no bullet over 25 words, the newest entry at most 250. The house style is in `CHANGELOG.md`'s own preamble, which is the version to keep current.
- `.changelog-entry-body` in `style.css` styles headings, `strong`, `em`, `code`, `pre`, `a`, ordered and unordered lists, nested lists (indented, hollow marker), `blockquote` (accent left rule), `del`, `hr` and tables (scroll rather than widen, because the What's new card is about 512 px). The house style uses few of these; the coverage is there so one that does appear does not land with browser defaults. Add a rule before using an element this list does not name.
- `changelog.category(title)` picks the icon from the title's first word: Added, Created, Built, New → feature; Fixed, Guarded, Hardened → fix; Updated, Improved, Polished, Reworked, Made, Replaced → improvement; Refactored, Rewrote, Restructured → refactor; Removed, Deleted, Dropped, Retired → removal; anything else → neutral dot.
- Text before the first entry is a preamble (the file documents its own format there) and is ignored.
- Entry ids are `<date>-<slug>`; the What's new card shows the newest entry once per browser when the id changes (`localStorage` key `ma:lastSeenChangelogEntry`).
- Add the entry in the same change that ships the feature. Write for users: what they will notice, in their words, no module names, no emoji, no marketing verbs. Infrastructure, docs, CI and tooling changes get no entry.

### Commit messages

Past-tense verb first, then what changed and why, for the developer reading `git log`. Body optional. **Never add `Co-Authored-By:`, `Claude-Session:` or generated-with footers** (repo policy, every branch). The `[internal]` subject marker from the git-based changelog is retired: nothing filters on it any more.

### Pull requests

`main` is squash-merge only (branch policy). The pull request title and description are for the reviewer; Azure DevOps prefills the squash commit from them and that is fine, because users never see the commit. Delete the branch on completion (pre-ticked for PRs created from the CLI).

---

## Common Pitfalls

- **Don't change device selection without an opt-in.** Any change to how a capture device is picked or moved ships behind a setting that is off by default, an existing one (`loopback_follow_output` for anything that follows audio) or a new one. See "Device selection changes are opt-in" under Key Behaviors to Preserve.
- **Don't move a GPU check without checking what it loaded.** The in-process check loaded cuBLAS, and live Whisper on the GPU depended on that: after moving it to a child, CTranslate2 failed to load cuBLAS itself and every later GPU call hung. `gpu_probe.load_cublas()` now does it explicitly; run `tests/test_whisper_gpu_start.py` on a machine with an NVIDIA GPU after touching GPU startup.
- **Don't hold `_state_lock` during I/O.** Snapshot values, release the lock, then do DB/network/file operations.
- **Don't call `_push()` while holding `_state_lock`.** `_push` acquires `_cq_lock` and could deadlock if another thread holds `_cq_lock` and tries to acquire `_state_lock`.
- **Don't touch `_state["segments"]` after stop.** The cleanup thread calls `storage.end_session()` asynchronously. Use the snapshot taken at stop time.
- **pystray menu items must be rebuilt, not mutated.** Call `_tray.refresh()` which rebuilds the full menu. Don't try to update individual menu items in place.
- **pyannote is not in requirements.txt.** It's installed separately or pulled in by the HuggingFace pipeline on first diarizer load. Don't add it to requirements.txt, it has complex CUDA-version-dependent dependencies.
- **WAV writer tracks sample offsets.** These are used to compute `start_time`/`end_time` for segments. If you change the audio pipeline, maintain the `sample_offset` tracking in `WavWriter.write()`.
- **SSE queues have a max size of 200.** A client that falls behind (slow browser, many events) has its queue cleared and its stream ended, so the page reconnects and replays the transcript lines it missed. Every other event it missed is gone. Don't rely on SSE for durability, use the DB or REST for historical data.
- **Don't raise `_MAX_SPEAKERS` above ~15.** Each speaker profile adds an O(1) cosine similarity check per embedding. At 30+ profiles the diarizer thread can't keep up with real-time audio, triggering the backpressure cascade described above.
