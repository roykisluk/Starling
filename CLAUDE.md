# Starling — operating rules & lesson log

## Rules
- `record` → `transcribe-meeting` → `transcribe` → `notion-meeting` → `meeting-tasks` (detached). Env vars set on
  `record` propagate down (child processes), so per-run overrides go on the `record` line.
- Knobs: `TRANSCRIBE_LANG` (default `he`), `TRANSCRIBE_MODEL`, `TRANSCRIBE_VAD` (`0` off),
  `TRANSCRIBE_VAD_MODEL`, `TRANSCRIBE_PROMPT` (vocab biasing).
- Recordings live in `~/Recordings/`. The `.m4a` is the only irreplaceable artifact —
  `.txt`/`.srt` are always regenerable, and re-running `transcribe-meeting` **overwrites**
  them. Copy the old `.txt` aside first if it still has value.
- `RECORD_CONTROL=<pidfile> record` (set by Hammerspoon's `zoom_record.lua`, in
  MacSync): no terminal language prompt; `record` writes its pid and obeys
  `USR1` = discard (stop + delete the .m4a, no transcription) and `USR2` = English.

## Lesson log

### 2026-08-11 — English meeting came out as Hebrew
- **Symptom:** `record` on an English meeting produced a fluent-Hebrew transcript
  (`meeting-20260811-172946.txt`) — whisper translated instead of transcribing.
- **Root cause (two layers):** (1) `transcribe` hardcoded `-l he`. (2) The bigger one —
  `ggml-model-whisper-custom.bin` is a **Hebrew fine-tune and emits Hebrew regardless of
  `-l`**. Setting `-l en` alone changed almost nothing. Verified on a 60 s slice:
  custom model + `-l en` → `היי`, stock `ggml-large-v3.bin` + `-l en` → `Hi.`
- **Fix:** `LANG_CODE=${TRANSCRIBE_LANG:-he}`, `-l "$LANG_CODE"`, **and** the model
  default follows the language — `he` → custom fine-tune, anything else → stock
  `ggml-large-v3.bin`. `TRANSCRIBE_MODEL` still overrides both. English meetings:
  `TRANSCRIBE_LANG=en record`. Wrong-language transcript kept as `<file>.he-wrong.txt`.
- **Lesson:** a language flag is not a language switch when the model is fine-tuned.
  Check what the model *is* before trusting `-l`. The first fix looked right, changed
  the flag, and produced the same Hebrew output.
- **Rejected:** `-l auto`. Whisper's auto-detect flips mid-file on code-switched
  Hebrew/English speech, which is Roy's common case — a wrong explicit language is at
  least consistent and obvious. (Previously rejected 2026-07-20 for the same reason.)
- **Open:** `notion-meeting` uploaded the Hebrew version to Notion before the fix; there
  is no update-in-place path, re-running creates a second page.
### 2026-08-11 — `record` asks the language, without costing audio
- **Want:** `record` prompts "Meeting in English? [y/N]", 5 s timeout → Hebrew, and
  capture must start the instant `record` is typed (nothing lost to the prompt).
- **Design:** the language isn't needed until transcription (after Ctrl-C), so ffmpeg is
  **backgrounded first** and the prompt runs *during* recording. Measured: ffmpeg starts
  at +0.04 s, unchanged by the prompt.
- **Trap 1 — `read -q -t5` never times out in zsh.** Prompt appears, waits forever.
  `read -k1 -t5` timed out in isolation but hung inside `record`. Settled on letting the
  **tty driver** enforce it: `stty -icanon min 0 time 50` + `dd bs=1 count=1`, which
  cannot hang and gives a true single-keypress. Measured: y→en and n→he instantly,
  silence→he at 5.1 s.
- **Trap 2 — zsh without job control does NOT forward the terminal's SIGINT to a
  background job.** Backgrounding ffmpeg silently breaks Ctrl-C unless the trap relays
  it: `trap 'stop; restore' INT TERM` with `stop() { kill -INT $ff_pid }`. SIGINT, never
  KILL, so ffmpeg finalizes the file. Verified: ffmpeg receives INT, m4a finalized,
  record proceeds to transcription.
- **Trap 3 — `wait` is interrupted by the trap**, so it needs a loop:
  `while kill -0 $ff_pid; do wait $ff_pid; done`.
- **Behaviour change:** ffmpeg now runs with `-nostdin` (so it can't swallow the language
  keypress), which means **`q` no longer stops a recording — Ctrl-C only.**
- **Also:** the INT/TERM handler doesn't exit, so `record` survives a plain `kill`; test
  leftovers needed `kill -9`. Pre-existing, not a regression.
- **Testing note:** `zpty` harnesses for this were flaky and produced contradictory
  results across trivially different variants; `script(1)` can't allocate a pty in the
  agent sandbox. Test the prompt in isolation, and test the signal relay with a plain
  background process + `kill -INT` (no pty needed). Also: `print "--- x ---"` fails with
  `bad option: -` — leading dashes are parsed as options.

### 2026-08-11 — `-ml` on the near channel only
- **Symptom:** in the English transcript the `[Me]` side had 21 lines to `[Them]`'s 170,
  with four minutes of separate replies fused into one line at the top.
- **Root cause:** VAD + a sparse channel. The mic is mostly silence, so whisper's window
  spans minutes of wall-clock and emits one segment stamped at the first reply's time.
  The merge sorts on start time, so every reply in that block lands at the top.
