# HymnRO patcher UI (WebView2) vs Wine build — measured 2026-12-01

Companion to `README.md` (it covers the client/GEPard side and how to run things). This file is only about
`HymnRO Patcher.exe` rendering, and about the "Chrome DevTools to type into the login boxes" trick.

## Answer to the three questions

1. **What was used before:** GE-Proton 10-22 (wine 10.0.2) for *both* the patcher and the client,
   prefix `~/Games/Heroic/Prefixes/geo-test-GE-Proton10-22`. Nothing dwmango-related was in play
   on 2026-11-25: `~/Games/runners/dwproton-*` are dated 2026-11-30 21:24, i.e. after that work.
2. **Does dwproton-11.0-17 help the patcher?** Not measurably, and the question turned out to be beside
   the point. With the probe fixed (viewable window only + saved image), the launcher window is a flat
   panel on **both** builds on 2026-12-01: on the dwproton-11.0-17 prefix the player logs in with, the
   900×600 `IsViewable` window holds one colour (`#153454`, 55-64 distinct colours in 540 000 px), and a
   launcher prefix rebuilt on GE-Proton 10-22 shows the same. Earlier that day the same prefix was
   reported as showing news + login, so this is a state/session difference, not a runner choice. The
   "wine 10 paints just as well — 84 059 colours" claim written in between is **void** (unmapped window,
   desktop counted). For the game client wine 11 stays harmful: GEPard rejects it (`A debugger has been
   found running in your system.`), as it rejects GE-Proton 10-34 and Proton-CachyOS 11.0. Current
   configuration, as the player asked: **two builds, two prefixes** — patcher on dwproton-11.0-17,
   client on GE-Proton 10-22, token relayed.
