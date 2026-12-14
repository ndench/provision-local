# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ansible-based provisioning for Arch Linux personal workstations (installed with `archinstall`; previously ArchLabs, which is discontinued). Automates package installation, system configuration, and user setup to make a fresh machine ready for development. Also holds the dotfiles (`dotfiles/`, linked into `~` with rcm; see `dotfiles/CLAUDE.md`).

## Commands

```bash
# List the targets (default)
make

# Dry run: show what would change with diffs (prompts for sudo password)
make dry-run

# Apply for real
make apply

# Limit to specific Ansible tags (works with both)
make apply tags=provision-user
make dry-run tags=provision-arch skip-tags=provision-config

# Bootstrap on a fresh Arch install (one-liner)
bash <( curl -s https://raw.githubusercontent.com/ndench/provision-local/master/bootstrap.sh )

# Link dotfiles/ into ~ (bootstrap runs this; rerun after adding a file)
make rcup
```

## Architecture

**Ansible playbook** (`playbook.yml`) runs four roles against localhost:

| Role | Privilege | Tags | Purpose |
|------|-----------|------|---------|
| `weareinteractive.sudo` | `become: yes` | `provision-system`, `provision-sudo` | `/etc/sudoers.d/ansible` from `sudo_defaults`/`sudo_users` in vars.yml (external Galaxy role) |
| `arch` | `become: yes` | `provision-system`, `provision-arch` | Package installation, services, AUR |
| `system-config` | `become: yes` | `provision-system`, `provision-config` | LightDM, samba, X11 keyboard, systemd services |
| `user-config` | no sudo | `provision-user`, `provision-config` | SSH keys, `~/.rcrc`, app configs (ngrok, wakatime, docker) |

**Key files:**
- `group_vars/dev/vars.yml` — all package lists and configuration variables
- `group_vars/dev/vault.yml` — encrypted secrets (GitHub token, etc.)
- `ansible.cfg` — vault password file at `.ansible_vault.pass`, imported roles in `.imported_roles/`
- `requirements.yml` — external Ansible Galaxy role and collection dependencies (pinned versions)
- `bootstrap.sh` — initial setup script (installs git/make, clones repo, runs provisioning)
- `dotfiles/` — home directory config (i3, zsh, nvim, ...) symlinked into `~` by rcm, not Ansible
- `pkgbuilds/` — local PKGBUILDs (not on the AUR), built by the `arch` role from the `local_packages` var

