# Changelog

Notable changes, newest first. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

Versions track the Debian point release the appliance is built from: `13.7` is built from
`debian-13.7.0-amd64-netinst.iso`, and the tag is `v13.7`. A version is cut once the Debian
bump **and** the appliance changes that go with it have all landed — one tag per Debian
point release. A respin of the same Debian version takes a third digit (`v13.7.1`).

**Cutting a release.** Changes land under `[Unreleased]` as they are made. When a new Debian
point release is out: create `zboxdesktop-X.Y.json` (ISO URL and sha256), build the OVA with
`./build-zboxdesktop.sh`, publish it, then `python3 tools/release.py X.Y --push` does the rest:
`[Unreleased]` becomes `[X.Y] — date`, `build-zboxdesktop.sh` is pointed at the new var file, the
commit is tagged `vX.Y` and pushed, and the tag publishes this file's section as the GitHub
release note, with the ISO, its checksum and the OVA link above it
(`.github/workflows/release.yml`, `tools/release_notes.py`). The script refuses a dirty tree, an
empty `[Unreleased]` (`--from-commits` fills it from the commits), a version not above the last
tag, a var file that does not exist yet, and any string from the local `.release-denylist`;
`--check` runs the same rules, and CI runs it on every push. Preview a note with
`python3 tools/release_notes.py X.Y`.

## [Unreleased]

## [13.8] — 2026-11-28

### Changed

- **Debian 13.8** (`debian-13.8.0-amd64-netinst.iso`), so a fresh deploy starts with the 13.8
  point release fixes and security updates already in the image.

- **Charm apt repository is preconfigured.** `apt install glow` (or `gum`, `vhs`, `freeze`,
  `mods`, ...) works out of the box; nothing from it is installed by default.

- **Newer tools replace dated ones**, as in the zBox base image. `lnav` (already here) now
  stands alone without `ccze` and `colortail`, `delta` replaces `colordiff` and is the git pager
  for every user (ANSI look: the terminal's own colors, no red/green backgrounds; line numbers in
  red and green mark what changed, and changed lines keep their syntax highlighting), `xh`
  replaces `httpie` (same syntax, `http` is an alias for it), `netcat-openbsd` replaces
  `netcat-traditional` (Unix sockets, proxies), and `btop` is back next to `htop`. `diff` is now
  GNU diff with `--color=auto`.

- **Shells start faster.** `.zshrc` no longer runs a second, uncached `compinit` on every shell
  (its cache check used macOS `stat` syntax); oh-my-zsh's own one is enough.

- **catppuccin/tmux 2.3.2** (was 2.1.3).

- **`ssh-forget <host>`** drops a host's saved SSH keys (`ssh-keygen -R`), for lab VMs
  redeployed on the same IP or name.

- **zBox shell helpers**, so nobody has to remember the paths: `zbox-log` (first-boot log),
  `zbox-extend-disk` (grow root after enlarging the disk), `zbox-update` (apt full-upgrade, then
  `mise upgrade` when mise is installed) and `ports` (`ss -tulpn`).

- **`tree` is `eza --tree`** (with icons over SSH and in the xrdp desktop); the `tree` package is
  gone.

- **`zoxide` and `atuin` come from Debian** (`/usr/bin`) instead of their `curl | sh`
  installers (`/usr/local/bin`): two fewer remote scripts in the build, same `z` and history
  search in the shell.

### Fixed

- **The tmux Catppuccin theme loads.** `tmux.conf` loads it from `/usr/share/tmux/plugins`, but
  the build cloned it into root's `~/.config/tmux`, so the theme never loaded.
  It is now installed system-wide where `tmux.conf` looks, for every user.

- **No more "Failed to extend partition" when the disk is already full size.** First boot and
  `zbox-extend-disk` now say there is nothing to extend, show the disk usage, and succeed.

### Removed

- `speedometer` (`btop` shows interface traffic) and `bridge-utils` (`brctl` is deprecated;
  `ip link` and `bridge` from iproute2 do the same).

- The unused tmux plugin manager (`tpm`).

## [13.7.1] — 2026-10-10

### Changed

- **The OVA is named after the release, not the Debian point release.** The appliance version
  moved out of the var file into `APPLIANCE_VERSION` in `build-zboxdesktop.sh`, which packer takes
  as `appliance_version` and uses for the VM, the output directory and the OVA; the var file keeps
  only the Debian facts. A respin of the same Debian release now publishes its own
  `zboxdesktop-13.7.1.ova` instead of overwriting `zboxdesktop-13.7.ova`.

- **Releases follow the shared zPodFactory standard.** `tools/release.py` (cut, `--check`,
  `--draft`, `--from-commits`) and `tools/release_notes.py` are the same files as in every other
  repository, with a configuration block at the top: here the version is the var file
  `build-zboxdesktop.sh` names, and the note carries the ISO, its checksum and the OVA link.
  `tools/README.md` explains the release in a page.