3. **The DevTools bypass** (the quoted user's workaround): **not available with this patcher
   build**, and not needed for input (see the last paragraph). Measured 2026-12-01:
   `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS="--remote-debugging-port=9222 --remote-allow-origins=*"`
   exported for `HymnRO Patcher.exe` (bare `proton run`, prefix `~/.local/share/hymnro/pfx/launcher`)
   never reaches Chromium - the browser process argv is exactly:
   `msedgewebview2.exe --embedded-browser-webview=1 --webview-exe-name="HymnRO Patcher.exe"
   --webview-exe-version=main-2026-11-25-release
   --user-data-dir=C:\users\steamuser\AppData\Local\HymnROPatcher\EBWebView --noerrdialogs
   --embedded-browser-webview-dpi-awareness=1 --mojo-named-platform-channel-pipe=…`
   Nothing listens on 9222 for the whole session and no `DevToolsActivePort` file exists in any
   prefix (`~/Games/Heroic/Prefixes/*`, `~/.local/share/hymnro` all searched). Cause: WebView2
   only applies that environment variable when the *application* does not pass its own
   `AdditionalBrowserArguments`, and this app does (`--noerrdialogs`). The claim in the earlier
   draft of these notes that `curl 127.0.0.1:9222/json/version` answered is **not reproducible**
   - treat it as wrong. The quoted user's setup probably used an older WebView2 runtime that
   appended the env arguments instead of replacing them.

   Input on this machine: the launcher window opens **off‑screen** (`@-620,-201`), so no
   pointer click can be delivered to it from a script (WM refused the move), and synthetic
   XTEST keystrokes sent while the window had input focus did **not** land in the email field
   (placeholder text unchanged). That test is inconclusive for the interactive case - with a
   real mouse you can move the window in, click the box and type; nothing in the process tree
   is touched, so GEPard is unaffected either way. An XTEST driver (`xtype.py`: `keys`, `tab`,
   `click`, `--at`) and a CDP client (`cdp.py`) lived in the Heroic-era `.hymnro/` folder that was
   deleted on 2026-12-01; neither is shipped here, and the CDP one would need a runtime that honours
   the env argument anyway (item 3).

## Rendering matrix (patcher window, software compositing, `~ WIN7SP1` pins on both exes)

Method that is honest here (Wayland session, COSMIC/Smithay): list the windows owned by the patcher
process or its `msedgewebview2.exe` children (`_NET_WM_PID`), **keep only those with
`Map State: IsViewable`**, take the largest, ask the compositor to raise it (a `_NET_ACTIVE_WINDOW`
client message to the root — Xlib's own `Above` request is ignored for XWayland windows), screenshot the
desktop with `cosmic-screenshot --interactive=false`, crop the window rectangle with ffmpeg, count
distinct RGB colours **and save the crop**: `wingrab.py <id> [step] [--png file.png]`, driven by
`run_hymnro.sh --render-test <runner>`. Look at the saved image before believing a number. Blank page
≈ 5 colours, painted page in the thousands — but only ever for a viewable window.

The probe needs no Python (since 2026-12-01). With a `python3` around, `run_hymnro.sh --render-test`
runs `wingrab.py`; with none it does the same steps in shell: screenshot (`grim` / `cosmic-screenshot`
on Wayland, `import -window <id>` only when there is no `WAYLAND_DISPLAY` — that path is valid on real
X11 and void here, per the next paragraph), `ffmpeg` crop to the window rectangle, then
`od -An -v -tx1 -w3 | sort -u | wc -l` over every 3rd pixel. Sampling every 3rd pixel is denser than
`wingrab.py`'s default x-and-y step of 2, so the shell count is never *below* what `wingrab.py`
reports for the same image — the two share one threshold. Calibrated on synthetic images (no game
needed): a single-colour `#153454` frame → 1, a `testsrc` frame → 306, ≈0.4 s per 900×600. The crop is
kept at `~/.local/share/hymnro/logs/render-crop.png`. Bounds come from `xwininfo -root`, never from 0:
an output placed left of or above the primary one has legal negative coordinates, so a window is
refused only when its rectangle is not fully inside the desktop rectangle, and the crop offset is
window minus desktop origin — the whole-desktop screenshot starts at the desktop origin, which is that
other output's corner. (`wingrab.py` used `max(x, 0)` and so quietly measured the wrong rectangle for
any negative coordinate.) Kept as an oracle: three solid bands in a 900×600 window over a flat black
desktop must measure exactly 3; an offset 100 px wrong gives 4, using the raw window coordinate as the
offset gives 1. This launcher opens at `-620,-201`, and cropping that rectangle photographs the
desktop — the exact error behind the void table below.

Any count taken with `import -window <id>`, `xwd` or `ffmpeg -f x11grab` measures **nothing** on a
Wayland session: `XGetImage` on an XWayland window returns `BadDrawable`, `COMPOSITE` is not
advertised (no offscreen pixmap), and the X11 root window holds no picture, so the grab comes back
empty and an empty image counts as 0-1 colours — indistinguishable from "blank" unless you know it.

**Void table** (2026-12-01 morning, `xwininfo` + `import -window <id>` / X11 grabs). Its verdicts are
wrong; it is kept so the earlier notes stay traceable:

| build (wine) | prefix | webview2 procs | patcher window | colours | verdict |
|---|---|---|---|---|---|
| dwproton-11.0-17 (wine 11.0) | `Prefixes/dw11-17` (existing) | 6 | `0x1800007` | **3102** | paints |
| dwproton-11.0-17, fresh prefix (new install) | `Prefixes/dw11-tmp2` | 6 | `0x1c00007` | **3133** | paints |
| dwproton-10.0-26 (wine 10.0) | `Prefixes/dw10-26` (existing) | 5 | `0x2000010` | 5 | blank |
| GE-Proton10-22 (wine 10.0.2) | `Prefixes/HymnRO_Test2` | 5 → 6 | `0x1600009` | 5 | blank |
| GE-Proton10-22 (same, sampled every 30 s for 4 min) | `Prefixes/HymnRO_Test2` | 6 | `0x1600009` | 5 | blank at 240 s |
| dwproton-9.0-r3 (wine 9.x, from dw.sha512) | — | not run | — | — | not tested |

The "re-measured the same evening with the screenshot method" table is **void as well**, and this is the
row to remember:

| build (wine) | window the probe used | map state | colours | what those colours actually were |
|---|---|---|---|---|
| GE-Proton10-22 (wine 10.0 Staging) | `0x8200003` 1432×776 | `IsUnMapped` | 84 059 | the desktop: wallpaper + terminal text |
| GE-Proton10-22 + `dcomp.dll=d` / hw-accel off | same id | `IsUnMapped` | 65 917 / 65 373 | the same desktop |
| dwproton-11.0-17 (wine 11.0 CachyOS) | `0x8800003` 1432×776 | `IsUnMapped` | 65 375 | the same desktop |
| GE-Proton10-22, production launcher prefix, `--ui` | `0x8200003` | `IsUnMapped` | 22 701 | the same desktop |

`xwininfo -root -tree` also lists *unmapped* windows, with sizes, and "the largest window belonging to
the patcher" lands on that 1432×776 decoy. The window that is really on screen is a different id —
measured at t=200 s: `0x6a00009`, **900×600, `Map State: IsViewable`, `WM_STATE: Normal`**. Every
"paints" verdict above therefore describes the desktop, not the app, and `--render-test`'s threshold
(`>200` colours = painted) is meaningless until the id is viewable. The crop images make it obvious:
one of them, at 1432×776 over the launcher window's own reported position, contained the file manager,
two terminals and the wallpaper - and no page.

With the fixed probe the same evening, the honest numbers are small: `dwproton-11.0-17`, production
launcher prefix, `run_hymnro.sh --ui` → window `0x7a00009` 900×600 `IsViewable`, **55-64 colours** at
t=25…150 s, and the saved PNG is a flat `#153454` rounded rectangle — the panel the player sees. Two
controls show the probe is not at fault: `notepad` in the same prefix (1018×612, menu bar, caret,
`Ln 1, Col 1` visible in the crop) and `winecfg` (410×446). So the app's WebView2 content really is not
on screen, while the same process completes its patch phase and keeps six `msedgewebview2.exe` children
alive. What the flat colour is *not*: the page's own background (`html { background: #16283C }`,
measured from `index.html`) — the panel is `#153454`, i.e. nothing of the page at all.

