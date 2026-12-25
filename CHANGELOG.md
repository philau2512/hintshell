# Changelog

All notable changes to HintShell will be documented in this file.

## [0.4.4] - 2026-12-25

### Improvements & Bug Fixes
- **Release CI macOS arm64 cross-compile**: build `aarch64-apple-darwin` on `macos-15-intel` so releases no longer stall waiting for congested `macos-latest` arm64 runners.

## [0.4.3] - 2026-12-25

### Improvements & Bug Fixes
- **Avoid `npm postinstall` hang on Windows**: `runInit` in `scripts/npm-install.js` now isolates `hintshell init` stdio (`["ignore", "pipe", "pipe"]`) and destroys pipe ends on exit, while `start_daemon` and Windows `uninstall_assets` clear `HANDLE_FLAG_INHERIT` on parent stdio around `spawn()`.
- **Deterministic partial-download cleanup**: `downloadFile` now waits for the `WriteStream` to close before unlinking `dest`, fixing a POSIX race where an in-flight `fs.open` recreated a truncated file after rejection.
- **Release CI macOS runner**: route `x86_64-apple-darwin` to `macos-15-intel` to reduce contention on the `macos-latest` arm64 runner pool.

## [0.4.2] - 2026-12-25

### Improvements & Bug Fixes
- **No console window flashes on Windows**: `ProcessRunner` in `hintshell-core` now spawns child tools (`git`, `docker`, `zoxide`) with `CREATE_NO_WINDOW` (`0x08000000`) and `stdin(Stdio::null())`, preventing hidden/blank terminal windows from flashing while typing suggestions in Git Bash.
- **Daemon & helper process launch hygiene**: `hs start`, `hs status`, `hs stop`, `hs uninstall`, and `overlay_keys` use `CREATE_NO_WINDOW` for background/helper processes on Windows instead of `DETACHED_PROCESS` or default console inheritance.
- **Reduced subprocess churn**: increased `ProcessRunner` cache TTL from `2s` to `10s` for dynamic context candidates.

## [0.4.1] - 2026-11-25

### Improvements & Bug Fixes
- **npm install no longer depends on one unpacker**: `postinstall` unpacks the Windows release with `System32\tar.exe` (bsdtar) first, then `.NET ZipFile`, then PowerShell 7 and finally Windows PowerShell `Expand-Archive`. On machines where the auto-loaded `Microsoft.PowerShell.Archive` module is broken or blocked by policy, the install previously died with `CouldNotAutoloadMatchingModule`; it now places the binaries regardless. `tar` is resolved by absolute path because Git Bash puts GNU tar first on `PATH`, and GNU tar cannot read a zip.
- **Extraction is judged by what landed in `vendor/`**: an unpacker that exits `0` but leaves no `hintshell`/`hintshell-core` now falls through to the next one instead of reporting a successful install.
- **Real lock release before overwrite**: the installer waits until no `hintshell-core.exe`/`hintshell.exe` process survives the daemon stop, and retries extraction once if a lock was still held.
- **Truncated assets are refused**: the downloaded byte count is compared with `content-length`, and a completion line is printed after the milestone lines, which previously made a 7 MB asset look cut off at "Downloaded 5/7 MB".
- **Failure advice matches the failure**: a PowerShell module error now points at `Get-Module -ListAvailable Microsoft.PowerShell.Archive` and `Get-ExecutionPolicy -List` instead of sending the user to stop a daemon that was never the problem.

### Testing
- `scripts/npm-install.test.js` packs a release-shaped archive, poisons `PSModulePath` with a `Microsoft.PowerShell.Archive` copy that cannot load, and asserts that the old single-cmdlet path fails while the shipped chain still installs.
- The release workflow now runs the installer tests before the build, so a packaging regression cannot ship again.

## [0.4.0] - 2026-11-24

### New Features
- **Advisory overlay keys (live Bash/Zsh overlay)**:
  - `Tab` or `→` accepts the highlighted command, `Alt+→` accepts only the next word, `Esc` hides the panel for the rest of the line and `Ctrl+Space` brings it back without typing.
  - Readline chords the overlay does not consume now reach the shell instead of vanishing: `Ctrl+R`, `Ctrl+D`, `Ctrl+L`, `Ctrl+W`, `Ctrl+A`/`Ctrl+E`, `Ctrl+`arrows, `PageUp`/`PageDown`, `Insert` and `F1`–`F12`.
  - Cursor keys keep their modifiers, so `Ctrl+Left` is still a word motion rather than a plain `←`.