- **Fix:** `-ml 60 -sow` (via `TRANSCRIBE_MAXLEN`) on the **near channel only**, so
  `transcribe-meeting` now makes two `transcribe` calls instead of one.
- **Measured** (21 min meeting, speaker switches as the interleaving proxy): no `-ml` 20
  switches · `-ml 60` both channels 40 but every `[Them]` line chopped at 60 chars ·
  `-ml 60` near only 38 switches with `[Them]` intact. `-ml 30` (164 segments) too choppy.
- **Costs:** none in time — `-ml` re-segments already-decoded output, measured 33 s vs
  34 s vs 33 s for baseline/60/30. The real cost is that split points get whisper's
  *heuristic* word timestamps, so a fused utterance can still be cut mid-sentence
  ("But I can observe" / "bonuses.") with the pieces landing at different times.
  Acceptable on the near side (short acknowledgements); not on the content-bearing side.
- **Rejected:** capping both channels. Better ordering isn't worth shredding the far
  side, which is where the meeting's substance lives.

### 2026-08-11 — whisper decode loop silently ate 2.5 minutes of the meeting
- **Symptom:** `[Them] And then you have to pay for it.` repeated 60x in the transcript.
- **Not cosmetic — data loss.** That span (17:16–19:45) measures **−30 dB, LOUDER than
  the rest of the call** (−36 dB): ordinary speech, not silence. Sixty repeated lines
  replaced real content (first welfare theorem ⇒ efficient flexible-price allocation ⇒
  no role for policy; skepticism that sticky wages bind under a positive shock). It was
  missing from the transcript *and* from the Notion summary built on it.
- **Root cause:** whisper's text-context carry-over. Default `-mc -1` = unlimited, so each
  segment's text is fed back as the next one's prompt; once a phrase repeats it reinforces
  itself. Transcribing the same slice standalone (fresh context) decoded it correctly —
  that's the test that proves it's context, not audio.
- **Fix:** `-mc 64` (`TRANSCRIBE_MAXCTX`), now the default in `transcribe`.
- **Measured** on the far channel, loop lines / real words / punctuation marks per 100
  words: `-mc -1` 60 / 1082 / 18.3 · `-mc 0` 0 / 1341 / **6.7** · `-mc 64` **0 / 1316 /
  17.6**. `-mc 0` is the widely-cited fix but it strips punctuation continuity along with
  the loop; a *bounded* window keeps both. 16 and 128 also work — 64 is the middle.
- **Checked:** Hebrew recordings don't show this (top repeat is a genuine `אוקיי?` ×7),
  so it's a latent trap, not chronic.
- **Also settled:** `-mc 64` does NOT make the near-side `-ml` redundant — without `-ml`
  the mic channel still returns 21 segments with one 4.8-minute fused cue. Keep both.
- **Lesson:** a repeated line in a transcript is not noise to skim past. Check the audio
  level of the span it covers before assuming nothing was there.

- **Open:** `transcribe-meeting`'s awk merge printed `towc: multibyte conversion failure`
  on a Hebrew `.srt` line — macOS awk under a non-UTF-8 locale. Ran the retry with
  `LC_ALL=en_US.UTF-8`. If it recurs, set the locale inside `transcribe-meeting`.

### 2026-09-18 — `lecture-subtitles` on a clean-audio physics course (Susskind, 10×~100 min)
Ran the script outside its design case: clear American English, not heavily accented.
Three knobs added, all defaulting to previous behaviour. 17.4 h → 10 sidecar `.srt`.

- **The default prompt is a footgun for any other subject.** `lecture-prompt.txt` is
  International Macroeconomics and `--carry-initial-prompt` re-injects it into every
  30 s window. Running on physics without `-p` biases every window toward Calvo pricing
  and the Solow residual. The `-p`/`-g` defaults should arguably be per-course files.
- **`LECTURE_MAXLEN` (new, default 0 = old behaviour).** whisper's `-ml` default is 0 =
  uncapped. On fluent continuous speech that gives 17 s / 217-char cues — fine as a
  transcript, unusable as subtitles. `-ml 90 -sow` → max 84 chars, median 3.5 s.
- **`LECTURE_BEAM` (new, default 8 = old behaviour).** Beam 8 is tuned for accented
  speech. On clean audio beam 2 was ~16x realtime vs ~9x, i.e. ~6 min per 110 min
  lecture, with no measurable quality loss (cue density identical, 17-18 cues/min).
- **whisper was never niced** — `NICE` was applied only to the x264 encode. Fixed.
  But note it barely matters: whisper.cpp runs on the **Metal GPU** and sits at ~15%
  CPU, so `nice` does not reduce heat. **Beam width is the only real thermal lever.**

#### The `-mc 192` header comment is probably wrong, and the collapse is cosmetic
The header blames `-mc 192` for a "lowercase run-on gibberish" collapse. On this course:
- The collapse is **real and progressive**: no-leading-capital ran 48% → 98% → 99.6%
  across the thirds of one 89 min lecture, *at* `-mc 192`, so 192 does not prevent it.
- It is **not** caused by the prompt's style. Four variants on identical minute-60 audio
  (comma-list prompt, prose prompt, prose without carry, no prompt at all) all gave
  33-40%. Disproven.
- Cause is **accumulated context feeding forward**: a *fresh* run on minute-60 audio is
  clean (39%); the *full* run arriving at that same audio is collapsed (98%).
