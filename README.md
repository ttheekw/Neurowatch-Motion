# NeuroWatch Motion (nw-motion)

[![CI](https://github.com/ttheekw/Neurowatch-Motion/actions/workflows/ci.yml/badge.svg)](https://github.com/ttheekw/Neurowatch-Motion/actions/workflows/ci.yml)
[![Release](https://github.com/ttheekw/Neurowatch-Motion/actions/workflows/release.yml/badge.svg)](https://github.com/ttheekw/Neurowatch-Motion/releases/latest)

The motion detection plugin for [NeuroWatch](https://github.com/ttheekw/Neurowatch). NeuroWatch
sends it the cameras' compressed H.264/H.265 video; it decodes and analyses that video itself and
answers with motion events and drawings (the boxes on the live wall). The recorder never decodes
video for it. ONVIF camera events stay in NeuroWatch.

NeuroWatch's packages don't include this plugin (since NeuroWatch 0.1.8). In NeuroWatch versions
with one-click setup, an administrator installs it from NeuroWatch's **Plugins** page with one
click: see [Install from NeuroWatch](#install-from-neurowatch-one-click). Otherwise install it
from the [downloads](#download) below, then add it in NeuroWatch under **Plugins → Add Plugin →
Local** and approve its key. Either way it runs in **local mode**, with no daemon command or
socket to configure (one-click setup and the installers start it for you); remote hosting and
[access codes](#access-codes) are optional.

## Install from NeuroWatch (one click)

In NeuroWatch versions with one-click setup:

1. In NeuroWatch, open **Plugins** (administrators only).
2. On **NeuroWatch Motion**'s card, click **Install and Enable**.

NeuroWatch downloads the latest release from this repository, checks it against the release's
signed `SHA256SUMS` (the checks in [Check a download](#check-a-download)), installs it for your
account and starts it, then adds and approves it. It is approved only when every check passes.
Then choose its cameras on the plugin's page.

If you already installed Motion by hand, the card offers **Enable** instead, which adds and
approves that copy. For a copy NeuroWatch installed, the card also offers **Check for Update**,
**Update**, **Reinstall** and **Uninstall**; a copy installed by hand is updated and removed the
way it was installed.

Installing by hand and adding with **Plugins → Add Plugin → Local** still works, as do
[remote mode](#remote-mode-optional) and [checking a download](#check-a-download) yourself.

## Download

To install by hand (or with a NeuroWatch version without one-click setup), download the package
for your system. The [release workflow](.github/workflows/release.yml) builds packages with
their own GStreamer and FFmpeg decoders. Each link below downloads that file from the latest
release; to build it yourself instead, see [Run from source](#run-from-source).

| System | Download |
|---|---|
| Windows 10/11 (64-bit), automatic startup | [nw-motion-windows-x86_64-setup.exe](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion-windows-x86_64-setup.exe) |
| Windows 10/11 (64-bit), portable/manual | [nw-motion-windows-x86_64.zip](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion-windows-x86_64.zip) |
| Ubuntu 22.04+, Debian 12+ (64-bit PC) | [nw-motion_amd64.deb](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion_amd64.deb) |
| Ubuntu 22.04+, Debian 12+ (ARM 64-bit) | [nw-motion_arm64.deb](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion_arm64.deb) |
| Fedora and other RPM systems (64-bit PC) | [nw-motion.x86_64.rpm](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion.x86_64.rpm) |
| Fedora and other RPM systems (ARM 64-bit) | [nw-motion.aarch64.rpm](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion.aarch64.rpm) |
| Arch Linux | [nw-motion-x86_64.pkg.tar.zst](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion-x86_64.pkg.tar.zst) |
| Any other Linux (64-bit PC), portable/manual | [nw-motion-linux-x86_64.tar.gz](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion-linux-x86_64.tar.gz) |
| Any other Linux (ARM 64-bit), portable/manual | [nw-motion-linux-arm64.tar.gz](https://github.com/ttheekw/Neurowatch-Motion/releases/latest/download/nw-motion-linux-arm64.tar.gz) |

Older versions, release notes and `SHA256SUMS`: [all releases](https://github.com/ttheekw/Neurowatch-Motion/releases).
Linux packages target glibc 2.35 or newer and require the host's GLib and standard runtime
libraries (installed automatically by native packages). The release workflow checks ARM builds
in Ubuntu 22.04, Debian 12/13 and Fedora containers; 64-bit Raspberry Pi OS (bookworm) meets the requirement but has not been
tried on a Pi. For a camera's **V4L2 (ARM boards)** decoder the Linux packages carry GStreamer's V4L2
decoders: the stateful `v4l2h264dec`/`v4l2h265dec` (a Raspberry Pi 4's H.264), and the stateless
`v4l2slh264dec`/`v4l2slh265dec` (a Pi 4's or Pi 5's H.265) when the bundled GStreamer was built with them
(`--check` lists the ones found). The releases' GStreamer has no stateless ones yet, so a Raspberry Pi 4 or 5
decodes H.265 on the CPU, and the camera's status says so: H.264 uses less of the processor.

### Install

```sh
sudo apt install ./nw-motion_amd64.deb          # Ubuntu, Debian
sudo dnf install ./nw-motion.x86_64.rpm         # Fedora
sudo pacman -U nw-motion-x86_64.pkg.tar.zst     # Arch Linux
sha256sum -c SHA256SUMS --ignore-missing        # optional: check the download
```

**Linux packages:** install to `/opt/nw-motion`, put `nw-motion` on the PATH, and install a
systemd user service. It starts in existing user sessions at installation and at subsequent
sign-ins, and restarts if it crashes. It runs as your account, using the default private local
socket that NeuroWatch's local discovery scans. No `--listen` command or `systemctl enable`
step is required. A systemd user session is required for automatic startup.

**Windows installer:** run the setup executable. It installs for your account, starts the
daemon without a console window, and adds a sign-in shortcut. The default local named pipe
is available to NeuroWatch's local discovery. Uninstalling removes the shortcut and stops
that installed copy; upgrades preserve its identity.

**Portable downloads:** extract the tarball or ZIP and run `nw-motion/nw-motion` on Linux or
`nw-motion\bin\nw-motion.exe` on Windows. These are the manual option and do not install startup
entries. `nw-motion --check` checks the bundled decoders.

### Check a download

`SHA256SUMS` lists every file of a release, and the release workflow signs it with
[Sigstore cosign](https://docs.sigstore.dev/cosign/signing/overview/). No signing key is stored
anywhere: the signature, certificate and transparency-log proof are in
`SHA256SUMS.sigstore.json` beside it (releases up to v0.2.1 have `SHA256SUMS` only). Download
both next to the package, then, with cosign 3 or newer:

```sh
sha256sum -c SHA256SUMS --ignore-missing
cosign verify-blob --bundle SHA256SUMS.sigstore.json \
  --certificate-identity-regexp '^https://github\.com/ttheekw/Neurowatch-Motion/\.github/workflows/release\.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  SHA256SUMS
```

The first command shows the file is the one the release lists; the second that the list was
made by this repository's release workflow for a version tag. NeuroWatch's one-click setup makes
both checks itself, offline, before it installs anything.

### Local mode (default)

The daemon listens locally by default and is detected in **Plugins → Add Plugin → Local**; no
address needs entering. Approve it (check the key fingerprint it prints) and choose its cameras
there; one-click setup adds and approves it for you. Local discovery does not bypass the app's approval or camera-binding controls. No network
port is opened by the installers.

On Linux, `systemctl --user status nw-motion` and `journalctl --user -u nw-motion` show the
standalone service's status and logs. To opt out of automatic startup, use
`systemctl --user mask --now nw-motion.service`; `systemctl --user unmask nw-motion.service`
followed by `systemctl --user start nw-motion.service` restores it. On Windows, disable
**NeuroWatch Motion** in Startup Apps to opt out.

### Remote mode (optional)

On the remote computer, run a separate daemon with an explicit network listener (open UDP
port 7690, or TCP for `tls:`), give it its own persistent identity and an access code file (see
[Access codes](#access-codes)):

```sh
nw-motion --listen quic:0.0.0.0:7690 --identity ~/.local/state/nw-motion/remote.key \
    --access-codes ~/.local/state/nw-motion/codes.json
```

A recorder needs nothing but the address to use the daemon (it proves only its own key), so on an
address other machines can reach the daemon refuses to start without `--access-codes`. Add
`--open` to serve every recorder that connects instead.

In NeuroWatch open **Plugins → Add Plugin → URL**, enter `quic://that-computer:7690`, check that
the fingerprint shown matches the one the daemon logs, and approve it. Then bind cameras on the
plugin's page. Keep the identity file: a new key needs approving again. `tls:` works where UDP is
blocked.

## Run from source

Install Rust 1.88 or newer, a C/C++ build toolchain, pkg-config, and GStreamer development
libraries. On Ubuntu 24.04:

```sh
sudo apt-get update
sudo apt-get install -y build-essential pkg-config libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev gstreamer1.0-plugins-base \
    gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly gstreamer1.0-libav
```

Source builds run in the foreground unless you arrange startup yourself; the native installers
provide automatic startup. On Windows, use an MSVC developer shell and GStreamer's MSVC runtime and development
installation; set `GSTREAMER_1_0_ROOT_MSVC_X86_64`, add its `bin` directory to `PATH`, and
set `PKG_CONFIG_PATH` to its `lib/pkgconfig` directory.

```sh
cargo build --release --locked
target/release/nw-motion --check
# Default: private Unix socket, or local Windows named pipe.
target/release/nw-motion
# Remote encrypted transport with a persistent identity (and access codes, or --open):
target/release/nw-motion --listen quic:0.0.0.0:7690 --identity /private/path/motion.key \
    --access-codes /private/path/codes.json
# Encrypted fallback when UDP is blocked:
target/release/nw-motion --listen tls:0.0.0.0:7690 --identity /private/path/motion.key \
    --access-codes /private/path/codes.json
# Loopback development:
target/release/nw-motion --listen tcp:127.0.0.1:7690
```

The two required analytics libraries are included under [`vendor/`](vendor/README.md), so
building from source does not require a NeuroWatch checkout. Use GStreamer >=1.24 with
h264parse/h265parse and gst-libav (the release packages bring their own). When a sibling
NeuroWatch checkout is present, a binary started by hand can use that checkout's release GStreamer
(`.cache/gstreamer-sdk-<newest>`, from `scripts/install_gstreamer_dev_sdk.sh`) when it is there,
as NeuroWatch runs its backend: Ubuntu 24.04's GStreamer 1.24.2 logs a
`gst_mini_object_unref` critical for every picture the analysis skips. `NW_GSTREAMER_SDK=0`
keeps the system's, a directory names another SDK; a set `GST_PLUGIN_SYSTEM_PATH_1_0` wins. Each camera's **Video decoder**
setting (Automatic, VA-API, NVIDIA NVDEC, Intel Quick Sync, V4L2 or CPU; Direct3D on Windows)
names the decoder used. Automatic tries VA-API, NVDEC, Direct3D 11, then V4L2, as NeuroWatch
does; a choice that cannot be used, or a hardware decoder with no picture after 10 s, moves on
and ends on the CPU, with the reason in the camera's status. VA-API is refused on GStreamer
1.24.0–1.24.5 (it leaks). A hardware decoder that worked but fails twice within 10 minutes (an error
from the decoder itself, or no picture for 10 s while video arrives) is given up the same way; a
stream restart or format change never counts against it. `--hardware-decoding` is ignored.
**Scaling on the GPU:** a hardware decoder's picture is shrunk to the analysis size while it is
still in GPU memory, and only the small picture is downloaded (VA-API: `vapostproc`; NVDEC:
`cudaconvertscale` + `cudadownload`; Direct3D 11 / 12: `d3d11convert` / `d3d12convert` + the matching
`…download`). Quick Sync, V4L2 and the older `vaapi*`/`msdk*` decoders, the CPU decoder and the
pictures NeuroWatch already decoded (in system memory) scale on the CPU. The GPU scaler is optional
and per camera: one that is not installed is never used, a video that is not larger than the
analysis size is not sent through it, and one that fails to start, gives no picture in 10 s or keeps
failing is dropped for that camera (until its Video decoder setting changes) while the same
decoder carries on with CPU scaling. The camera's status says who decoded and who scaled, for
example `VA-API (Intel, AMD) · scaled down on the GPU` or `CPU (software) · scaled down on the CPU`,
with the reason (for example "Scaling on the CPU: vapostproc could not scale this video") in its
detail. `--check` lists the hardware decoders and the GPU scalers found. Preserve the identity file across restarts. Unix
socket directories are private (0700), sockets and secret files owner-only (0600); Windows uses
local named pipes and DPAPI-protected keys. QUIC binds its TLS certificate to the same plugin key.
The host must approve that key and permissions before sending media or credentials.

NeuroWatch's packages don't include Motion. In NeuroWatch versions with
[one-click setup](#install-from-neurowatch-one-click), install it from NeuroWatch's **Plugins**
page; otherwise install it from this repository's [releases](#download), then in NeuroWatch
choose **Plugins → Add Plugin → Local**, which finds it at its default address, and approve its
key. A copy you install is
started by its installer, not by the recorder; NeuroWatch starts, updates and removes only a copy
it installed itself. Up to 1024 camera bindings may be attached per session, subject to actual CPU/decoder
capacity; callbacks and media are bounded.

## Access codes

Without a code file, every recorder that reaches the daemon may use it: the recorder approves
the plugin's key, but the plugin does not approve recorders. That is fine for the local socket
(this user only); on a network address the daemon needs `--access-codes`, or `--open` to say
that everyone is welcome. To admit only recorders that know a code, and only so many at a time,
write a code file and start the daemon with it:

```sh
target/release/nw-motion access-codes add /private/path/codes.json site-a --max-connections 10
# prints a new random code once; or bring your own:
echo "$CODE" | target/release/nw-motion access-codes add /private/path/codes.json site-b \
    --max-connections 2 --code-stdin
target/release/nw-motion --listen quic:0.0.0.0:7690 --identity /private/path/motion.key \
    --access-codes /private/path/codes.json
```

The file never holds a code: only a random salt and, per code, its PBKDF2-HMAC-SHA256 hash
(600,000 rounds), its name and its limit. It is written owner-only (0600). `access-codes list`
shows names and limits, `limit PATH NAME N` changes a limit and `remove PATH NAME` removes a
code. Giving an existing name a new code with `add` replaces the old one.

A recorder sends its code as the plugin's vendor credential (NeuroWatch: Plugins → Vendor
Credential…). Each connected recorder holds one place under its code from sign-in until it
disconnects; probes from the Add Plugin dialog take none. A missing or unknown code is refused
with `ACCESS_CODE`, one over the limit with `CONNECTION_LIMIT`; NeuroWatch shows the message on
the plugin's page and tries again every 2 s, so it gets in once a place is free.

- **Edits apply while running.** The daemon reads the file again every 2 s. A removed code, or
  a name given a new code, disconnects the recorders using it; a lowered limit disconnects the
  newest connections above it. A file that is broken, missing or unreadable keeps the list in
  force (one warning per version of the file); at start it stops the daemon instead of serving
  everyone.
- **Lost recorders give their place back.** NeuroWatch pings every 5 s; a connection silent for
  15 s (a lost network can leave one open for minutes) is closed and its place freed.
- **Guessing is slowed.** After 5 wrong codes within a minute, each further refusal is answered
  250 ms later than the one before (at most 5 s), whoever sends it. A correct code is never
  delayed.
- **Restarts start from zero.** Places are kept in memory only: after a restart every recorder
  reconnects within seconds and is counted again. If more recorders share a code than its
  limit, which of them get in after a restart is first come, first served.

## Updating from 0.1.0

Version 0.2.0 includes mandatory signed session identities. Older 0.1.0 binaries built before
that feature connect and disconnect before any camera is bound. The recorder reports that the
daemon needs updating; adding a new server entry does not upgrade the executable.

Stop the older daemon, rebuild it (`cargo build --release` in this checkout), and start
`target/release/nw-motion` again. Keep the new persistent identity file across later restarts.
Approve the daemon's displayed key and permissions in NeuroWatch's Plugins tab before it
receives cameras.

## Cameras and dashboard

Open NeuroWatch's Plugins tab to bind cameras, select Main/Sub, tune sensitivity, minimum
duration, cooldown, low CPU and watched/ignored zones. Live shows all drawing layers; Output
lists actual events.

What counts as motion: a pixel has changed when its brightness differs from the learned scene by
more than the **pixel change** (brightness levels of 255), a cell of the 16 × 9 grid has changed
when a fifth of its pixels did, and there is motion when the changed cells reach the **moving
area** (percent of the watched cells: the watched zones, or the whole picture). **Thresholds**
chooses where those two come from: *From sensitivity* (the default; 28 − 2 × sensitivity levels and
10% − 0.8% × sensitivity, so 18 levels and 6% at 5) or *Custom* (`thresholds_pixel_change`,
2–100, and `thresholds_area_percent`, 0.5–50). A small or distant object changes only one or two
cells, about 1% of a large watched area, which no sensitivity reaches: use Custom, or watch a
smaller area. The analysis layer shows the score next to what it needs. Exclude a camera's
on-screen clock with an ignored zone: it changes every second and counts as motion. The motion browser dashboard uses the host SDK's camera picker, live view,
zone editor and event list. Plugin pages are authenticated and sandboxed by NeuroWatch.

### A camera analysed too seldom

Motion looks at five pictures a second. Below **Warn below (pictures per second)** (`min_fps`, 3 by
default, averaged over half a minute) NeuroWatch shows the camera as slow: this computer is too busy,
or the camera sends fewer pictures. 0 never warns, and keyframes only (low CPU) is not measured.

### When it runs

Each camera's settings have **When it runs**: *Always* (the default), or *Only at chosen times*.
For chosen times, drag over a week of days and hours, as in the camera's recording schedule: blue
is when the plugin runs, the rest is paused. For example, paint 18:00 to 08:00 on weekdays and the
whole of Saturday and Sunday. Paint in steps of an hour or 15 minutes, or open **Exact Times** to
set days, a start and an end to the minute; an end earlier than the start is on the next morning.
With nothing painted the plugin always runs. NeuroWatch 0.3.0 or newer shows this setting.

Times follow the clock of the computer the plugin runs on, daylight saving included. That matters
when the plugin runs on another computer than NeuroWatch, or NeuroWatch is set to another time zone.

Outside its times a camera's video is neither decoded nor analysed: an open event ends, and there
are no new events, alerts or drawings. NeuroWatch goes on recording; a camera that keeps only
events keeps all its video meanwhile, unless something else detects events on it. The plugin's
status is then `settling` (paused), with the detail "Paused until 22:00". Without shared pictures, analysis
starts again at the camera's first keyframe after the start time.

### Drawings and pictures

Two layers: `detections` shows the moving area/score (wall default); `debug` shows changed blocks,
zones and analysis metrics. Drawings expire after 1.5 seconds and clear on detach/loss. Events
close when a session is lost; NeuroWatch reconnects with 2/5/10/30 second backoff.

A verified local session can reuse existing stable desktop RGB/NV12 pictures at <=5 fps through
a read-only capability ring, of the bound stream only (the manifest asks for no minimum size):
what is detected never depends on which stream a desktop shows. A camera shown on its own (its
main stream) used to move the analysis to those main pictures, where the same object is smaller
at 320x180 and the settings no longer fit, so the boxes stopped while the zones still showed.
All conversion/scaling happens here. The SDK resumes from the cached compressed GOP after one
second without desktop pictures. Low-CPU mode always uses compressed keyframes and can miss
short movement. Source switches reset detector background without ending a healthy open event
unnecessarily. A spot that has differed from the background for 5 seconds becomes background
(`detector.rs` `STALE_MS`): something that stopped moving, or was in the first picture and then
left, stops counting as motion instead of lingering for minutes and stretching every box to it.
Each group of touching moving blocks gets its own box, fitted to the changed pixels in it rather than
to the blocks, so it sits on the object rather than on the grid's lines. After every (re)start
nothing is reported for a second, and a spot is background once it has held still that long: learned
from one picture, or from what a spot showed most of that second, something moving through slowly
left a box behind for seconds. Spots that changed keep learning, for at most 3 seconds
(`LEARN_MS`), while the rest of the picture is already watched.

## Develop

`nw-analytics-protocol` and `nw-analytics-sdk` are included library snapshots with explicit
dependencies; see [`vendor/README.md`](vendor/README.md) for their origin and update procedure.
`src/detector.rs` is canonical plugin logic: the recorder's builtin detector has
been removed. `src/worker.rs` owns decoding/sharing, `activity.rs` the event lifecycle,
`drawing.rs` overlays, `server.rs` authenticated protocol, and `web/index.html` the dashboard.

```sh
cargo fmt --all -- --check
env -u GIO_MODULE_DIR cargo test --workspace --locked
cargo clippy --all-targets --locked -- -D warnings
python3 -m unittest discover -s tools/motion-eval -v
python3 -m unittest discover -s tests -p 'test_*.py' -v
```

Tests include real x264 moving-ball video over the daemon protocol, settings, detector, event
lifecycle and drawing behavior. Loopback motion qualification fixture remains available in
NeuroWatch's `tests/fixtures/motion_rtsp.py` for isolated recorder integration.

The separate [CPU motion evaluator](tools/motion-eval/README.md) compares the current
detector with pinned SuBSENSE/PAWCS reference code and OpenCV MOG2/KNN on labeled
video. [Initial results](docs/research/cpu-motion-comparison/README.md) include mask
quality, CPU/memory measurements, seed repeats, and regression fixtures. This
evaluation tool does not change the production detector or its build dependencies.

## Releasing

1. Set the new version in `Cargo.toml` and run `cargo build` (updates `Cargo.lock`).
2. Pin `neurowatch.ref` to a public NeuroWatch commit containing the GStreamer build
   (`scripts/build_release_gstreamer.sh`). Analytics libraries come from this repo's `vendor/`.
3. Push, wait for CI, then tag: `git tag v0.3.0 && git push origin v0.3.0`.

Pushing `main` or opening a pull request runs source checks and tests. Downloadable executables,
installers and Linux packages are built and published **only when a version tag is pushed**
(for example, `v0.3.0`). Normal branch pushes do not produce downloadable packages.

To try the packaging without releasing, run the workflow by hand: **Actions → Release → Run
workflow**, choose the branch and, if you like, enter a version such as `v0.3.0-rc.1` (left
empty, it is the one in `Cargo.toml`). It builds and checks every package exactly as a tag
does and publishes nothing: the packages stay on the run's page as artifacts.

The [Release workflow](.github/workflows/release.yml) builds the Windows installer/ZIP and Linux
packages (x86_64 and arm64), installs each one in clean Ubuntu, Debian, Fedora and Arch
containers, runs `--check`, serves with an access code, and only then publishes the GitHub
Release with a signed `SHA256SUMS` ([Check a download](#check-a-download)) and the version-free
names the download table links to. Before publishing, it checks that signature with NeuroWatch's
own verifier (`crates/nw-release-verify` at the commit in `neurowatch.ref`), the check one-click
setup makes, so a change in cosign or its bundle format stops the release instead of users'
installs. The check is skipped, with a notice on the run's page, for a pre-release (one-click
setup installs only stable releases, so the verifier accepts only `vMAJOR.MINOR.PATCH` tags) and
if the commit in `neurowatch.ref` has no such crate. A manual run signs nothing, so it doesn't make this check. A tag with a suffix (`v0.3.0-rc.1`) is published as a
pre-release. The containers are pulled by digest (the `digest` beside each image in the
workflow): refresh a tag and its digest together. The pinned NeuroWatch revision is public;
no cross-repository token is required.

The [Windows workflow](.github/workflows/windows.yml) is called only by the release workflow
(a tag or a manual run). It checks installer startup at the default local pipe, the sign-in shortcut, identity preservation
on upgrade, and shutdown/shortcut removal on uninstall. Linux native packages include the
automatically enabled user service; package smoke tests also check the default local socket.

Locally: `scripts/package_linux.sh --version v0.3.0 --arch x86_64 --format portable,deb`
(builds NeuroWatch's GStreamer once into `build/gstreamer-sdk`; use a sibling checkout at the
commit in `neurowatch.ref`, or set `NEUROWATCH_DIR`), and on Windows, from an MSVC
developer shell with GStreamer's MSVC packages and Inno Setup 6,
`scripts/package_windows.ps1 -Version v0.3.0` (use `-InnoSetupCompiler` for a custom compiler path).