- **Protocol markers on every shell**: the Bash and Zsh hooks report the working directory, end-of-prompt, continuation and startup phase, so suggestions follow `cd` and stop shadowing a heredoc or an open quote.
- **Readable suggestion rows**: each row carries a match-tier tag (`≈` typo-tolerant, `~` substring/fuzzy, none for a plain prefix or contextual hit), a source label (`here`, `history`, `most used`, `starter`, `path`, `git`, `docker`…) and a usage count, and risky commands are marked `[!]`. The README gains a "How to read a suggestion row" legend.
- **Adaptive layout**: the frame never exceeds the terminal width, collapses to a compact list below 64 columns, and falls back to dim ghost text when there is no room to draw a box.
- **Diagnostics**: `HINTSHELL_TRACE_KEYS=1` appends one line per keystroke to `~/.hintshell/keys-trace.log` (the key, the tracked/dismissed flags, the shadowed buffer, the row count), which makes "it stopped suggesting" reportable from text.
- **`hs config`** prints the effective configuration and reports each unknown or out-of-range value in `config.toml` exactly once.

### Improvements & Bug Fixes
- **Marker wire format moved to OSC 5522** *(breaking between hook and wrapper, see Upgrade notes)*: Windows ConPTY re-maps bare `0x1e`/`0x1f` control bytes through the console codepage, so the previous RS/US markers reached the screen as `▲HINTSHELL_CWD:C:\Users\me▼` and made the prompt flicker on Backspace. Escape sequences pass through ConPTY unchanged and a terminal that does not implement OSC 5522 ignores it, so a leaked marker is now invisible instead of garbage. The legacy byte shape and its post-translation glyph shape are still filtered, so an old generated rcfile cannot print marker text.
- **PowerShell arrow keys restored**: the handlers were built with `.GetNewClosure()`, which clones the defining scope, so `↑`/`↓` moved a throwaway copy of the selection and the panel never changed. They are plain scriptblocks now and derive the direction from the key event PSReadLine passes in.
- **`Ctrl+U` recovers the overlay**: after history recall or a paste, discarding backwards from the end of the line proves the line is empty, so suggestions resume on the next keystroke instead of waiting for `Enter`.
- **Ranking honesty**: the client-side prefix/substring filters that hid the engine's typo and fuzzy tiers were removed, and destructive candidates are refused by the silent one-keypress accept path, which now requires an explicit `Tab`.
- **Risk and tier reach the PowerShell overlay**: the daemon projection dropped both fields, so `[!]` and `≈`/`~` could never appear there; `Test-HSDestructive` falls back to a local high-confidence list when an older daemon sends no risk field.
- **Starter catalogue**: 29 descriptions rewritten, the duplicate PowerShell copy is byte-identical to the embedded one, and a drift-guard test fails if they diverge again.
- **Presentation consistency**: fabricated `(0x)` counters removed, footer hints unified across the Rust and PowerShell surfaces, TrueColor gradients quantised to the 256-colour cube when `COLORTERM` is absent, and colour is never the only signal.
- **Config and init**: warnings no longer print twice per load, and `hs config` stops advertising a component that is not shipped.

### Testing
- `cli/tests/overlay_keys.rs` drives the real wrapper inside a real ConPTY with real keystrokes and asserts on the bytes that would reach the screen, which is the only layer that can see ConPTY's byte translation.
- `scripts/test-marker-gate.sh` covers marker authorisation across nested, unwrapped and re-sourced shells; `scripts/test-marker-conpty.sh` proves no marker text survives on a live stream.
- `scripts/test-overlay-layout.ps1` adds source-contract rules plus a behavioural test that invokes the bound PSReadLine scriptblocks with synthetic key events against shared module state.
- 61 CLI and 52 core unit tests, 6 ConPTY integration tests.

### Upgrade notes
- Reopen your Git Bash, WSL and PowerShell windows after upgrading so a new wrapper is paired with a new hook.
- `~/.hintshell/git-bash-fast.bashrc` is written once by `hs init --git-bash-fast`. The compatibility filter keeps an old copy harmless, but re-running that command restores the continuation marker used to hide the panel inside a heredoc or an open quote.

## [0.3.16] - 2026-08-25