`NtQueryInformationToken` errors in the wine log: **0** in the GE-Proton10-22 run (the log was empty
because `WINEDEBUG=-all`), **4510** in the dwproton-11.0-17 run. So that error is not the rendering gate,
contrary to the 2026-11-26 note in `hymnro-lutris-steam-research.md` - though "rendering" was itself
misread there, see the void table above.

The 2026-11-25 observation (the launcher rendered on GE-Proton 10-22 in a Heroic-era prefix) is **not**
backed by anything measurable on this box today: the November report is a single human observation, the
login state that carried the player into the game on 2026-12-01 belongs to the wine-11 prefix, and the
wine-10 rebuild produced a flat panel. Two things did change for real between November and the
"never painted in 4 minutes" note: the runtime went from `158.0.4370.33` to `158.0.4370.45`, and prefixes
are now rebuilt per Proton build. If a patcher window looks blank, `--render-test <runner>` prints
`UNTESTED` when the grab itself fails — and the saved PNG is the verdict, not the count.

## WebView2 acquisition facts (2026-12-01)

| item | value |
|---|---|
| runtime in use | `158.0.4370.33`, `C:\Program Files (x86)\Microsoft\EdgeWebView\Application\<ver>` in each launcher prefix, x86 **and** x64 (`EBWebView/{x64,x86}/EmbeddedBrowserWebView.dll`), 961 MB |
| registry keys needed by the *installer*-style (Evergreen) runtime | `HKLM\Software\WOW6432Node\Microsoft\EdgeUpdate\Clients\{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}` (`pv`), `HKLM\Software\Microsoft\EdgeUpdate\Clients\{F3017226-…}` (`pv`, `location`), `HKLM\Software\Classes\{WOW6432Node/,}CLSID\{daa52b27-8897-50af-ada5-c6c71bb64e17}` (`InprocServer32`) — copied from a working prefix, see `Prefixes/HymnRO_Test2/sysreg.wv2bak` |
| Evergreen bootstrapper under wine | **does not install**: `MicrosoftEdgeWebview2Setup.exe` (294 302 984 B, `111d3b45d5e3688ff6ef317fc98cac90f6564f516c7adaf2c24a47030b468b2168019e6c22541264a378e2a37164819a2198f276e51241239d5c65556710d91d *MicrosoftEdgeWebview2Setup.exe`) ran to completion in a bare GE-Proton10-22 prefix; no `EdgeWebView` folder, no registry values. Do not script it as the primary route. |
| fixed-version route | works and needs no registry at all: keep the `Application\<ver>` folder anywhere and set `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER` to it. `HymnRO Patcher.exe` and `WebView2Loader.dll` contain those env-var names (verified with `strings`). Verified end-to-end on 2026-12-01 by copying the folder into a brand-new dwproton-11.0-17 prefix + `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER` → page painted (3133 colours). |
| download hosts (all Google Drive; `web.archive.org` and `archive.org/wayback-api` unreachable from this box) | official link `wv2.exe` = `https://go.microsoft.com/fwlink/p/?linkid=2124701` → `https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/62450915-f1b6-4745-b541-0c892ca1d9db/MicrosoftEdgeWebview2Setup.exe` |
| build-arch note | `HymnRO Patcher.exe` and `HymnRO.exe` are PE32 (32-bit): the runtime tree must contain the `x86` `EBWebView`. A x64-only runner still runs 32-bit apps (wow64), and the x86 WebView2 binaries still work under it — that is what `dw11-17` does today. |