**Patterns:**
- System and secret config lives in `roles/*/files/` and is deployed via Ansible `copy`. Plain user config goes in `dotfiles/` instead, so edits are live without `make apply`
- A dedicated `aur_builder` user is created for AUR package operations
- Swap is zram only (zswap disabled), with earlyoom as the OOM killer; systemd-oomd is deliberately unused because it kills whole cgroups and i3 runs every app in one session scope
- Nvidia early KMS (mkinitcpio `MODULES`, `kms` hook removed) is required: without it Xorg can start before nvidia-drm and come up intel-only (black screen / dead dock monitors). It fits the 260M `/boot` because dropping `kms` removes nouveau's firmware
- DNS goes through systemd-resolved (NetworkManager `dns=systemd-resolved`, `/etc/resolv.conf` is the stub). The servers come from `/etc/systemd/resolved.conf.d/20-dns-profile.conf`, a symlink to a profile in `/etc/systemd/dns-profiles/`: NextDNS over TLS by default, or plain Cloudflare. `nextdns-toggle on|off|status` switches it; Ansible only creates the link when it's missing, so the choice survives `make apply`. The NextDNS AUR/CLI client is deliberately not used (slow to connect). The network's DHCP DNS server still gets local lookups (LAN reverse zone, search domain), so NetworkManager sets `connection.dns-over-tls=0` for it, and `nsswitch.conf` puts `myhostname` before `resolve`: routers don't do DoT, and those lookups otherwise hang (this froze `aws sso login`). `files` and `mdns4_minimal` also come before `resolve`, which answers NOTFOUND for `.local` and would otherwise stop mDNS lookups (CUPS needs them to reach network printers)
- Reboot-needed detection: upgrading `linux` or nvidia leaves the old kernel/driver running (missing modules, GL apps like Zoom crash on start). The `reboot-required.hook` pacman hook writes `/run/reboot-required` (tmpfs, clears on boot), which i3status shows. `dotfiles/bin/needs-reboot` checks the live state and runs at the end of `make apply`
- Printing is CUPS with driverless (IPP Everywhere) queues: no drivers or cups-browsed. Network printers in `cups_printers` (vars.yml) get permanent queues via `lpadmin -m everywhere`, which needs the printer reachable, so the task warns instead of failing when it isn't
- Emoji always come from Noto Color Emoji: `/etc/fonts/conf.d/45-color-emoji-only.conf` strips the default-emoji codepoints from every other font's charset, because DejaVu (the default sans) and FreeSerif have black-and-white emoji glyphs that browsers would otherwise use. It's a `target="scan"` rule, so it only takes effect when the system font cache is rebuilt (`fc-cache -f` as root), which is why it isn't in the user `fonts.conf`. That only fixes fallback: Chromium apps (Brave, Paseo) draw any character the page's main font has without asking fontconfig, so the user `fonts.conf` makes Bitstream Vera the default sans/serif (DejaVu's letters, no emoji glyphs) with DejaVu behind it. CSS `system-ui` in Chromium is GTK's `gtk-font-name` (read via GTK, so `settings.ini` on X11, not gsettings), so that's set to plain `Sans` to follow `fonts.conf`; naming DejaVu there brings the black-and-white emoji back
- Secrets are managed with Ansible Vault (password file: `.ansible_vault.pass`)
- The Makefile auto-installs Ansible (pacman) and `requirements.yml` (the sudo role and the `kewlfft.aur` collection, pinned, into `.imported_roles/`) when missing or changed
- Modules use FQCNs (`ansible.builtin.*`, `community.general.*`, `kewlfft.aur.aur`); lint with `ansible-lint` (installed from pacman; config in `.ansible-lint`)

## Working on the live machine

This repo provisions the machine you're running on, so commands act on the user's real desktop session. Never run session or power actions to test them: no `xautolock -locknow`, `i3lock`, `i3-msg exit`, `systemctl poweroff`/`reboot`/`suspend` (not even with `--dry-run`), and nothing a rofi/menu entry would trigger. Debug these by reading the scripts and checking state (`command -v`, `pacman -Q`, `fc-list`, `journalctl`). If a live test is really needed, give the user the command to run themselves.

sudo needs a password, so Claude can't run it. When something needs root (installing a package, `make apply`), give the user the command to run in their own terminal, and don't suggest running it in the session with the `!` prefix.

Don't guess at how a program behaves. Before you propose a fix, check how the program actually does it: read its source or official docs, and its config and bundled files (for example, the CSS font stack inside an Electron app's resources). Then check the live state against that. Each fix the user has to apply and test costs them a `make apply`, an app restart or a reboot, so a plausible theory that's wrong is expensive. In your answer, say which parts you confirmed (and where) and which are still untested. For example, the emoji font problem took three tries: the first two fixes worked in `fc-match` but not in Chromium. Reading Chromium's source showed it takes CSS `system-ui` from GTK's `gtk-font-name` and uses any glyph the first font has, without asking fontconfig.

Don't reach for a long-running watcher script (an `exec_always` loop on i3 IPC, `xev`, polling) to fix desktop behaviour. Find a static fix first: i3 criteria (including the less obvious ones like `floating_from`, `window_role`, `machine`), app settings, or picom rules. For example, Zoom's popups are told apart by `floating_from="auto"`, not a size-checking watcher. If a watcher really is the only option, explain why and ask before adding one.

## Git

Commit straight to `master` and push; don't create feature branches or PRs. If you're in a worktree on another branch, push with `git push origin HEAD:master`.