### Improvements & Bug Fixes
- **Zero-Flicker Live UI Overlay**:
  - Eliminate visual flickering during rapid typing by replacing proactive screen clearing with atomic in-place frame overwriting.
  - Retain existing overlay frame smoothly until new suggestion results arrive, eliminating blank gap frames.
  - Automatically prune trailing lines when transitioning between different suggestion list heights in a single stdout write.
  - Fix prompt overlay clearing when deleting the input buffer to empty via Backspace / Delete, ensuring immediate re-triggering upon typing new characters.
  - Synchronize atomic overwrite mechanics across both Rust Live PTY and PowerShell PSReadLine overlay modules.

## [0.3.15] - 2026-08-22

### New Features
- **Apple Intelligence Glow Theme**:
  - Add `border_color = "apple"` with aliases `siri`, `apple-intelligence`, `glow`, and `neon`.
  - Render a smooth 24-bit TrueColor perimeter gradient from Siri cyan and blue through violet, magenta, coral, and amber.
  - Use a Siri-blue frosted selected-row background with consistent highlight restoration, preventing background-color artifacts inside matched command text.

## [0.3.14] - 2026-08-22

### New Features & Enhancements
- **Smart Directory Navigation (`cd`)**:
  - Contextual `cd` directory completion: automatically lists child directories in the current working directory (`cwd`), sorted by most recent modification time (`mtime`).
  - Out-of-the-box shortcut suggestions for `cd ..` (parent directory) and `cd -` (previous directory).
  - Balanced hierarchy ranking: The highest-scoring historical/frequent command retains the **#1 Top Slot**, with real-world directory candidates immediately following beneath.
- **Deep Context Engine**:
  - Automatically identifies project stack markers (`pnpm-lock.yaml`, `bun.lockb`, `yarn.lock`, `Cargo.toml`, `docker-compose.yml`, `.git/index`) to recommend contextual dev, build, test, and git workflows.
- **Typo Tolerance & Fuzzy Substring Matching**:
  - Tolerates single-character command typos (Levenshtein distance $\le 1$ for common slips like `gti`, `dcoker`...).
  - Case-insensitive substring (`contains`) fallback matching when exact prefix matches are unavailable.
- **Customizable UI Config (`~/.hintshell/config.toml`)**:
  - Automatically generates `~/.hintshell/config.toml` on `hintshell init` or on first interactive shell launch.
  - Multi-palette popup border customization (`border_color`: `apple`/`siri`/`glow`, `rainbow`/`gemini`, `purple`, `blue`, `cyan`, `green`, `yellow`, `orange`, `pink`, `magenta`, `minimal`).
  - Configurable suggestion count limit (`max_visible`) and inline preview toggle (`ghost_text`).

## [0.3.13] - 2026-08-21

### Bug Fixes
- **Git Bash Fast overlay rendering**: Fix newline injection and dual-cursor desync in Windows ConPTY by restoring exact relative cursor coordinates via `MoveTo` and eliminating non-printable control byte leaks from `PROMPT_COMMAND`.
- **Git Bash Fast Tab completion**: Synchronize buffer replacement and discard delays so Tab acceptance cleanly stays on a single line without leaving duplicate command artifacts.

## [0.3.12] - 2026-08-21

### Bug Fixes
- **Git Bash startup tracing**: `HINTSHELL_TRACE_STARTUP` now enables terminal and file trace output only when explicitly set to `1`; setting it to `0` keeps diagnostics disabled.
- **PowerShell update completion**: Keep the active module loaded while `hs update` restarts and verifies the daemon, preventing a successful npm update from incorrectly reporting missing private daemon helpers.

### Improvements
- **Update version check**: `hs update` compares the installed CLI version with npm `latest` before stopping the daemon or running npm lifecycle scripts, and exits cleanly when the installed version is current.

## [0.3.11] - 2026-08-21

### Improvements
- **PowerShell overlay responsiveness**: Remove intentional key-handler delays, bound named-pipe connection and response waits, and cancel predictor IPC when its deadline expires so typing, pasting, and Enter remain responsive.
- **Daemon concurrency**: Process named-pipe clients independently so a slow client does not delay suggestion requests from other terminal sessions.
- **Interactive regression harness**: Run manual checkpoints through the real PSReadLine input loop, allowing overlay suggestions and registered key handlers to be tested in a disposable PowerShell session.

### Testing
- **Overlay coverage**: Add operator-driven checks for slow and rapid typing, single-line and multiline paste, plus Enter behavior when the daemon is available or offline.

## [0.3.10] - 2026-08-21