- **It costs almost nothing.** Word-level similarity, collapsed vs fresh on the same
  audio: **95.2%**, residual is window-boundary alignment, not wrong words. Only case
  and punctuation are lost. Untested: whether `-mc 0` removes it — the run was cancelled
  as irrelevant once Roy said he doesn't care about case/punctuation.
- **~35% no-capital is the healthy floor** once `-ml`/`-sow` is on, since cues split
  mid-sentence. Measuring against 0% invents a defect.
- **Method lesson:** a 3 min benchmark cannot see a failure that develops over 30 min.
  I concluded twice from slices and was wrong twice. Validate on one full lecture.

#### Gotcha repeat
- `print "--- cooling ${x}s ---"` → `print:15: bad option: -`. **Already in this log**
  (2026-08-11) and I hit it again. Non-fatal without `set -e`, so the `sleep` after it
  still ran — but the log line vanished. Use `print -r --` or `printf`.
- **Never edit a running zsh script.** zsh reads it incrementally from disk, so a
  mid-run edit can corrupt the part not yet parsed. Fix after the batch exits.

### 2026-09-22 — a garbled tail is not automatically a hallucination
- **Symptom:** a 26 s Hebrew WhatsApp voice note ended with a garbled phrase
  — nonsense in context (an econ argument about labor-share channels),
  exactly the shape of the decode-loop damage from 2026-08-11.
- **Root cause:** not whisper. It is **Waze talking over the speaker** — "בכיכר, צא
  ביציאה השנייה" (at the roundabout, take the second exit) plus a street name. The
  sender recorded while driving.
- **How to tell the two apart, cheaply:** re-decode the slice **with the other model**.
  Context carry-over is model-specific; real audio is not. The Hebrew fine-tune and
  stock `ggml-large-v3.bin` produced the same words here, so
  it is signal. A loop would have decoded correctly with fresh context — that was the
  2026-08-11 test and it is the *opposite* result.