## Files added 2026-12-01 — the `~/Games/Heroic` layout, deleted the same day (see the last bullet)

Kept as a record of what existed. The "play" default described here (patcher on dwproton‑11.0‑17, client
on GE‑Proton 10‑22) is the current setup again: the one-build experiment of 2026-12-01 was undone the same
day. The files now live in this folder.

| file | purpose |
|---|---|
| `~/Games/Heroic/installer_hymnro_debian.sh` | one-shot setup on Debian/Ubuntu: packages + i386 multiarch, downloads GE-Proton 10-22 (`sha512 819ae20d…be7d7408`, 513 203 278 B) and dwproton-11.0-17 (`sha512 4cba612f…f46488a8`, 342 043 716 B, as published in `~/Games/runners/dw.sha512`), creates one prefix per build, applies the `~ WIN7SP1` pins, installs the WebView2 runtime (copy + registry mirror, or `--webview2-dir`), writes `~/.config/hymnro/linux.env`, then starts `run_hymnro.sh` |
| `~/Games/Heroic/run_hymnro.sh` | play / `--ui` / `--patch` / `--client` / `--check` / `--gepard-test <dir>` / `--single` / `--devtools`. Default "play" = patcher on dwproton‑11.0‑17, capture the patcher's `HymnRO.exe 1rag1 -t:SSO_… <userid> G Ragnarok` launch line from `/proc/*/cmdline`, kill that wine tree, replay the same argv on GE‑Proton 10‑22. `--devtools` exports `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS="--remote-debugging-port=9222 --remote-allow-origins=*"` (the current patcher build ignores it, item 3). |
| `~/Games/Heroic/.hymnro/cdp.py` | CDP client for the patcher's Chromium (`127.0.0.1:9222`): `login -u U -p P [--submit]`, `type`, `pick`, `state`, `eval`, `shot`. Same thing DevTools does, scriptable |
| `~/Games/Heroic/.hymnro/xtype.py` | XTEST keyboard/click driver for the patcher window (`keys`, `tab`, `key`, `click X,Y`, `--at X,Y`); needs the window on‑screen. |
| `~/Games/Heroic/howto_hymnro_in_linux.md` | updated: split-runner architecture, the capture-and-replay handoff, the DevTools route, dwproton verdict |

## Proton plumbing facts that cost time (2026-12-01)

* With bare `<runner>/proton run`, GE-Proton 10-22 and dwproton-11.0-17 both put the wine
  prefix at **`$STEAM_COMPAT_DATA_PATH/pfx/`** (`CompatData.prefix_dir = self.path("pfx/")`),
  not at `$WINEPREFIX`. Any `reg`/file operation aimed at `$WINEPREFIX` silently edits a
  different tree. dwproton additionally *requires* `STEAM_COMPAT_CLIENT_INSTALL_PATH` when
  `STEAM_COMPAT_DATA_PATH` is set (python KeyError otherwise).
* `proton run` **swallows the child's stdout** (its ProtonFixes output scanner), so
  `proton run reg query … | grep` yields nothing. Read-only commands (`reg query/export/add`,
  `regedit`) go through `<runner>/files/bin/wine` with `WINEPREFIX` set to the real prefix;
  `proton run` is used only to launch the patcher/client/updater.
* `reg export` without `/y` opens a modal "file already exists, overwrite? (Yes/No)"
  `reg.exe` window when the target exists — it hangs the script and litters the desktop.
  Always `rm -f` the target and pass `/y`.