### New Features
- **History retention**: The daemon removes only user-recorded commands that have not been used for 90 days and were used fewer than three times. Commands from the default catalog remain protected.
- **Manual pruning**: Run `hs history prune --dry-run` to preview the default 90-day cleanup, or provide `--days <N>` for an explicit retention period. Run without `--dry-run` to remove the reported candidates.

### Improvements
- **Bounded maintenance**: Automatic history cleanup runs during daemon startup at most once every 24 hours, outside the suggestion input path.
- **Context cleanup**: Pruning removes matching per-directory history records in the same SQLite transaction.

## [0.3.9] - 2026-08-21

### Improvements
- **Git Bash Fast startup**: Add an opt-in `hs init --git-bash-fast` profile that starts the live Bash overlay directly through the managed HintShell launcher, uses a minimal isolated rcfile, and keeps the user’s `.bashrc` and `.bash_profile` untouched.
- **Startup path**: Generate a static Bash hook, defer daemon startup away from initial prompt rendering, and record command history asynchronously so the prompt remains responsive.
- **ConPTY compatibility**: Use stable ASCII internal markers for prompt and working-directory synchronization through Windows ConPTY.

### Bug Fixes
- **Bash rcfile loading**: Start the live child with `bash --rcfile <managed-file> -i`; this avoids the incompatible `--norc` combination that prevents Bash from loading the requested rcfile.
- **Bash job notifications**: Detach asynchronous command-history writes with `disown`, preventing `[N]+ Done ...` messages from appearing at later prompts.

### Diagnostics
- **Opt-in startup trace**: `HINTSHELL_TRACE_STARTUP=1` records wrapper, ConPTY, rcfile, and first-prompt timing to `~/.hintshell/startup-trace.log` without relying on terminal output that can be cleared during initialization.

## [0.3.8] - 2026-08-04

### Bug Fixes
- **Windows update progress**: `hs update` runs npm lifecycle scripts in the foreground, showing release download and setup output while using bounded npm network retry and timeout settings.
- **Safe updater shutdown**: npm lifecycle cleanup stops only the live `hintshell.exe bash` wrapper and daemon, so it does not terminate the CLI process performing the update.
- **Update efficiency**: Remove the redundant `hintshell init` after npm postinstall, reducing the time before the daemon is restarted.

### Documentation
- **Installer visibility**: Recommend `--foreground-scripts` for manual installs so users can observe download, extraction, and setup progress.

## [0.3.7] - 2026-08-03

### Bug Fixes
- **Installer lifecycle**: Stop both daemon and live wrapper before replacing binaries, use a bounded release download, and extract Windows ZIP archives with PowerShell instead of Git Bash `tar`.
- **Isolated configuration**: Support test-specific home, shell-profile, and data paths so installer validation does not modify user configuration.

### Testing
- **Installer coverage**: Add redirect, timeout, local fixture, and isolated PowerShell/Git Bash installation validation.

## [0.3.6] - 2026-03-14

### Bug Fixes
- **Windows release build**: Compile Unix raw-TTY passthrough only on Unix targets and ignore Unix-only prompt markers in the Git Bash event loop, restoring Windows CI builds.

## [0.3.5] - 2026-03-14

### Bug Fixes
- **Interactive TTY passthrough**: The Unix live wrapper now forwards raw terminal input while a command runs and restores the overlay at the next prompt. Interactive programs such as `gh auth login`, `fzf`, editors, and password prompts can receive their native key input.

## [0.3.4] - 2026-07-30

### New Features
- **macOS Bash/Zsh live overlay**: `hs init` enables the realtime Unix PTY-backed overlay for interactive macOS Bash and Zsh by default; no environment-variable opt-in or manual shell-profile edits are required.

### Improvements
- **Bash login-shell setup**: On macOS, `hs init` manages a dedicated block in `~/.bash_profile` that loads `~/.bashrc`, allowing the Bash overlay to start reliably in Terminal and iTerm2.
- **Live shell CWD synchronization**: Unix live children preserve their opening directory and emit an internal prompt marker after directory changes, keeping contextual suggestions aligned with `cd` without changing the daemon protocol.
- **Shell-specific requests**: The shared live runtime identifies Bash and Zsh independently in suggestion requests while keeping Git Bash on ConPTY and WSL2 Bash on its Unix PTY policy.
- **Clean uninstall**: `hs uninstall` removes the managed macOS Bash login block together with the HintShell Bash hook.

