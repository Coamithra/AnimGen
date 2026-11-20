# AnimGen — pickup guide

Native **PySide6 desktop app** that turns keyposes into game-ready 2D animations.
Work is organized into **projects** (`.animproj` files); each project holds **shots**
(start/end keyframe + framing + prompt + model + settings) and a library of keyframe
**assets**. Fire **generations** on hosted (Replicate) or local (ComfyUI) backends behind
a **cost-confirm gate**, **triage** the resulting **takes** in a folder view
(star / delete-to-bin / filter), and **export** selected takes as frame sets + a
settings record. Extracted from the *Fighter* sprite project on 2026-06-13.

**Nomenclature (renamed 2026-06-16):** *Project* → *Shot* → *Take*. A **Shot** is the
authored spec (was "config"); a **Take** is one generated `.mp4` (was "result").
**Assets** are the project's keyframe images, kept flat in the `.assets/` sidecar; a shot
references assets for its start/end keyframes.

**Which hosted models belong in the roster comes from the owner's shared registry, `C:\Users\coami\.claude\VIDEO-MODELS.md`** (prices, leaderboard standing, field names, cross-project verdicts). Before a hosted generation run or roster change, read its "To try" list and remind the owner of any candidate not yet tested here, and take the model from its TL;DR, which names the pick for each job. `replicate_client.ALIASES` already map H3's `first_frame_image`, so adding H3 to the roster needs only a `model_library.json` entry. A verdict from AnimGen takes goes back into the registry.

## Project links

- **GitHub:** https://github.com/Coamithra/AnimGen  (public, `main`)
- **Trello (build board):** https://trello.com/b/7SycR6UZ  ("Animation Generator Tool").
  **When grabbing a ticket from Trello, follow the contributing runbook
  (`~/.claude/CONTRIBUTING.md`)** — the card-pickup runbook (atomic grab claim, worktree
  flow, smoke-gate, ship steps); AnimGen specifics are in the **Contributing workflow**
  section below.
- Origin/source project: *Fighter* (`../Fighter`), referenced at runtime — see "External wiring".

## Contributing workflow

Card -> worktree -> PR runbook: follow `~/.claude/CONTRIBUTING.md` (the global generic runbook). AnimGen specifics:

- **Board:** Animation Generator Tool (https://trello.com/b/7SycR6UZ), id `6a2d752eee5f9d7478ad3250`, remote `trello` backend. Lists: To Do -> In Progress -> Done (plus a Notes / Decisions list). Atomic pickup: `trello --board 6a2d752eee5f9d7478ad3250 grab --from "To Do" --to "In Progress"`.
- **Default branch:** `main`. **GitHub:** `Coamithra/AnimGen` (public; unprotected `main` -> PR + self-merge, no approval needed).
- **Worktrees:** `.trees/wt<k>` (fixed slots `wt1`..`wt8`, gitignored). Bootstrap before running anything: `python -m venv .venv` then `.venv/Scripts/python.exe -m pip install -r requirements.txt`. A fresh worktree also lacks `data/` (runtime projects) - re-seed the starter project if the card needs it. From a worktree, smoke phase 6 needs the real Fighter root - prefix `ANIMGEN_FIGHTER_ROOT=C:/Programming/Fighterproto/sprite-lab` (the source project lives at `../Fighterproto`, and its seed manifest + keypose assets were reorganized under `sprite-lab/`, so the var must point at that subdir - the repo root no longer has `scripts/game_sprites_manifest.json` or `assets/`).
- **Verification gate:** the headless smoke suite IS the gate (no typecheck/build). Run phases 1-7 and **gate on the EXIT CODE, not the "PASS" line** (a teardown segfault after PASS still exits 139): `QT_QPA_PLATFORM=offscreen PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/smoke_phase<n>.py` for n in 1..7, breaking on a non-zero rc. Add/extend a phase for behaviour you changed; smoke tests stay headless (never `.exec()` a modal). Phase 8 (offline mock-ComfyUI integration) is opt-in. Manual UI verification via the built-in control server (`ANIMGEN_REMOTE=1` + `scripts/remote_cli.py`), NOT desktop computer-use.
- **Cost/GPU gate:** a live hosted (Replicate) or local (ComfyUI) take spends money / GPU - fire one ONLY with the user's explicit go-ahead for that card. Driving the UI is free; verify backends offline (`scripts/mock_comfy.py` is the GPU-free harness). The cost-confirm gate still appears and must be driven, never bypassed.

## Status (2026-06-16)

Built in 6 phases, **all 7 headless smoke suites pass** (`scripts/smoke_phase1-7.py`;
phase 7 covers the `remote/` control server).
Storage is **file-based `.animproj` documents** (Project → Shots → Takes), replacing the
old single SQLite DB. Shots reference **assets** (keyframe images imported into the
project's `.assets/`); the 1254² contract keypose is framed **at generation time** from
the asset + the shot's crop params (no baked files). The seeder writes a starter
`data/Fighter.animproj` with 31 shipped moves, importing their keyframes as assets.
**Still pending (needs explicit go-ahead — it spends money / GPU):** a live hosted take
and a live local take. The backends are verified offline only.

## Run / test / seed

```bash
# from the repo root
.venv/Scripts/python.exe app.py                      # launch the app (Windows)

# headless smoke tests (no spend, no GPU, no real renderer). Check the EXIT CODE, not just
# the "PASS" line: a teardown segfault AFTER PASS still exits non-zero (139) and is a real
# failure (card #78) - the bare loop below hides it, so gate on rc.
for n in 1 2 3 4 5 6 7; do QT_QPA_PLATFORM=offscreen PYTHONIOENCODING=utf-8 \
  .venv/Scripts/python.exe scripts/smoke_phase$n.py; rc=$?; \
  [ $rc -eq 0 ] || { echo "PHASE $n FAILED (exit $rc)"; break; }; done

# phase 8 is the OPT-IN offline integration smoke (NOT in the 1-7 gate): drives one real
# take through the mock-ComfyUI submit -> /history -> claim path. Run it when touching the
# local queue / comfy backend / mock_comfy (a real socket server + JobManager; ~a few seconds).
QT_QPA_PLATFORM=offscreen PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/smoke_phase8.py

# (re)build the starter project from the shipped-move manifest (idempotent;
# delete data/Fighter.animproj + data/Fighter.assets first for a clean rebuild)
PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/seed_configs.py

# live-drive the running GUI without full-PC control (see "Driving the app" below)
ANIMGEN_REMOTE=1 .venv/Scripts/python.exe app.py        # launch with the control server
python scripts/remote_cli.py snapshot                  # list drivable widgets
python scripts/remote_cli.py shot out.png              # screenshot the window
python scripts/remote_cli.py set --ref mainTabs --value Assets   # switch tab
```

Setup if `.venv` is missing: `python -m venv .venv` then
`.venv/Scripts/python.exe -m pip install -r requirements.txt`.

### Driving the app (agents: use this to live-test, don't ask for PC control)

**If you (an agent) need to interactively test the GUI — click things, switch tabs,
read on-screen state, take screenshots — use the built-in control server, NOT desktop
computer-use / full-PC-control.** It's the supported flow and scoped to AnimGen:

1. Launch with the server on: `ANIMGEN_REMOTE=1 .venv/Scripts/python.exe app.py`
   (background it; it logs `Remote control listening on http://127.0.0.1:<port>`,
   default 8765 via `ANIMGEN_REMOTE_PORT`).
2. Drive it with `scripts/remote_cli.py` (or `curl`): `snapshot` (DOM-like widget list),
   `shot <file>` (PNG screenshot via `QWidget.grab()`), `click`/`type`/`key`/`set`
   targeting a widget by `--ref` / `--object-name` / `--text`.
3. Read the PNG back to *see* the result; re-`snapshot` to confirm state.
4. Stop it by `taskkill //F //PID <pid>` for **that** instance's port (find it with
   `netstat -ano | grep :<port>` — never blanket-kill `python.exe`, other agents share it).

Still the rules: **a live hosted/local *take* spends money / GPU — explicit go-ahead only.**
Driving the UI (tabs, framing, dialogs) is free; only the Generate launch costs. The
cost-confirm gate still appears and must be driven, never bypassed. Headless `smoke_phase*`
remains the gate for logic; the control server is for *interactive* UI verification.
Full mechanism + invariants in **Hard-won rule #13**.

### Offline GPU-free harness (mock ComfyUI)

`scripts/mock_comfy.py` is the supported way to drive **real local batches with NO GPU**. It
stands up a fake ComfyUI that speaks just enough of the HTTP+WS protocol — `/system_stats`
with safe argv so `preflight()` passes, `/prompt`, `/history`, `/queue`, `/interrupt`, and a
hand-rolled `/ws` streaming `progress` + binary preview frames — for the **unmodified** app to
queue, render, and claim takes against it. Each fake render finishes in ~8s and serves a real
canned `.mp4` the app copies + extracts frames from (genuine CPU load). Use it for long offline
soak tests (does the app survive without the GPU? widget/memory growth — pair with the `applog`
heartbeat `max_widgets=` census, rule #18) and for fast iteration on the local-render / Queue-tab
UI without spending GPU time.

```bash
# keep the REAL ComfyUI down so 8188 is free; honors ANIMGEN_COMFY_DIR
PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/mock_comfy.py --delay 8 --jitter 3
PYTHONIOENCODING=utf-8 .venv/Scripts/python.exe scripts/mock_comfy.py --fail-rate 0.25
```

The same fake server also runs **in-process** for the opt-in headless integration smoke
`scripts/smoke_phase8.py` (card #76): `mock_comfy.make_server(0, ...)` binds the `Handler` to
an ephemeral port and `comfy_client.COMFY_URL` is monkeypatched at it (the phase-2 redirect
pattern), so one real take goes through the full `submit -> /history -> claim` path with no
GUI, no GPU, no spend - landing DONE (output claimed + written through to `takes.json`), and
with `fail_rate=1.0` landing FAILED + `interrupted=False`. It is NOT part of the always-run
1-7 gate (a real socket server + `JobManager` is heavier/timing-sensitive); run it explicitly.

then launch the app and fire **Generate batch…**. **`--fail-rate F`** (0..1) makes that fraction
of renders return a `status_str=="error"` `/history` entry (an `execution_error`, no outputs) so
the app records a **FAILED** take — the server stays **up**, so it reads as a genuine workflow
error (`interrupted=False`, not a crash), exercising crash-recovery's "up == not a crash"
discrimination (rule #12) and the FAILED-take / queue-continuation path offline. Because these are
*genuine* failures (not crash-*interrupted* takes), they do **not** feed the **Restart interrupted
takes** action (rule #17). It also does **not** simulate a server-death crash (that needs the real
ComfyUI lifecycle, since `restart_server` relaunches via `build_launch_command`). GPU-free, no
spend — but the cost-confirm gate (rule #1) still appears and must be driven.

## Architecture map

| Path | Role |
|---|---|
| `app.py` | entry point (adds repo root to `sys.path`; opens the last/seeded/new Project, shows MainWindow). Wires up `applog` diagnostics + `_force_software_rendering()` (Windows software-GL so a GPU TDR can't kill the UI — rule #15) before `QApplication` |
| `paths.py` | all paths + external-location config (see below); `DEFAULT_PROJECT`, `SCRATCH_DIR`, `APP_STATE` |
| `library.py` / `model_library.json` | model-roster loader (+ `aspect_ratios(model_id)`, `sync_model_capabilities` — writes the two refresh-derived capability flags back into the roster, atomic+lock-guarded) + the roster (authored IDs/costs/notes/`aspect_ratios`/`supports_end_frame`, plus auto-synced `supports_negative_prompt`/`supports_camera_fixed`; local `comfy_nodes.size_node`) |
| `store/project.py` `store/models.py` | file-based **Project** document (shots / takes / jobs) + dataclasses (`Shot`/`Take`/`Job`). Hybrid persistence: shot edits buffer (`dirty`, saved on `save()`); takes write through to `<assets>/takes.json`. Keyframe **assets** (`list_assets`/`import_asset`/`remove_asset` — image files flat in `.assets/`; per-asset **background metadata** in an `assets_meta.json` sidecar + transparent references under `.assets/.originals/` via `asset_meta`/`set_asset_meta`/`store_transparent_ref`/`transparent_ref`/`clear_asset_meta` — keyed by asset filename, read on demand, carried by `save_as` and excluded from `list_assets`; backs the Replace-background reuse path, rule #22) + a load-time migration that flattens old `keyposes/<hash>/` baked files (`_migrate_flatten_keyposes`: re-points the shot to an imported copy of its source, **persists the re-point write-through (`_write_project_file`) BEFORE deleting the keyposes sources** so a Discard at the next save-prompt can't strand a half-applied, source-deleted migration — and so the freshly-loaded project stays clean, no phantom `*`; a failed persist keeps the sources and falls back to `dirty=True`). Carries an optional `ui_state` window-layout blob (open tabs; UI-owned, written only when non-empty — see the Project model section). Shots carry a `starred` flag (`set_shot_starred`) that — unlike other shot edits — **writes through** to a `<assets>/shot_stars.json` sidecar (`_write_shot_stars_file`/`_load_shot_stars`), so a star persists instantly with the same timing as a take's star, without flushing buffered shot edits or marking the project dirty. The star is no longer serialized into the `.animproj`; a legacy `.animproj` still carrying `starred:true` migrates into the sidecar on load (sidecar authoritative thereafter) — and a sidecar that is **present but unreadable** falls through to that same migration path (re-materialized from the in-memory legacy flags), because the next ordinary Save strips `starred` from the `.animproj`, so leaving a corrupt sidecar in place would silently lose those stars for good (card #55). A Take records `created` (queued) **and `started`** (stamped at the GENERATING transition in `jobs.GenerationJob.run`), so the Queue tab's "done in X" shows render duration (`started`→`completed`) not queue wait — additive field, `None` for pre-existing takes (falls back to `created`). `purge_takes(ids)` is a **hard delete** — drops takes from `takes.json` entirely (no bin, no restore; distinct from `soft_delete_take`'s move-to-bin) and best-effort unlinks each take's **managed** media (files under `.assets`; an external ref is left in place, gotcha #2), one write for the batch; backs the Edit-menu *Remove cancelled takes*. RLock-guarded; atomic JSON writes |
| `backends/replicate_client.py` | hosted generation (refactor of Fighter's `run_replicate.py`). `get_input_schema` **inlines enum `$ref`s** (`_resolve_enums`/`_follow_enum`/`_deref`): Replicate stores a property's allowed values as a `$ref`/`allOf`/`anyOf`/`oneOf` into `components.schemas`, not inline, so the resolver pulls each referenced `enum` (+ `type`) onto the property before returning — without this the editor never sees live options and silently falls back to the authored lists. `run_prediction`/`generate` take an `on_submit(pred_id)` callback (mirrors comfy's) that fires right after the create POST so the take records `backend_job_id` mid-render and becomes cancellable; `cancel_prediction(pred_id)` POSTs `/predictions/{id}/cancel` (best-effort, stops spend). **`get_prediction(pred_id)`** GETs `/predictions/{id}` (idempotent → retried, **NO spend — observe only**) and **`download_output(prediction, out_path)`** fetches a *succeeded* prediction's video (idempotent GET, same retry-with-backoff as the render path) — the pair backs hosted orphan reconciliation on load (card L5): reconcile a take a prior session left GENERATING without re-running/re-charging it. **`api_request` also retries bare transport errors (`URLError`/`TimeoutError`/`socket.timeout` — a connection reset / DNS blip / read timeout), folding them into the same 5xx/429 backoff loop, but ONLY for idempotent GETs (`_is_idempotent`: no request body and no explicit non-GET method) — a non-idempotent create/upload POST is NOT network-retried (a 504 may have committed the create, so a retry double-spends, finding M2) and wraps on the first blip; a GET wraps in `ReplicateError` (`_network_error_message`) only after exhausting all 8 attempts. The result download (`_download_result`) has the same retry-with-backoff since it's an idempotent GET, and reads the whole body into memory before writing so a truncated read never leaves a partial file (card H4)** |
| `backends/comfy_client.py` | local ComfyUI generation (node-role mapping); also server lifecycle/status/preflight: `launch_server` (tracks the Popen in `_server_proc`), `stop_work(prompt_id=None)` (interrupt + drop **just our** pending prompt via `POST /queue {delete:[id]}`, falling back to `{clear:True}` only when no id is known — targeting avoids nuking foreign prompts and avoids the take sitting GENERATING for the full 1h timeout with no `/history` entry, card L8; `jobs.request_stop`/`stop_and_requeue` pass `take.backend_job_id`), `stop_server` (terminate ours, else kill by port via `_pid_on_port`/`_kill_pid`), `server_status`, `monitor_snapshot`, `list_models`, `build_launch_command`, `preflight`, `launch_env`/`clear_gpu_cache`/`gpu_cache_size_mb` (videogen's CUDA kernel cache redirected into an isolated, capped `data/gpu_cache` via `CUDA_CACHE_PATH`/`CUDA_CACHE_MAXSIZE` instead of the global NVIDIA ComputeCache — wipe via the **Clear GPU cache** button or `scripts/clear_gpu_cache.py`; this is the CUDA *compute* cache, NOT the DirectX DXCache), `dynamic_vram_enabled`/`async_offload_enabled` (preflight refuses a server using *either* PCIe weight-streaming path — see rule #10); plus crash-recovery lifecycle: `wait_until_responsive` (poll `server_status` until the server answers), `restart_server` (stop -> `launch_server` -> wait, used after a mid-render crash), and `ensure_server` (launch + wait if the server is *down*, no-op if up — the cold-start path called once before a local render, distinct from the mid-render `restart_server`). During a render `submit()` opens a **best-effort progress WebSocket** (`/ws`) on a daemon thread and feeds per-step fractions to the UI; `progress_fraction()` (pure, headless-testable) maps `progress`/`progress_state` `value`/`max` → a 0..1 fraction. **Robustness bundle (Wave3 A, cards M3/M4/M8/L8/L9/L10, 2026-07-03):** `_api` catches `HTTPError` *separately* from `URLError` and reads the 4xx/5xx body — a `/prompt` validation 400 with `node_errors` (invalid workflow / missing model file) now surfaces its node-level detail (`_http_error_detail`) instead of the misleading "unreachable" message, and a `socket.timeout` read stall / truncated-body `JSONDecodeError` are wrapped as `ComfyError` too (were escaping); `_poll_until_done` tolerates a short run (`_POLL_MAX_CONSECUTIVE_FAILURES`=6) of consecutive `/history` poll failures with a backoff before treating one as fatal, so a transient HTTP stall (ComfyUI's thread blocked loading 14B weights) doesn't lose an hour of GPU work or get misread as a crash (a success resets the streak; the 1h `timeout_s` still bounds it, backoff included; deliberate trade-off: a REAL crash also gets the retries, so crash recovery sees the failure up to ~30s late); `copy_input_image` names the ComfyUI `input/` copy by **content hash** (`kp_<sha1>.<ext>`), not the source name — every local keypose used to be `start.png`/`end.png` deduped by name+byte-size, so two framings that compressed to the same size silently rendered the first one's image (card M8); `restart_server` swallows `subprocess.SubprocessError`/`OSError` (not just `ComfyError`) from the pre-restart `stop_server` so a transient `taskkill` `TimeoutExpired` stall doesn't abandon the whole local queue (card L9); `_claim_output` **raises** on an empty produced list (a `/history` entry with only unrecognized output keys) instead of returning a DONE take pointing at a file that was never written (card L10). Smoke-tested in `smoke_phase2` (`test_comfy_api_errors`, `test_poll_retry`, `test_claim_output_empty`, `test_stop_work_targets_prompt`, `test_restart_server` L9 case, `test_comfy_prepare` M8 content-hash names) |
| `backends/batch.py` | overnight **batch render** pure helpers (no Qt; dependency-injected, headless-testable): `plan_batch` (eligibility filter — unknown model / invalid aspect / no start frame skipped — + the `confirm_launch` item list, **N per eligible shot**, enqueued round-major via `queue_order`), `BatchRun` (in-memory tracker; done when every take is terminal — done/failed/cancelled, which also covers 3-strike abandon), `build_batch_report` (morning summary), `sleep_command` (OS suspend argv), `POWER_NONE`/`POWER_STOP_COMFY`/`POWER_SLEEP`. The Qt side (queueing, the single cost gate, drain reaction, power action) lives in `main_window.start_batch`/`_finalize_batch`/`_perform_power_action`; the dialog is `ui/batch_dialog.py` |
| `backends/restart.py` | **restart cancelled takes** pure planner (no Qt; headless-testable): `plan_restart(takes, ...)` splits cancelled takes into `restartable` (exact-replay-from-snapshot) vs `unrestartable` (`(take, reason)`) + the `confirm_launch` item list. A take is restartable iff its snapshot is new-format (`_has_framing` = both `canvas` and `crop` keys, added 2026-06-17), its model is still in the roster, and its start keyframe still exists; otherwise unrestartable with a reason (caller marks it FAILED). The Qt side (gate, in-place flip, mark-failed) lives in `main_window.restart_cancelled_takes`/`_restart_takes`/`_restart_in_place`/`_shot_from_snapshot` — see rule #17 |
| `backends/crash_recovery.py` | `run_with_crash_recovery` — wraps one local render with crash detection + auto-restart + 3-strike retry (pure / dependency-injected so it's headless-testable): a failure with ComfyUI **down** is a crash (restart the server, retry the same take in place), a failure with it **up** is a genuine workflow error (propagates, fails only that take); on the **final (`MAX_ATTEMPTS`-th) crash it tries one last `restart_server()` + probe before giving up** (card #61) — raises `QueueAbandoned` (caller pauses the local queue) only if that restart fails or the server stays unreachable, else re-raises so just that take fails and the queue keeps running. **Every `QueueAbandoned` MUST go through `_abandon`** (logs the reason, calls `on_abandon`, stamps `CRASH_INTERRUPTED_ATTR`); `run_with_crash_recovery` **asserts `max_attempts >= 1` up front** (Wave3 G / L21) so the loop can't be skipped into the trailing defensive `raise QueueAbandoned` that would bypass that contract. `format_elapsed` (pure) for the "failed in XmYs" note |
| `backends/jobs.py` | `JobManager` on QThreadPool; hosted parallel, local serialized; status signals; `cancel_pending`/`pending_count`; **`cancel_shot_takes(shot_id)`** (cancel just one shot's queued takes) + **`request_stop(take_id)`** (stop an in-flight GENERATING render — comfy `stop_work` / replicate `cancel_prediction`, best-effort; flags the take in `_stopping` so the worker's unwinding backend error records CANCELLED, not FAILED; **`is_stop_requested(take_id)`** lets the hosted runner's `on_submit` self-cancel a prediction whose create-POST returned only after the stop was requested — closing the window where `request_stop` skipped the cancel because `backend_job_id` wasn't recorded yet) + **`abandon_local(reason)`** (pause the local queue after repeated crashes — clears the local pool + cancels still-pending *comfyui* takes, hosted untouched, emits **`queue_abandoned`**) + **`pause_local`/`resume_local`/`is_local_paused`** + **`stop_and_requeue`** (pause/resume the local queue for a batch — rule #16; holds queued local takes as PENDING, keeps their runners in `_runners` for re-enqueue) + **`restart_take`** (re-enqueue a CANCELLED take being restarted in place — clears its stale `_cancelled`/`_stopping`/`_requeue` membership first so the worker doesn't bail, then `enqueue`s; rule #17); `set_project` to switch the active project. **On a project switch with work in flight, the MainWindow drops the batch, then calls `quiesce()` (rule #21)** — it cancels the OUTGOING project's PENDING takes (`interrupted=True`, so they're restartable via rule #17), prunes the stale `_cancelled`/`_stopping`/`_requeue` id sets by intersection (keeping the just-cancelled ids as the dequeue-race safety net and a live worker's stop/requeue flags), but **leaves the currently-GENERATING take running** (its `GenerationJob` captured the old `Project` instance, so its write-through keeps landing in the OLD `takes.json`) and **keeps that take's `_runners` entry**. `live_take_ids()` (= `set(self._runners)`) names the takes a live worker still owns; `has_in_flight_work()` is the pure predicate driving the switch prompt. Worker threads call `project.update_take` (write-through). **On a genuine terminal failure of a HOSTED take the worker fires a best-effort `replicate_client.cancel_prediction` to stop remote spend (follow-up H4):** `GenerationJob._cancel_remote_spend`, called only from the `else` (genuine-failure) branch — NOT the `_stopping`/`_requeue` branches — POSTs a cancel when `backend == "replicate"` AND the take recorded a `backend_job_id` (stamped mid-render by the runner's `on_submit`), because the H4 network retries mean a take that *does* fail terminally (poll retries exhausted / download error / unwind) after the create-POST returned a prediction id otherwise leaves that prediction running to completion at full cost with its output never claimed. It **re-fetches** the take (to read the id `on_submit` persisted, not a stale snapshot), does **not** change the take's terminal status (it stays FAILED — the cancel only stops the bleed, it's not a status change like the deliberate-stop CANCELLED path), skips a never-submitted take (no id) and the comfyui backend, and **swallows all transport errors** like `request_stop` does (a failed cancel must never abort the worker). This is cancel-to-stop-the-bleed, deliberately NOT the reconcile-then-claim (orphan-recovery) alternative that would salvage the output. **On a successful render the worker stamps `fps`/`frame_count` off the produced video via `extract.probe_media_fields` (card #80)** — no runner returns them, so without this a finished take keeps `fps=None` and `export`'s settings.txt prints `fps: None`; the orphan-recovery RECLAIM path (`main_window._execute_plans`) stamps them the same way since it sets `video_path` outside the worker. Emits **`progress_pct(take_id, fraction, label)`** (ephemeral, UI-only — never persisted) alongside the free-text `progress` signal; the runner callback is widened to `progress(line)` for milestones / `progress(frac=.., label=..)` for the step fraction. **Every signal emit inside `GenerationJob.run` MUST go through the guarded `_emit()` helper (card #48)** — a worker thread that emits after its `_JobSignals` C++ object was deleted (project/JobManager churn mid-render) raises `RuntimeError: Signal source has been deleted`, and since `run()` is a QRunnable override invoked from C++ that uncaught exception aborts the whole process (std::terminate, no Python traceback). `_emit` (shiboken6.isValid + try/except RuntimeError) degrades a dead source to a dropped signal; `run()` also wraps its whole body so nothing escapes the override (and still fires `done_cb` so the queue slot is freed). Don't add a raw `self.signals.x.emit()` |
| `pipeline/framing.py` | `normalize_keypose` (contract framer) + `canvas_size(aspect, local=)` (hosted: longest side 1254; local: ~410k-px budget snapped to /16) + `render_keyposes(shot, dir)` (keys each keyframe sprite and places it `{scale,cx,cy}` on the aspect canvas at **generation time**). `keyed_sprite(crop_to_content=True)` crops to the foreground bbox; placement/generation pass `crop_to_content=False` so the **full original frame** is keyed transparent and `scale` is relative to the **original image height**, not the cutout (two to-scale source frames at the same scale render at the same size) |
| `pipeline/bg_replace.py` | **chroma-key background replacement for assets** (pure / Qt-free, headless-testable — rule #22). Analytic **unmix** ported + generalized from Fighter's `unmixMagenta` (`src/render/assets.ts`): models `observed = a*fg + (1-a)*bg` and, from the per-pixel spill along the screen's colour axis, recovers a **soft alpha + despilled fg** (feathered edges, no coloured halo — far better than `framing._foreground`'s binary corner threshold). `SUPPORTED_CHROMA` (magenta/green/blue + cyan/yellow/red); `unmix_chroma` (generalized by the canonical chroma's hi/lo channel structure — 2-hi `spill=min(hi1,hi2)-lo`, 1-hi `spill=hi-max(lo1,lo2)`; `_FG_MAX`/`_BG_MIN` cutoffs match unmixMagenta); `sample_corner`/`nearest_chroma` (snap a corner sample to the nearest chroma, or None → AUTO); `key_to_transparent` (named chroma → unmix; **AUTO / unknown → falls back to the binary `framing._foreground` keyer** for a non-chroma flat corner); `composite_over` (flatten a transparent sprite onto a solid fill); `replace_background` (key → return both opaque + transparent); `has_transparency`. Smoke: `smoke_phase3.test_bg_replace` |
| `pipeline/extract.py` | frame extraction + thumbnails (PyAV); `video_info` (fps + frame count off a clip) and `probe_media_fields(video_path, fps=None, frame_count=None)` — best-effort: fills whichever of fps/frame_count is `None` by probing the video, leaves them `None` on a missing/unreadable file (never raises). Used to stamp a finished take's `fps`/`frame_count`, which no backend runner reports (card #80) |
| `pipeline/export.py` | `export_takes` → `<name>_<timestamp>/` frames + `settings.txt` |
| `pipeline/gif_export.py` | take → **animated GIF** (pure / Qt-free, headless-testable): `encode_gif(frames, out, fps, *, loop=0, max_side=None)` writes an animated GIF via Pillow (`save_all`, per-frame `duration` from fps, `loop=0`, `disposal=1` full-frame repaints); `take_to_gif(source, out, ...)` decodes a take's video with `extract.iter_frames` (PyAV → PIL) and delegates. Backs the take player's right-click *Save as GIF…* / *Copy GIF to clipboard* (rule #3) |
| `pipeline/takes_io.py` | bin / restore (only files under the project's `.assets/`; external refs left in place). **`move_to_bin` is per-move atomic (M13):** it flips `deleted=True` and writes each successful file move's new path through to the take AS IT HAPPENS (not one batched `update_take` at the end), so a transient AV/indexer lock on a *later* move (the documented Windows failure mode) leaves the record consistent with disk — the already-moved video keeps its `.bin` path and the take is flagged deleted, instead of the video sitting in `.bin` while the record still points at the vanished old path and is never marked deleted. `restore_from_bin` restores such a partial bin cleanly (it moves back only files actually under `.bin`, skipping ones that never moved) **and mirrors the same per-move write-through**, so a failed move-back can't strand an already-restored file's record either — a partial restore is simply retryable. The caller `TakesView.delete` wraps the per-take `move_to_bin` in `try/except OSError` so one take's failed move can't abort binning the rest of a multi-delete |
| `ui/main_window.py` | shot cards + global filters (model + two star filters: **Starred takes** = shots with ≥1 starred take, `starredFilter`; **Starred shots** = shots the user starred, `starredShotsFilter`) + Generate/Export + **Cancel pending** + a **Restart cancelled takes** action (`restart_cancelled_takes`; enabled when the project has ≥1 cancelled take — rule #17) and a right-aligned **Full set** total-price label (`_refresh_total_price`: sums `estimate_cost` over *all* shots, ignoring the view filters; unknown-rate shots tallied as `(+N unknown)`) (the queue actions **Pause batch** / **Cancel pending** / **Restart interrupted takes** are created here via `_build_queue_actions` but render in the **Queue** tab header, not the Shots strip; the Shots-tab control strip keeps the filters, Export view, Generate batch and the Full-set price); **File** menu project lifecycle (**New/Open/Save/Save As** + **New Shot**) with dirty-marker title (`*` when the project is untitled, has buffered edits, or any open shot tab has uncommitted edits — `_has_unsaved_changes`) + save-prompt (and, **before** that save-prompt, an **in-flight-render close warning** — card L5: `closeEvent` calls `_confirm_close_with_inflight_renders()`, which — if any take is GENERATING on **either** backend, per the pure `generating_takes`/`close_warning_text`, the hosted ones flagged as still-**billing** — shows a modal offering *Close anyway* / *Stop renders && close* (best-effort `jobs.request_stop` per take — **stops** spend/GPU, never creates any) / *Cancel* (aborts the close); returns True to proceed. No takes generating → no dialog. The pure decision split is smoke-tested in `smoke_phase2.test_close_warning`); an **Edit** menu whose first entry is **Remove cancelled takes** (`remove_cancelled_takes` → `project.purge_takes` over every cancelled take in the project, ignoring the view filters; confirms first, defaults to No; enabled only when ≥1 cancelled take exists, `_refresh_purge_cancelled_action` refreshed in `reload` **and on every queue status change** — `_on_status_changed`/`_after_job` call it so *Remove cancelled takes* enables live right after Cancel pending, not only on the next reload, L12); a **Settings** menu with a checkable **Update Replicate model data on startup** (persisted via `store/app_settings.py`; when on, `_maybe_refresh_schemas_on_startup` kicks off the Model Library tab's off-thread schema fetch at launch); **closable** tabbed central widget (Shots / Assets / Model Library / ComfyUI Status; reopen from **View**). Double-click a shot row (or **+ New Shot**) opens a shot tab; shot tabs tracked in `shot_tabs`. The open-tab layout (which fixed/shot/take tabs, order, active) is captured into `project.ui_state` on save (`_capture_tab_state`) and rebuilt on open (`_restore_tab_state`) — see the Project model section |
| `ui/comfy_monitor_window.py` | the **ComfyUI Status** tab: status/version, RAM+VRAM, queue, launch settings, installed models + **Launch ComfyUI**/Stop working/Shut down controls (the latter two emit `stop_intent` so MainWindow pauses an active batch first — rule #16); `start_monitoring`/`stop_monitoring` poll only while the tab is visible (off-thread `_MonitorPoller` + `_AsyncCall` for stop/shutdown, same closed-port-timeout reason) |
| `ui/shot_card.py` `ui/takes_view.py` | shot row (double-click opens its shot tab; Generate / Export; a **★/☆ star toggle** in the header (`star_btn`/`_refresh_star_btn`, emits `star_toggled`); **right-click context menu** — Edit / Generate / Duplicate / Star (Star/Unstar) / Delete, built in `_build_context_menu` so it's headless-testable without `exec()`) + inline takes folder grid. `takes_view` likewise builds its per-take right-click menu in `_build_context_menu(ids)` (no `exec()`); a **Restart take** entry appears when the selection holds a cancelled take **or a crash-interrupted FAILED take** (card #64) and emits `restart_requested` up to MainWindow (rule #17). A **Stop rendering** entry (UX1) appears when a `JobManager` is wired in (`self.jobs`) and the selection holds a **GENERATING** take, calling `TakesView.stop_rendering` → `jobs.request_stop` to halt spend/GPU in place (best-effort on both backends; the worker unwinds to CANCELLED) — the only per-take stop surface besides delete-to-bin's neutralize (H2). Each **take** thumbnail also carries a **clickable ★/☆ star badge** (top-left, painted + hit-tested by `_StarDelegate` via the pure `star_badge_rect`; a click toggles the take's star write-through, mirroring the shot-card star and the right-click "Toggle star" — the star shows as this badge, not prefixed into the tile label). `TakesView` takes an optional `jobs` (the `JobManager`, threaded through `ShotCard`/`ShotTab`): when given, it subscribes to `progress_pct` and shows a **generating take's live render %** in its tile label (`▶  NN%`, the same number the Queue tab reports), updated in place. Hosted takes expose no native % (the Queue shows a busy bar) so they stay `▶  generating`. Pure label helpers `progress_percent`/`take_tile_label` are smoke-tested in `smoke_phase4`. **A take's status signal refreshes incrementally, not by full reload (card #75):** `jobs.status_changed`/`finished` → `main_window._refresh_shot_for_take` → `ShotCard`/`ShotTab.update_take` → `TakesView.update_take(take_id)`, which updates just that take's `QStandardItem` (badge/%/star/thumbnail) in place instead of `load()`'s `model.clear()`+rebuild + every-thumbnail/strip re-decode — so a shot accumulating N takes during a batch no longer does O(N) item+icon+strip work (and twice, on the done+finished double-fire) per transition. It falls back to `load()` only when view membership actually changed (a not-yet-shown take, a deletion, a Favorites-filter boundary); a finished take gets a **single-take** strip decode (`_strip_pending`-deduped) rather than re-decoding the whole grid. `_icon_for` is QIcon-cached per take by a content signature (thumbnail path+mtime, else status placeholder). `load()` stays for the initial fill / shot switch and for the discrete `_refresh_shot` (queue/restart/delete) path; `reload()` still full-rebuilds all cards on discrete actions. **The same fan-out also reaches an open take-viewer tab (L6):** `_refresh_shot_for_take` calls `TakePlayerTab.refresh_status()` for `take_tabs.get(take_id)`, so a viewer opened on a still-generating take catches up when it finishes/fails/cancels — `refresh_status` re-runs `_load()` only if nothing has decoded yet (no-ops once `_frames`/`_loader` are set, since a produced video is immutable). **A star toggle (the clickable badge or right-click *Toggle star*) likewise routes through `update_take` per id, not `load()`** — `toggle_star` was the last hot path still doing a full `model.clear()`+rebuild + every-take PyAV strip re-decode (froze the UI for seconds on a many-take row); it falls back to `load()` only on the genuine membership cross (un-starring a shown take under the Favorites filter). Smoke-tested in `smoke_phase4.test_takes_view_incremental_update` + `test_take_star_toggle_incremental` |
| `ui/shot_tab.py` | the **shot tab**: full editor + the shot's takes grid + Save/Generate/Export. Tab title shows a trailing `*` while the editor has uncommitted edits (`is_dirty`/`dirty_changed`; cleared on `commit()`, suppressed during load). Per-model **Aspect** dropdown (turns red + blocks Generate if invalid for the model); a shot whose **model left the roster** gets the same treatment (card M9): `_select_model` keeps the stored id visible as a **disabled placeholder** combo entry (`(missing) <id>`, tracked in `_missing_model_idx`), `model_valid()` flags the combo red, `_generate` blocks with a warning, and `commit()` **round-trips the stored model_id verbatim** (never snaps to the first roster model) until the user actively picks a real model — which drops the placeholder (`_on_model_changed`). Smoke: `smoke_phase4.test_shot_tab_missing_model_flag` + `smoke_phase5.test_shot_tab_missing_model_commit_and_generate`; per-keyframe placement: left-click a keyframe to frame it, double-click to pick. **Prompt** subtab: **Load template** / **Save as template** buttons (backed by `store/prompt_library.py`; Load pops a picker of saved prefabs, Save stores the current prompt under a name) above the positive/negative boxes; the **Negative** box is greyed + disabled for models whose live schema has no `negative_prompt` field, its text replaced by a "does not support negative prompting" placeholder — the real text is **stashed** (`_neg_stash`) and restored when a supporting model is reselected, so it's never shown as a stale value nor silently lost (`_negative_supported`/`_refresh_negative_state`; all negative reads/writes route through `_negative_value`/`_set_negative`). Left editable when the schema's unfetched, since the backend drops an unsupported negative anyway |
| `ui/placement_widget.py` | the framing canvas: drag a keyed sprite to position + corner-handle scale on the magenta aspect canvas, plus an **editable readout panel** (X/Y px, W/H px, W%/H% spin boxes) for precise numeric entry — all linked views of the placement; placement stored normalized `{scale,cx,cy}` |
| `ui/asset_picker.py` | the visual keyframe picker dialog (thumbnail grid + Import) |
| `ui/assets_view.py` | the **Assets** tab: drag-drop / Import keyframe images into `.assets/`; thumbnail grid + delete; a right-click **Replace background…** (rule #22) that keys a source chroma screen out and composites onto a chosen fill (dialog `ui/bg_replace_dialog.py` — source prefilled via `bg_replace.nearest_chroma`, target fill default magenta; `_build_context_menu` is `.exec()`-free for headless tests). Import forces a background composite on a **transparent** asset (`_prepare_imported_asset`: video models can't take alpha), storing the transparent original as the asset's reusable reference. Both flows go through `Project.store_transparent_ref` so a later re-fill reuses the clean transparent sprite. Smoke: `smoke_phase4.test_replace_background_ui` + `test_transparent_import_forces_bg` |
| `ui/cost_confirm.py` | the launch gate (`confirm_launch(items: list)` — takes a **batch**, shown as one summary; the overnight batch uses this to confirm the whole run once) |
| `ui/batch_dialog.py` | the **Generate batch…** dialog (Shots-tab control strip): scope (all shots / current view), takes-per-shot, and the when-finished power action (nothing / stop ComfyUI / sleep PC). Thin Qt over `backends/batch.py` |
| `ui/model_library_window.py` | the **Model Library** tab: model roster + a **Refresh from Replicate** button (off-thread `_ReplicateRefresher`) that pulls every Replicate model's input schema into `store/schema_cache.py` AND derives + syncs its capability flags into `model_library.json` (`library.sync_model_capabilities`); a **Schema** column shows the cached field count and a **Capabilities** column shows the synced negative/fixed-camera flags. Pricing isn't API-exposed, so costs are left alone. **`_ReplicateRefresher` runs on a daemon thread and emits its `result`/`finished` signals through a guarded `_emit()` (shiboken6.isValid + try/except RuntimeError — the same card #48 pattern as `jobs.GenerationJob._emit`, here on the EXIT path): a fetch still walking the roster when the window/app tears down would otherwise emit after its own C++ QObject was deleted → `RuntimeError('Signal source has been deleted')` → exit-time SIGSEGV (card #78). `MainWindow.closeEvent` also calls `library_tab.stop_fetch()` (a cooperative `threading.Event` checked between models) so the thread stops issuing new fetches at close. Don't add a raw `self.result.emit(...)`** |
| `store/_doc_io.py` | shared JSON-store reader for the three app-global single-file stores below (`schema_cache` / `app_settings` / `prompt_library`). `read_doc(path)` makes the three-way persistence distinction explicit (M11): **absent** (`FileNotFoundError`) → `None` (caller uses seeds/defaults), **readable** → the parsed top-level `dict` (or `{}` if the root isn't an object), **present-but-unreadable/corrupt** (any other `OSError` — notably a transient Windows AV/indexer `PermissionError` — or JSON `ValueError`) → **raises `UnreadableStoreError`**. See rule #20 |
| `store/schema_cache.py` | persistent cache of Replicate input schemas (`data/schema_cache.json`, keyed by `replicate_model_id`); lock-guarded, atomic writes (reuses `store.project._atomic_write_json`). Populated by the Model Library tab; read by the shot editor for per-param enums/types **and to decide whether a model accepts a negative prompt**. Loader routes through `store._doc_io.read_doc` (rule #20): `put` reads `strict=True` (refuses to clobber an unreadable file — raises `UnreadableStoreError`, caught per-model by the Model Library fetch loop), the read-only accessors tolerate it (fall back to `{}`) |
| `store/app_settings.py` | app-global user preferences (`data/app_settings.json`; `get_bool`/`set_bool`). Own file (NOT `app_state.json`, which `main_window._remember_last` rewrites wholesale). Same lock + atomic-write discipline as `schema_cache`, same `store._doc_io.read_doc` loader (rule #20): `set_bool` reads `strict=True` (refuses to clobber an unreadable file — raises `UnreadableStoreError`), `get_bool` tolerates it (falls back to the registered/explicit default). First key `update_schemas_on_startup` (default off) — read by `MainWindow` to auto-refresh Replicate schemas at launch, toggled from the **Settings** menu |
| `store/prompt_library.py` | app-global library of reusable prompt prefabs (`data/prompt_templates.json`; entry = `{name, positive, negative}`, upsert-by-name). Same lock + atomic-write discipline as `schema_cache`; ships seed templates; read/written by the shot tab's Prompt subtab template combo. `_load_list` routes through `store._doc_io.read_doc` (rule #20): `save`/`delete` load `strict=True` (an unreadable file raises `UnreadableStoreError` — must NOT persist 'seeds +/- one entry' and discard every user template), the read-only accessors tolerate it (fall back to seeds) |
| `remote/` | opt-in localhost control server so an external agent (Claude) can drive the live GUI like a web page — `server.py` (`RemoteControlServer`: `ThreadingHTTPServer` on 127.0.0.1, endpoints `/health` `/snapshot` `/screenshot` `/click` `/type` `/key` `/set`), `bridge.py` (`GuiBridge`: marshals each widget touch onto the GUI thread via a posted `QEvent`, so it never races the event loop and still works while a modal is open), `snapshot.py` (pure, headless-testable: `build_snapshot`/`resolve_target` + action primitives `do_click`/`do_type`/`do_key`/`do_set`/`grab_png`). Off unless `ANIMGEN_REMOTE` is truthy; `MainWindow._maybe_start_remote` starts it, `closeEvent` stops it |
| `scripts/` | `seed_configs.py` (writes `Fighter.animproj`, imports keyframes as assets) + `smoke_phase*.py` (`smoke_phase1-7` = the always-run gate; **`smoke_phase8.py`** = the opt-in offline mock-ComfyUI integration smoke driving a real take end-to-end via `mock_comfy.make_server`, card #76) + `remote_cli.py` (stdlib client for the `remote/` control server) + `launch_comfyui.py`/`.bat` (local backend, `--disable-dynamic-vram`; both set the isolated CUDA kernel cache via `comfy_client.launch_env()`) + **`clear_gpu_cache.py`** (wipe videogen's isolated CUDA kernel cache in `data/gpu_cache`; `--all` also clears the global pre-isolation NVIDIA ComputeCache — the CUDA compute cache, not the DirectX DXCache) + **`mock_comfy.py`** (the supported **offline GPU-free** fake ComfyUI — drive real local batches with no GPU; see "Offline GPU-free harness" under Run / test / seed). `_`-prefixed scripts are dev/diagnostic scratch (the rule #18 crash hunt: `_app_watch.py`/`_crash_watch.py`/`_widget_census.py`/…) |
| `data/` | runtime (gitignored): `*.animproj` project files (default `Fighter.animproj`) + their sidecar `<name>.assets/` (flat keyframe images + `takes/`, `thumbs/`, `.bin/`); plus `exports/`, `_scratch/` (untitled-project assets), `gpu_cache/` (videogen's isolated CUDA kernel cache, created at ComfyUI launch — see `comfy_client.launch_env`), `app_state.json` (last opened) |
| `workflows/` | bundled ComfyUI templates for the local backend |

## Project model (file-based, 2026-06-16)

- A project is a `Foo.animproj` JSON file (`{format, version, name, shots:[...]}`,
  authoring data only — plus an optional `ui_state` window-layout blob, see below) + a
  sidecar `Foo.assets/` folder beside it holding `takes.json` (take metadata),
  `shot_stars.json` (write-through shot stars), the flat keyframe **asset** images, and
  managed media (`takes/`, `thumbs/`, `.bin/`).
- **Open-tab layout (`ui_state`, 2026-06-18):** the `.animproj` doc carries an optional
  `ui_state = {"tabs": [...], "active": int}` recording which tabs were open (and their
  order) so reopening a project restores its layout (`active` is the index into the `tabs`
  descriptor list — not a raw tab position — so it survives a later tab being skipped on
  restore, and the active tab is re-selected by identity). Each tab descriptor is `{"kind":
  "fixed", "key": <title>}` (a closable fixed tab — Shots/Queue/Assets/Model Library/
  ComfyUI Status), `{"kind": "shot", "id": <shot_id>}`, or `{"kind": "take", "id":
  <take_id>}`. It's **UI-owned window metadata, not authoring data**: `Project.ui_state`
  is a plain dict the MainWindow fills in, it does **not** set `dirty`, and it's
  **captured at save time** (`_capture_tab_state` in `save_project`/`save_project_as`,
  right after `_commit_open_shot_tabs`) and **restored on open** (`_restore_tab_state` in
  `__init__` + `_switch_project`, after `reload()`). Additive/back-compatible: omitted
  from the doc when empty; a missing key (older/seeded files) falls back to the default
  full fixed-tab set. Restore reopens shot/take tabs by id via `open_shot`/`open_take`,
  which silently skip an id whose shot/take was since deleted. A pure tab rearrange on an
  otherwise-clean project is NOT an unsaved edit and won't arm the save-prompt. **It IS,
  however, persisted at window close (card #50):** `closeEvent` → `_persist_layout_on_close`
  records the layout even on a no-save close, but **only on the genuinely-clean path** —
  titled project, and **no unsaved authoring edits** (`_has_unsaved_edits` checked *before*
  `_maybe_save_changes`). It's skipped on Discard (writing would serialize the just-discarded
  in-memory shots back to disk) and on untitled (nowhere to write without a Save-As prompt),
  and it's gated on the layout *actually differing* from disk — `_compute_tab_state()` vs the
  effective on-disk state (`project.ui_state`, or `_default_tab_state()` when empty) — so an
  unchanged close never touches the `.animproj` mtime. The write goes through
  `Project.persist_ui_state()`, which rewrites **only the `.animproj`** (not `takes.json`) and
  does **not** clear `dirty`, keeping it out of the authoring save contract. Smoke-tested in
  `smoke_phase5.test_tab_state_persistence` + `test_tab_state_persists_on_close`.
- **Assets & framing:** keyframe images live flat in the `.assets/` root (folder-scanned).
  Drag images into the **Assets** tab (or Import) to `import_asset` them (copied in,
  originals untouched). A shot's `start_frame`/`end_frame` point at assets; `shot.crop` is
  `{aspect, start:{scale,cx,cy}, end:{...}}`. The canvas **aspect** (a per-model dropdown)
  drives the canvas size (hosted: longest side 1254; local: a ~410k-px budget snapped to
  /16, written into the Wan workflow via `comfy_nodes.size_node` so wide/tall aspects
  render wide/tall). Each keyframe sprite is keyed (whole frame, transparent background) +
  drag/scale-placed on that canvas at generation time; `scale` is the **original image
  height** as a fraction of the canvas (not the cutout), so two source frames drawn to-scale
  with each other render at the same size when given the same scale. No baked keypose files /
  no `keyposes/<hash>/` folders. **Migration note (2026-06-17):** `scale` switched from
  cutout-relative to original-relative with no data migration — the stored number is
  reinterpreted, so shots authored before this change render the character a bit smaller
  (original frame height ≥ cutout height) and may need re-framing. Existing takes are
  unaffected (their `settings_snapshot` framing is frozen); the seeder writes no custom crop,
  so seeded shots only pick up the new default semantics.
- **Hybrid persistence:** authoring edits (add/rename/delete shots, prompts, framing)
  buffer in memory and set `dirty` (title shows `*`, prompt before discarding); a
  **completed Take auto-persists immediately** to `takes.json`. The split (shots in the
  `.animproj`, takes in `takes.json`) is what lets a finished render persist without
  flushing buffered shot edits. **Shot stars are the one authoring field that also writes
  through** (to `shot_stars.json`), so star/unstar — of a shot *or* a take — persists
  instantly without a Save and without marking the project dirty. Note shot-tab editor edits set the tab's own dirty flag
  *before* they're committed to the buffer, so an open-but-unsaved shot tab shows `*` on
  its tab and contributes to the project title `*` even while `project.dirty` is still False.
- **Deleting a shot is a BUFFERED authoring edit that does NOT destroy its takes early
  (2026-07-02 review finding H1, fixed 2026-07-03):** `delete_shot` removes the shot
  (buffered, `dirty=True`, discardable) and moves its takes OUT of the live view/queue into a
  `Project._pending_take_purge` buffer, but writes **nothing** to disk. `_write_takes_file`
  serializes `_pending_take_purge` MERGED with the live `_takes` (the two dicts are disjoint
  by construction), so a concurrent take write-through (a sibling shot finishing mid-batch)
  still keeps the deleted shot's takes on disk. `save()` commits the purge **atomically**: it
  clears the buffer and writes `takes.json` in one lock scope, and **restores the buffer if
  the write fails** — otherwise the purge would be committed in memory while disk still held
  the takes, recreating the half-state this buffer exists to prevent. `update_take` also
  reaches held takes, so a worker unwinding a stopped render after its shot was
  deleted-but-not-saved still records its terminal status (a Discard then restores the take
  as CANCELLED, not a stale GENERATING). `_remap_paths` covers the held takes too — they can
  still be serialized after a failed `save_as` rollback, so their paths must track
  `assets_dir`. Net: delete a shot then **Discard** (or close unsaved) and reload restores
  BOTH the shot (from the untouched `.animproj`) and its takes (from `takes.json`); Save
  (or Save-As — both commit all buffered authoring edits) drops them for good. **UI-side, `MainWindow.delete_shot` also `_close_take_tabs` for the shot's takes (M10)** — mirroring `remove_cancelled_takes` — so a deleted shot leaves no dangling take-viewer tab (which would otherwise be captured into `ui_state` as a dead descriptor). Previously
  `delete_shot` immediately rewrote `takes.json` with the takes purged, so a Discard
  resurrected the shot with its takes gone forever. Smoke-tested in
  `smoke_phase5.test_delete_shot_discard_preserves_takes` (discard restores; a
  surviving-shot write-through preserves; a held take's update routes; a failed save
  restores the buffer; save drops for good).
- **Load robustness (Wave3 B, 2026-07-03):** a project must open even with a damaged
  `takes.json`. A **corrupt/unreadable `takes.json`** (L2) degrades to zero takes: `load`
  warns via `logging.getLogger("animgen.store.project")`, moves the bad file aside to
  `takes.json.corrupt.<id>.bak` (so the first write-through can't clobber whatever might be
  manually recoverable), and opens with the shots intact. A **take whose `shot_id` matches no
  shot** (L3) is NOT dropped — it's held in a dedicated `_orphan_takes` buffer that
  `_write_takes_file` serializes alongside `_takes`/`_pending_take_purge` (all three DISJOINT
  by uuid4 id) but which — **unlike `_pending_take_purge` — is never cleared by `save()`**, so
  a transiently-missing shot's take can't be permanently erased by a write-through; `_remap_paths`
  covers it too. `app._resolve_project` **logs** its fall-throughs (L2) instead of the old silent
  `except: pass`. `update_shot`/`update_take` **filter kwargs against `dataclasses.fields()`**
  (`_SHOT_FIELDS`/`_TAKE_FIELDS`, L4) so a stray key can't be persisted and then `TypeError`
  `Shot(**d)`/`Take(**d)` on the next load. `list_takes`/`list_shots`/`used_model_ids` **snapshot
  the dict under the RLock** before iterating (M12) so a concurrent GUI-thread mutation can't
  `RuntimeError: dictionary changed size during iteration` on the crashing worker's abandon path.
  `_atomic_write_json` **finally-unlinks its tmp** on every failure (L19), and `import_asset`
  **rejects a non-image source** (raises `ValueError` — `list_assets` would never surface it).
  Smoke-tested in `smoke_phase5` (`test_load_corrupt_takes_json_degrades`,
  `test_load_orphan_takes_preserved`, `test_update_filters_stray_kwargs`,
  `test_list_reads_snapshot_under_lock`, `test_atomic_write_no_tmp_leak_and_import_rejects_nonimage`).
- **Paths:** managed media + assets serialize **relative to `assets_dir`**; external
  references (seeded `../Fighter/out/*.gif`/`.mp4` takes) stay **absolute**. Untitled
  projects keep assets in `data/_scratch/<id>/` until the first **Save As**, which
  relocates them next to the chosen file. **`save_as` is atomic against a failed document
  write:** it moves scratch (untitled) / copies assets (saved) + remaps in-memory paths +
  swaps identity (`path`/`name`/`_assets_dir`) and only commits once `save()` succeeds; if
  the write raises (e.g. `_atomic_write_json` exhausts its Windows AV/indexer retries) it
  rolls everything back — identity restored, remap reversed, the moved scratch moved back
  (so untitled work is never lost), the copy/partial `.animproj` dropped. A Save-As **over
  an occupied target** moves that neighbour's existing `.assets` sidecar **and its
  `.animproj`** *aside* (each to a `.bak`, not `rmtree`) and restores both on failure, so a
  failed overwrite leaves both this project and the neighbour exactly as they were. Displacing
  the doc too is what closes the M1 window: `save()` writes the `.animproj` first, then
  `takes.json`, so a `takes.json` failure after the doc write used to roll back identity +
  sidecar but leave OUR document at the target — the neighbour ended up with this project's
  shots document paired with its own restored sidecar. Smoke-tested in
  `smoke_phase5.test_save_as_rollback_on_write_failure` +
  `test_save_as_over_neighbour_preserves_doc`.
- **Generate** saves the project first (untitled → Save As prompt) so a take never
  references an unsaved shot.

## External wiring (overridable env vars)

- `ANIMGEN_FIGHTER_ROOT` (code default `../Fighter`) — keypose assets + the seed manifest.
  On this machine the source project is `../Fighterproto` and its manifest/assets sit under
  `sprite-lab/`, so point it at `C:/Programming/Fighterproto/sprite-lab` to seed / run phase 6.
- `ANIMGEN_COMFY_DIR` (default `../comfyui`) — local ComfyUI (input/output dirs).
- **`REPLICATE_TOKEN`** — read from the environment, then a repo-local `.env`, then
  the source project's `.env`. The token is **never committed** (`.env` is gitignored).
- `ANIMGEN_REMOTE` (default off) — when truthy, start the localhost control server that
  lets Claude drive the GUI (see `remote/`). `ANIMGEN_REMOTE_PORT` (default 8765; 0 =
  ephemeral) sets its port. Localhost-only, no auth — a dev/automation aid, not for prod.
- `ANIMGEN_NO_WS_PROGRESS` (default off) — when truthy, disable the best-effort local-render
  progress WebSocket (`comfy_client._start_progress_ws`). Renders still complete via the
  `/history` poll (rule #11); you only lose the live % bar. It's both an escape hatch and a
  **bisection lever** for the 2026-06-18 native stack-overflow crash investigation (rule #18):
  run a batch with it off — if the crash stops, the WS is the culprit; if it still crashes, the
  WS is exonerated and the overflow is in Qt/C++ on the main thread.
- `CUDA_CACHE_PATH` / `CUDA_CACHE_MAXSIZE` — **set BY AnimGen** at every ComfyUI launch
  (`comfy_client.launch_env`, mirrored in `launch_comfyui.bat`), not read as config: they
  redirect videogen's CUDA JIT kernel cache into the isolated, gitignored `data/gpu_cache`
  (capped at 2 GiB) instead of the global `%APPDATA%/NVIDIA/ComputeCache`, so it's a single,
  identifiable, bounded, wipeable folder (**Clear GPU cache** button / `scripts/clear_gpu_cache.py`).
  A value already present in the environment is **respected** (`setdefault`), so you can override
  either. This is the CUDA *compute* cache; it has nothing to do with the DirectX **DXCache**
  (filled by desktop/browser/Electron apps — AnimGen's own UI runs software GL per rule #15 and
  writes neither).

## Hard-won rules / gotchas

1. **Cost-confirm gate before EVERY launch** (hosted or local). The dialog defaults to
   Cancel. Don't bypass it. Mirrors the source project's "ask before every generation".
2. **Additive — copy in, never move external originals.** Importing a keyframe asset
   COPIES it into `.assets/` (deliberate; the original is left untouched). Delete-to-bin
   only moves files under the project's `.assets/`; a take pointing at an external file
   (e.g. a seeded `../Fighter/out/` gif) is flagged deleted but left in place. Never
   relocate/delete anything outside the project. **Binning a non-terminal take neutralizes
   it in the queue first (H2, PR #92):** `TakesView.delete` cancels a PENDING take
   (`jobs.cancel_take`) / stops a GENERATING one (`jobs.request_stop`) before `move_to_bin`,
   so a binned take can't keep spending or stick PENDING. Belt-and-braces: the queue-wide
   sweeps (`cancel_pending`/`pause_local`/`abandon_local`) and orphan recovery
   (`recovery.comfy_orphans`) scan with `include_deleted=True`, and a binned orphan's
   RECLAIMed media lands in `.bin/<take_id>/`, not the live `takes/` dir (the take stays
   deleted throughout). `pending_count` deliberately stays `include_deleted=False` - a
   binned take shouldn't inflate the user-visible pending count now that bin-time
   neutralize exists. **`move_to_bin` is also per-move atomic (M13):** it flips `deleted`
   and writes each successful file move's new path through immediately (not one batched
   `update_take` at the end), so a mid-sequence AV/indexer lock on a later move leaves the
   record consistent with disk (moved files recorded + `deleted=True`), and `restore_from_bin`
   restores such a partial bin cleanly (it mirrors the same per-move write-through, so a
   partial restore is retryable too); `TakesView.delete` swallows a take's `OSError` so one
   failed move can't abort binning the rest of a multi-delete.
3. **Each take stores an immutable `settings_snapshot`** — frozen at launch
   (`main_window.generate_shot`). This is the whole point (the source project had no
   per-take metadata). Don't mutate it. It captures model/backend/replicate id/workflow,
   start+end frames, prompt+negative, the resolved `settings` dict, **and the framing**
   (`canvas` `[w,h]` + `crop` aspect/placement — added 2026-06-17 so re-framing a shot
   post-generation can't silently change a take's recorded canvas/aspect). `export.py`
   writes the snapshot verbatim into `settings.txt`, and the take viewer
   (`ui/take_player.py`) surfaces it on demand: a **⚙ Settings** button next to the frame
   timer and a right-click **Show generation settings** on the video both reveal a
   dockable panel (a floatable `QDockWidget` in an inner `QMainWindow`) rendered by the
   pure, headless-testable `format_generation_settings(take, shot=None)`. The same
   right-click menu also offers **Save as GIF…** (file dialog → `pipeline.gif_export.take_to_gif`)
   and **Copy GIF to clipboard** (encode to a stable temp `.gif` under
   `tempfile.gettempdir()/animgen_gif_clip/<take>.gif`, then a file-URL `QMimeData` →
   CF_HDROP, so paste carries the *animated* file into a chat/email/Explorer — user's call,
   file-only, not a static bitmap); both are gated on a playable source, encode off the GUI
   thread via `_GifExporter`, and are smoke-tested in `smoke_phase5` (`test_gif_export` +
   `test_take_player_gif_export`). **The render also
   reads FROM the snapshot, not the live Shot (card #53):** `_queue_take` feeds `_make_runner`
   a snapshot-derived synth Shot (`_shot_from_snapshot`, the same helper the restart path
   uses), so a shot edited+saved before the serialized worker (or a later batch round)
   dequeues can't make the take render a different prompt/framing/canvas than its own
   snapshot records. The worker-thread closures (`framing.render_keyposes` + both backends'
   `generate`) must keep reading off that synth Shot — never re-close over the live `shot`.
   `_shot_from_snapshot` deep-copies the snapshot's `crop`/`settings` into the synth so a
   reader can't mutate the frozen snapshot through a shared dict. **The pre-gate SAVE is what
   makes the snapshot coherent (card H3):** `generate_shot` and `start_batch` call
   `save_project()` (which `_commit_open_shot_tabs()` flushes every open shot-tab editor into
   the buffer, mutating the live Shot in place) BEFORE they read model/settings/est, show the
   cost gate, and freeze the snapshot — so the gate confirms exactly what renders (rule #1) and
   the snapshot can't mix pre-commit backend/replicate-id/settings with post-commit
   prompt/crop/frames. Keep the save FIRST; don't reintroduce a compute-then-save order. The
   ShotTab-Generate path already `commit()`s its own tab first (`shot_tab._generate`), but the
   card-Generate / batch paths must save to also flush OTHER open tabs.
4. **Smoke tests run headless** with `QT_QPA_PLATFORM=offscreen`; never call a modal's
   `.exec()` in a test (it blocks). Tests override `paths.SCRATCH_DIR` to a tempdir so
   untitled-project scratch stays out of `data/`. `build_summary` / pure functions are
   split out for exactly this reason. **Gate on the process EXIT CODE, not just the printed
   "PASS"** — a *teardown* segfault after PASS still exits 139 and is a real failure (card
   #78). Two known offscreen-teardown traps: (a) leaving `QMimeData` on
   `QApplication.clipboard()` at interpreter exit SIGSEGVs on the offscreen QPA (the
   in-process clipboard, not the app — real Windows hands the file to the OS clipboard), so a
   clipboard test must `clipboard().clear()` before returning; (b) a daemon thread still
   emitting a Qt signal during teardown crashes if its C++ source was deleted — guard the
   emit (`shiboken6.isValid` + try/except, card #48/#78). **The shared guard is
   `qt_guard.guarded_emit(obj, signal_name, *args)`** (repo-root module, Wave3 G): route
   EVERY daemon-thread / `QRunnable.run` emit through it — a raw `self.sig.emit(...)` after
   its C++ QObject is deleted raises `RuntimeError('Signal source has been deleted')` and, on
   a thread invoked from C++, aborts the whole process (std::terminate / exit-time SIGSEGV)
   with no traceback. Current sites: `jobs.GenerationJob._emit` and
   `model_library_window._ReplicateRefresher._emit` keep their own method (same body) for the
   hot per-take / per-model paths; `jobs.abandon_local`, `takes_view._StripLoader`,
   `take_player._FrameLoader`/`_GifExporter`, and `main_window._OrphanReconciler` call
   `guarded_emit` directly. Smoke: `smoke_phase5.test_guarded_emit_and_daemon_workers` +
   the two `test_*_survives_deleted_signals`.
5. **`model_library.json` is mostly authored, with two auto-synced capability flags.**
   IDs, costs, notes, aspect_ratios, and `supports_end_frame` are hand-authored
   (Replicate's API exposes **NO** pricing — costs are scraped from the web pricing page,
   so the refresh can't and doesn't touch them; `supports_end_frame` predates the sync and
   a roster invariant relies on it). The two **capability flags** `supports_negative_prompt`
   and `supports_camera_fixed` ARE auto-derived from the live input schema and written back
   into `model_library.json` by the **Model Library** tab's *Refresh from Replicate* button
   (`library.sync_model_capabilities`, derived via `replicate_client.derive_capabilities`)
   — don't hand-edit those two, a refresh overwrites them. They're a roster record shown in
   the Model Library tab's Capabilities column; the shot editor still reads negative-prompt
   support live from the schema cache, not from this flag. Per-param schemas are fetched
   live and cached to `data/schema_cache.json` (`store/schema_cache.py`, keyed by
   `replicate_model_id`), read from there by the shot editor — the editor no longer fetches
   per shot. `get_input_schema` **resolves enum `$ref`/`allOf`/`anyOf`/`oneOf` into inline
   `enum`s** at fetch time, so the cached schema carries live option lists and the shot
   editor reflects Replicate's current resolution/duration/mode values automatically; the
   authored `resolution_options`/`duration_range`/`mode_options` are a fallback for when the
   live fetch hasn't run or failed. The same refresh path (`start_schema_fetch`) backs both
   the *Refresh from Replicate* button and an opt-in launch-time refresh via **Settings →
   Update Replicate model data on startup** (default off; `store/app_settings.py`) — so a
   startup refresh also re-syncs the capability flags. Note: a refresh rewrites the file via
   `_atomic_write_json` (indent=2), so the roster is stored in that normalized format.
6. **Windows/MINGW:** use `python` (not `python3`); set `PYTHONIOENCODING=utf-8`.
   `rm -rf` is guarded — don't rely on it for cleanup. Pass Windows-style paths
   (`C:/...`) to `sys.path.insert`, not MINGW (`/c/...`) paths.
7. **Secrets:** never copy `.env` into the repo tree (it's destined for a public repo).
   The runtime token fallback exists precisely so we don't have to.
8. Pyright may flag `from store... / from ui...` imports as unresolved — false
   positives (the repo root is on `sys.path` at runtime; `pyrightconfig.json` sets the
   venv). Runtime is the source of truth; smoke tests gate it.
9. **Take persistence is write-through and runs off worker threads** — keep all project
   JSON writes serialized under the `RLock` and use unique temp names (see
   `store.project._atomic_write_json`). Two takes finishing at once will otherwise race
   `os.replace` on Windows (`WinError 32`); the atomic-write helper holds the lock across
   build+write and retries briefly for AV/indexer locks.
10. **Local backend MUST disable BOTH PCIe weight-streaming paths
    (`--disable-dynamic-vram --disable-async-offload`).** ComfyUI streams 14B weights
    RAM↔VRAM mid-kernel over PCIe, and on the 12GB card a single op can stall past Windows'
    2s GPU watchdog (TDR) → driver reset → server dies mid-job, no traceback (Fighter, a
    night of crashes 2026-06-14; AnimGen overnight-batch kill 2026-06-17; see
    `../Fighter/research/comfyui-gpu-watchdog-crash-and-aimdo.md`). There are **two
    independent** streaming engines and disabling one is not enough: **dynamic VRAM**
    (the `comfy-aimdo` engine, gated by `enables_dynamic_vram()`, off via
    `--disable-dynamic-vram`/`--highvram`/`--gpu-only`/`--novram`/`--cpu`) **and async
    weight offloading** (`--async-offload`, a *separate* path **default-on on Nvidia/AMD**,
    `NUM_STREAMS=2`, NOT covered by `--disable-dynamic-vram` — off only via
    `--disable-async-offload`/`--cpu`/`--async-offload 0`). The 2026-06-17 kill happened with
    aimdo correctly off but async offload still on ("Using async weight offloading with 2
    streams"). AnimGen doesn't start ComfyUI, so `comfy_client.preflight()` reads the launch
    `argv` (+ device type) from `/system_stats` and **refuses to submit a local job** if
    *either* path is active (`dynamic_vram_enabled()` / `async_offload_enabled()`; `/system_stats`
    exposes no direct aimdo field, so detection stays argv-derived). Start ComfyUI with both
    flags via the **Launch ComfyUI** button in the **ComfyUI Status** tab (detached, logs to
    `data/comfyui_server.log`) or `scripts/launch_comfyui.py`/`.bat` — `build_launch_command()`
    is the source of truth (`REQUIRED_FLAGS`); the `.bat` hardcodes the same flags to match.
    Escape hatch: `ANIMGEN_ALLOW_DYNAMIC_VRAM=1` (bypasses the whole guard).
    Note: probing a *down* localhost port costs a full socket timeout on this machine (SYNs
    to closed ports are dropped, not refused), so the **ComfyUI Status** tab polls on a
    daemon thread (`_MonitorPoller`, started only while that tab is visible) and never
    blocks the GUI thread on `server_status()`.
11. **Local-render progress comes over ComfyUI's WebSocket, best-effort.** ComfyUI exposes
    true per-step progress only on `/ws` (`progress` / `progress_state` messages with
    `value`/`max`) — there's no HTTP progress endpoint. `comfy_client.submit()` opens
    `ws://…/ws?clientId=…` on a daemon thread and translates each message into a 0..1
    fraction via `progress_fraction()` (pure → unit-tested in `smoke_phase2`), surfaced as a
    determinate **% bar** in the Queue tab (`ui/queue_view.py`) **and as a `▶ NN%` label on
    the generating take's tile** in its shot's takes grid (`ui/takes_view.py`, which subscribes
    to the same `progress_pct` signal when handed the `JobManager`). It is **non-fatal**: any WS
    failure is swallowed and the `/history` poll still drives the render to completion —
    and `/history` (not the last WS message) stays the authoritative *done* signal, because
    a documented `progress_state` tail keeps arriving ~20–30s after completion. Requires
    `websocket-client` (in `requirements.txt`). **Hosted (Replicate) exposes no native
    %** — progress lives only as free text in `logs` — so the Queue tab shows the
    elapsed-time line `run_prediction` already emits as **plain text**, not a percentage.
    (Card #72: the Queue's Progress column is now delegate-painted and draws a determinate
    bar ONLY on a still-rendering *local* take; a hosted running take, a queued take and a
    finished take are all plain text - no per-row widget. The old indeterminate *busy*
    QProgressBar is gone, since it was a per-row widget and part of the rule #18 pileup.)
12. **Local renders auto-recover from a ComfyUI crash; 3 strikes pauses the queue.** A 14B
    render can still occasionally trip the 2s GPU watchdog (TDR) even with
    `--disable-dynamic-vram`, killing the ComfyUI *process* mid-render. **First, though, the
    comfyui runner cold-starts ComfyUI if it isn't running at all** — `_make_runner` calls
    `comfy_client.ensure_server(progress_cb=...)` *before* the crash-recovery loop, so firing a
    local Generate with the server down launches it (with the safe flags via
    `build_launch_command`) as an honest "starting ComfyUI" step rather than letting the
    server-down failure get misread as a crash and burn a retry attempt. The local pool is
    serialized, so the first queued take starts the server and the rest find it up; a genuine
    start failure (install missing / port won't bind) raises straight out of the runner and
    fails just that take. The comfyui runner is then
    wrapped in `crash_recovery.run_with_crash_recovery` (`ui/main_window._make_runner`): the
    **crash signal is "the server is down at the moment the render failed"** (`server_status()`)
    — a failure with the server still *up* is a genuine workflow error and propagates, failing
    only that take. The "down" reading is **reconfirmed up to `CRASH_PROBES` (3) times**
    (`_looks_crashed`) before committing to a restart so a transient `/system_stats` blip on a
    still-alive server isn't misread as a crash; the *first* "up" is trusted immediately, so the
    common workflow-error path still probes exactly once (no slowdown), and on a genuinely down
    server each probe already eats a full socket timeout so the reconfirmation needs no sleep.
    On a crash it `restart_server()`s (which relaunches with the safe flags via
    `build_launch_command`, fixing the root cause) and retries the **same** take *in place*.
    `restart_server` waits `RESTART_SETTLE_S` (2s) after the kill so the OS releases `COMFY_PORT`
    before the relaunch rebinds it, and watches the relaunched process (`proc.poll()` via
    `wait_until_responsive(is_alive=...)`) so a bind loss / immediate exit fails fast instead of
    stalling the full `ready_timeout_s` (120s).
    Because the local pool is serialized, retrying in the blocked worker makes "requeue the
    rest" automatic — the other queued takes just wait behind it; nothing is re-enqueued. On the
    **final (`MAX_ATTEMPTS`-th, 3rd) crash the queue is NOT abandoned on attempt count alone**
    (card #61): a transient GPU drop can crash all three attempts yet still recover with one more
    restart, so the last strike first tries **one final `restart_server()` + responsiveness probe**
    (`_looks_crashed`). The queue is abandoned (`raise QueueAbandoned` -> `jobs.abandon_local()`
    cancels the remaining **local** pending takes, hosted untouched, `queue_abandoned` surfaces a
    "queue paused" warning) **only if that final restart raises or the server stays unreachable** —
    so a legitimately-broken GPU can't trigger a restart loop, but a recoverable one isn't condemned
    on count alone. If the final restart brings ComfyUI back, the render error is **re-raised so only
    *this* take fails** and the rest of the local queue keeps rendering. (That recovered-but-failed
    take is recorded `FAILED` with **`interrupted=True`** so the bulk *Restart interrupted takes*
    action picks it up like its `abandon_local`'d siblings — card #68: `crash_recovery` stamps the
    re-raised render error with `CRASH_INTERRUPTED_ATTR` and the worker's else branch reads it via
    `getattr`, distinguishing a crash-killed take from a genuine workflow error, which stays
    `interrupted=False`; the original error message is kept verbatim.) The **queue-abandon crash
    victim is flagged the same way** (card #71): the `QueueAbandoned` raised when the final restart
    fails or the server stays unreachable is itself stamped `CRASH_INTERRUPTED_ATTR`
    (`crash_recovery._abandon`), so the worker's else branch records the take that crashed
    `MAX_ATTEMPTS` times as `FAILED + interrupted=True` too, matching the still-PENDING siblings
    `abandon_local` cancels with the same flag (so the bulk *Restart interrupted takes* picks up the
    whole abandoned batch, victim included). The retry/abandon notes
    ("failed in XmYs, retrying (attempt n/3)", "attempting a final restart…", "recovered after a
    final restart…") flow through the normal `progress(line)` path, so they show on the take in the
    Queue tab and the main log.
    Each retry re-runs `preflight()`, so the dynamic-VRAM gate is never weakened. (Distinct from
    `backends/recovery.py`, which reconciles takes orphaned by an *app* restart on load.)
    **A deliberate user stop suppresses the auto-restart** (rule #16): `run_with_crash_recovery`
    takes a `should_abort` predicate (wired to `jobs.is_local_paused`); when the user has paused
    the local queue, a render failure is treated as the intended stop and re-raised verbatim
    (no restart, no abandon) instead of being misread as a crash — otherwise pausing/shutting
    down ComfyUI mid-batch would just get undone by the restart.
13. **Claude can drive the GUI over an opt-in localhost control server** (`remote/`), so a
    desktop-app change can be verified without full-PC-control / pixel-clicking. It's the
    same model as the Chrome MCP, scoped to AnimGen: `GET /snapshot` returns a DOM-like list
    of the visible widgets (`ref`/`class`/`name`/`text`/`rect`/`enabled`), `GET /screenshot`
    returns a PNG of the window via **`QWidget.grab()`** (Qt's own compositor — no OS
    screen-capture, works even occluded), and `POST /click|/type|/key|/set` drive a widget by
    `ref` / `objectName` / visible `text`. **`/type` separates the selector from the payload
    (Wave3 L1):** send `{keys: "...", ref?|object_name?|text?}` to type `keys` into the *selected*
    widget, or a bare `{text: "..."}` (no selector) to type into the *focused* widget (the
    documented "type into focus" path). `text` is a selector ONLY when `keys` is also present —
    so a bare `{text}` can no longer be mis-resolved onto a same-text button. CLI: `type --keys
    <s>` (with `--ref/--object-name/--text` selecting) or `type --text <s>` (types into focus);
    `type --ref X --text hello` still types `hello` into `X`. `/set` (Wave3 L16) also drives
    `QSpinBox`/`QDoubleSpinBox` (numeric `value`), fails honestly on a non-editable combo given
    an unknown value (400, not a silent `ok:true`), and 404s a negative `Class:ordinal` ref (no
    Python negative-index wrap-around). Two non-obvious invariants: **(a)** the HTTP server
    runs on a daemon thread but every widget touch is marshalled onto the GUI thread by
    `GuiBridge.call` (a posted `QEvent`); a modal runs a nested event loop so the calls still
    land while the **cost-confirm gate** is open — the gate is *driven*, never bypassed. The
    timeout↔execute race is settled with a **once-claim under a lock (Wave3 L15)**: whichever
    of {GUI thread about to run `fn`, caller timing out} takes the claim first wins, so a
    504-reported call can never also execute afterward (no double-click on retry); if the GUI
    thread claims just as the caller times out, the caller *waits* for the real result instead
    of raising a spurious 504. And `_dispatch` **never double-responds on a dead socket (Wave3
    L20)**: a `_send_json`/`_send_png` marks `_response_started`, so an exception raised AFTER
    a response began (a BrokenPipe mid-write) propagates for the base handler to close the
    connection rather than triggering a second `_send_json` on the same broken socket; only
    exceptions raised BEFORE any bytes went out map onto an error response (404/400/504/500).
    **(b)** It is **off by default** and **127.0.0.1-only, no auth** — enable per-launch with
    `ANIMGEN_REMOTE=1` (port via `ANIMGEN_REMOTE_PORT`, default 8765). Drive it with
    `scripts/remote_cli.py` or `curl`; pure helpers + a full round-trip are covered by
    `smoke_phase7`. Add an `objectName` to a control only when text/`Class:ordinal` targeting
    is ambiguous (a few exist: `mainTabs`, `modelFilter`, `starredFilter`, `starredShotsFilter`, `logDock`).
14. **Overnight batch render is one cost-confirm for the whole run, then unattended.**
    **Generate batch…** (Shots-tab control strip) queues every eligible shot × N takes after a
    **single** `confirm_launch(plan.items)` — this is how the per-launch cost gate (rule 1) is
    honored for an unattended run: the one dialog itemizes all N×shots and the full total, so no
    take fires without confirmation. Both backends (hosted parallel, local serialized as usual);
    each take reruns the random-seed roll in `_queue_take` so N takes vary. Takes are
    enqueued **round-major** (`batch.queue_order(plan.eligible, n)`): one take of every
    eligible shot per round, repeated N rounds, NOT all N takes of shot 1 before shot 2's
    first (shot-major) - so on the serialized local queue an early take of every shot lands
    before extra takes pile onto any one shot (card #51). The render side is
    already unattended-safe (crash recovery + 3-strike abandon, write-through takes). A `BatchRun`
    (in `main_window`, in-memory, **not persisted** — a mid-batch app restart falls back to ordinary
    orphan recovery) tracks the take-ids; `_on_status_changed` marks each terminal take and, once all
    drained, `_finalize_batch` writes a report to `data/exports/overnight_<ts>.txt` and runs the chosen
    **when-finished** power action: stop ComfyUI (frees the GPU) and optionally sleep the PC
    (`batch.sleep_command()`), both best-effort on a daemon thread. Pure logic (`plan_batch`,
    `BatchRun`, `build_batch_report`, `sleep_command`) is in `backends/batch.py`, smoke-tested in
    `smoke_phase2.test_batch`.
15. **AnimGen runs its own UI on software rendering so a GPU TDR can't kill it.** A driver
    reset (rule #10) is a kernel-level event that invalidates **every** GPU device context on
    the machine at once — it killed ComfyUI *and* AnimGen together (2026-06-17), so the rule-#12
    crash recovery never got to run (the orchestrator died too). `app._force_software_rendering()`
    runs **before `QApplication`** (Windows-only) and forces Qt to software OpenGL
    (`QT_OPENGL=software` + `AA_UseSoftwareOpenGL`) so the UI process holds **no GPU device
    context**. AnimGen is pure QtWidgets + **CPU (PyAV) video decode** (`ui/take_player.py`
    decodes to QImages/QPixmaps — no QtMultimedia/QtQuick/QOpenGL anywhere), so this changes
    only how its *own* window paints; the WAN render runs in ComfyUI/CUDA and is **bit-for-bit
    unaffected (zero quality impact)**. A TDR now kills only ComfyUI; AnimGen survives, sees the
    dropped render, and rule-#12 restarts+retries — overnight batches become resilient. Escape
    hatch `ANIMGEN_ALLOW_GPU_UI=1` keeps hardware GL. (Complementary to rule #10: #10 *prevents*
    the TDR, #15 *survives* it — both quality-neutral.)
16. **A running batch can be PAUSED/RESUMED, and a deliberate ComfyUI stop halts it instead of
    being auto-restarted.** Before this, stopping ComfyUI mid-batch did nothing: a *Shut down*
    killed the server, crash-recovery (rule #12) read the down server as a crash and relaunched
    it; a *Stop working* failed the current take and the serialized worker just moved to the
    next. The fix is one flag the queue and crash-recovery share: **`JobManager._local_paused`**
    (`is_local_paused()`), consulted by `run_with_crash_recovery`'s `should_abort` so a render
    failure while paused is the *intended* stop (re-raised, no restart). `pause_local(requeue_current=False)`
    sets the flag, `clear()`s the queued local runnables and returns the held take ids — left
    **PENDING, not cancelled** (so the batch can't finalize while paused → no when-done power
    action fires); the GENERATING take is left to finish, unless `requeue_current` (then
    `stop_and_requeue` interrupts it and resets it to PENDING so resume re-runs it). `resume_local(held)`
    clears the flag and re-enqueues each held take with its **original retained runner**
    (`JobManager._runners`, dropped only when a take goes terminal — kept across a requeue reset
    to PENDING) so there's no `settings_snapshot` drift. UI: a **Pause batch / Resume batch**
    toggle in the **Queue** tab header (enabled only while `self._batch` is active; the Pause
    dialog offers *pause after current* vs *halt current & re-add*), and the **ComfyUI Status**
    tab's *Stop working* / *Shut down* emit `stop_intent` → `MainWindow._pause_local_on_stop_intent`
    pauses an active batch first so the stop sticks. `held` + `paused` live on the in-memory
    `BatchRun`; `cancel_pending` clears the pause flag (aborting the whole queue). Scope: **local
    (ComfyUI) queue only** — hosted (Replicate) takes are a separate pool with no crash/restart
    issue and keep running. Pure logic is smoke-tested in `smoke_phase2` (`test_pause_resume_local`,
    `test_pause_requeue_current`, and crash_recovery case (g)).
    **The same `stop_intent` handler also covers a non-batch local queue (card #42):** a manual
    ComfyUI stop with single local takes in flight (queued *not* via *Generate batch…*) would
    otherwise be fought by crash-recovery exactly like the batch case (server down → read as a
    crash → relaunch + retry). With no batch active, `_pause_local_on_stop_intent` calls
    `jobs.pause_local()` to set the flag (so the in-flight take fails cleanly, no restart) and
    — since there is **no Resume UI** for single takes — `cancel_take`s each queued local take
    (leaving them held PENDING would either zombie the queue or re-launch the server via the
    runner's `ensure_server`). The pause is **transient**: `_on_status_changed` calls
    `jobs.clear_local_pause()` (clears the flag, re-enqueues nothing — distinct from
    `resume_local`) once `_local_work_in_flight()` reports the local queue has drained, so a
    later render recovers from a genuine crash normally and the flag can't stick True. Marked by
    `MainWindow._stop_paused_local` (reset by `cancel_pending` too). Smoke-tested in
    `smoke_phase2` (`test_clear_local_pause`, `test_stop_pauses_nonbatch_local`).
17. **Cancelled takes can be RESTARTED — exact-snapshot replay in place, else marked failed (card #49).**
    A cancelled take (esp. the batch of PENDING takes orphan recovery cancels after a mid-batch
    crash) carries its immutable `settings_snapshot` (rule #3), which — for takes made on/after
    2026-06-17 — records the framing (`canvas`+`crop`) alongside model/frames/prompt/settings/seed.
    So a restart rebuilds the runner straight from the snapshot (same seed, same framing) and re-runs
    the take **in place** (flip CANCELLED→PENDING, reset only its output/timing fields, re-enqueue via
    `jobs.restart_take`) — the snapshot is never mutated. `main_window._shot_from_snapshot` wraps the
    snapshot in a throwaway `Shot` fed to the existing `_make_runner` + `framing.render_keyposes`, so
    local restarts reuse the unchanged `ensure_server`/`preflight`/crash-recovery path (rules #10/#12).
    A take that **can't** be replayed exactly (its snapshot predates framing-in-snapshot, its model
    left the roster, or its start keyframe is gone) is **marked FAILED with a reason** — there is no
    fresh re-Generate/reroll fallback (deliberate, user's call 2026-06-18: "exact restart in place, if
    assets are no longer available then just set it to failed with a message"). The split (restartable
    vs unrestartable+reason) is the pure `backends/restart.plan_restart`. Two surfaces, both through the
    rule-#1 cost gate (`confirm_launch(plan.items)`, one summary): a project-wide **Restart interrupted
    takes** action in the **Queue** tab header (ignoring view filters, like Cancel pending) and a per-take **Restart
    take** entry in the takes-grid context menu (`takes_view._build_context_menu`, no `exec()`, bubbles
    `restart_requested` up). Cancelling the gate fails nothing; only the unrestartable takes are failed,
    and only after a confirmed (or no-spend) restart.
    **`Take.interrupted` flag (2026-06-18):** "cancelled" / "failed" conflated user intent with
    crash damage — takes the user *deliberately* cancelled, and genuine render *failures*, vs takes
    a crash / ComfyUI-or-app *death* cut short: orphan recovery's CANCEL (a queued take never
    submitted) **and its FAIL** (an in-flight render lost to the restart — `generating`→FAILED when
    ComfyUI is unreachable, card from PR #52), the 3-strike `abandon_local` (its still-PENDING
    siblings AND, via the stamped `QueueAbandoned`, the crash victim itself that exhausted the
    retries - card #71), **and a take whose
    in-flight render was lost to a GPU TDR that crash recovery recovered from on the final restart
    (card #68 — re-raised FAILED, stamped `CRASH_INTERRUPTED_ATTR`, read in `jobs.py`'s else
    branch)**. The
    `interrupted: bool` field on `Take` records the difference: the **crash/death paths set it
    True** (both recovery CANCEL and FAIL, abandon_local and its queue-abandon crash victim,
    recovered-crash FAIL), every **manual
    cancel AND every genuine render failure set it False** — set explicitly at each terminal site,
    so a take crash-cancelled
    → restarted → user-cancelled (or genuinely failed) doesn't keep a stale True; `_restart_in_place`
    clears it too, and marking a take unrestartable-FAILED clears it (drops it from the set so it
    isn't retried forever). The **bulk** "Restart interrupted takes" re-runs every take with
    `interrupted and status in (CANCELLED, FAILED)` — so a lost in-flight render is restarted
    alongside the cancelled queue (`plan_restart` accepts both statuses;
    `main_window._interrupted_take_count` gates the action's enabled state). The **per-take**
    "Restart take" restarts *any* cancelled take (an explicit user override) **and a
    crash-interrupted FAILED take** (card #64) — so a single lost in-flight render can be
    surgically re-run from its own context menu, not only via the bulk action; both the menu gate
    (`takes_view._build_context_menu`) and the handler (`main_window._restart_takes_by_ids`) use the
    `cancelled or (failed and interrupted)` predicate, so a deliberately-FAILED (non-interrupted)
    take is still not offered. Additive/
    back-compat: `_take_from_dict` **backfills** a legacy take's flag from its `error` against
    `_INTERRUPTED_REASON_MARKERS` (the exact orphan-recovery/abandon phrases, NOT a bare "restart"
    substring — so a "cannot restart: …" unrestartable mark is not misread) so a pre-existing
    crashed batch is recognised on load. Smoke-tested in `smoke_phase2` (`test_restart_plan`,
    `test_restart_take`, `test_restart_from_snapshot`, `test_interrupted_flag`).
    **Orphan-recovery seed matching refuses ambiguous fixed-seed matches (M5, 2026-07-03):**
    `backends/recovery.py` matches an orphaned local take to a `/history`/`/queue` entry by
    `backend_job_id` (authoritative) then by concrete `seed`. But a seed only *identifies* a
    take when it's unique within its shot — a **fixed-seed shot** (an authored, non-random seed;
    the random path rerolls per take in `_queue_take`) gives all N takes the SAME seed, so a bare
    seed match let a never-submitted PENDING orphan (no `backend_job_id`) RECLAIM a **sibling's**
    finished render (or REATTACH a sibling's live prompt) — the `claimed` set only dedupes among
    orphans, not against a non-orphan (already-DONE) sibling whose render that history belongs to.
    Fix: `recovery.ambiguous_seeds(project)` computes the `(shot_id, seed)` keys shared by ≥2 takes
    across the **whole** project (every status, `include_deleted` — the colliding sibling is often
    a non-orphan not in the orphan set), and `plan_comfy_recovery(orphans, history, queue,
    ambiguous)` (new optional 4th arg; `None` = no shared seed anywhere) has `_match_history`/
    `_match_queue` **skip the seed fallback** for an ambiguous take. `backend_job_id` matching is
    unaffected — a fixed-seed take that recorded its own prompt-id still matches. An ambiguous take
    with no prompt-id gets no match → FAIL (generating) / CANCEL (pending), both `interrupted=True`
    (via `main_window._execute_plans`), so it's restartable via this rule rather than misclaiming
    another take's output; the reason text notes the fixed-seed skip. `main_window._apply_recovery`
    passes `recovery.ambiguous_seeds(proj)`. Smoke-tested in `smoke_phase2.test_orphan_recovery`
    (fixed-seed sibling: PENDING→CANCEL / GENERATING→FAIL with no misattribution, prompt-id still
    RECLAIMs, unique seed still matches).
    **Hosted (Replicate) orphan reconciliation on load (card L5, 2026-07-03):** orphan recovery
    used to be **comfy-only** — a HOSTED take a prior session left GENERATING was never reconciled,
    so it kept **billing** on Replicate's servers and sat as a permanent, undismissable "running"
    row in the Queue. `recovery.replicate_orphans(project)` selects those (mirrors `comfy_orphans`:
    replicate-backed, `include_deleted`, generating-before-pending) and the pure
    `recovery.plan_replicate_recovery(orphans, statuses)` reconciles each against its prediction —
    `statuses = {take_id: replicate_client.get_prediction(backend_job_id) or None}`, fetched
    **off-thread** by `main_window._ReplicateReconciler` (an idempotent GET — it **OBSERVES, never
    re-runs or re-charges**, so reconciliation can **NEVER create spend**). Mapping: `succeeded` →
    RECLAIM (download the already-paid-for output via `replicate_client.download_output`, stamp
    fps/frame_count via `extract.probe_media_fields` — mirrors the comfy RECLAIM path, incl. a
    binned take's media going to `.bin/<id>/`, H2); `failed` → FAILED (**genuine render error,
    `interrupted=False`**); `canceled` → CANCELLED (`interrupted=True`); `starting`/`processing`/an
    unrecognized status/**a GENERATING take with no `backend_job_id`**/**network-down or poll-error
    (status `None`)** → FAILED + `interrupted=True`; and a **PENDING take that was never submitted**
    (no id, or unreachable) → CANCELLED + `interrupted=True` (mirrors the comfy never-submitted
    CANCEL). Each plan carries an **explicit `interrupted` flag** the planner sets (not re-derived
    in the executor), so the intent is unambiguous. **A `succeeded` prediction whose DOWNLOAD fails
    this session** (a Replicate blip) is **left GENERATING**, not FAILED — the render is already paid
    for, so `_execute_replicate_plans` defers it for **next launch's free-download retry** rather than
    marking it interrupted (which would push it into Restart-interrupted → a re-render that **re-bills**
    an output we already have). It's **resilient to Replicate being unreachable** — a raised poll →
    `None` → the take is cleared restartable, the load never crashes. Interrupted hosted takes feed the
    **same recovery banner / Restart interrupted takes** flow. Wired in `_recover_orphans` (kicks off
    BOTH the comfy and the hosted reconcilers, on `__init__` and project-switch), applied in
    `_apply_replicate_recovery` → `_execute_replicate_plans`. Smoke-tested in
    `smoke_phase2.test_hosted_orphan_recovery` (select + each status → action + interrupted flag, the
    paid-download-defer path, no spend — a stubbed client, the real Replicate API is never hit).
18. **The 2026-06-18 native stack-overflow crash is ROOT-CAUSED: a runaway
    `QWidgetPrivate::paintSiblingsRecursive`. Card #72 has since REMOVED the prime suspect's
    mechanism (the Queue's per-row widgets) - see "FIX LANDED" at the end of this rule.** The genuine
    crash was the **overnight run at 03:34 on 2026-06-18** (pid 42392), logged as `Windows fatal
    exception: stack overflow` in `animgen_faults.log`. It is a **native (C/C++) overflow on the
    GUI thread**, not Python: faulthandler dumped only shallow Python frames ("Current thread" =
    the main thread in `app.exec()`; the `_ws_progress_listener` recv chain is a *different*
    thread, printed first only by enumeration order, NOT the faulting frame). Now confirmed three
    ways: **(1)** WER **Event 1000** names faulting module **`Qt6Widgets.dll` 6.11.1.0**, exception
    **`0xC00000FD` (STATUS_STACK_OVERFLOW)**; **(2)** a full **minidump survived** (see below);
    **(3)** cracking that minidump with pure-Python `minidump` + `pefile` (no PDBs needed —
    `scripts/_dump_analyze.py` scans the faulting thread's stack, `scripts/_sym_nearest.py` maps
    hot RVAs to the nearest export) shows the faulting GUI thread (tid `0x9ef8`, matching
    faulthandler's "Current thread") with a **~1968 KiB stack — essentially the full ~2 MB
    main-thread limit, exhausted** — filled by **6913 copies of the same return address
    `Qt6Widgets.dll+0x62a15`** at a **288-byte stride** (6913 x 288 = ~1.99 MB = the whole stack),
    interleaved with Qt6Gui paint frames. `+0x62a15` sits +0x2e5 inside the nearest export
    **`QWidgetPrivate::paintSiblingsRecursive`** (the backingstore sibling-paint walk). So the
    crash is **unbounded / re-entrant recursion in Qt's sibling-paint path on the GUI thread** —
    and crucially it is **NOT bounded by AnimGen's widget count** (Biker has only 31 ShotCards;
    the takes grid and the Queue are delegate-painted `QListView`/`QTableView` with no per-item
    child widgets), so it is a true runaway cycle, not a "too many children" linear walk.
    **Trigger / what's RULED OUT (deeper hunt, 2026-06-18):** the WS thread is exonerated as the
    *faulting* frame (different thread). The earlier "minimized window" suspicion was WRONG — at
    the genuine 03:34 crash every heartbeat reads `minimized=False visible=True`, 1 shot tab, 183
    pending, RSS flat 342mb, dying 2s after a normal heartbeat (the `minimized=True` state was the
    *unrelated* 12:27 GPU event). The recursion is a **flat self-recursion** of
    `paintSiblingsRecursive` (no `drawWidget` frame between levels — confirmed by the per-module
    slot counts) and it skips hidden / non-intersecting siblings, so the dump demands **~6900
    VISIBLE, OVERLAPPING children under ONE parent**. The obvious churners were tested and
    **rejected** as that parent: the **Queue table** cell widgets (`QProgressBar`/`QPushButton`
    rebuilt each `refresh()`) do NOT leak under a real `app.exec()` loop — a manual-drain probe
    (`scripts/_leak_probe.py`) only "leaks" because `processEvents()` skips `DeferredDelete`; under
    a real loop (`scripts/_repro_loop.py`) the viewport child count *plateaus* (bounded by active
    rows), and table cells don't overlap anyway; the **takes grids** + **shot cards** are
    delegate-painted `QListView`/`QStandardItemModel` (no per-item child widgets; `load()` does
    `model.clear()`); `reload()` `deleteLater()`s old cards; the log is a `QPlainTextEdit` (text).
    A live census of the REAL Biker window (`scripts/_widget_census.py`) stays bounded (~649
    widgets, max ~101 children under any one parent) and doesn't grow under churn. So the
    accumulator is some **rare, conditional** path the offscreen runs don't reach (matching the
    "~1 in 14" rarity), NOT the hot per-take path. `ANIMGEN_NO_WS_PROGRESS=1` stays a bisection
    lever. **To NAME it on recurrence (instrumentation added 2026-06-18):** `applog._widget_census()`
    walks `QApplication.allWidgets()` on the GUI thread each **heartbeat** and logs
    `max_widgets=N(Class#objectName <ChildClassxN>)` — the direct analog of `max_pydepth` (GUI-thread
    only; `allWidgets()` isn't thread-safe so it's NOT in the watchdog daemon). On the next
    occurrence the heartbeat tail shows the offending container's child count climbing over the
    hours BEFORE the fatal repaint and names its class + dominant child type.
    **Minidump capture works, with one timing caveat:** `scripts/enable_crashdumps.py` writes the
    WER LocalDumps key `HKLM\...\LocalDumps\python.exe` (DumpFolder=`data/crashdumps`,
    DumpType=2 full, DumpCount=10). It was applied at 10:53 — *after* the 03:34 crash — so that
    dump went to WER's **default** folder `%LOCALAPPDATA%\CrashDumps\python.exe.42392.dmp`
    instead; it is preserved at `data/crashdumps/python.exe.42392.0334.stackoverflow.dmp`. Future
    crashes land in `data/crashdumps` directly. The rest of the instrumentation still stands: the
    **watchdog logs `max_pydepth`** (`applog._max_stack_depth`) — it stayed flat at 14, which is
    exactly what confirms the overflow is native, not Python. **Separately, the 12:27 'death' the
    same day was NOT this crash** — an nvlddmkm **GPU fault (System Event 153)** wedged ComfyUI
    mid-render and the python processes were terminated with **no** WER/minidump/faulthandler
    artifact (external kill, not a fault). Smoke: `smoke_phase2.test_ws_progress_diagnostics`.
    **FIX LANDED (card #72, 2026-06-18):** the earlier "exoneration" of the Queue cell widgets
    above was WRONG - it used a `processEvents()` probe (which skips `DeferredDelete`) at shallow
    depth. A GPU-free deep-queue soak (`scripts/mock_comfy.py`) then caught the real mechanism:
    driving a mass-cancel (`cancel_pending` / `abandon_local` emit `status_changed` PER take) at
    ~390 pending made the old `ui/queue_view.py` `QTableWidget.refresh()` rebuild EVERY row and
    reconstruct a `QProgressBar` per pending/generating row on EACH per-take signal, with no
    `DeferredDelete` flush between - a widget census hit **75,132 QProgressBars** (~390x the steady
    ~388), well past the ~6900 overlapping children that overflow `paintSiblingsRecursive`. The fix
    rewrote the Queue as a `QAbstractTableModel` + a **delegate-painted Progress column**
    (`QStyle.CE_ProgressBar`; a determinate bar only on a still-rendering *local* take, everything
    else plain text) with **ZERO per-row widgets** - so the child count is bounded regardless of
    queue depth and a mass-cancel can no longer construct any widgets. It also **coalesces** the
    status_changed / finished / failed signals through a 0-delay `QTimer` into ONE rebuild per
    event-loop turn (a completion no longer triggers ~3 rebuilds; a mass-cancel storm collapses to a
    single model reset), and makes the high-frequency progress / progress_pct ticks a granular
    single-row `dataChanged`. Per-take cancel of a queued take moved to the row's right-click menu
    (`_build_context_menu`, no `exec()`) — which also carries a **Stop rendering** entry for a
    GENERATING row (UX1: `_stop` → `jobs.request_stop`, the queue-side mirror of the takes-grid
    entry); the bulk *Cancel pending* button is unchanged. So the
    rule-#18 overflow's most likely trigger is removed at the source. Smoke:
    `smoke_phase4.test_queue_view` (child-widget count stays bounded vs queue depth; a progress tick
    touches one row; a per-take signal storm coalesces to a single rebuild).
    **Follow-on (card #74, 2026-06-18):** with zero per-row widgets the Queue can now show *every*
    finished take, not a capped tail — `queue_view.select_rows` dropped the 15-row `_RECENT_LIMIT`
    cap and orders the finished section by **completion time descending** (`completed`, falling back
    to `created`), newest on top, instead of the old slice-by-list-position. That fixes the stale-
    completions bug: a restarted take finishes at its original (earlier) list position, so list-order
    slicing left the freshly-finished result buried and the section frozen on old completions; ordering
    by completion surfaces it. Active rows still come first; `Clear finished` is how the user prunes the
    now-unbounded finished list. Smoke: `smoke_phase2.test_select_rows`.

19. **Triaging an "AnimGen died" report - there are THREE distinct death modes; do NOT
    assume it's the rule #18 crash.** The processes have died from at least three unrelated
    causes - classify by *artifact* before concluding anything. (This decision tree + checklist
    was built live during the **2026-06-19 00:54** death, which turned out to be Mode C.)

    **Mode A - native stack-overflow crash (rule #18).** Tells: a faulthandler dump in
    `data/animgen_faults.log` with the GUI thread deep in `QWidgetPrivate::paintSiblingsRecursive`;
    WER **Event 1000** naming `Qt6Widgets.dll`, exception `0xC00000FD` (STATUS_STACK_OVERFLOW); a
    **fresh minidump** in `data/crashdumps/` (WER LocalDumps is armed for `python.exe` via
    `scripts/enable_crashdumps.py`); and the heartbeat *just before* death showing `max_widgets`
    climbing into the thousands. Card #72 removed the prime trigger (the Queue's per-row widgets),
    so this should no longer fire - if it does, that's a regression.

    **Mode B - GPU TDR / nvlddmkm fault (rules #10/#15).** Tells: the System event log carries
    **Event 153 (nvlddmkm)** and/or **4101 (display driver stopped responding / recovered)** at the
    death time; ComfyUI's `data/comfyui_server.log` cuts off mid-render; and there is NO faulthandler
    dump / NO minidump (a TDR is an external kill, not a Python/Qt fault). Per rule #15 AnimGen's
    software-GL UI is meant to **survive** a TDR (only ComfyUI dies, then rule #12 restarts it) - so
    if *both* died at a TDR, suspect `ANIMGEN_ALLOW_GPU_UI=1` was set, or it isn't actually a TDR.
    (Recorded TDRs on this box: 2026-06-18 12:27 and 16:27.)

    **Mode C - external force-kill of `python.exe` (what happened 2026-06-19 00:54).** Tells: **both**
    `python.exe` processes (the AnimGen GUI **and** the ComfyUI server) vanish at the *same instant*;
    the heartbeat is **healthy to its very last line** (`max_widgets` bounded ~16, `max_pydepth` flat
    ~14, RSS flat ~760mb, mid-batch with `generating=1`); there is **no** faulthandler dump, **no new**
    minidump (despite LocalDumps being armed), **no** System Event 153/4101, **no** Kernel-Power event;
    and the machine stays **up** (no reboot). That exact combination means something *outside* the app
    called `TerminateProcess` on `python.exe` - overwhelmingly a blanket **`taskkill /F /IM python.exe`**
    (the image-name match kills *every* python at once, which is why the GUI and ComfyUI die together),
    most plausibly a cleanup step in *another* Claude Code agent session (worktree cleanup is supposed
    to kill by **PID**, never `/IM` - see the global "never blanket-kill python.exe" rule). **AnimGen
    never does this to itself:** `comfy_client._kill_pid` only ever runs `taskkill /F /T /PID <specific
    pid>`, and nothing else in the repo - including the `_`-prefixed diagnostic watchers, which only run
    `netstat`/`tasklist` - blanket-kills python. No stop/shutdown/abandon/power line precedes the death
    in `animgen.log` either, confirming it wasn't a self-inflicted batch-stop / power action.

    **Forensic checklist (classify any death with these - all read-only):**
    - `data/animgen.log` tail - the last heartbeat's `max_widgets` / `max_pydepth` / `rss`; the last
      timestamp == the death time; grep the tail for `stop|shutdown|abandon|power|sleep` to rule out a
      self-inflicted stop.
    - `data/animgen_faults.log` - a faulthandler dump => native crash (Mode A); none => external kill (B/C).
    - `data/comfyui_server.log` tail + mtime - did ComfyUI die at the same instant? (a clean mid-render
      cut with no traceback => external kill, not a ComfyUI error).
    - `data/crashdumps/` - a *new* `.dmp` => a real WER-caught crash; only the old
      `python.exe.42392.0334.stackoverflow.dmp` => NOT a crash this time.
    - `Get-WinEvent System` for **153 / 4101** (GPU) and **41 / 6008 / 109 / Kernel-Power** (power /
      reboot / sleep); `Get-WinEvent Application` Id **1000** (WER crash).
    - `tasklist //FI "IMAGENAME eq python.exe"` - is anything still alive?

    **Catching the Mode-C killer - process-creation auditing (enabled 2026-06-19).** *Audit Process
    Creation* (Security **Event 4688**) was turned on so the next external kill logs the
    `taskkill.exe`/`wmic` process **and its `Creator Process Name` (the parent == the actual culprit)**.
    Three gotchas, all hit while setting it up:
    1. **Reading the Security log needs admin or *Event Log Readers* membership.** The non-elevated
       Claude Code Bash shell **cannot** read it - `Get-WinEvent -LogName Security` comes back empty and
       `auditpol /get` fails with `0x00000522 "A required privilege is not held by the client"`. So run
       the post-mortem query in an **elevated** shell, or add `coami` to the *Event Log Readers* group
       (only takes effect on the next logon, since group membership is baked into the logon token).
    2. **Command-line capture is a SEPARATE setting** from the audit subcategory. Without
       `HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System\Audit\ProcessCreationIncludeCmdLine_Enabled = 1`
       (REG_DWORD, admin), the 4688 names `taskkill.exe` + its parent but **not** its `/IM python.exe`
       argument. As of 2026-06-19 the subcategory is on but this key is **not yet set** - enable it for
       the full picture.
    3. **Auditing only catches kills that SPAWN a process** - `taskkill.exe`, `wmic process delete` -
       which does cover the #1 suspect (an agent's Bash `taskkill /F /IM python.exe`). An **API-based**
       kill (PowerShell `Stop-Process`, Task Manager *End task*, a python `os.kill`) spawns nothing and
       leaves **no 4688** - so a textbook Mode-C death with *no* matching 4688 is itself the clue: it
       points to an in-process/API kill (Task Manager / `Stop-Process`), not a spawned `taskkill`.

    Post-death query (elevated): `Get-WinEvent -FilterHashtable @{LogName='Security';Id=4688;StartTime=(Get-Date).AddHours(-1)} | ? { $_.Message -match 'taskkill|wmic|Stop-Process' } | fl TimeCreated,Message`
    - the `Creator Process Name` line in the matching event names who did it.

20. **App-global store loaders distinguish ABSENT from PRESENT-BUT-UNREADABLE — a mutating op
    must NEVER clobber an unreadable file (M11, card Wave3 C).** The three single-file JSON
    stores (`store/schema_cache.py`, `store/app_settings.py`, `store/prompt_library.py`) share a
    reader, `store._doc_io.read_doc(path)`, that answers the three-way persistence question:
    **absent** (`FileNotFoundError`) → `None` (seeds/defaults are correct); **readable** → the
    parsed top-level `dict` (or `{}` if the JSON root isn't an object); **present but
    unreadable/corrupt** — any other `OSError` (notably a transient Windows AV/indexer
    `PermissionError`, the exact lock `store.project._atomic_write_json` retries around) or a JSON
    `ValueError` → **raises `UnreadableStoreError`**. A **0-byte file counts as unreadable, not
    absent** (it's most plausibly an interrupted/truncated write — don't overwrite it blind;
    deleting the file is the recovery). Previously each loader swallowed *any*
    `OSError` into "return the seed/empty set", so a mutating op (`prompt_library.save`/`delete`,
    `app_settings.set_bool`, `schema_cache.put`) reading that degraded set then wrote it back —
    silently discarding **every** user entry the locked file actually held. Now each private
    loader (`_load_list`/`_load_doc`) takes a `strict` flag: **mutating ops load `strict=True`**
    (the `UnreadableStoreError` propagates — the write is refused, disk untouched), **read-only
    accessors load `strict=False`** (tolerant — a degraded read falls back to seeds/defaults and
    writes nothing, so it's harmless). Callers: `schema_cache.put`'s only caller (the Model
    Library fetch loop) already wraps per-model in `try/except Exception`, so a refusal is reported
    and the loop continues; `app_settings.set_bool` (Settings-menu toggle lambda) and
    `prompt_library.save` (`shot_tab._save_template`) do **not** yet catch it, so on the rare
    transient lock the raise surfaces as an error rather than as data loss — acceptable and far
    better than the silent clobber (a follow-up could wrap those two GUI slots in a
    retry/toast). Smoke: `smoke_phase2.test_store_absent_vs_unreadable` (monkeypatches
    `builtins.open` to `PermissionError` the store path — the AV-lock analog — and proves
    save/delete/set_bool/put all raise + leave the file intact, while absence still yields seeds).

21. **Switching projects QUIESCES the outgoing queue; it does not abandon its in-flight render
    (M7, card Wave3 H).** `set_project` used to just swap `self.project`, leaving the old
    project's runnables in the pools and stale ids in `_cancelled`/`_stopping`/`_requeue`/`_runners`
    — so project A's takes kept rendering but `pending_count`/`cancel_pending`/`pause_local` saw
    only B (the user couldn't cancel or pause A's queue at all), and an A->B->A switch made
    `_recover_orphans` misclassify the still-rendering take as an orphan (a second monitor of the
    same prompt + two `Project` instances racing last-writer-wins on `takes.json`). The fix,
    entirely in `backends/jobs.py` (`quiesce`/`live_take_ids`/`has_in_flight_work`) +
    `ui/main_window._switch_project`:
    - **Drain-vs-cancel is a user prompt.** `_switch_project` calls
      `_confirm_switch_with_queued_work()` (a QMessageBox split into its own method so the
      decision path is driveable headlessly — tests monkeypatch it, never `.exec()`); it returns
      True only if nothing is in flight (`jobs.has_in_flight_work()`, the pure predicate) or the
      user chose *Switch anyway*. On abort `_switch_project` returns False and `new_project`/
      `open_project` bail with the CURRENT project untouched.
    - **`jobs.quiesce()` runs while `self.project`/`jobs.project` still point at the
      OUTGOING project** (but AFTER the batch drop — see below): it `clear()`s both pools, marks
      every still-PENDING take CANCELLED with `interrupted=True` (an app-driven switch, so it's
      **restartable via rule #17**, not a deliberate user cancel), and **prunes** the stale
      `_cancelled`/`_stopping`/`_requeue` id sets by INTERSECTION, not a wholesale clear: each
      just-cancelled id is first ADDED to `_cancelled` (the same dequeue-race safety net as
      `cancel_pending` — a runnable the pool handed to a worker between the scan and `clear()`
      must bail at its `tid in cancelled` check, not fire the backend), and an id still in
      `_runners` (a live GENERATING worker) KEEPS its `_stopping`/`_requeue` membership so a
      stop/halt requested just before the switch still records CANCELLED/PENDING, not FAILED.
      `quiesce` also resets the jobs-level `_local_paused` flag (like `cancel_pending`), so
      `_switch_project` only resets its own `_stop_paused_local`.
    - **The currently-GENERATING take is LEFT running.** Its `GenerationJob` captured the OLD
      `Project` instance at construction (verified: `GenerationJob.__init__` stores `self.project`),
      so its write-through keeps landing in the OLD project's `takes.json` and completes correctly
      after the switch — stopping it would waste the spend/GPU already committed. `quiesce` KEEPS
      that take's `_runners` entry (only the cancelled PENDING ids are popped); its own worker pops
      it via `_on_job_done` when it finishes.
    - **`live_take_ids()` (= `set(self._runners)`) is the orphan-recovery skip-set.**
      `recovery.comfy_orphans(project, skip=...)` excludes those ids, so on an A->B->A switch the
      take the original A worker still owns is NOT reconciled as an orphan (no double monitor, no
      write-through race). `_recover_orphans`/`_apply_recovery` pass `self.jobs.live_take_ids()`.
    - **Batch + transient-pause state is reset on switch — and the batch is dropped BEFORE
      `quiesce()` fires (review blocker).** quiesce's per-take CANCELLED emits run
      `_on_status_changed` synchronously on the GUI thread, so a still-set `self._batch` could
      drain to complete mid-switch and fire `_finalize_batch`'s power action (stop ComfyUI /
      sleep the PC) — the exact same ordering hazard `cancel_pending` already documents and
      avoids. `_switch_project` therefore nulls `self._batch` and `_stop_paused_local` first,
      then quiesces (which resets the jobs-level pause flag itself). A stale batch would
      otherwise also finalize with an empty morning report, its take ids resolving against the
      wrong document.
    Scope was `jobs.py` + the `main_window` switch path only. Smoke:
    `smoke_phase2.test_quiesce_on_switch` (pending cancelled+restartable, stale ids pruned while a
    live worker keeps its `_stopping` flag, the GENERATING take survives and completes,
    `live_take_ids` tracks it across the call), `test_switch_skips_live_orphans` (the skip-set
    excludes a live-worker take), and `test_switch_resets_batch_and_pause` (abort leaves the
    project intact; proceed drops the batch BEFORE quiesce so the power action provably never
    fires — asserted via a captured `_perform_power_action` — + lifts the pause, headless prompt).

22. **Assets carry an OPT-IN "Replace background" chroma-key, and a transparent import is
    force-composited (video models can't take alpha).** Two distinct keyers exist and serve
    different jobs — don't conflate them: (a) **generation-time** `framing.keyed_sprite` /
    `_foreground` keys a silhouette onto the magenta canvas for *placement* (a crude binary
    corner threshold; unchanged, still robust to any flat fill); (b) **asset-time**
    `pipeline/bg_replace.py` is a much better **analytic unmix** (soft alpha + despill, ported +
    generalized from Fighter's `unmixMagenta`) for cleaning a chroma-screened *source* into a
    flat, opaque, model-valid asset. The Assets-tab **Replace background…** (right-click) runs
    (b): a dialog picks a **source screen to key out** (prefilled by snapping the corner sample
    to the nearest `SUPPORTED_CHROMA`, editable, with an **AUTO** binary-fallback for a
    non-chroma flat corner) **and a separate target fill** (default magenta = the generation
    contract; a non-magenta fill still generates fine since gen re-keys the corner adaptively).
    It overwrites the asset **in place** (same path, so shots keep referencing it). **Import is
    still copy-as-is** (`import_asset` unchanged) EXCEPT a **transparent** asset is
    force-composited onto magenta at import (`assets_view._prepare_imported_asset` — no keying,
    just a flatten) because transparency is invalid model input and gen's
    `Image.open().convert("RGB")` would drop alpha unpredictably. **Both flows persist the clean
    transparent sprite** as the asset's reusable reference (`Project.store_transparent_ref` →
    `.assets/.originals/<name>.png` + `assets_meta.json`), so a later re-fill **reuses that
    transparent original** (`transparent_ref` → `composite_over`, recording only the new fill via
    `set_asset_meta`) instead of re-keying the background we just added — the reuse path must NOT
    call `key_to_transparent` (spied in the smoke test) and must NOT record a `source_chroma` it
    never applied. The dialog disables its source selector when reusing. The generalized unmix is magenta/green/blue-capable but the analytic assumption
    is "fg must not lean the screen colour" (documented in `unmix_chroma`), same constraint as
    the TS original. Generation-time keying was deliberately left alone (a follow-up could have
    `render_keyposes` prefer the stored soft-alpha `transparent_ref`, but that touches the
    snapshot/framing path — rule #3 — and is out of scope). Smoke:
    `smoke_phase3.test_bg_replace` (unmix soft alpha + AUTO fallback + transparency detect),
    `smoke_phase5.test_asset_meta` (ref store/read, survives Save As, remove clears),
    `smoke_phase4.test_replace_background_ui` (prefill + apply + reuse-not-rekey) +
    `test_transparent_import_forces_bg`.