* The Evergreen WebView2 bootstrapper does not install under wine (see the table above), so
  `installer_hymnro_debian.sh` prefers copying an existing runtime tree + mirroring the
  EdgeUpdate/CLSID keys from its prefix, and only falls back to the bootstrapper.

## End-to-end proof of the fresh install (2026-12-01)

`installer_hymnro_debian.sh` was run into a clean state dir and then into the production one
(`~/.local/share/hymnro`): GE‑Proton10‑22 sha512 verified, both prefixes created by bare
`proton run`, `2 WIN7SP1 pins` reported in each, WebView2 158.0.4370.33 copied and all four
`EdgeUpdate`/`CLSID` keys mirrored, `run_hymnro.sh --check` => `looks complete`. The patcher
then painted its page on dwproton‑11.0‑17 in the production prefix (news list + Login form +
"Up to date. Ready to play."), i.e. the copy + mirror + env‑var route is enough on a fresh
prefix; nothing from the old prefixes was needed besides the runtime files and their keys.

Probe gotcha: the launcher's X11 window title in that state is **`HymnRO: Requiem of Dreams`**
(900x600, WM_CLASS `steam_proton`), not `HymnRO Patcher`. Matching only `HymnRO Patcher`
reports `window=none` while the page is painted - match case‑insensitively on `hymnro`.

## umu-launcher is now the only entry point (2026-12-01, after the fresh-install proof above)

`run_hymnro.sh` and `installer_hymnro_debian.sh` no longer call `<runner>/proton` themselves: every
Wine process is one `umu-run` call (umu-launcher 1.4.4, `~/.local/bin/umu-run` → `~/Games/umu-run`).
Measured consequences, all of them the reason the scripts look the way they do now:

* Prefix layout: with `WINEPREFIX` and `STEAM_COMPAT_DATA_PATH` set to the **same** directory, the
  prefix is that directory — no `/pfx` layer. Proton's own helper steps still aim at `pfx/` and log
  harmless noise (`Error while copying to "…/pfx/drive_c/system32/nvngx_update.exe"`,
  `Error: unable to use parent for game drive`); that is why the old Heroic prefixes contain both a
  top-level `drive_c` and a nested `pfx/`.
* Runtime choice is umu's: `Running 'GE-Proton10-22' using runtime 'sniper'` (`steamrt3`) and
  `dwproton-11.0-17 … 'steamrt4'`, each `using runtime 'host'`. Proton runs inside pressure-vessel
  (`srt-bwrap` → `pv-adverb` → `umu-shim` → `proton`) and reports `ntsync: up and running` inside it.
  `UMU_NO_RUNTIME=1` is only *forwarded* (`umu_run.py` has three references, none of which skip the
  container), so the scripts do not set it — pressure-vessel is always in the tree.
* Process identity changes: the client shows as `comm=HymnRO.exe` with
  `argv[0] = X:\Games\Heroic\HymnRO\HymnRO.exe` (Proton maps the game folder to drive `X:`), not a
  host path. `pgrep -f <host-path>/HymnRO.exe` then matches only the python/umu wrappers and calls a
  dead client alive — the probe used to report exactly that. `pgrep -x HymnRO.exe` is the liveness
  test, and the token relay reads the argv of that pid.
* Inside the prefix the app is started by `c:\windows\system32\umu.exe`; there is no `steam.exe` /
  `steamclient` shim because `GAMEID=umu-0`. WM_CLASS becomes `steam_app_0` (Heroic gave
  `steam_proton`), so match windows by title, never by class.
* GEPard's verdict is unchanged by the container: dwproton-11.0-17 → rejection box at t≈5 s
  (window title `gepard.dll`, 318x89, mapped at `-1202,-237`); GE-Proton10-22 → client window
  `HymnRO | Gepard Shield 3.0 (build …)` mapped from t≈15 s, alive past 45 s. Title-grepping for
  "gepard" therefore has to exclude the healthy client window. The two-build split stays required.
* A `HymnRO.exe` started with no arguments quits by itself after ~30 s (no SSO token) and may or may
  not rewrite `savedata/` first: liveness alone is not a GEPard verdict, the dialog is.

## Installer bugs the fresh test run exposed (2026-12-01, ~/Games/hymn_test)

