# VitalGuard — STATUS

*Last updated: 2026-12-13 (periodic check; see "Periodic check
2026-12-13" below). Public repo:
https://github.com/yierliu2023github/vitalguard (created and pushed
2026-11-25; local `main` tracks `origin/main`).*

## Phase 1 (host-side build): DONE

Everything that does not require the QNX SDP is built, compiling clean
under `gcc -std=c11 -Wall -Wextra` with **zero warnings**, and covered by
a test suite that was actually run (output below).

### What is built

- **Repo scaffold** — README.md (pitch, mermaid architecture, evidence
  table), Apache-2.0 LICENSE, .gitignore, docs/design.md (alarm
  philosophy, latency budget, QNX 8.0 mechanism mapping), qemu/ notes.
- **Signals** (`src/signals/`) — ECG with 7 rhythms (normal with
  respiratory sinus arrhythmia, tachy, brady, AFib, VTach, VFib,
  asystole) with timed injection and auto-return; SpO₂ with first-order
  desaturation/recovery events; respiration with apnea events.
  Deterministic xorshift32 PRNG — reproducible demos.
- **DSP** (`src/dsp/`) — Pan–Tompkins-lite QRS, median-RR heart rate,
  VFib/asystole discrimination by 1 s RMS, 8 s SpO₂ moving average,
  hysteresis respiration detector, per-condition persistence timing.
  All timing on the signal clock (block timestamps), so the pipeline is
  deterministic offline.
- **Alarm manager** (`src/alarm/`) — HIGH/MEDIUM/LOW priorities,
  HIGH latching, 60 s escalation (MEDIUM promotes to HIGH), 120 s
  silence with re-annunciation, ack, append-only audit log.
- **IPC** (`src/ipc/`) — one interface, two backends: POSIX Unix-socket
  framed transport (working, host) and `ipc_qnx.c`, a clearly marked
  QNX port skeleton behind `#ifdef __QNX__` (the only stub in the tree,
  together with the QEMU launcher script).
- **Supervisor** (`src/supervisor/` + `src/apps/vgsupervisor.c`) —
  policy/mechanism split: heartbeat timeout 3 s, restart budget
  10 per 60 s, backoff 0.5 s → 4 s; dependency-ordered startup
  (alarmgr → vitaldsp → vitalgen); status file. QNX target: QPLMS/`slm`.
- **Processes + faults** — vitalgen / vitaldsp / alarmgr /
  vgsupervisor, `faultctl` CLI (vfib, rhythm, desat, apnea, hog
  start/stop, kill dsp, ack, silence, status), `vghog` CPU hog, and a
  guided `tools/demo.sh` (smoke-tested: boots, reports status, shuts
  down cleanly).

### Test results (real output, `make test`, 2026-11-24)

```
===== tests/test_dsp =====
test_hr_accuracy
  target 60 bpm -> measured 59.6 bpm
  target 72 bpm -> measured 72.3 bpm
  target 90 bpm -> measured 88.8 bpm
  target 120 bpm -> measured 118.1 bpm
test_vfib_latency
  VFib onset t=10000 ms, raised at 11499 ms (latency 1499 ms)
test_spo2_persistence
  desat at t=5000 ms, SPO2_LOW raised at 21900 ms (16900 ms after desat began)
test_asystole
  asystole onset t=8000 ms, raised at 11799 ms (latency 3799 ms)
test_dsp: ALL PASSED
===== tests/test_alarm =====
  audit log lines: 11
test_alarm: ALL PASSED
===== tests/test_ipc =====
test_ipc: 200 ping-pongs in 4 ms (avg 0.020 ms round trip)
test_ipc: ALL PASSED
===== tests/test_supervisor.sh =====
  vitaldsp pid 5475 -> 5541, restarts=1        (after `faultctl kill dsp`)
  t=6199 alarm #2 RAISED cond=VFIB prio=HIGH   (post-restart VFib, audit log)
test_supervisor: ALL PASSED
==================================
ALL TESTS PASSED
```

### Bugs the tests caught and fixed during Phase 1

1. **Dropped one-shot commands.** faultctl sends a command and closes
   immediately, so server sockets show `POLLIN|POLLHUP` together; the
   supervisor and alarm manager originally handled HUP first and
   discarded the unread command (`kill dsp` silently did nothing).
   Both loops now read before honouring a hangup.
2. **Respiration over-counting.** A single-threshold breath detector
   read a 13/min signal as ~24/min (noise wiggle near the threshold on
   the descending phase passed the refractory as phantom breaths).
   Fixed with threshold hysteresis (arm < 0.10, trigger ≥ 0.30);
   the detector now converges to exactly 13.0/min.
3. **SIGPIPE hardening.** All long-lived processes ignore SIGPIPE and
   the POSIX backend sends with `MSG_NOSIGNAL`, so a peer dying
   mid-send cannot kill the sender.

## QNX SDP — installed and verified; QSTI package still blocked

- [x] **myQNX licence**: the account holder accepted and deployed the
      free QNX Everywhere non-commercial licence for QNX SDP 8.0
      (perpetual) to their myQNX account — **done 2026-11-24**. This
      blocker is cleared.
- [x] **SDP 8.0 baseline installed and verified (2026-11-24)** — see
      "Phase 2 completion" below. Baseline `com.qnx.qnx800`
      **8.0.0.00141T202311271501L** in `~/workspace/qnx/sdp/qnx800`
      (3.6 GB); licence synced and activated via the CLT using the
      temporary password the holder provided for this one-time use
      (used only as CLT arguments, never written to any file);
      `qcc` (GCC 12.2.0) cross-compiles for x86_64 and aarch64le —
      verified with real QNX ELF outputs.