### Compatibility
- **Per-session escape hatches**: `HINTSHELL_DISABLE_AUTO_BASH=1 bash` and `HINTSHELL_DISABLE_AUTO_ZSH=1 zsh` bypass the live wrapper for one session.
- **Native completion authority**: The live overlay continues to defer path and flag completion to Bash/Zsh.
- **Linux behavior**: Linux Bash and Zsh remain on the native Tab/fzf integration outside WSL2.

## [0.3.2] - 2026-03-14

### New Features
- **WSL2 Bash live overlay**: Interactive WSL2 Bash sessions now use a Unix pseudo-terminal backend for the same realtime command overlay and Bash-native path/flag completion policy as Git Bash.

### Bug Fixes
- **WSL workspace directory**: The Unix PTY child now explicitly inherits the parent terminal's current directory, so a WSL terminal opened at a workspace remains there after the live wrapper starts.

### Compatibility
- **Git Bash isolation**: Git Bash remains on its existing Windows ConPTY backend.
- **PowerShell isolation**: PowerShell module, predictor, handlers, protocol, and overlay behavior are unchanged.
- **Native Unix fallback**: Linux/macOS Bash continue using the existing Tab/fzf picker outside WSL2.

## [0.3.1] - 2026-03-14

### 🐛 Bug Fixes
- **Cross-platform release builds**: Compile the Git Bash live overlay only on Windows, with a clear unsupported-platform response elsewhere. This restores Linux and macOS release builds.
- **Unix warning cleanup**: Gate Windows-only tracing imports and preserve the daemon lock-file contents when opening it on Unix.

## [0.3.0] - 2026-03-14

### ✨ New Features
- **Context-aware suggestions**: The suggestion protocol now carries the current directory and shell. HintShell merges local/global history with bounded candidates for paths, Git branches/remotes, npm scripts, Docker, SSH hosts, and zoxide directories.
- **Local history ranking**: Commands used in the active directory receive a bounded boost without displacing stronger prefix matches or relevant global history.
- **Git Bash live overlay auto-start**: `hs init` now configures normal interactive Git Bash sessions to launch `hintshell bash` automatically. Set `HINTSHELL_DISABLE_AUTO_BASH=1` to bypass it for one session.

### ✨ Improvements
- **Git Bash completion policy**: The live wrapper accepts command-prefix suggestions on Tab and defers path and flag input to native Bash completion.
- **Git Bash overlay viewport**: Up/Down selection scrolls a six-row viewport for longer result sets.
- **Safe contextual I/O**: Filesystem, workspace, and external-process generators use bounded output, deadlines, caches, and fail-closed behavior so suggestion requests do not block terminal input.
- **PowerShell installation refresh**: `hs init` replaces an existing HintShell integration block and updates the installed module asset instead of retaining an older module.

### 🐛 Bug Fixes
- **Overlay at terminal bottom**: Live Git Bash now caps visible rows to the space below the prompt, and hides the frame when even a minimal overlay would scroll the terminal. This prevents stale or duplicated render artifacts.
- **Git Bash path resolution**: Contextual filesystem lookup converts MSYS `/c/...` paths before filesystem access and keeps the user's slash style in displayed suggestions.

## [0.2.1] - 2026-07-18

### 🐛 Bug Fixes
- **Daemon single-instance (Windows)**: Named mutex + pipe first-instance so IDE multi-terminal races no longer stack `hintshell-core` processes.
- **IDE offline / “Daemon is not running”**: Start/status verify real IPC health; prefer `~/.hintshell/bin` over stale `module/` binaries; profile start uses a file lock and waits before killing orphans.
- **npm update while daemon running**: `postinstall` stops the daemon (IPC + force kill) before extracting binaries and runs `hintshell init` so `npm i -g hintshell@latest` can overwrite locked `.exe` files.
- **`hs update` / CLI `update`**: Real upgrade path (stop → npm install → init/start), not version-check only; PowerShell update no longer writes `.disabled`.
- **`hintshell init` file lock**: Force-kill before asset copy; skip self-overwrite of the running CLI on Windows; resolve module from `~/.hintshell/module` when re-init from `bin/`.

### ✨ Improvements
- Clearer logs on `hs start` / `hs stop` / `hs status` / `hs update` (success vs failure).
- SQLite `busy_timeout` + WAL to reduce multi-process DB contention.

## [0.2.0] - 2026-07-18