* `ask()` printed its question and echoed the answer on **stdout**, but every call site is
  `var=$(ask …)` — stdout is captured there, so the user saw *no prompt at all* (step 3 looked hung)
  and `$var` became the prompt text instead of the answer. Consequences in that run: the
  "already installed?" test fell through to the download branch, and `mkdir -p "$dest"` created a
  nested tree of folders literally named `Download the client into which folder? (default ~/…`.
  Fix: prompt + echo to stderr, only the reply on stdout.
* The MediaFire client mirror is **404** (`https://www.mediafire.com/file/6o7csbn6jt2gxm1/HymnRO.zip/file`,
  checked with `curl -I`). The Google Drive page id `1VEAr2_biiyEgzgLHpZ8JzGvWxoFnkxkY` does download
  from `https://drive.usercontent.google.com/download?id=…&export=download&confirm=t` (400 MB in 12 s,
  `PK\x03\x04`), while `drive.google.com/uc?…&confirm=t` just returns a 2.4 KB virus-scan page.
  `download_client` now tries both sources, requires the `PK` magic before unzipping, and deletes the
  partial file; the constant must stay **quoted** — an unquoted `&` in the URL splits the assignment
  and leaves the variable unset under `set -u`.

## Teardown facts (2026-12-01, after the split run painted and the client reached the world)

* `<compatdata>/pfx` is a **symlink to `.`** (`lrwxrwxrwx … launcher/pfx -> .`) when `WINEPREFIX` and
  `STEAM_COMPAT_DATA_PATH` are the same directory, so the "nested `pfx/drive_c`" trees in the old
  prefixes are the same tree, not a second prefix. The wineserver still reports
  `WINEPREFIX=<root>/pfx/` and `STEAM_COMPAT_DATA_PATH=<root>` in its environment.
* `wineserver -k` run from the host does **not** stop a session umu started: pressure-vessel runs its
  own `wineserver`, and the launcher tree stayed alive after the handoff - observed twice
  (`X:\Games\HymnRO\HymnRO\HymnRO Patcher.exe` + 6 `msedgewebview2.exe` still running after the client
  had already been replayed on GE-Proton 10-22). `kill_pfx` now finds the wineserver by
  `WINEPREFIX`/`STEAM_COMPAT_DATA_PATH` in `/proc/<pid>/environ` (argv fallback) and `kill -TERM`s it,
  then sweeps `msedgewebview2.exe`, which survives the wine session. Measured: fresh patcher launch
  `wineservers=2 patcherprocs=11 webview2=6 umu=2` -> after `kill_pfx` all `0`, and
  `run_hymnro.sh --ui` returned by itself.
* The `~ WIN7SP1` pins live in **`user.reg`** (HKCU `…\AppCompatFlags\Layers`), 4 values per launcher
  prefix; `system.reg` has none, so grepping `system.reg` gives a false "pins missing" reading.
* Client archive: `unzip` exits **1** for warnings and this archive always warns (CP949 names whose
  local-header spelling differs from the central directory) - setup must accept 0/1 and fail on >=2.
  The zip nests a top-level `HymnRO/`, so the client lands at `<dest>/HymnRO`; `find -printf '%h'`
  must not be wrapped in `dirname`. A valid cached `$STATE/downloads/HymnRO.zip` is reused.
* Prompts: `ask` shows defaults as `[Y/n]` / `[y/N]` (capital = default, free text as `[value]`, `$HOME`
  collapsed to `~`) and `ask_yn` re-prompts on anything that is not y/n instead of guessing.
* **2026-12-01 wipe:** `~/Games/Heroic` (scripts, notes, `Prefixes/`, `.hymnro/` helpers),
  `~/Games/HymnRO` (extracted client) and `~/.local/share/hymnro` (both Proton builds, both prefixes,
  the WebView2 158.0.4370.33 tree, the 6.3 GB archive, logs) were deleted. `~/.config/hymnro/linux.env`
  still points at those paths, so a rebuild needs `installer_hymnro_debian.sh --dir <new client>` (it
  re-downloads the runners + archive and rewrites the config). Everything that survives is in
  `~/Games/hymn_test/`: `installer_hymnro_debian.sh`, `run_hymnro.sh` (with the `kill_pfx` fix),
  `README.md`, this file.