- [ ] **QSTI for QEMU package NOT installed** — five CLT attempts on
      2026-11-24 failed in the Collect (download) phase; two distinct
      causes, both documented with exact errors in "Phase 2
      completion" below: (1) VM filesystem layout (7.5 GB overlay
      root) → "No space left on device", fixed for the QSC cache by
      relocating it to the workspace disk; (2) afterwards the
      artifact-download requests fail in ~11 s with an Apache
      HttpClient `ProtocolException` ("The server failed to respond
      with a valid HTTP response") on the download redirect, while
      the same endpoint answers a plain curl with a valid HTTP 401 —
      i.e. the server is healthy; the failure is in the CLT/proxy
      download path and may be transient. *(Superseded 2026-11-25:
      the QEMU image was built with mkqnximage from the SDP baseline
      instead — see "Phase 2 port" below; QSTI is no longer needed
      and this item is closed by bypass, not by download.)*
- [x] Create the public GitHub repo under the owner's account and push.
      Done 2026-11-25: https://github.com/yierliu2023github/vitalguard
- [x] Upload the demo video to the owner's YouTube channel.
      Done 2026-11-25: https://www.youtube.com/watch?v=xsWSZhib14E
- [x] Final Devpost submission. Submitted 2026-11-25:
      https://devpost.com/software/vitalguard-hgapes ("Project
      submitted!" confirmed; editable until the 2026-12-15 14:00 EST
      deadline). Form notes: no license field and no opt-in checkboxes
      for the Best-use-of-QNX / Best-Codelab tracks existed; the
      optional Codelab URL field ("Link to your codelab — Best
      Codelab / Tutorial only") was filled on 2026-11-25 with the
      published codelab URL (docs/codelab.md on GitHub) and the
      submission re-verified as SUBMITTED, 5/5 steps. Devpost
      normalised the "gcc" built-with tag to "c++".
      (Devpost deadline 2026-12-15 14:00 EST).

## Phase 2 prep (this VM, 2026-11-24): DONE (credential-free part)

- Workspace created: `~/workspace/qnx/{sdp,targets,traces}`.
- QEMU **8.2.2** installed via apt (`qemu-system-x86`, `qemu-utils`,
  `qemu-block-extra`) — the version Ubuntu 24.04 ships; the QSTI guide
  only recommends QEMU 10 for >720p/Vulkan, which this headless VM
  doesn't use.
- **No `/dev/kvm`** — QEMU will run in TCG emulation. In-guest timings
  are emulation-skewed distributions, never hardware numbers (already
  the project's reporting rule). QSTI default launch (8 vCPU / 4 GB)
  exceeds this VM (4 vCPU / ~6 GB shared); reduce to 2 vCPU / 2 GB at
  first boot.
- Disk: **134 GB free** of 150 GB — SDP (~6.4 GB) + QSTI (~20 GB) fit
  with wide margin; nothing needs freeing. `/tmp` is a 512 MB tmpfs —
  all QNX work stays under `~/workspace/qnx/`.
- qnx.com reachability verified with QNX's own test URL.
- Install runbook written: `~/workspace/qnx/INSTALL-RUNBOOK.md`
  (official-docs CLI route, exact commands, credentialed step marked).
- The QSC installer was **not** downloaded during prep: per QNX's
  official unattended-install procedure it is served only with a myQNX
  session cookie, so fetching it is part of the credentialed Step 2
  (including verification against the checksum posted on the download
  page). *(Superseded the same day — see below.)*

## Phase 2 continuation (2026-11-24, later session)

- **QSC installer obtained and installed.** The account holder
  downloaded `qnx-setup-2.0.4-202501021438-linux.run` (104,701,288
  bytes) through the signed-in browser. It was staged at
  `~/workspace/qnx/`, SHA-256
  `5695a0ec8a1fd91840753b2cba86a9325f6052d4f69c757166cc61b09bcbe507`
  (no official checksum was recorded at download time; the
  archive's own Makeself integrity check passed). The `.run`
  wrapper cannot complete on this headless VM (`/dev/tty` failure),
  so the payload's own `start.sh` was run with the same headless
  flags — the result is identical to the official route:
  **QNX Software Center 2.0.4 (build v202501021438) installed at
  `~/workspace/qnx/qnxsoftwarecenter/` (207 MB)**,
  `~/.qnx/qnx_env.ini` written. Full log in
  `~/workspace/qnx/INSTALL-RUNBOOK.md` (execution log section).
- **License-file route ruled out (with evidence).** The CLT has no
  `-importLicense`/file-import option; `-syncLicenseKeys` without
  credentials errors `Credentials for myQNX are required …`, and
  `-mirror` fails against `https://www.qnx.com/swcenter` with
  `Request requires authorization`. A license key string alone
  (`-addLicenseKey`) registers locally but does not authorize
  package downloads; QNX manual activation is GUI-only and
  activation-only. **Remaining blocker is exactly one CLT block**
  (runbook Step 2e–2g) with the holder's myQNX password supplied
  once via `read -s`. SDP 8.0 and QSTI are therefore **not yet
  installed**; QEMU boot remains the following phase.
  *(Superseded the same day — see Phase 2 completion below.)*

## Phase 2 completion (2026-11-24, credentialed session)

The holder provided a temporary myQNX password for one-time use. It
was passed only as `-myqnx.user` / `-myqnx.password` CLT arguments
(via a helper that reads it from stdin into the process environment);
it was never written to any file, log, or this repo, and is discarded.

- **Licence sync + activation: SUCCESS.**
  `-syncLicenseKeys -activateAll -listLicenseKeys` →
  `License key is added: …` and the key listed as **Activated —
  QNX Software Development Platform 8.0 — Perpetual — Developer
  License — Non-Commercial Single-User (ver. 8.0)**.
- **Mirror: SUCCESS.** `-mirror` generated metadata for the dropins
  and per-account repositories without error.
- **Baseline install: SUCCESS.** `-installBaseline com.qnx.qnx800`
  installed **com.qnx.qnx800 8.0.0.00141T202311271501L** (profile
  `com.qnx.qnx800_1`; targets x86_64 + aarch64le) into
  `~/workspace/qnx/sdp/qnx800` — **3.6 GB** on disk. The fallback ID
  was not needed.
- **Verification (runbook Step 3): PASS.**
  `qcc`, `q++`, `mkqnximage`, `traceprinter` all present;
  `qcc -V` → GCC **12.2.0**, targets `gcc_ntox86_64` (default),
  `gcc_ntoaarch64le`, plus C++ variants. A hello-world was
  cross-compiled for **both** targets, producing QNX ELF binaries
  (interpreter `/usr/lib/ldqnx-64.so.2`). One fix was needed first:
  the CLT (Java `user.home` = passwd entry) stores the activated
  licence in `/root/.qnx/license/licenses`, while native tools read
  `$HOME/.qnx/license/` (`HOME=/home/hatch` on this VM) — the
  `licenses` file was copied there, after which `qcc` reports no
  licence complaint.
- **QSTI package install: FAILED (5 attempts, 2 causes).**
  Package `com.qnx.qnx800.quickstart.qemu`
  0.5.0.00050T202609021847L; its three binary artifacts have
  download sizes ≈ 1.04 GB + 1.03 GB + 0.43 GB (≈ 10 GB uncompressed).
  - Attempts 1–2: `java.io.IOException: No space left on device` in
    the Collect phase. Root cause (attempt 1): QSC state lives under
    `/root/.qnx/` (Java `user.home`), which sits on this VM's
    **7.5 GB overlay root filesystem**, not the 150 GB workspace
    disk. Remedy applied: `/root/.qnx/swupdate` (the download cache)
    was moved to `~/workspace/qnx/swupdate-store` and symlinked back
    (symlinking all of `/root/.qnx` does not work — the CLT errors
    `Cannot create /root/.qnx`). The retry also forced
    `-Djava.io.tmpdir` to the workspace disk (ECF stages downloads
    in `java.io.tmpdir`; `/tmp` here is a 512 MB tmpfs).
  - Attempts 3–4: downloads now fail in ~11 s with
    `org.apache.http.client.ClientProtocolException … ProtocolException:
    The server failed to respond with a valid HTTP response`
    (stack shows `RedirectExec`) for all three artifacts. The same
    endpoint answers an unauthenticated curl with a valid HTTP 401
    and the runbook connectivity test still passes, so the QNX
    server is healthy; the failure is in the CLT/egress-proxy
    download path and may be transient rate-limiting after the
    earlier multi-GB transfers. **Next step:** rerun the single
    Step 2g command in a later session (helper:
    `~/workspace/qnx/run-clt.sh qsti`, password via stdin). No other
    blocker stands between that and the QEMU boot phase.
  - Attempt 5 (2026-11-24 15:38 CST, later session): the recorded
    retry (`run-clt.sh qsti`, temporary password via stdin only)
    failed identically — exit 13 after ~12 s, all three artifacts
    erroring in the Collect phase with
    `org.apache.http.client.ClientProtocolException` caused by
    `org.apache.http.ProtocolException: The server failed to respond
    with a valid HTTP response`. No partial install. Post-run, the
    log scrubber was re-run (this time with the log paths passed
    explicitly): 3 further occurrences of the temporary password in
    QSC's own logs were redacted, and a full scan of the QSC log
    locations, `~/.qnx`, `/root/.qnx` and this repo verified **0
    occurrences remain**. Next retry to be scheduled in a later
    session; the temporary password should still be rotated by the
    holder.

## Phase 2 port (2026-11-25): native backend + supervisor on target — DONE

Full evidence: `~/workspace/qnx/custom-image/PORT-REPORT.md` (spike:
`SPIKE-REPORT.md` in the same directory). The QSTI blocker was
bypassed by building the target image with `mkqnximage` from the
installed SDP baseline; QSTI itself is no longer needed.

- **Custom QEMU image boots** to a ksh shell (mkqnximage standard
  profile, 2 vCPU / 2 GB, TCG); VitalGuard binaries ride in
  `/system/bin` via the `system_files.custom` snippet.
- **`/proc/self/exe` port fix**: new `src/common/vg_path.c`
  (`vg_self_dir()`: $VG_BINDIR → Linux /proc/self/exe → argv[0]/PATH
  resolution). SDP headers verified to offer no QNX path mechanism
  (procfs `exefile` is the image, not a path). vgsupervisor and
  `faultctl hog start` use it; host behaviour unchanged.
- **`ipc_qnx.c` implemented** (was the skeleton): name_attach /
  name_open + HELLO handshake keyed by scoid, MsgSend/MsgReceive/
  MsgReply with receive→queue→reply discipline and a two-slot
  per-conn bound (backpressure), disconnect pulses mapped to the
  POSIX hangup semantics, TimerTimeout for timeouts. Apps wait via
  the new backend-neutral `vg_ipc_wait_any()` (ipc.h; poll() on
  host, channel pump on QNX) — all four app loops adapted.
  `Makefile.qnx` links the native backend instead of ipc_posix.c.
  Host `make` + `make test` green; QNX build **zero warnings**.
- **Guest-verified end-to-end on the native backend**: supervisor
  starts the pipeline in dependency order (bare-name PATH route);
  `/dev/name/local` shows all four endpoints and there are no
  `.sock` files; `faultctl kill dsp` → vitaldsp restarted
  (pid 442387 → 696339, restarts=1) and monitoring resumes;
  `faultctl vfib 10` → vitalgen logs the fault, audit log shows
  VFIB HIGH raised and cleared exactly 10.0 s apart.
- **Autostart**: `post_start.custom` starts vgsupervisor
  (VG_BINDIR=/system/bin) at boot; a clean boot brings the whole
  pipeline up unattended (verified, incl. a vfib 7 sanity alarm).
- **Native MsgSend spike + tracelogger** (spike session): demo pair
  round-trips over name_attach/MsgSend; a 30 s instrumented-kernel
  trace (715,569 events) decoded on the host with full COMM chains.
- **Finding — DSP restart transient**: a vitaldsp that rejoins a
  running stream mid-flight (i.e. after a supervisor restart) can
  raise a brief spurious HIGH alarm (VFIB / APNEA / ASYSTOLE,
  ~1–5 s) from its zeroed detector state. Does not occur on a
  normal start. *(Closed the same day — see "Warm-up fix" below.)*
- Still open: QPLMS/`slm` mechanics (mapping documented in
  docs/design.md; image runs OPT_SLM=no, supervisor via post_start),
  on-target latency distributions, sshd startup segfault in the
  image (serial console is the access path), public repo + video +
  Devpost submission (owner actions).

## Warm-up fix (2026-11-25): DSP restart transient — CLOSED

Full evidence: `~/workspace/qnx/custom-image/WARMUP-FIX-REPORT.md`
(host tests + two-boot guest run, `logs/warmup-console.log`,
`logs/warmup-result.txt` — all 16 guest checks true).

- **Fix** (`src/dsp/dsp.c`, the only production file changed):
  (a) *warm-up guard* — alarm raises are suppressed until the DSP
  has consumed 5 s of contiguous samples after a (re)join
  (`WARMUP_GUARD_MS`, sized from the detectors: 1 s RMS window,
  ≥ 2 RR intervals at 40 bpm = 3 s, one breath cycle at 12/min =
  5 s; the 8 s SpO₂ ring is covered by SPO2_LOW's own 10 s
  persistence). Persistence timers keep running on the reset
  state, so the guard only ever binds for the zero-persistence
  conditions (VFib/asystole) — the ones that misfired.
  (b) *stream-discontinuity reset* — a t0 that breaks the block
  sequence (backwards, duplicate, or a gap > 1.5 blocks; ±half a
  block tolerated because the generator stamps t0 from a double
  clock with measured ±1 ms jitter) resets all detector state and
  re-anchors beat/breath timing at the join, so "no beat" is never
  again measured from stream time zero.
- **Host**: `make` zero warnings; `make test` ALL PASSED, with the
  pre-existing numbers unchanged (VFib latency 1499 ms, asystole
  3799 ms, SpO₂ raise 16900 ms after desat) plus two new regression
  tests — `test_rejoin_warmup` (60 s stream, fresh DSP joins: zero
  raises in 12 s; genuine VFib then raises at 1999 ms) and
  `test_discontinuity_reset` (+30 s t0 jump: zero raises; VFib
  raises at 1300 ms). The strict-equality first cut of the
  continuity check was caught by `test_spo2_persistence` (jitter
  resets delayed the raise 21900 → 31000 ms) — hence the tolerance.
- **Guest** (rebuilt binaries + image, native backend): cold boot
  autostart — no alarm; `faultctl kill dsp` → supervisor restart →
  audit log byte-identical after a 20 s rejoin observation (pre-fix
  this window produced the spurious HIGH alarms); `faultctl vfib
  10` → RAISED t=45599 → CONDITION_CLEARED_LATCHED t=55499
  (Δ 9900 ms ≈ the 10 s injection).
- **Stated trade-off**: a genuine VFib/asystole whose onset falls
  inside the 5 s warm-up window is announced at the window
  boundary instead of at its usual ~2 s / ~4 s mark — worst-case
  added delay ≈ 3 s (VFib) / ≈ 1 s (asystole), only for onsets
  within 5 s of a (re)join; all other conditions' persistence
  delays already exceed the window, and post-warm-up detection is
  unchanged. Latency runs should still note the first 5 s after a
  DSP restart as guard-covered, by design.

## On-target latency measurements (2026-11-25): DONE — one budget MISS

Full evidence: `~/workspace/qnx/custom-image/LATENCY-REPORT.md`
(71 fault-injection runs + 5 supervisor-restart runs, kernel trace,
raw logs alongside it). **All figures are TCG-emulated distributions
(no KVM on this VM) — never quote them as hardware numbers.**
Method: signal-clock onset (interpolated from DSP wall/signal
anchors) → audit-log raise; reported values are upper bounds
(true latency up to ~0.3 s lower; matters only for HR_HIGH).

Headline medians (n=10 per condition):

| Condition | median | max | budget | verdict |
|---|---|---|---|---|
| VFib | 1664 ms | 2298 ms | ≤ 4 s | ✅ |
| VFib under 2× vghog | 2009 ms | 2332 ms | ≤ 4 s | ✅ holds under load |
| Asystole | 3828 ms | 4205 ms | — (3.5 s persistence by construction) | ✅ |
| Tachycardia (HR_HIGH) | 7846 ms | 8062 ms | ≤ 8 s | ⚠️ borderline — p95/max exceed by ≤ 62 ms, within the method's bias; not proven within budget |
| Bradycardia (HR_LOW) | 14140 ms | 14542 ms | ≤ 8 s | ❌ **MISS** |
| SpO₂ drop | 17176 ms | 17212 ms | ≤ 24 s | ✅ |
| Apnea | 8923 ms | 11393 ms | ≤ 12 s | ✅ |

- **HR_LOW miss is a design property, not emulation:** the 8-beat
  median-RR ring needs ~5 beats (≈ 7.9 s at 38 bpm) to cross the
  limit, then 5 s persistence runs. Phase 1 never measured brady
  latency on the host. Fix options (shorter ring / honest budget
  restatement) are listed in the report; **the ≤ 8 s HR_LOW claim
  in `docs/design.md` must not be quoted until resolved.**
- **Supervisor restart:** kill → streaming resumed in **0.78–2.11 s**
  (n=5); growth across rapid kills is the designed 0.5→4 s backoff.
- **Kernel trace** (`latency.kev`, tracelogger + traceprinter):
  the full VFib alarm path under both hogs — DSP →(MsgSend,
  VG_MSG_ALARM_EVENT)→ alarmgr round trip completes in **94 µs**;
  fault-command → event-send 1.465 s; raise → clear-send 15.251 s
  for a 15 s injection. IPC is ~0.005 % of end-to-end latency;
  the budget is spent in the designed detection/persistence windows.
- **Code/docs inconsistency found:** `priority_for` in
  `src/dsp/dsp.c` classifies APNEA as HIGH (latched); design.md
  says MEDIUM. Flagged in the report; not fixed in this phase.

## HR latency budgets + APNEA priority: FIXED (2026-11-25)

Addendum in `~/workspace/qnx/custom-image/LATENCY-REPORT.md` §7;
guest evidence `logs/hrfix-*` alongside it (driver `hrfix_test.py`).

- **HR_LOW / HR_HIGH — dual-path detection** (`src/dsp/dsp.c`).
  The HR conditions are now raw when the 8-beat median is beyond
  the limit **or** the most recent completed RR interval is beyond
  the same limit; for HR_LOW the in-progress interval also counts
  (gap since last beat > the limit's interval, capped at the 3 s
  staleness bound, so a no-beat stream can never raise HR_LOW).
  The 5 s persistence is unchanged and still requires raw to hold
  continuously, so an isolated abnormal interval (raw ≈ 1
  interval) cannot raise. Host: HR_LOW **6999 ms**, HR_HIGH
  **5799 ms** after a step change (new `test_brady_latency` /
  `test_tachy_latency`, asserted ≤ 8000 ms); transient bursts
  still rejected (`test_transient_hr_no_raise`). Guest (TCG,
  upper-bound method of the latency report): brady n=5 median
  **7269 ms**, max **7693 ms** — within budget on every run (was
  14140 / 14542); tachy n=3 median **6165 ms**, max **6203 ms** —
  proven within budget (was borderline 7846 / 8062). Phase 1
  numbers unchanged: VFib 1499 ms, asystole 3799 ms, SpO₂
  +16900 ms; warm-up regression tests still pass; `make test`
  ALL PASSED, zero warnings. One deliberate boundary move,
  documented in design.md §2: a tachycardia burst ≥ ~3 s now
  raises HR_HIGH, because the median rate remains above the
  limit for > 5 s in total (the condition as measured meets the
  persistence requirement); ≤ 2.5 s bursts still raise nothing.
- **APNEA priority resolved: HIGH.** The code was right and
  design.md was wrong. Sustained apnea (≥ 11 s without a breath
  at annunciation) is an arrest-class event; IEC 60601-1-8
  practice treats apnea-time-exceeded as high priority, and
  latching matches the self-terminating-VFib rationale.
  design.md §1 now agrees with `priority_for` (and its table
  carries a Priority column incl. SPO2_LOW's HIGH < 80 % rule);
  grep confirms no contradictory statement remains. The ≤ 8 s
  HR_LOW claim in design.md may be quoted again — as fixed, with
  the numbers above.

## Periodic check 2026-12-07 — all green, no changes

Fourth run of the periodic check (every ~3 days until the deadline).

- **GitHub**: local `main` == `origin/main` (`e24bcf7`); repo still
  PUBLIC, 0 stars / 0 forks / 0 issues, no new activity since the
  2026-12-04 push.
- **Devpost** (verified in the owner's signed-in browser): still
  "SUBMITTED TO QNX Global Hackathon", 5/5 steps, "9 days to
  submit"; deadline Dec 15, 2026 14:00 EST. The Codelab URL field
  was re-checked in the edit form (read-only, nothing saved) and is
  still filled with
  `https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md`
  — no edit needed. GitHub repo URL and YouTube demo URL in the
  form also verified correct. No organizer/judge notifications,
  comments, or likes (0/0; only the author's own Nov 25 "started
  this project" update; notification tray empty).
- **YouTube**: demo video still public and playable
  (`xsWSZhib14E`, 2:11, 4 views, 0 likes; channel 18 subscribers).
- **Environment**: SDP 8.0 baseline intact, QEMU 8.2.2 present
  (no reinstall needed this run — root filesystem was NOT reset
  this time), `gh auth status` OK as yierliu2023github.
  `/root/.qnx` absent as before, `~/.qnx/license/` intact, `qcc`
  works — no recovery needed.
- **Host**: `make` clean rebuild, zero warnings; `make test`
  ALL PASSED (dsp/alarm/ipc/supervisor; VFib 1499 ms, asystole
  3799 ms, HR_LOW 6999 ms, HR_HIGH 5799 ms — unchanged).
- **QNX**: `make -f Makefile.qnx` clean rebuild (after sourcing
  `qnxsdp-env.sh`), zero warnings, 6 QNX ELF binaries. Image
  rebuilt with `mkqnximage --clean`.
- **Guest smoke** (`warmup_test.py`, two boots): all 16 checks true
  — autostart, streaming, `kill dsp` → supervisor restart with no
  spurious alarm in the 20 s rejoin window, `vfib 10` raised and
  cleared exactly 9.9 s apart, cold boot with no alarm.
- **Latency spot check** (anchor-interpolation method, TCG):
  VFib n=4 median **1939 ms**, max 2143 ms (budget ≤ 4 s);
  brady n=4 median **7149 ms**, max 7642 ms (budget ≤ 8 s).
  Both track the 2026-11-25 campaign (1664/2298 and 7269/7693)
  and the 2026-12-04 spot check (1913/2183 and 7093/7382) — no
  drift beyond TCG noise.
- **Fix this round**: none — no code, doc, or submission change.
- Evidence: `~/workspace/qnx/custom-image/logs/periodic-2026-12-07-*`
  (image build, warmup, spot-check runs); run log
  `~/workspace/goals/5/hidden_files/qnx/periodic-check-log.md`.

## Periodic check 2026-12-10 — all green, no changes

Fifth run of the periodic check (every ~3 days until the deadline).

- **GitHub**: local `main` == `origin/main` (`a79bc65`); repo still
  PUBLIC, 0 stars / 0 forks / 0 issues, no new activity since the
  2026-12-07 push.
- **Devpost** (verified in the owner's signed-in browser): still
  "SUBMITTED TO QNX Global Hackathon", 5/5 steps, "6 days to
  submit" (page display); deadline Dec 15, 2026 14:00 EST. The
  Codelab URL field was re-checked in the edit form (read-only,
  nothing saved) and is still filled with
  `https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md`
  — no edit needed. GitHub repo URL and YouTube demo URL in the
  form also verified correct. No organizer/judge notifications,
  comments, or likes (0/0; only the author's own Nov 25 "started
  this project" update; notification tray empty).
- **YouTube**: demo video still public and playable
  (`xsWSZhib14E`, 2:11, 4 views; channel Jion White).
- **Environment**: SDP 8.0 baseline intact, QEMU 8.2.2 present
  (no reinstall needed this run — root filesystem was NOT reset
  this time), `gh auth status` OK as yierliu2023github.
  `/root/.qnx` absent as before, `~/.qnx/license/` intact, `qcc`
  works — no recovery needed.
- **Host**: `make` clean rebuild, zero warnings; `make test`
  ALL PASSED (dsp/alarm/ipc/supervisor; VFib 1499 ms, asystole
  3799 ms, HR_LOW 6999 ms, HR_HIGH 5799 ms — unchanged).
- **QNX**: `make -f Makefile.qnx` clean rebuild (after sourcing
  `qnxsdp-env.sh`), zero warnings, 6 QNX ELF binaries. Note: a
  bare run without the env fails with `qcc: No such file or
  directory` (qcc not on PATH) — expected, the Makefile header
  says to source the env first. Image NOT rebuilt this run: no
  source change since the 2026-12-07 `mkqnximage --clean` build,
  so the guest ran the current image (warmup check
  `a_dsp_binary_matches_host` true).
- **Guest smoke** (`warmup_test.py`, two boots): all 16 checks true
  — autostart, streaming, `kill dsp` → supervisor restart with no
  spurious alarm in the 20 s rejoin window, `vfib 10` raised and
  cleared exactly 10.0 s apart, cold boot with no alarm.
- **Latency spot check** (anchor-interpolation method, TCG):
  VFib n=4 median **1679 ms**, max 1945 ms (budget ≤ 4 s);
  brady n=4 median **6886 ms**, max 6954 ms (budget ≤ 8 s).
  Both track the 2026-11-25 campaign (1664/2298 and 7269/7693)
  and the 2026-12-04/12-07 spot checks (1913/2183 and 7093/7382;
  1939/2143 and 7149/7642) — no drift beyond TCG noise (brady
  median 6886 ms is the lowest yet, still well inside budget).
- **Fix this round**: none — no code, doc, or submission change.
- Evidence: `~/workspace/qnx/custom-image/logs/periodic-2026-12-10-*`
  (warmup, spot-check runs); run log
  `~/workspace/goals/5/hidden_files/qnx/periodic-check-log.md`.

## Periodic check 2026-12-13 — green; brady TCG spot check borderline, no regression

Sixth run of the periodic check (every ~3 days until the deadline);
the last scheduled run before the Dec 15, 2026 14:00 EST deadline.

- **GitHub**: `git fetch` at run start found local `main` ahead by
  the depth-review commit `20d87f2` (demo v2); during the run the
  remote advanced by that review's pushes — `4d88a24` (codelab/draft
  demo links → `N8Ju81kLIM4`, draft duration corrected) and
  `04b7756` (v2 `demo/vitalguard-demo.mp4` via web UI, 1,112,840
  bytes; SHA-256 matches the local v2 file, ffprobe duration
  92.0 s). Local `main` was re-synced to `origin/main` (`04b7756`)
  before this run's commit — no force-push, no divergent history
  kept. Repo still PUBLIC, 0 stars / 0 forks / 0 issues.
- **Devpost** (verified read-only in the owner's signed-in browser;
  nothing edited or saved): still "SUBMITTED TO QNX Global
  Hackathon", 5/5 steps, "3 more days to submit" (deadline Dec 15
  at 2:00pm EST). Demo video URL = `N8Ju81kLIM4`, GitHub repo URL
  correct in both link fields, gallery = video + 5 images
  (6 items). The Codelab URL field was re-checked in the edit form
  (read-only) and is filled with
  `https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md`
  — no edit needed. No organizer/judge comments (0 comments; only
  the author's own Nov 25 "started this project" update). The page
  shows no notification tray/badge, so tray contents could not be
  inspected; no visible notification signs.
- **YouTube**: v2 demo `N8Ju81kLIM4` public and playable (1:32,
  4 views, channel Jion White); the original `xsWSZhib14E` is still
  public (2:11, 4 views).
- **Environment**: root filesystem had been reset again (QEMU gone,
  VM uptime 27 min at check time); recovered per the runbook —
  `apt-get update` (slow mirror, 11m52s) then `qemu-system-x86`
  8.2.2 reinstalled. SDP 8.0 baseline intact, `gh auth status` OK
  as yierliu2023github, `/root/.qnx` absent as before,
  `~/.qnx/license/` intact, `qcc` works — no licence recovery
  needed. Image NOT rebuilt: no source change since the 2026-12-07
  build, and the freshly cross-compiled `vitaldsp` is 66056 bytes,
  matching the image (warmup `a_dsp_binary_matches_host` true).
- **Host**: `make` clean rebuild, zero warnings; `make test`
  ALL PASSED (VFib 1499 ms, asystole 3799 ms, HR_LOW 6999 ms,
  HR_HIGH 5799 ms — unchanged).
- **QNX**: `make -f Makefile.qnx` clean rebuild (after sourcing
  `qnxsdp-env.sh`), zero warnings, 6 QNX ELF binaries.
- **Guest smoke** (`warmup_test.py`, two boots): all 16 checks true
  — autostart, streaming, `kill dsp` → supervisor restart with no
  spurious alarm in the 20 s rejoin window, `vfib 10` raised and
  cleared exactly 10.0 s apart, cold boot with no alarm.
- **Latency spot check** (anchor-interpolation upper-bound method,
  TCG; two sets run because the first brady set sat close to its
  budget): VFib set 1 median **1833 ms** / max 1999 ms, set 2
  median **1605 ms** / max 1987 ms (combined n=8 median 1757 ms,
  max 1999 ms; budget ≤ 4 s — PASS). Bradycardia set 1 median
  **7653 ms** / max 7962 ms (PASS), confirmatory set 2 median
  **7574 ms** / max **8064 ms** — one run 64 ms over the 8000 ms
  upper-bound line; combined n=8 median 7653 ms, max 8064 ms,
  7/8 runs within budget. **Localization — emulation variance,
  not a regression:** no source or binary change since the
  2026-11-25 HR fix (host deterministic HR_LOW latency still
  6999 ms; guest audit logs contain exactly the 8 expected raises
  per set, nothing spurious); today's brady medians sit at the
  high end of the historical TCG envelope (2026-12-01:
  7628/7905; 2026-12-10: 6886/6954) with ~700 ms within-set
  spread from beat-phase alignment at the rhythm switch; and the
  reported figures are upper bounds (true latency up to ~0.3 s
  lower per LATENCY-REPORT), so the 8064 ms run's true latency is
  ≲ 7.76 s. The submitted campaign numbers (2026-11-25 brady
  median 7269 ms / max 7693 ms, n=5) stand unchanged; no
  threshold, persistence, or submitted text/number was changed.
  Flagged to the owner with the old/new numbers side by side:
  keep the submission as-is (recommended) or order an extra full
  re-measurement before the deadline.
- **Fix this round**: README demo duration corrected
  ("2 min 11 s" → "1 min 32 s", stale after the v2 mp4 replaced
  the original; the draft's duration was already corrected in
  `4d88a24`). No production code changed.
- Evidence: `~/workspace/qnx/custom-image/logs/periodic-2026-12-13-*`
  (warmup, both spot-check sets + `latency-s*` segments); run log
  `~/workspace/goals/5/hidden_files/qnx/periodic-check-log.md`.

## Periodic check 2026-12-04 — all green, no changes

Third run of the periodic check (every ~3 days until the deadline).

- **GitHub**: local `main` == `origin/main` (`09792db`); repo still
  PUBLIC, 0 stars / 0 forks / 0 issues, no new activity since the
  2026-12-01 push.
- **Devpost** (verified in the owner's signed-in browser): still
  "SUBMITTED TO QNX Global Hackathon", 5/5 steps, "12 more days to
  submit"; deadline Dec 15, 2026 14:00 EST. The Codelab URL field
  is still filled with
  `https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md`
  — no edit needed. No organizer/judge notifications, comments,
  or likes (0/0; only the author's own Nov 25 "started this
  project" update).
- **YouTube**: demo video still public and playable
  (`xsWSZhib14E`, "VitalGuard — Patient Monitor Alarms on QNX 8.0 |
  Hackathon Demo").
- **Environment**: SDP 8.0 baseline intact, `gh auth status` OK as
  yierliu2023github. Root filesystem had been reset again (QEMU
  gone); recovered per the runbook — `apt-get update` first (one
  mirror failed, old index used), then `qemu-system-x86` 8.2.2
  reinstalled (note: the binary is `qemu-system-x86_64`, not
  `qemu-system-x86`). `/root/.qnx` absent again, `~/.qnx/license/`
  intact, `qcc` works — no recovery needed.
- **Host**: `make` clean rebuild, zero warnings; `make test`
  ALL PASSED (dsp/alarm/ipc/supervisor).
- **QNX**: `make -f Makefile.qnx` clean rebuild (after sourcing
  `qnxsdp-env.sh`), zero warnings, 6 QNX ELF binaries. Image
  rebuilt with `mkqnximage --clean`.
- **Guest smoke** (`warmup_test.py`, two boots): all 16 checks true
  — autostart, streaming, `kill dsp` → supervisor restart with no
  spurious alarm in the 20 s rejoin window, `vfib 10` raised and
  cleared exactly 10.0 s apart, cold boot with no alarm.
- **Latency spot check** (anchor-interpolation method, TCG):
  VFib n=4 median **1913 ms**, max 2183 ms (budget ≤ 4 s);
  brady n=4 median **7093 ms**, max 7382 ms (budget ≤ 8 s).
  Both track the 2026-11-25 campaign (1664/2298 and 7269/7693)
  and the 2026-12-01 spot check (1810/2169 and 7628/7905) — no
  drift beyond TCG noise.
- **Fix this round**: none — no code, doc, or submission change.
- Evidence: `~/workspace/qnx/custom-image/logs/periodic-2026-12-04-*`
  (image build, warmup, spot-check runs + `latency-s-*` segments);
  run log
  `~/workspace/goals/5/hidden_files/qnx/periodic-check-log.md`.

## Periodic check 2026-12-01 — all green, one harness fix

Second run of the periodic check (every ~3 days until the deadline).

- **GitHub**: local `main` == `origin/main` (`21a1e4e`); repo still
  PUBLIC, 0 stars / 0 forks / 0 issues, no new activity since the
  2026-11-28 push.
- **Devpost** (verified in the owner's signed-in browser): still
  "Project submitted", 5/5 steps, "15 more days to submit";
  deadline Dec 15, 2026 14:00 EST. The Codelab URL field is still
  filled with
  `https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md`
  — no edit needed. No organizer/judge notifications, comments, or
  likes (notification tray empty; only the author's own Nov 25
  "started this project" update).
- **YouTube**: demo video still public and playable
  (`xsWSZhib14E`, 2:11, 3 views, 0 likes).
- **Environment**: SDP 8.0 baseline intact, `gh auth status` OK as
  yierliu2023github. Root filesystem had been reset again (QEMU
  gone); recovered per the runbook — `apt-get update` first (the
  package lists were stale: "Unable to locate package"), then
  `qemu-system-x86` 8.2.2 reinstalled. `/root/.qnx` absent again,
  `~/.qnx/license/` intact, `qcc` works — no recovery needed.
- **Host**: `make` clean rebuild, zero warnings; `make test`
  ALL PASSED (dsp/alarm/ipc/supervisor).
- **QNX**: `make -f Makefile.qnx` clean rebuild (after sourcing
  `qnxsdp-env.sh`), zero warnings, 6 QNX ELF binaries. Image
  rebuilt with `mkqnximage --clean`.
- **Guest smoke** (`warmup_test.py`, two boots): all 16 checks true
  — autostart, streaming, `kill dsp` → supervisor restart with no
  spurious alarm in the 20 s rejoin window, `vfib 10` raised and
  cleared exactly 10.0 s apart, cold boot with no alarm.
- **Latency spot check** (anchor-interpolation method, TCG):
  VFib n=4 median **1810 ms**, max 2169 ms (budget ≤ 4 s);
  brady n=4 median **7628 ms**, max 7905 ms (budget ≤ 8 s).
  Both track the 2026-11-25 campaign (1664/2298 and 7269/7693)
  and the 2026-11-28 spot check (1767/2014 and 7242/7353) — no
  drift beyond TCG noise (brady max 7905 is the closest to its
  budget so far, still inside).
- **Fix this round**: the spotcheck's first attempt crashed in the
  print loop — `KeyError: 'anchor_span_ms'` for VFib run #1, whose
  fault wall (32020 ms) preceded the first retained vitals anchor
  (32878 ms). Root cause: `boot_and_prepare` in
  `latency_test.py` captured the segment offsets *after* the 15 s
  settle pump, so `dump_segments` dropped the early anchors
  (t=5/10/15/20 s) that would have bracketed the first injection
  — a timing race (the 11-28 run happened to land after the first
  retained anchor). Fix: capture offsets right after
  `wait_pipeline_up`, before the pump; plus defensive
  no-anchor handling in the print loops of
  `spotcheck_2026-11-28.py` and `analyze_latency.py` (print
  "NO ANCHOR" instead of crashing). Re-ran the spotcheck to prove
  it: full n=4/n=4, all PASS (numbers above). The first attempt's
  7 analyzable runs agreed (VFib median 1874/max 1878, brady
  median 6837/max 6927). No production code changed; no submitted
  numbers or text changed.
- Evidence: `~/workspace/qnx/custom-image/logs/periodic-2026-12-01-*`
  (image build, warmup, both spotcheck attempts + `latency-s-*`
  segments); run log
  `~/workspace/goals/5/hidden_files/qnx/periodic-check-log.md`.

## Periodic check 2026-11-28 — all green, one harness fix

First run of the periodic check (every ~3 days until the deadline).

- **GitHub**: local `main` == `origin/main` (`3c08ed4`); repo still
  PUBLIC, 0 stars / 0 forks / 0 issues, no new activity since the
  2026-11-25 push.
- **Devpost** (verified in the owner's signed-in browser): still
  "Project submitted", 5/5 steps, "SUBMITTED TO QNX Global
  Hackathon, 18 more days to submit"; deadline Dec 15, 2026 14:00
  EST. The Codelab URL field is already filled with
  `https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md`
  — no edit needed. No organizer/judge notifications, comments, or
  likes (0/0).
- **YouTube**: demo video still public and playable
  (`xsWSZhib14E`).
- **Environment**: SDP 8.0 baseline intact, QEMU 8.2.2 present,
  `gh auth status` OK as yierliu2023github, no `/dev/kvm` (TCG, as
  before). `/root/.qnx` is absent after another root-filesystem
  reset, but the licence copy in `~/.qnx/license/` is intact and
  `qcc` works — no recovery needed.
- **Host**: `make` clean rebuild, zero warnings; `make test`
  ALL PASSED (dsp/alarm/ipc/supervisor).
- **QNX**: `make -f Makefile.qnx` clean rebuild (after sourcing
  `qnxsdp-env.sh` — without it `qcc` is not on PATH), zero
  warnings, 6 QNX ELF binaries. Image rebuilt with
  `mkqnximage --clean` (note: without `--clean` it reports
  "Nothing to do" even after the binaries change).
- **Guest smoke** (`warmup_test.py`, two boots): all 16 checks true
  — autostart, streaming, `kill dsp` → supervisor restart with no
  spurious alarm in the 20 s rejoin window, `vfib 10` raised and
  cleared 9.9–10.0 s apart, cold boot with no alarm.
- **Latency spot check** (same anchor-interpolation method as
  LATENCY-REPORT, TCG): VFib n=4 median **1767 ms**, max 2014 ms
  (budget ≤ 4 s); brady n=4 median **7242 ms**, max 7353 ms
  (budget ≤ 8 s). Both track the 2026-11-25 campaign numbers
  (1664/2298 and 7269/7693) — no drift.
- **Fix this round**: the warmup driver's binary-presence check
  asserted a hardcoded size (`65800`, the 2026-11-25 build) and
  failed on the rebuilt binary (66056). Changed it to compare
  against the current host-built `bin-qnx/vitaldsp` size, in both
  `~/workspace/qnx/custom-image/warmup_test.py` and the in-repo
  copy `qemu/harness/warmup_test.py`; re-ran the driver to prove
  it (16/16 true). No production code changed; no submitted
  numbers or text changed.
- Evidence: `~/workspace/qnx/custom-image/logs/periodic-2026-11-28-*`
  (image build, warmup, spot-check runs + `latency-s-*` segments);
  run log `~/workspace/goals/5/hidden_files/qnx/periodic-check-log.md`.

## Submission package (2026-11-25): prepared — owner steps remain

Everything the Devpost submission needs now exists in the repo; the
three remaining actions are the owner's (public repo push, YouTube
upload, submission click — see the checklist below).

- **README polished** (judge-facing): architecture, design
  highlights, the measured on-target table with the TCG caveat,
  host + target build/run instructions, known limitations. Every
  command it documents was re-verified in this session:
  `make` (zero warnings), `make test` (ALL PASSED),
  `tools/demo.sh` (all beats observed under a timeout run; it ends
  in its documented Ctrl-C wait), `make -f Makefile.qnx` (zero
  warnings), and the guest `faultctl` commands (exercised in the
  recorded demo session).
- **Latency report copied into the repo** as
  `docs/latency-report.md` (with a provenance header; raw logs and
  the `.kev` trace stay in the target workspace) so README/Devpost
  numbers are checkable in-repo.
- **Devpost text drafted**: `docs/devpost-submission-draft.md` —
  full description (inspiration, what it does, how it was built,
  the three challenges told plainly, accomplishments with the
  measured table, lessons, what's next incl. the companion codelab,
  built-with tags, category Robotics & Medical + Best use of
  QNX-specific Technologies + Best Codelab/Tutorial). Repo/video
  URLs are bracketed placeholders for submission time.
- **Demo video recorded**: `demo/vitalguard-demo.mp4` — 2 min 11 s,
  1920×1080, a single scripted guest session (driver
  `~/workspace/qnx/custom-image/demo_session.py`): clean boot →
  autostart → streaming → `faultctl vfib 10` → VFIB HIGH raised
  (t=9799, ≈1.7 s after onset) → CONDITION_CLEARED_LATCHED →
  `faultctl ack 1` → `faultctl kill dsp` → supervisor restart
  (restarts=1, new pid) → streaming resumes, audit log unchanged.
  All 8 session checks true. Raw serial log
  `demo/demo-session.log`, per-beat segments
  `demo/demo-events.json`, renderer `demo/render_demo.py`
  (PIL frames → ffmpeg; frames visually verified, no black frames).
  The mp4 is committed (1.4 MB); the session log is on disk next to
  it (the repo's `*.log` gitignore keeps it out of git).
- **`qemu/run-qemu.sh` fixed**: it was still the pre-SDP QSTI
  scaffold ("NOT YET VERIFIED", pointing at an image that was never
  obtained). It now boots the mkqnximage output with the harness's
  proven QEMU flags (serial on stdio); verified — guest reaches
  "Startup complete" with the pipeline autostarting.
  `qemu/README.md`'s stale "still ahead" list updated to match.
- Environment note: this VM's root filesystem had been reset again
  (QEMU gone); QEMU 8.2.2 was reinstalled via apt before the demo
  session — same version as all prior measurements.

## Milestone checklist

### Week 1 (Nov 24–30) — platform + spine
- [x] Host-side spine complete: generators → DSP → alarm manager →
      supervisor, all processes running under supervision on Linux
- [x] ECG/SpO₂/resp synthesis library with host unit tests
- [x] Repo scaffold (README, LICENSE, design docs)
- [x] Licence accepted + deployed (account holder, 2026-11-24)
- [x] SDP 8.0 + QSTI installed — **SDP 8.0 baseline installed and
      verified 2026-11-24** (see Phase 2 completion); the QSTI
      package download stayed blocked, so the target image was
      built with **mkqnximage from the SDP baseline** instead
      (2026-11-25, see "Phase 2 port" above) — QSTI no longer needed
- [x] MsgSend spike on target: block flow over native message
      passing (spike 2026-11-25; full pipeline since the port)
- [x] First `tracelogger` capture (spike: 30 s, 715,569 events)
- **Week 1 exit criterion:** vitalgen → vitaldsp data flowing inside
  QEMU over QNX message passing — **met 2026-11-25** (native
  backend, supervised, autostarting).

### Day 3–4 go/no-go spike (restated)
GO requires, inside QEMU: (1) sample blocks flowing vitalgen →
vitaldsp over **native QNX message passing** (not the socket backend);
(2) a `tracelogger` trace of one full block→vitals→alarm pass;
(3) a fault-command round trip answered by vitaldsp.
NO-GO fallback: demo the host build; submit the measurement tooling as
the Developer Tooling & Host Tools entry instead.

### Week 2 (Dec 1–7) — the real system
- [x] QRS/HR/SpO₂ pipeline running on target; alarm persistence +
      latching verified on target (port, 2026-11-25 — ahead of plan)
- [ ] slogger2 audit trail; QPLMS/`slm` supervision configuration
      (mechanics; the supervisor policy already runs on target via
      the hand-written vgsupervisor + post_start autostart)
- [x] Fault-injection CLI on target; kill-DSP recovery demonstrated
      on target (2026-11-25)
- [x] DSP warm-up guard (restart transient — fixed and guest-verified
      2026-11-25, see "Warm-up fix" above)
- [ ] Dashboard stream (io-sock TCP) or target text console fallback
- **Exit criterion:** full scenario runs unattended; DSP killed →
  QPLMS restarts it → monitoring recovers with the gap logged.
  (Unattended run + kill/restart/recovery already demonstrated with
  vgsupervisor; the QPLMS mechanics swap is what remains.)

### Week 3 (Dec 8–15) — evidence + submission (submit by Dec 13)
- [x] ≥ 30 latency measurement runs (median / p99 / max), incl. under
      CPU-hog load and across DSP restart — **done 2026-11-25**
      (71 injections + 5 restarts, see "On-target latency
      measurements" above; HR_LOW budget miss recorded there)
- [x] Single-image build via `mkqnximage` (CTI) — the custom image
      of the Phase 2 port (2026-11-25); boots unattended into the
      supervised pipeline
- [x] Demo video (< 3 min) recorded — `demo/vitalguard-demo.mp4`,
      2 min 11 s (2026-11-25, see "Submission package" above);
      published 2026-11-25: https://www.youtube.com/watch?v=xsWSZhib14E
- [x] Companion codelab: “Measure your alarm latency on QNX 8.0”
      — **written 2026-11-25**: `docs/codelab.md` (10 steps:
      prerequisites/scope, mkqnximage image build, host+target
      builds and autostart check, faultctl driving, the
      anchor-interpolation measurement method, under-load set,
      tracelogger/traceprinter alarm-path reading, supervisor
      restart timing, the two pitfalls with fixes, exercises).
      Published URL for the Devpost Codelab URL field:
      https://github.com/yierliu2023github/vitalguard/blob/main/docs/codelab.md
      Reproducibility gap closed 2026-11-25: the harness scripts
      the codelab references (`latency_test.py`, `analyze_latency.py`,
      `warmup_test.py`, `hrfix_test.py`, `analyze_hrfix.py`,
      `latency_sink.py`) are now in the repo under `qemu/harness/`,
      copied byte-for-byte from `~/workspace/qnx/custom-image/`
      (SHA-256 verified at copy time) with a README; the codelab's
      references now point at the in-repo paths, noting the
      originals remain in the target workspace.
- [ ] Devpost submission (also targets: Best use of QNX-specific
      Technologies, Best Codelab/Tutorial) — **text drafted**
      (`docs/devpost-submission-draft.md`); the submission click
      is an owner step, after the public repo push + video upload

### Degradation paths (pre-agreed)
- Week 2 slips → ship ECG + SpO₂ only; still a complete demo.
- Port slips entirely → the latency-measurement tooling becomes the
  submission (TraceLab fallback, Developer Tooling category).
