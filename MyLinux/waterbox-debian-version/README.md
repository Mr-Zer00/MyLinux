# Waterbox for Debian 13 (Trixie)

A secure sandbox for running CLI AI agents (such as **Claude Code** and **Codex**) using **systemd-nspawn**, adapted for Debian 13.

This script is an adaptation of the [original waterbox](https://github.com/morkin1792) created by **morkin1792** (Arch-based), ported to Debian-based distributions — with no manual post-installation adjustments required.

> **Version:** `v1.23-debian` — a faithful port of the upstream v1.23, bringing multiple environments, Codex support, user-namespace **ID-mapping** isolation, autostart/session restore, scheduling, and gaming capabilities.

---

## What is Waterbox?

An isolated container (namespace, user, and network isolation) that provides a complete interactive terminal (ZSH + tmux) with development tooling preinstalled. It is well suited to:

- Running AI agents in *bypass* mode (elevated permissions) **without exposing the host system**.
- Testing potentially dangerous scripts or commands.
- Sharing only specific host directories, in a controlled manner.

The container runs on the **host kernel**, but with:

- **ID-mapping (user namespace):** by default, the container's root is **not** the host's root. The internal user (`water`, uid 1000) is mapped to your host user only within the directories you explicitly share; the container's root remains unprivileged on the host. (On filesystems that do not support ID-mapping, such as *live* media, an explicit `--unsafe-host-root` fallback reproduces the legacy behaviour in which the container's root equals the host's root.)
- **Isolated networking** via `veth`, with the host reachable from inside as `host` (e.g. `host:3000` for local services).
- **Resource limits** (RAM, CPU, I/O, and process count) so the container cannot take down the host.

---

## Key Features of This Version

- **Multiple environments:** independent boxes (each with its own rootfs, packages, accounts, shares, and network). Use one for work and another for gaming, for example.
- **Two agents:** Claude Code and Codex, installed via `npm`. Accounts are shared across agents (`agent-env`): a single account applies to both, each keeping its own login, while conversation history is shared across accounts of the same agent.
- **GUI:** display forwarding. **Wayland is on by default** (it isolates clients well); **X11 is off by default** (it provides no isolation between clients) — enable it deliberately with `--x11`. The GPU (`/dev/dri`) is shared by default.
- **Gaming:** `--game` (= `--gui` + `--audio` + `--gamepad`), Wine + DXVK in environments created with `--game`, i386 multiarch, and optional `--usb`, `--audio`, and `--gamepad` passthrough.
- **Autostart + session restore:** the box can start together with the host; after an unexpected shutdown (power loss, reboot), tmux sessions and agent chats are restored.
- **Scheduling:** `wake-claude` (opens a Claude account's rolling 5-hour quota window, even while the box is powered off) and `schedule-command` (sends a command to a live session at a set time).
- **Directory sharing** with ID-mapping (correct ownership inside the box).
- **Claude Code statusline**, the **oh-my-posh** theme, and a per-account/per-environment **tmux** status bar.

---

## Differences From the Original (Arch)

- **Debian base:** uses `debootstrap` instead of the Arch tarball/`pacman`.
- **Packages** mapped to Debian repositories, with a resilient install (if a name differs, the package is skipped rather than aborting the bootstrap).
- **i386 multiarch** (`dpkg --add-architecture i386`) in place of Arch's `[multilib]`, for 32-bit games.
- **Claude Code, Codex, and oh-my-posh** are installed into the user's environment (npm / official installer), as they are not available in the Debian repositories. `zsh-history-substring-search` is cloned during bootstrap.
- **vim/nano dotfiles** are fetched from your own GitHub (configurable via `WATERBOX_DOTFILES_URL`).
- **Auto-update is disabled by default** (so it never overwrites the Debian port with the Arch script). Enable it by pointing `WATERBOX_UPDATE_URL` at the raw URL of your own Debian waterbox.

---

## Host Dependencies

Before using Waterbox, install the following on Debian:

```bash
sudo apt update
sudo apt install debootstrap systemd-container iptables iproute2 curl gnupg python3 acl
```

> `acl` (the `setfacl` command) is only required if you intend to use `--usb` or `--gamepad`. On first run, Waterbox also detects missing tools and offers to install them.

---

## Installing the Script

Clone the repository and change into the Debian port directory:

```bash
git clone https://github.com/Mr-Zer00/MyLinux.git
cd MyLinux/MyLinux/waterbox-debian-version
```

Copy the script to a directory on your `PATH` and make it executable:

```bash
sudo cp waterbox /usr/bin/waterbox
sudo chmod +x /usr/bin/waterbox
```

Verify the version:

```bash
waterbox version      # e.g. waterbox v1.23-debian.3
```

Start it:

```bash
waterbox
```

On first run, Waterbox will:

1. Install a small, immutable **root helper** (it asks for your password once; this is what allows privileged operations without an open `sudo`).
2. Create the first environment (`main`) — it asks whether the environment is for gaming.
3. **Bootstrap** a minimal Debian system in `~/.waterbox/root` (debootstrap + apt + npm). This takes a few minutes, depending on your connection.
4. Start the container and attach a **tmux session** inside it.

---

## First Use (Inside the Box)

```bash
agent-env            # create/select the account and sign in (once per agent)
claude               # run Claude Code in the active account
codex                # run Codex in the active account
```

- Detach without closing the session: **`Ctrl-b d`**. Reattach later: run `waterbox` on the host.
- End the session: `exit` or `Ctrl-d`.
- Start `claude remote-control` for a project folder of its own: `waterbox-rc <folder>`.

Back up **`~/.agent-env`** (inside the box) to preserve the logins for all agents plus the shared conversation history.

---

## Usage (Commands)

### Box

| Command | Description |
| ----- | ----- |
| `waterbox` / `waterbox start [<session>]` | Starts the box (if needed) and attaches. With no session, it opens a menu to attach or create one. Tab-completes live sessions. |
| `waterbox start --here` | Shares the current directory and opens a new session inside it. |
| `waterbox stop` | Powers the box off gracefully (data is preserved). |
| `waterbox restart` | `stop` + `start` (use it after changing GUI/GPU/USB/audio flags). |
| `waterbox status` | Shows whether the box is running, and its resource limits. |
| `waterbox reset` | Wipes the rootfs and rebuilds it from scratch (prompts for what to keep: home, shares, wakes). |
| `waterbox autostart [on\|off\|status]` | Starts the box with the host and restores sessions after a crash. |
| `waterbox update` | Self-update (disabled by default in this port; see `WATERBOX_UPDATE_URL`). |
| `waterbox version` | Prints the version. |
| `waterbox help` | Help. `waterbox <command> --help` details each command. |

### Environments

| Command | Description |
| ----- | ----- |
| `waterbox env` | Environment menu (Enter starts · `a` new · `r` rename · `d` delete). |
| `waterbox env list` | Lists environments and their state (running / stopped / not built). |
| `waterbox env create <name> [--game]` | Creates an environment (built on first start; `--game` ships with Wine). |
| `waterbox env rename <old> <new>` | Renames it (even while the box is running). |
| `waterbox env delete <name>` | Destroys the environment's rootfs (it must be stopped; you type the name to confirm). |
| `--env <name>` | Selects the environment for any of the commands above. |

### Sharing

| Command | Description |
| ----- | ----- |
| `waterbox share add "<path>"` | Shares a host directory inside `~/workspace` (allowed within your home, or in `/mnt`, `/media`, `/run/media` directories you own). Ownership is mapped correctly (ID-mapping). |
| `waterbox share detach "<path>"` | Removes the share (live; it only unmounts and never deletes files). |
| `waterbox share list` | Lists the shared directories. |

### Scheduling

| Command | Description |
| ----- | ----- |
| `waterbox wake-claude [<account> <HH:MM> [once\|daily]]` | **(Claude only)** Opens an account's rolling 5-hour quota window at a set time — it fires even while the box is powered off. With no arguments, it opens a manager. |
| `waterbox schedule-command [<session> <HH:MM> "<cmd>" [once\|daily]]` | Types `<cmd>` + Enter into a live session at the set time. `""` sends Enter only. |

### Accounts (Inside the Box)

| Command | Description |
| ----- | ----- |
| `agent-env` | Account menu (applies to all agents): `load` / `add` / `default` / `usage` / `delete` / `help`. |
| `claude` / `codex` | Runs the agent in the active account. |

---

## Boot Flags (start / restart)

| Flag | Effect |
| ----- | ----- |
| `--gui` / `--no-gui` | Enables/disables display forwarding. |
| `--x11` | Exposes X11/Xwayland explicitly (⚠ X11 does not isolate clients). |
| `--no-gpu` | Does not share `/dev/dri`. |
| `--usb` | Shares USB (⚠ raw access to **every** attached USB device). |
| `--audio` | Audio (input and output) through a sandboxed Pulse bridge on the host (⚠ can access the microphone). |
| `--gamepad` | Passes in the controllers connected at that moment. |
| `--game` | Gaming bundle: `--gui` + `--audio` + `--gamepad`. |
| `--here` | Shares the current directory and opens the session in it. |
| `--env <name>` | Selects the environment. |

> Device flags apply **at boot**: to change them on a box that is already running, use `waterbox restart` with the desired flags.

---

## Security (Summary)

- The container's root is **not** the host's root (ID-mapping). The only bridges to the outside are the directories you share, mapped to your user.
- **X11 (`--x11`)** hands the entire display to the box (any X client can log keystrokes, capture the screen, and inject events). It is therefore opt-in. On Wayland, X11-only apps use the box's own X server (when `xwayland-satellite` is available in your Debian release).
- `--usb`, `--audio`, and `--gamepad` widen the box's access to hardware; use them only when needed.
- Privileged operations go through an **immutable root helper** governed by a `sudo` rule restricted to that single binary (fixed, validated verbs), rather than an open `sudo`.

---

## Locations and Configuration

**Files on the host:**

- First environment: `~/.waterbox/root` (rootfs) · others under `~/.waterbox/envs/<n>/`.
- Recommended backup: `~/.waterbox/root/home/water/.agent-env` (logins + history).
- Host reachable from inside: `host` (or the real hostname), IP `10.20.(30+n).1`.

**Useful environment variables:**

| Variable | Purpose |
| ----- | ----- |
| `DEBIAN_RELEASE` | Debian release used at bootstrap (default `trixie`). |
| `DEB_MIRROR` | apt mirror used at bootstrap. |
| `WATERBOX_DOTFILES_URL` | Base URL for `vimrc`/`nanorc` (fetches `<base>/vimrc` and `<base>/nanorc`). |
| `WATERBOX_UPDATE_URL` | Enables self-update by pointing at the raw URL of your Debian waterbox. |
| `WATERBOX_GUI` | `1`/`0` forces GUI on/off (default: auto — on under Wayland). |

---

## Credits

- Original project (Arch): **morkin1792** — <https://github.com/morkin1792/mylinux>
- Debian port: **Mr-Zer00** — <https://github.com/Mr-Zer00/MyLinux>