- **Also worth the 10 s:** compare the last `.srt` timestamp against the file duration.
  Full coverage means nothing was dropped, which rules out the loss case without any
  audio-level analysis. (`volumedetect` with `-ss` before `-i` silently printed nothing;
  put `-ss`/`-t` before `-i` *and* keep `-hide_banner` off `grep`'s way, or skip it.)
- **Lesson:** the 2026-08-11 entry says don't skim past a weird transcript line. The
  other half of that rule: don't assume it is the decoder's fault either. Two models
  agreeing is the discriminator.

### 2026-09-22 — Notion accepts `.ogg` voice notes directly, no transcode
- WhatsApp voice notes (`audio/ogg`, opus) upload to Notion as-is via
  `notion-create-file-upload` → one multipart POST to `upload_url` → use the returned
  `markdown_source` in `<audio src="file-upload://…">` inside create-pages content.
  No `ffmpeg -i in.ogg out.m4a` step needed, and they render as playable audio blocks.
- Upload the media **before** creating the page: the `file-upload://` source can go
  straight into the page's markdown, so it is one create call instead of create+update.
  Upload URLs expire in ~15 min, so don't create them and then go do something slow.
- Still no update-in-place path for `notion-meeting` (open item above) — unrelated, but
  the same page-per-run trap applies to anything that re-uploads.

### 2026-10-07 — auto-start on Zoom meetings, with a keep/discard popup
- **Want:** a Zoom meeting starts → `record` starts on its own, and a 10 s popup
  [Hebrew] [English] [Discard] lets Roy throw it away. No answer = keep, Hebrew.
- **Design:** `~/.hammerspoon/zoom_record.lua` polls every 3 s for Zoom's `CptHost`
  helper and fires on its not-running → running edge, opening `record` in an iTerm tab
  (reuses `command_runner.in_iterm`). The popup is `osascript display dialog … giving up
  after 10` run via `hs.task` (async; `hs.dialog.blockAlert` would freeze Hammerspoon).
  Its answer reaches `record` as a signal to the pid in `~/Recordings/.record.pid`.
- **CptHost = in a meeting, verified both ways:** Zoom launched 13:59:56, CptHost
  appeared 14:01:22 at join, and exited 15:39:56 when the meeting ended.
- **Trap 1 — `pgrep -f` inside `hs.execute` always matches.** `hs.execute` runs the
  command through `sh -c`, whose own argv contains the pattern; pgrep skips itself but
  not its parent shell, so "is record running?" was always yes and nothing ever
  started. Fix: `pgrep -qf 'zsh .*/bin/[r]ecord'`. The `[r]` matches the real process
  but not the literal text.
- **Trap 2 — the `hs` CLI hangs from a non-tty shell** (even with `-t 3`) while waiting
  on stdin. Hammerspoon itself was idle. Always call it as `hs -t 3 -c '…' </dev/null`.
- **Guard:** the watcher skips if any `record` is already running, including one typed by
  hand (which writes no pidfile). Two of them would fight over the default output.
- **Order matters:** traps are installed before the pid is published, since USR1/USR2
  kill by default. Language is now printed after the stop, because it can change
  mid-recording.
- **Tested live:** start→Discard and start→English→Discard (ffmpeg survives USR2, the tab
  shows `Language: en` and `Discarded:`, and the .m4a is gone). **Not yet seen:** a real
  click on the popup, or the timer firing at a real meeting join.

### 2026-10-11 — Notion page created without a Date
- **Symptom:** the 2026-10-07 meeting page
  had an empty Date; the 7 pages around it were fine.
- **Root cause:** `notion-meeting` left the Date to the headless `claude -p` call. Its
  session log shows the `notion-create-pages` call set only Meeting name + Summary.
  The prompt says "non-negotiable"; the model skipped it anyway, and nothing checked.
- **Fix:** after the page exists, `notion-meeting` PATCHes `Date` itself via the REST
  API (same keychain token as `notion-append-transcript`; header piped via `-H @-` so
  the token stays out of `ps`). Date = recording mtime in UTC. Tested by running that
  block on the 10-07 page: Date became 12:40Z (15:40 local), `is_datetime` 1.
- **Lesson:** anything deterministic (date, parent) belongs in the script, not the
  prompt. The model is only there for title + summary.
- **Related gotcha:** an auto-titled page doesn't contain the attendee's name (an
  in-person recording is all `[Me]`), so a Notion search for the attendee misses it. Pass
  the name: `record meeting "Dana"`.

### 2026-10-15 — `tbox transcribe` now splits meeting channels itself
- **Want:** GPU transcription (tbox, ivrit-ai turbo) of a `record` file with the same
  `[Me]`/`[Them]` labels `transcribe-meeting` gives locally. Before this, `tbox
  transcribe` downmixed everything to mono, so there were no speaker labels.
- **Fix (in `~/.zshrc`, MacSync):** 3+ channels → same ffmpeg pan split as
  `transcribe-meeting`, two tbox runs, merge on `.segments.txt` start times.
  `record` itself still uses the local pipeline; this is the manual/GPU path.
- **Trap:** `"c0=$mix[near]"` in zsh is an array subscript, not text, so the mix
  silently vanished and ffmpeg said only `Error : Invalid argument`. Write `${mix}[...]`.
- **Also seen:** `meeting-20261013-133104.m4a` is an unfinalized m4a ("partial file",
  `aac … END element`), so `record` never transcribed it. ffmpeg still decoded 2052 s
  of 2227 s, and speech ended at 1112 s, so nothing was lost. Check the last segment
  against the speech before assuming loss.

### 2026-10-15 — `record` transcribes on tbox; meeting-end popup stops it
- **`record`** now calls `tbox transcribe` (GPU, ivrit-ai turbo, auto [Me]/[Them]) and
  falls back to local `transcribe-meeting` if tbox is unreachable or fails. Probe is
  `timeout 20 ssh devbox true`: ssh's `ConnectTimeout` doesn't cover the Cloudflare
  ProxyCommand. Same 2-min slice, local vs tbox: local fused the opening into one
  run-on `[Them]` line; tbox kept clean turns.
- **Trap:** `${0:A:h}` inside a zsh function is the *function's* name, not the
  script's. Hoisted to `here=${0:A:h}` at top level.
- **`zoom_record.lua`:** CptHost running → not-running edge with our record still alive
  (pidfile) → popup [Keep recording] [Stop], 60 s, no answer = Stop. Stop = SIGINT,
  i.e. Ctrl-C, so record finalizes + transcribes + uploads. Hand-typed records have no
  pidfile and are never asked about.
- **Testing trap:** a backgrounded `sleep` in a non-interactive shell **ignores SIGINT**,
  so a fake-record test with `sleep` looked like the stop failed. Use a stand-in that
  installs an INT handler (perl `$SIG{INT}`), as record does.

### 2026-10-17 — one meeting split across Voice Memos + `record`
- **Case:** a meeting on 2026-10-16 = two iPhone Voice Memos (10:23, 10:42) + one `record`
  (11:54), back to back, in person. Wanted one Notion page, not three.
- **Voice Memos live at** `~/Library/Group Containers/group.com.apple.VoiceMemos.shared/Recordings/`;
  start time + duration from `CloudRecordings.db` table `ZCLOUDRECORDING` (`ZDATE` is
  Apple epoch: `+978307200`). Copy them to `~/Recordings` first — `tbox transcribe`
  writes `.txt` beside the audio.
- **Recipe:** transcribe each file separately, join the `.txt`s under `=== Part N · HH:MM ===`
  headers, `touch -t` the joined file to the first start time (notion-meeting dates the
  page from mtime), then `notion-meeting joined.txt "<title>"`. Worked first try.
- **In-person `record` file:** far channels were −91 dB. Extracted the mic channel to mono
  (`pan=mono|c0=c0`) before tbox, so the silent channel can't produce hallucinated `[Them]` lines.
- **Unfinalized** ("partial file") because Roy stopped it without finalizing — not a bug.

### 2026-10-17 — `record` silently dropped ~10% of samples (FIXED same day)
- **Symptom:** recordings decoded to 84–92% of their wall-clock length (10-16: 694 s of
  786 s), so transcript timestamps drifted ~90 s behind by the end. pts rose evenly with
  no jump: thin dropouts spread over the whole file. Ratios: 10-07 12:36 **84%** (48k) ·
  10-07 14:02 100% (16k) · 10-11 87% (48k) · 10-12 88% (24k) · 10-13 92% (24k) · 10-16 88% (48k).
- **Check:** `ffprobe -count_packets` → `nb_read_packets*1024/sample_rate` vs wall clock.
  `format=duration` alone LIES (reports the pts span); decode to see the truth.
- **Root cause: ffmpeg's avfoundation input, not the aggregate.** `libavdevice/avfoundation.m`
  keeps ONE audio buffer slot; each CoreAudio callback overwrites it (`CFRelease` + replace).
  When the slot is empty, `fftools/ffmpeg_demux.c` sleeps `av_usleep(10000)` — measured
  **11.90 ms** on this Mac. 48 kHz buffers are 512 frames = **10.67 ms**, so ~1 in 10 is
  overwritten before it is read: predicted 10.67/11.90 = 89.7%, measured 89–90%.
- **Proof it isn't the aggregate / the encoder / the date:** 60 s captures — Meeting Input
  AAC 89.5% · Meeting Input raw PCM 89.1% · built-in mic alone 90.2% · BlackHole alone 89.6%.
  The loss predates 10-11 (10-07 12:36 was 84%); the one clean file was 16k, where a
  buffer lasts 32 ms. ffmpeg 9.0.1 throughout (since 08-26); `record` unchanged since 10-07.
- **Ruled out:** `-thread_queue_size 4096` (90.2%, the loss is upstream of that queue);
  avfoundation has no buffer option (`ffmpeg -h demuxer=avfoundation`).
- **Unexplained:** the 24k files lost 8–12% too, though 512 frames at 24k = 21 ms. Likely
  the IO buffer is time-based (~10.67 ms) rather than 512 frames; not verified.
- **Fix:** `meeting-capture.swift` (new, built by `install.sh` into `~/bin`) records
  Meeting Input with an AudioQueue, 8 × 100 ms buffers, at the device's own rate and
  channel count, writing raw f32le to stdout. `record` pipes it into ffmpeg, which now
  only encodes (same AAC + fragmented mp4). Stop path unchanged: `$!` is ffmpeg (last in
  the pipeline), INT → ffmpeg finalizes → meeting-capture gets EPIPE and exits. Any
  buffer still lost shows up as a sample-time gap: "lost N frames" on stderr.
- **Second bug found on the way: the last channel was gutted.** ffmpeg's default layout for
  3 channels is `2.1`, so BlackHole R (c2) was LFE and AAC cut it to bass: in old files
  c2 is **−96 dB above 1 kHz** vs −32 dB on c1. [Them] survived only because the far mix
  averages c1+c2. Fix: `-ch_layout 3.0`. Tone test: 3.0 keeps c0/c1/c2 in order through
  AAC (same as wav); 2.1 drops even a 440 Hz tone on c2 to −81 dB. Old files keep it.
- **Verified:** 5-min live `record` (RECORD_CONTROL mode, USR2 → en, INT stop) =
  299.20 s decoded / 299.26 s wall = **99.98%**, 48 kHz, layout 3.0. c0 = room noise
  (−53 dB), c1/c2 = BlackHole identical and full-band. `say -a 61` (BlackHole) × 30
  sentences → `tbox transcribe` gave all 30 as `[Them]`, none as `[Me]`. Mic speech on
  [Me] not re-tested (speakers were muted); c0 is the same index as before.
- **Test traps:** `join` maps mono inputs to FC, so a 3-tone test file is c0=2nd, c2=1st
  tone — check the plain wav before blaming the encoder. Measure a piped capture against
  **wall clock**, never `-t N` (raw PCM pts come from the sample count, so it always reads 100%).
  Run `record` copies from a scratch dir with a stub `notion-meeting` beside them (found
  via `${0:A:h}`) to test end-to-end without creating Notion pages.

### 2026-10-18 — WhatsApp call: the other side recorded as pure silence (FIXED same day)
- **Symptom:** `meeting-20261018-133732` (WhatsApp desktop call): far channels exact −inf
  for the whole call; mic fine. Output was on Meeting Output; a test `afplay` DID reach
  BlackHole, so the routing worked — WhatsApp just never played into it. It has no
  speaker setting; setting the *system-sound* output to Meeting Output mid-call didn't help
  (it likely binds its device at call start — not verified).
- **Fix: drop BlackHole + output switching; capture the far end with a CoreAudio process
  tap** (`CATapDescription(stereoGlobalTapButExcludeProcesses: [])`, macOS 14.2+). The tap
  hears every app whatever device it plays to, even with the speakers **muted** (tested).
  `meeting-capture` builds a private aggregate = default mic + tap (mic first, tap's 2
  channels last, so `transcribe-meeting`'s near/far split is unchanged). `record` no
  longer touches the output device; `meeting-devices` deleted. (Built-in mic now shows as
  1 channel in the aggregate → files are 3-ch, not 5.)
- **Trap 1 — permission, silently.** The tap needs "System Audio Recording" for the
  *responsible* app (iTerm). iTerm has no `NSAudioCaptureUsageDescription`, so macOS
  never prompts; ungranted taps deliver exact zeros, no error. Grant by hand (Settings →
  Screen & System Audio Recording → System Audio Recording Only → + iTerm) and restart
  iTerm. Processes under a tmux server started by the old iTerm keep the old state; test
  from a fresh window (`osascript -e 'tell application "iTerm" to create window with
  default profile command "zsh script.sh"'`). Check with private
  `TCCAccessPreflight("kTCCServiceAudioCapture")` (0 = granted, 2 = undecided);
  `meeting-capture` now warns at start when it isn't 0.
- **Trap 2 — AudioQueue reads zeros from a tap aggregate**, even granted, while an
  IOProc (`AudioDeviceCreateIOProcIDWithBlock`) on the same device gets the audio. The
  aggregate delivers one buffer per stream (mic, tap) → interleave them by hand.
- **Trap 3 — the tap stalls the whole aggregate when nothing is playing**: zero IOProc
  callbacks, mic included, until any sound plays. Fix: `meeting-capture` plays silence to
  the default output (AudioQueue output) for its lifetime. Verified: 30 s idle + beeps →
  mic throughout, beeps on the tap, 60.03 s decoded for 60 s, no lost frames.
- **Not a bug:** ffmpeg flushes the m4a in 256 KiB chunks (≈21 s at 96 kb/s), so a live
  file is 28 bytes for the first ~20 s. Don't diagnose a recording younger than that.
- **Unverified:** a real WhatsApp call through the tap (only `afplay` tested), and output
  device switching mid-recording (AirPods).
- **Today's file:** far channel is silent → its `[Them]` lines, if any, are hallucinated.

### 2026-10-18 — `tbox transcribe -l en` now uses Qwen3-ASR (vLLM), not Whisper large-v3
- **Why:** the 09-29 econ bake-off (`econ/CLAUDE.md`) had Qwen3 beat Whisper on jargon, but
  only the lecture pipeline used it; `record` English meetings still got large-v3.
- **How:** the tbox script (MacSync `dot_local/share/tbox/executable_transcribe`) execs
  `~/envs/asr/bin/python` and calls `econ/transcribe.py:_transcribe_qwen_torch` from tbox's
  clone `~/projects/Starling` — so **that clone must exist and be pulled** for econ fixes
  to apply; missing env/clone → silent fallback to large-v3. Hebrew unchanged (ivrit.ai).
  Context/PROMPT IS used on this torch path (only mlx ignores it).
- **Check:** `say` clip with econ terms → all right except "two-stage" → "II-stage" (synthetic
  voice?); ~3 min per call, mostly vLLM startup (paid twice per `record`: near + far).
  vLLM chatter lands in `.segments.txt`; the [Me]/[Them] merge reads only timestamp lines.

### 2026-11-13 — `record` opens a Notion page for Roy's own notes at the start
- **Want:** a Meeting Notes page exists (and is open in the Notion app) while the
  meeting runs, so Roy can type notes; the agent fills it in afterwards. Every meeting
  page starts with a `## My Notes` section.
- **Design:** `notion-meeting-page <title> <utc-date>` (REST, `Notion-Version: 2025-09-03`
  — the first that takes a `data_source_id` parent) creates the page with Date and an
  empty My Notes section, prints the id. `record` runs it in the background after
  ffmpeg starts (no audio cost), title = `Meeting YYYY-MM-DD HH:MM` unless named, Date =
  start time, then `open notion://www.notion.so/<id>`. `notion-meeting` now **updates**
  `NOTION_PAGE` (or makes a page with the helper, dated from mtime) — the model gets only
  `notion-update-page`: `update_properties` (name + Summary) and `insert_content` at
  `end`. This closes the old "no update-in-place path" open item: rerun with
  `NOTION_PAGE=<id> notion-meeting …`. Date PATCH removed (the helper sets it).
- **Tested:** fake 3-line transcript into a test page → My Notes on top, Action Items +
  sections, Transcript last, renamed by the model; test page trashed.
- **Hyper+R** (Hammerspoon `init.lua`, MacSync) = `record` in a new iTerm tab.
- **Not yet seen:** a full real `record` run; whether the summary should also read Roy's
  My Notes (it doesn't — the model is told only not to touch them). Discard (USR1)
  leaves the page in Notion.

### 2026-11-13 — cleaned for a public repo
- Meeting Notes data source id moved out of `notion-meeting-page` into the Keychain
  (`-a notion-meeting -s notion-meetings-ds`, or env `NOTION_MEETINGS_DS`); README shows setup.
- Attendee names and a street name removed from this log; MIT LICENSE added. History rewritten
  2026-11-27 to remove them (and the id) from older commits too (below).
- Keep it this way: no attendee names, meeting content, or Notion ids in tracked files.

### 2026-11-27 — history rewritten to drop names, a title, a quote and the Notion id (Roy)
- **Why:** before linking the repo from roykisluk.com. The 2026-11-13 cleanup fixed only the current files;
  53 commits still held three attendee first names, one meeting title, a quoted voice note and the Meeting
  Notes data-source id. Same choice as the Resume repo (see its CLAUDE.md, 2026-11-13).
- **Fix:** `git filter-repo --replace-text R --replace-message R` with every rule written as `regex:`, the
  specific rules first (each one turns the old line into exactly the wording that 770eee0 later used), then
  catch-alls (`NAME-REMOVED`, `TITLE-REMOVED`, `QUOTE-REMOVED`; the id → `NOTION-DS-REMOVED`). No file dropped:
  no audio, transcript or token was ever committed. Force-pushed `main` (no ruleset on this repo, no forks).
- **Trap:** filter-repo applies all `literal:` rules **before** any `regex:` rule, whatever the file order. The
  first trial's catch-all literals fired first, so the specific regexes matched nothing. Make them all regex.
- **Verified** on a fresh GitHub clone: `git log -p --all` greps 0 for the names, the title, the quote and the id;
  HEAD tree hash unchanged (`f2aff25`), so the current files are byte-identical; 53 commits kept; both self-checks
  (`notion-append-transcript --self-check`, `srtfix.py --demo`) pass. Clones on tbox and Ubuntu had nothing
  unique and were reset to `origin/main` + `gc --prune=now`. Backup of the old history:
  `~/Backups/Transcriber-pre-rewrite-2026-11-27.git` (Mac only).
- **Left on purpose:** a test page id in `notion-append-transcript`'s self-check (Roy's call), and the
  TAU email on 4 old commits' author line (not in scope; Roy can ask for a mailmap rewrite).
- **Still reachable:** after the push GitHub still served the old commits (their diffs show the removed names),
  and the public activity feed lists the force-push with the old head SHA, so a visitor can click through to
  them. Only GitHub Support can purge that (name the repo and the old SHAs, from the backup mirror). Self-service
  alternative: delete + recreate the repo (it had 0 stars, forks, issues). **Roy, 2026-11-27: leave it, not worth
  it.** What stays exposed: three first names with meeting dates, one meeting title, a street name, a dead
  Notion id; no secrets. Never write
  old SHAs in tracked files.
- **Rule:** any older clone must be reset, not pulled, or its next pull merges the old history back in.

### 2026-11-27 — meeting page left half-done: transcript appended, no summary or title
- **Symptom:** the 2026-11-26 17:30 `record` page had My Notes + Transcript, but kept the tentative
  `Meeting YYYY-MM-DD HH:MM` title, an empty Summary, and no summary sections. `record` did not report an error.
- **Root cause:** the headless `claude -p` summary session had **no Notion tools**. Its session log shows
  ToolSearch for "notion" returned nothing (only chrome-devtools was listed as failed), so the claude.ai
  connector simply wasn't loaded yet in that run. The model wrote a "couldn't fill the page" reply, but
  **`claude -p` exited 0**, and `notion-meeting` trusted only the exit code, so it went on and appended the transcript.
  The same call a day later found the connector fine (via ToolSearch). So this is intermittent, not a broken config.
- **Fix:** `notion-meeting` now counts the step as done only when the reply is literally `done`
  (case, spaces, `.` and `*` ignored); otherwise it retries up to 3× (30 s apart), then fails with
  the retry line **before** the transcript append.
- **How to find it next time:** headless runs leave a session log in `~/.claude/projects/<cwd>/*.jsonl`;
  grep for "filling in one existing Notion meeting page" and read the tool calls.
- **Trap for the retry:** if the transcript is already on the page, rerunning `notion-meeting` appends it a
  second time and puts the summary *below* it. Fill such a page by hand (insert the summary above `### Transcript`).
- **Open:** that run also left no `.segments.txt` and took ~1 h, which looks like the Mac fallback rather than tbox
  (not checked; nothing captured the terminal output).

### 2026-12-08 — Hyper+R moved to cmux; discard also trashes the Notion page
- **Want (Roy):** Hyper+R starts `record` without a terminal in front (only the Notion notes page), and
  Ctrl+C within 10 s throws away both the recording and the page.
- **Design:** Hammerspoon (`init.lua`, MacSync) opens a cmux workspace with ⌘N, pastes
  `RECORD_CONTROL=~/Recordings/.hyper-record.pid record`, then hides cmux. The cmux CLI can't be used:
  its socket is `cmuxOnly` (processes started inside cmux). For 10 s a global Ctrl+C hotkey sends USR1.
- **Fix in `record`:** discard now trashes the page (`PATCH /v1/pages/<id> {"in_trash": true}`), waiting up to
  25 s for the background page creation. Closes the 2026-10 note "Discard (USR1) leaves the page in Notion"
  (zoom_record's Discard benefits too). Trash call tested on a throwaway page.
- **Cost:** RECORD_CONTROL skips the English prompt, so Hyper+R recordings are Hebrew.
- **Not yet tested:** a live Hyper+R → Ctrl+C run (Roy declined the automated test).
- **First live run (same day) failed:** Roy's Ctrl+C reached the cmux terminal, not Hammerspoon's global
  Ctrl+C hotkey (console: hotkey enabled 09:26:54, deleted by the 10 s timer, never fired), so `record`
  stopped and transcribed a 1 s file. Why the hotkey missed it is unknown (cmux was front at the time).
  **Fix:** `RECORD_DISCARD_WINDOW=<s>` makes `record` treat SIGINT in the first <s> seconds as discard;
  Hyper+R sets 10. Both paths now discard. Dry-run with a fake `MEETING_CAPTURE` (`cat /dev/zero`):
  INT at ~3 s → `Discarded`, `Notion page trashed`.
- **Also seen:** `Error closing file: Immediate exit requested` — ffmpeg got two SIGINTs (the tty's and the
  relay), so the 2026-08-11 claim that ffmpeg doesn't get the terminal's SIGINT doesn't hold here. Not fixed;
  fragmented mp4 loses at most the last ~5 s.
- **Then (Roy):** the command was typed into the cmux shell but never ran — the synthetic Return got lost.
  **Fix (MacSync):** Hammerspoon writes the command to `~/.cache/cmux-run-next` and presses ⌘N only; a
  one-shot `precmd` hook at the end of `.zshrc` (cmux shells only, file < 10 s old) runs it before the first
  prompt. Tested: command runs, shell functions resolve, Ctrl-C interrupts it and the shell survives.
- **Discard closes the Notion tab (Roy, same day):** `record` now runs `RECORD_ON_DISCARD` after a discard,
  with `RECORD_PAGE_TITLE` set; Hyper+R passes `hs -c "closeNotionTab(...)"`, which focuses the Notion window
  whose title (= active tab's page title, e.g. `Meeting X | <workspace>`) contains it and presses ⌘W. A tab
  Roy has since left is not touched. Tested on a throwaway page: window title matched, tab closed.

### 2026-12-09 — `record --project <key>` files the page in a project's meetings database
- **Want (Roy):** each research project now has its own Notion meetings database on a page shared with that
  project's people; a meeting should land there directly instead of in the private Meeting Notes, and Roy picks
  the project himself (a model guessing it could show a private transcript to the wrong people).
- **Design:** `record --project <key>` exports `NOTION_PROJECT`; `notion-meeting-page` then reads the Keychain item
  `notion-meetings-ds-<key>` instead of `notion-meetings-ds`. The env var reaches `notion-meeting`, so its own
  page creation and the printed retry line follow it. No flag = Meeting Notes, as before. Hyper+R and the Zoom
  auto-start pass no project yet, so their meetings still go to Meeting Notes.
- **Setup:** the project databases share Meeting Notes' columns (Meeting name, Date, Summary), so the summary step
  and the transcript append work unchanged. The integration must be connected to each project page;
  `NOTION_PROJECT=<key> notion-meeting-page --check` (a read-only GET of the data source) prints `ok: <title>`,
  and printed `404` for both keys until Roy connects it. Ids live only in the Keychain (public repo).

### 2026-12-21 — `meeting-tasks`: Roy's notes become to-do rows, and the planner starts
- **Want (Roy):** after a recording, the page files itself under its project, each note becomes a to-do row (short
  title, the note verbatim as the body), and the research pipeline starts without a message.
- **Design:** `notion-meeting` starts `meeting-tasks <page>` when the transcript is in. It waits up to 2 h for exactly
  one *Project* on the page (never guessed: the project decides who can read the transcript), moves the page, makes the
  rows, and calls the pipeline's `agents/plan-next` over ssh. Log: `~/Recordings/meeting-tasks.log`.
- **Keychain:** `notion-meetings-ds-<Project>` and `notion-tasks-ds-<Project>`, `<Project>` being the option's exact
  text. `record --project <key>` uses the same items, so its key is now that text too.
- **Verbatim:** the model sees the notes only to write titles, with no tools; the script copies the blocks. An image or
  file cannot be copied, so it becomes a link to the meeting page.
- **Where the notes end:** the summary starts with a heading 3, which Roy may also use in his notes, so `notion-meeting`
  now adds a heading 2 "Summary" first (`--mark`) and `meeting-tasks` refuses a page without it.
- **Detached on purpose:** Hammerspoon starts no new recording while `record` runs, so a 2-hour wait inside it would
  lose the next Zoom meeting.
- **No duplicates:** a meeting that has rows gets no more; a failure trashes the rows of that run; writes are repeated
  only on 429, since after a timeout the row may exist.
- **A move loses new attendees:** a multi-select value the target database does not list yet is dropped with no error
  (tested 2026-12-21: a new name vanished, a listed one stayed). So the script reads the names first and writes them back after.
- **Tested:** `meeting-tasks --self-check` (a fake Notion). A move through the Notion connector kept the page id, body,
  Date and Attendees. On 2026-12-23 the script ran against the real API with `--no-start`: a test page moved with its
  date and both attendees (one new to the target list), and its two notes became two linked Inbox rows, the nested
  bullet kept. Not covered: a real recording, and the call to `plan-next`.
- **Connect the integration to each project page:** without it every call on that project's databases returns 404.
  Notion: ••• → More → Connections → the integration → Add to page. Its databases inherit the access; check with
  `notion-meeting-page --check`. A new project needs this too.
- **A rerun after the move failed** ("the page has no Project field") → the project databases have no such field, so the
  script no longer knew the project → it now matches the page's database to the Keychain items, counting only names
  that have both a meetings and a tasks item, since an old item may hold the same meetings id.
- **Notion links open the desktop app** (a browser script kept pulling it to the front) → the web page hands over to
  the app on a Mac → give the tab a Linux user agent (CDP `Emulation.setUserAgentOverride`) before loading the page.

### 2026-12-23 — `meeting-tasks` asks before anything is planned; two projects; every failure on Matrix
- **Want (Roy):** a meeting may be about two projects; not every note is a task, nor every task his; people add rows by hand
  during the meeting; and he wants a numbered list on Matrix to approve or change before the pipeline plans.
- **Sorting:** one `claude -p` call with no tools gives each note a kind (for the pipeline, his by hand, someone else's, not a
  task), a project, an owner and a title; the script still copies the note itself. Unsure = listed as a task, since a wrong
  one is dropped in a word and a missing one is never seen. A reply that fails the checks lists every note as a task.
- **Code over model:** a heading that is exactly a project's name decides the project; a row's own Owner decides whose it
  is; names that are not in the Owner list are thrown away.
- **Two projects:** the page moves to the first and a full copy goes to each other one (Roy's choice,
  12-23). Each row links to its own project's page.
- **Rows added by hand** used to make the script skip every note, because its "already has rows" test counted them. → The
  test is gone. What is done is written to `~/Recordings/.meeting-tasks/<page>.json` after every step, and a rerun goes on
  from there. The self-check stops the run at each of 12 points and reruns it: same rows, none twice. This replaced the
  look-up of a moved page's project in the Keychain (added this morning).
- **No notes:** tasks suggested from the summary go on the list; a row is made only for those he approves.
- **The list** goes to the pipeline's `agents/propose` over ssh, which posts it, waits, and starts the planners.
- **`tell-roy`:** every failure of `record` and `meeting-tasks` goes to Matrix, through the pipeline machine or, when that is
  down, straight from the Mac; offline, it tries for 12 hours. Before, a failed transcription or summary was only printed
  in a hidden terminal. **Not covered:** the Mac dying or restarting between the recording and the transcript.
- **Tested:** self-check; the real API and the real model on throwaway private databases (6 notes and 2 open rows, all sorted right;
  30 s); a rerun did nothing. **Not yet run:** a real recording.