## Second wipe + rebuild (2026-12-01 ~13:50, all in `~/Games/hymn_test`)

* The Evergreen bootstrapper **does** install under wine when run as `umu-run … /silent /install`: it
  wrote `…/EdgeWebView/Application/158.0.4370.45` (`EBWebView/x86/EmbeddedBrowserWebView.dll`
  6 010 696 B, `x64` 9 628 488 B) into the launcher prefix. The earlier "does not install" reading came
  from a bare `proton run` in an empty prefix. It also leaves `Application/SetupMetrics/` (telemetry).
* **`SetupMetrics` is not a runtime**, and `ls | sort -V | tail -1` picks it because `sort -V` puts
  non-numeric names after versions - that is how `HYMNRO_WV2_FOLDER` ended up pointing at it and the
  run started with no usable runtime. Selection is now `wv2_pick`: a numeric `^[0-9]+(\.[0-9]+)+$`
  folder that has both `msedgewebview2.exe` and `EBWebView/x86/EmbeddedBrowserWebView.dll`;
  `find_wv2` searches for the x86 dll, and `run_hymnro.sh --check` validates the **configured**
  `WV2_FOLDER` path (mapped into `drive_c`) instead of guessing a folder from the prefix. Missing or
  incomplete runtime is now a hard stop in both scripts, not a warning.
* The patcher replaces itself: a fresh install ships the 1 501 184 B `HymnRO Patcher.exe`; one patch
  cycle turns it into the self-contained .NET build and deletes the previous launcher generation
  (`HymnPatch.log` 13:51:59: `Launcher.exe`, `runtimes\win-{x86,x64,arm64}\native\WebView2Loader.dll`,
  `Microsoft.Web.WebView2.{Core,WinForms,Wpf}.xml`). At the end of that cycle it exits and asks to be
  restarted; nothing relaunched it, so the desktop went blank while `play` kept waiting. `play` now
  watches the umu wrapper (`PATCHER_PID`) and restarts the patcher up to twice, then gives up with the
  log tail.
## What the launcher page actually is (2026-12-01, read out of the app's own files)

* It is **not a remote web page**. `HymnRO Patcher.exe` unpacks a local skin and WebView2 navigates to
  `file:///C:/users/steamuser/AppData/Local/Temp/HymnROPatcher_Main_Skin/index.html` (58 805 B, with
  `bgskin.png` 1.9 MB, `btnstart.png`, `hymnro_logo.png`, `progressbg.png`, `progresscentre.png`) — the
  launcher prefix's `EBWebView/Default/History` has exactly that URL, title "HymnRO: Requiem of Dreams".
  A flat panel therefore cannot be "the site is down".
* `index.html`'s `html` element paints a flat colour (`#16283C`) behind everything; the entire UI is
  `body { width: 900px; height: 600px }` scaled by `applyViewportScale()` =
  `min(innerWidth/900, innerHeight/600, 1)`, and that function only runs at load and on `resize`. A
  viewport that arrives as (near-)zero collapses the whole UI to a few pixels and leaves the flat
  background — an unproven but concrete mechanism for the observed symptom, and it predicts that
  resizing the window brings the UI back. Worth trying when a panel stays flat.
* Dynamic data comes from `https://hymnro.com/modules/api/{time,status,news}.php` (all `success:true`
  from this machine on 2026-12-01: 15 players / 20 characters / 24 shops) and from the .NET host through
  `window.chrome.webview.postMessage('login:…' | 'launchgame:…' | 'patchretry' | 'openurl:…' |
  'savecredentials:…')`. The login itself is performed by the C# side; the page is a form, not a website.
* `account.ragnarokonline.tw` (the host named in the older notes) is **NXDOMAIN** on 2026-12-01 from
  192.168.1.1, 1.1.1.1 and 8.8.8.8 alike — the whole `ragnarokonline.tw` zone — and pinning its old IPs
  (38.242.141.183 / .184, Contabo `vmi2873037` / `vmi1189645`) gets no HTTPS answer. `hymnro.com` and
  `patch.hymnro.com` (38.242.141.183) resolve and answer, which is why patching keeps working
  (`HymnPatch.log`: `patch.inf=211, 0 pending`, `Up to date.`) while anything still pointing at the old
  domain could not load. Irrelevant to this build's UI, relevant to the older notes.
