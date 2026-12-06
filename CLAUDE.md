# AnimGen

Native PySide6 desktop app that turns keyposes into game-ready 2D animations. A **project** (`Foo.animproj` + a `Foo.assets/` sidecar) holds **shots** (start/end keyframe + framing + prompt + model + settings) and a flat library of keyframe **assets**. Generations run on hosted (Replicate) or local (ComfyUI) backends behind a cost-confirm gate; each generated `.mp4` is a **take**, triaged in a folder view (star / delete-to-bin / filter) and exported as frame sets plus a settings record. User-facing concepts and setup are in `README.md`.

Terms: Project → Shot → Take. Older names survive in places: "config" means shot (`scripts/seed_configs.py` seeds shots), "result" means take.

**Which hosted models belong in the roster comes from the owner's shared registry, `C:\Users\coami\.claude\VIDEO-MODELS.md`** (prices, leaderboard standing, field names, cross-project verdicts). Before a hosted generation run or roster change, read its "To try" list and remind the owner of any candidate not yet tested here, and take the model from its TL;DR, which names the pick for each job. `replicate_client.ALIASES` already map H3's `first_frame_image`, so adding H3 to the roster needs only a `model_library.json` entry. A verdict from AnimGen takes goes back into the registry.

## Commands

Run from the repo root (or a worktree root).

```bash
# setup / per-worktree bootstrap
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt

# launch the app
.venv/Scripts/python.exe app.py

# verification gate: headless smoke phases 1-7 (no spend, no GPU). Gate on the EXIT CODE, not the
# "PASS" line: a teardown segfault after PASS still exits 139 and is a real failure.
for n in 1 2 3 4 5 6 7; do QT_QPA_PLATFORM=offscreen PYTHONIOENCODING=utf-8 \
  .venv/Scripts/python.exe scripts/smoke_phase$n.py; rc=$?; \
  [ $rc -eq 0 ] || { echo "PHASE $n FAILED (exit $rc)"; break; }; done

# one test: import the phase module (its tests run only under __main__) and call the function
QT_QPA_PLATFORM=offscreen PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe -c \
  "import sys; sys.path.insert(0, 'scripts'); import smoke_phase5 as m; m.test_asset_meta()"

# phase 8, opt-in (not in the gate): one real take through a mock ComfyUI. Run it when touching
# the local queue, the comfy backend or scripts/mock_comfy.py.
QT_QPA_PLATFORM=offscreen PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/smoke_phase8.py

# (re)build the starter project data/Fighter.animproj (idempotent; delete data/Fighter.animproj
# and data/Fighter.assets first for a clean rebuild)
PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/seed_configs.py

# live-drive the running GUI (see docs/remote-control.md)
ANIMGEN_REMOTE=1 .venv/Scripts/python.exe app.py
python scripts/remote_cli.py snapshot                  # list drivable widgets
python scripts/remote_cli.py shot out.png              # screenshot the window
python scripts/remote_cli.py set --ref mainTabs --value Assets
```

There is no lint, typecheck or build step. Pyright may flag `from store...` / `from ui...` imports as unresolved: false positives (the repo root is on `sys.path` at runtime; `pyrightconfig.json` sets the venv). Runtime is the source of truth and the smoke tests gate it.

## Contributing workflow

Follow `~/.claude/CONTRIBUTING.md`. AnimGen specifics:

- Board: "Animation Generator Tool" (https://trello.com/b/7SycR6UZ), id `6a2d752eee5f9d7478ad3250`, remote `trello` backend. Lists: To Do -> In Progress -> Done, plus a Notes / Decisions list. Pickup: `trello --board 6a2d752eee5f9d7478ad3250 grab --from "To Do" --to "In Progress"`.
- Repo: https://github.com/Coamithra/AnimGen (public), default branch `main`.
- Worktrees: `.trees/wt<k>` (fixed slots `wt1`..`wt8`, gitignored). Bootstrap the `.venv` as above before running anything. A fresh worktree has no `data/` (runtime projects): re-seed the starter project if the card needs it.
- Smoke phase 6 needs the real Fighter source project. From a worktree, prefix it with `ANIMGEN_FIGHTER_ROOT=C:/Programming/Fighterproto/sprite-lab` (the seed manifest and keypose assets sit under `sprite-lab/`, not the Fighterproto root).
- Verification gate: smoke phases 1-7, gated on exit code. Add or extend a phase for behaviour you change. Verify UI changes manually through the control server (`ANIMGEN_REMOTE=1` + `scripts/remote_cli.py`, see `docs/remote-control.md`), not desktop computer-use.

## Cost gates

- A live take spends money (hosted, Replicate) or GPU time (local, ComfyUI). Fire one only with the owner's explicit go-ahead for that run. Every path that launches renders goes through the cost-confirm gate: Generate, Generate batch, Restart interrupted takes, Restart take.
- Driving the UI is free; only the launch costs. The cost-confirm gate (`ui/cost_confirm.confirm_launch`, defaults to Cancel) must appear before every launch, hosted or local, and an agent drives it, never bypasses it. A batch shows one gate for the whole run.
- A local Generate with ComfyUI down cold-starts the server (`ensure_server`), which is a GPU launch too.
- Verify backends offline: `scripts/mock_comfy.py` is a fake ComfyUI and phase 8 drives a real take through it (`docs/testing.md`). Hosted orphan reconciliation on load only reads prediction status and never spends.

## Environment

- Secrets: `REPLICATE_TOKEN` is read from the environment, then a repo-local `.env`, then the source project's `.env`. Never copy `.env` into the repo tree: the repo is public, and the fallback to the source project's `.env` exists so it never has to be.
- `ANIMGEN_FIGHTER_ROOT` (default `../Fighter`): keypose assets and the seed manifest. On this machine it is `C:/Programming/Fighterproto/sprite-lab`.
- `ANIMGEN_COMFY_DIR` (default `../comfyui`): the local ComfyUI install. Its server listens on `127.0.0.1:8188`.
- ComfyUI must run with `--disable-dynamic-vram --disable-async-offload` (plus `--cache-none`; all three are `comfy_client.REQUIRED_FLAGS`). `preflight()` refuses a local job while either PCIe weight-streaming path is on, because streaming stalls the GPU past the Windows watchdog and kills the server. Start it with the **Launch ComfyUI** button (ComfyUI Status tab) or `scripts/launch_comfyui.py`. Escape hatch `ANIMGEN_ALLOW_DYNAMIC_VRAM=1`. Detail: `docs/local-backend.md`.
- `ANIMGEN_REMOTE` (default off) starts the localhost control server; `ANIMGEN_REMOTE_PORT` (default 8765, 0 = ephemeral) sets its port. Localhost only, no auth.
- `ANIMGEN_ALLOW_GPU_UI=1` keeps hardware OpenGL for the UI; `ANIMGEN_NO_WS_PROGRESS=1` disables the local-render progress WebSocket.
- Probing a closed localhost port costs a full socket timeout on this machine (SYNs to closed ports are dropped, not refused). Keep network probes and calls off the GUI thread (worker or daemon thread).
- Runtime files live in `data/` (gitignored): projects, `exports/`, `schema_cache.json`, `app_settings.json`, `prompt_templates.json`, `animgen.log`, `animgen_faults.log`, `comfyui_server.log`, `crashdumps/`.

## Rules

- Additive: importing an asset copies it into `.assets/`; delete-to-bin moves only files under the project's `.assets/`. Never relocate or delete anything outside the project: seeded takes point at the source project's own files.
- Each take's `settings_snapshot` is immutable and is what renders: the worker builds its Shot from the snapshot, never from the live shot. Generate and Generate batch save the project before they read settings, show the gate and freeze the snapshot; keep the save first. Detail: `docs/project-model.md`.
- Project JSON writes run off worker threads (takes write through as they finish): keep them serialized under the project `RLock` and go through `store.project._atomic_write_json`. Two takes finishing at once otherwise race `os.replace` on Windows (`WinError 32`).
- Fields added to `Shot`, `Take` or the `.animproj` are additive: older files lack them and must still load.
- Smoke tests run headless (`QT_QPA_PLATFORM=offscreen`): never call a modal's `.exec()` in a test (it blocks), split decision logic into pure functions so it can be tested, and clear `QApplication.clipboard()` before a test returns (leftover `QMimeData` segfaults at exit). Detail: `docs/testing.md`.
- Route every Qt signal emit from a daemon thread or `QRunnable.run` through `qt_guard.guarded_emit` (or the class's guarded `_emit`). A raw emit after its C++ object is deleted aborts the whole process with no traceback.
- Item views are delegate-painted. Do not add per-row or per-item widgets (`setIndexWidget` and the like): a pileup of overlapping child widgets overflowed the GUI-thread stack (`docs/crash-forensics.md`).
- The UI holds no GPU context: `app._force_software_rendering()` forces software OpenGL and video decodes on the CPU (PyAV), so a GPU driver reset kills only ComfyUI. Do not add QtMultimedia, QtQuick or QOpenGL.
- `model_library.json`: IDs, costs, notes, `aspect_ratios` and `supports_end_frame` are hand-authored (Replicate exposes no pricing). `supports_negative_prompt` and `supports_camera_fixed` are overwritten by *Refresh from Replicate*; don't hand-edit them. Detail: `docs/model-roster.md`.
- Never blanket-kill `python.exe` (`taskkill /IM`): other agents' app instances and ComfyUI share the image name. Find the PID on the port (`netstat -ano | grep :<port>`) and kill that PID.
- Pass Windows-style paths (`C:/...`) to `sys.path.insert`, not MINGW paths (`/c/...`).

## Docs

- `docs/ARCHITECTURE.md`: what each file does, and the table that maps the `rule #N` / `gotcha #2` numbers cited in code comments to where each rule now lives. Read to locate code or when a comment cites a rule number.
- `docs/project-model.md`: `.animproj` / `takes.json` / sidecars, buffered vs write-through persistence, `save_as` rollback, the settings snapshot, bin/restore, app-global stores, asset background replacement. Read before touching `store/`, save/load, bin or asset import.
- `docs/queue-and-recovery.md`: job queue, overnight batch, pause/resume, restarting takes, orphan recovery on load, project-switch quiesce, Queue tab rows. Read before touching `backends/jobs.py`, `batch.py`, `restart.py`, `recovery.py` or the Queue tab.
- `docs/local-backend.md`: ComfyUI launch flags, WebSocket progress, crash recovery, the software-GL UI, CUDA kernel cache. Read before touching `comfy_client.py`, `crash_recovery.py` or the launch scripts.
- `docs/model-roster.md`: `model_library.json`, schema cache and capability sync. Read before editing the roster or the Model Library tab.
- `docs/remote-control.md`: driving the live GUI over the control server. Read before live-testing the app or touching `remote/`.
- `docs/testing.md`: smoke-test rules and the mock-ComfyUI harness. Read before writing a smoke test or soak-testing offline.
- `docs/crash-forensics.md`: the stack-overflow crash and how to classify an "AnimGen died" report. Read when the app or ComfyUI died.