### ✨ Improvements
- **PowerShell overlay layout**: Compact mode on narrow terminals (≤3 items, short frequency labels, no emoji footer) to prevent line wrap and residual ghost text.
- **Display-width aware rendering**: Truncate/pad suggestion rows by terminal display columns; clear uses window-relative available rows.
- **Bash/Zsh fzf resolver**: Resolve a working `fzf` binary on Git Bash/MSYS — prefer real WinGet package path over non-executable `WinGet/Links` shims.
- **Shell init hardening**: `.bashrc` / `.zshrc` install block uses POSIX paths and absolute `~/.hintshell/bin/hintshell[.exe]` so npm global never shadows hook generation.
- **fzf accept accuracy**: Suggestion format no longer truncates the command string to 60 characters before Tab accept.

### 🐛 Bug Fixes
- **Multi-line buffer (PowerShell)**: Suppress suggestion overlay when the edit buffer contains newlines so the panel does not paint over `>>` continuation lines.
- **Git Bash `Permission denied` on fzf**: Fixed Tab-to-suggest failing because MSYS cannot exec WinGet Links reparse-point shims.
- **Hook not loading after `source ~/.bashrc`**: Fixed path/order issues that caused old npm `hintshell` to be used for `hook bash` instead of the installed binary.

### 🔧 Internal
- Shared `_hintshell_try_fzf` / `_hintshell_resolve_fzf` helpers for Bash and Zsh hooks.
- Fallback when fzf is unavailable: accept top suggestion silently (no Permission denied noise).
- Multi-line skip for Bash/Zsh Tab picker (same product decision as PowerShell).
- Helper scripts: `scripts/test-overlay-layout.ps1`, `scripts/test-fzf-resolve-bash.sh`.

## [0.1.8] - 2026-07-02

### ✨ Bug Fixes
- **Update Flow Fix**: Automatically stop running daemon during `hintshell init` to prevent Windows File Lock errors (`os error 32`) and Unix stale background processes during updates.
- **Permissions Fix**: Fix Unix socket connection failure (`os error 2`) on macOS and WSL by automatically setting executable permission (`chmod +x`) on copied binaries.
- **Visual Clean**: Comment out welcome suggestions guides on shell startup to keep output clean.
- **Workflow Release**: Configure release workflow to publish production release rather than pre-release.

## [0.1.5] - 2026-03-16

### ✨ Bug Fixes
- **Update Lock Fix**: Fixed "os error 32" on Windows by stopping the daemon before updating assets.
- **Stable Update**: Removed @beta tag from default update command to ensure stability.

## [0.1.4] - 2026-03-16

### ✨ Improvements
- **Persistent Recent Commands**: Fixed an issue where the `recent` command would disappear or get buried too quickly.
- **Direct DB Recent Match**: Implementation of direct database query for the single most recent matching command to ensure high reliability.
- **Balanced Ranking**: Rebalanced weights between recency (40%) and frequency (35%) to keep recently used commands at the top longer.
- **Smooth Decaying**: Implemented a minute-based smoothing decay function for recency scores, preventing suggestions from "expiring" prematurely.

## [0.1.3] - 2026-03-16

### ✨ New Features
- **Multi-pass Ranking**: Smart suggestion ordering with 4-tier priority system:
  1. **Recent** — The most recently used command (within 30 min) appears first with `(recent)` tag
  2. **Default** — Built-in commands from the 600+ command library
  3. **Most Used** — The top frequently used command with `(most use)` tag
  4. **Others** — All remaining matching commands sorted by relevance
- **Source tracking**: Database now tracks command origin (`user` vs `default`) via `source` column
- **Visual tier tags**: Suggestion overlay displays `(recent)` and `(most use)` labels alongside frequency count

### 🐛 Bug Fixes
- **Bash/Zsh auto-start**: Daemon now auto-starts when opening a new terminal session on macOS/Linux — no more manual `hs start` required
- **Overlay sort override**: Fixed PowerShell overlay re-sorting suggestions by frequency, which was overriding the server's multi-pass ranking order
- **Default command seeding**: Default commands are now inserted with a historical timestamp (`2000-01-01`) and `frequency=0` to prevent them from flooding the "recent" tier on first launch

### 🔧 Internal
- Added `source` column to SQLite `history` table with automatic migration for existing databases
- Added 5 new unit tests for multi-pass ranking logic and deduplication
- Updated `SuggestionItem` protocol to include `source` field

## [0.1.2] - 2026-03-13

- Initial public release
- Real-time suggestion overlay for PowerShell
- Tab-to-fzf integration for Bash/Zsh
- 600+ built-in default commands
- Frequency-based ranking
- Cross-platform support (Windows, macOS, Linux)