### Fixed

- **syslog-ng runs at boot.** Debian 13's `syslog-ng-core` package registers only its sysvinit
  script and never enables the systemd unit, so the appliance came up with the unit
  `disabled` and no `/var/log/syslog`. The system script now enables it explicitly.

## [13.7] — 2026-09-24

### Changed

- **Debian 13.7** (`debian-13.7.0-amd64-netinst.iso`).
- **`eza` comes from apt alone now.** The image installed the Debian package *and* dropped the
  latest upstream binary into `/usr/local/bin`, where it shadowed the packaged one on PATH — so
  the apt copy was never the one that ran. The upstream drop is gone; `eza` now follows the
  Debian lifecycle like every other packaged tool.

### Removed

- **`btop` and `wakey`**, matching the same removal in the [zBox](https://github.com/zPodFactory/packer-zbox)
  base image.

## [13.6] — 2026-09-01

### Added

- **`snitch`, `witr` and `xfr`** — connection inspector, "why is this running", and an iperf3
  alternative with a live TUI.
- **`dnsutils`**, so `dig` and `nslookup` are present.

### Changed

- **Debian 13.6** (`debian-13.6.0-amd64-netinst.iso`).
- **`chrony` replaces `openntpd`** for time sync, aligning with the base image.
- **`mise` is no longer preinstalled.** Its apt repository still ships, so `apt install mise`
  works out of the box — the package itself is large enough not to be worth baking in.
- **README corrections.** The disk-expansion note said `zbox-init.sh --extend-disk` grows the
  root volume; first boot already does that, and the flag only re-runs the expansion after the
  virtual disk is grown later.

### Removed

- **`pure-ftpd` and `nfs-kernel-server`** — server daemons that do not belong on a desktop
  template.
- **`dstat`**.

## [13.5] — 2026-05-17

### Changed

- **Debian 13.5** (`debian-13.5.0-amd64-netinst.iso`).
- **`atuin` is installed globally** to `/usr/local/bin` instead of into root's home, so every
  user on the appliance gets the same shell history tooling rather than root alone.

## [13.4] — 2026-05-16

### Added

- **RDP keyboard layout mapping.** `/etc/xrdp/xrdp_keyboard.ini` now ships with the image. The
  preseed installs a `us` console keymap, so without this map a non-US client — AZERTY and the
  rest — typed the wrong characters over RDP.
- **[chezmoi](https://chezmoi.io/)** for dotfiles management.
- **`surge`**, a fast download manager.
- **Mise apt repository**, so `apt install mise` is available.
- **Netbird and Cloudflare Tunnel apt repositories.**

### Changed

- **Debian 13.4** (`debian-13.4.0-amd64-netinst.iso`).
- **Kubernetes repository tracks upstream stable.** The minor version is read from
  `dl.k8s.io/release/stable.txt` at build time instead of being pinned to `v1.33`, so the image
  stops drifting a release behind as soon as it is built.
- **Third-party repositories all use `/etc/apt/keyrings` and the native codename.** The
  bookworm fallbacks for repos that had not published trixie yet were dropped.
- **tmux tuned for true color**, with the Catppuccin theme via TPM.
- **zshrc moved to oh-my-zsh plugins** for autosuggestions, syntax highlighting and zoxide.

### Removed

- **Microsoft repository and PowerShell.**
- **`direnv`** — superseded by mise.

## [13.3] — 2026-01-22

### Added

- **`ttl`**, a traceroute with a live TUI.

### Changed

- **Debian 13.3** (`debian-13.3.0-amd64-netinst.iso`).
- **`eza` installed from the upstream release** rather than the maintainer's apt repository,
  which was dropped.

### Fixed

- **OVF properties are read correctly inside a vApp.** A vApp's OVF environment carries one
  `PropertySection` per VM, and `zbox-init` parsed the file as a whole — so an appliance
  deployed in a vApp could pick up another VM's hostname, address or password. It now reads
  only the first `PropertySection`, which is the one belonging to the VM itself.

## [13.2] — 2026-01-04

### Changed

- **Debian 13.2** (`debian-13.2.0-amd64-netinst.iso`), and made the default build target.

## [13.1] — 2026-01-04

### Added

- **Initial zBoxDesktop appliance**, built on Debian 13.1: an XFCE desktop reachable over
  xrdp, on top of the [zBox](https://github.com/zPodFactory/packer-zbox) base image's shell
  and tooling.
- **`zadmin` user**, created at first boot with the password from `guestinfo.password` and
  passwordless sudo.
- **Chromium**, plus the theming defaults applied per user at first login.
- **First-boot configuration from OVF properties** — hostname, address, gateway, DNS, domain,
  root password and SSH key — with LVM root expansion to the full disk.

### Changed

- **VMware Tools guest customization disabled**, so OVF properties and cloud-init are the only
  things configuring the appliance.
