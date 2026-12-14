  <p align="center">
    <img src="docs/hifox.png" alt="hifox" width="221" />
  </p>

<h1 align="center"><code>hifox</code></h1>
<p align="center">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FFA500?logo=linux&logoColor=black&labelColor=FFA500">
  <img alt="Firefox" src="https://img.shields.io/badge/Firefox-ff7139?logo=firefoxbrowser&logoColor=white">
  <img alt="Shell" src="https://img.shields.io/badge/Shell-2ea44f?logo=gnu-bash&logoColor=white">
</p>
<p align="center">Deterministic Firefox hardening with isolated webapp profiles.</p>



## quickstart

```bash
git clone https://github.com/q1sh101/hifox && cd hifox

# standard Firefox
bash hifox.sh install --standard

# Flatpak Firefox - must be a per-user install; hifox writes its
# systemconfig extension where only a --user installation reads it
flatpak install --user flathub org.mozilla.firefox
bash hifox.sh install --flatpak

# hifox is single-target: install refuses if both Firefox targets are present.
# install creates ~/.local/bin/hifox
# launch the main Firefox profile once, close it, then launch it again
# do the same first-run/close/relaunch cycle once for every webapp profile you use
hifox verify  # stops the selected target only for confirmed drift
hifox status
```

> **Snap Firefox is not supported** because `/snap/firefox` is read-only. Use Mozilla `.deb`, the `/opt/firefox` tarball, or `--flatpak`.

> `HIFOX_LAUNCHER` applies only to terminal launches; menu icons pin the selected target directly.

> Mozilla tarballs under `/opt/firefox` may need an AppArmor profile on Ubuntu 24.04+.

> **Protected media:** Flatpak Firefox is the tested target for DRM/audio/video webapps. Standard Linux Firefox builds vary by distro sandboxing and codec/CDM integration, so Prime Video, Netflix, or Spotify may fail playback even when hifox is deployed correctly.

## what it does

- Locks Firefox prefs with `lockPref()` so extensions, websites, and runtime code cannot override them.
- Stops the selected Firefox target only when drift is proven; a missing or stale dump is reported as pending a restart, not as failure.
- Turns Firefox updates into reviewable pref diffs through per-target `generated_pref_dump.<target>.txt`.
- Runs webapps as isolated Firefox profiles with per-app unlocks for things like microphone, screen share, or DRM.
- Pins uBlock Origin to one AMO file; its filter lists still update.
- On Flatpak, narrows the sandbox with a merged `flatpak override --user`: of the devices only the GPU stays.
- Treats the repo as the source of truth: edit config, save, deploy, verify.

## commands

```text
hifox install <--flatpak|--standard>          save target, deploy, install watchers
hifox deploy                                  sync repo config to Firefox
hifox verify                                  verify live state; stop selected target on confirmed drift
hifox status                                  compare repo state with deployed state
hifox clean                                   remove stale remnants while Firefox is stopped
hifox purge [--flatpak|--standard]            delete profile data after confirmation
hifox logs                                    follow deploy and verify logs
hifox watch install|remove|status             manage systemd file watchers
hifox ublock-update                           pin uBlock to the current AMO version and deploy
hifox install-systemconfig                    refresh Flatpak autoconfig + policies
```

Before install creates the `hifox` command, use `bash hifox.sh <command>`.

## development checks

```bash
bash tests/smoke.sh
bash tests/integration_background.sh  # runs real processes in a throwaway HOME
```

## reviewing Firefox pref updates

A Firefox update rewrites the baseline; read what changed with
`git diff config/generated_pref_dump.<target>.txt` and commit when you accept it.

## files

```text
config/global_lockprefs.cfg                   global Firefox lockPrefs
config/policies.json                          Firefox policy controls
config/user.js                                per-profile canary marker
config/autoconfig.js                          bootstrap loader for autoconfig.cfg
config/generate_pref_dump.cfg                 Firefox pref dump generator
config/generated_pref_dump.<target>.txt       per-target reviewed Firefox runtime dump
config/hifox.css                              default profile homepage CSS
webapp/shared/webapp.cfg                      shared webapp runtime behavior
webapp/shared/webapp.css                      webapp chrome CSS
webapp/<name>/prefs.cfg                       per-webapp permission overrides
```

## reference

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) - full system map.
- [Screenshot](docs/screenshot.png)
- [github.com/q1sh101/adamas](https://github.com/q1sh101/adamas) - optional sandbox layer: hifox hardens Firefox inside, adamas confines the Flatpak process outside (plugs into `~/.config/hifox/hooks`).
- [MIT License](LICENSE)
