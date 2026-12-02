<p align="center">
  <img src="icon.png" alt="Dragnet" width="128" height="128">
</p>

<h1 align="center">Dragnet</h1>

<p align="center"><strong>WiFi, exposed.</strong></p>

<p align="center">
  A WiFi scanner and inspector for the Linux desktop — every network around you in 3D,<br>
  who is really on an access point, and what is on your own network.
</p>

<p align="center">
  <a href="https://github.com/buxjr311/dragnet-app/releases/latest"><img src="https://img.shields.io/github/v/release/buxjr311/dragnet-app?label=latest&color=5a8bbf" alt="Latest release"></a>
  <a href="https://github.com/buxjr311/dragnet-app/releases"><img src="https://img.shields.io/github/downloads/buxjr311/dragnet-app/total?color=5a8bbf" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/license-proprietary-lightgrey" alt="Proprietary">
  <img src="https://img.shields.io/badge/platform-Linux%20x86__64-lightgrey" alt="Linux x86-64">
</p>

<p align="center">
  <a href="https://dragnet.buxjr.com">dragnet.buxjr.com</a>
  &nbsp;·&nbsp;
  <a href="https://dragnet.buxjr.com/download">Download</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/buxjr311/dragnet-app/releases/latest">Latest release</a>
  &nbsp;·&nbsp;
  <a href="https://dragnet.buxjr.com/faq">FAQ</a>
</p>

<p align="center">
  <img src="hero.webp" alt="Dragnet's 3D view of the 2.4 GHz band: every network a translucent veil standing on its channel, stacked by signal strength, beside the network list" width="900">
</p>

---

## Install

Dragnet ships for **x86-64 Linux** in three formats, all built from the same release. Every file is on the [latest release](https://github.com/buxjr311/dragnet-app/releases/latest); see [Verify your download](#verify-your-download) before installing.

**Debian / Ubuntu**

```bash
sudo apt install ./dragnet_<version>_amd64.deb
```

**Fedora / openSUSE**

```bash
sudo dnf install ./dragnet-<version>-1.x86_64.rpm      # Fedora
sudo zypper install ./dragnet-<version>-1.x86_64.rpm   # openSUSE
```

**AppImage** — any distribution, no install step.

```bash
chmod +x Dragnet-<version>-x64.AppImage
./Dragnet-<version>-x64.AppImage
```

The .deb and .rpm set up scanning when they install. The AppImage asks for your password once, the first time it runs, and says why before it asks.

### Staying up to date

Dragnet checks for a new version about once a day (you can turn that off in **Settings → Updates**) and offers it there with what changed. **Install and restart** downloads the package for how you installed Dragnet, checks it against the release key below, and installs it — the .deb and .rpm through your package manager, the AppImage by replacing itself.

## Pricing

**Free:** the 3D view of every network on every band your adapter supports, the network list, and the details on hover.

**$10 once** unlocks everything else — network detail, Inspect, the Channel Explorer, LAN Audit, Recommendations and the reports — on up to five machines. No subscription.

## Verify your download

Every release ships a `SHA256SUMS` file signed with Dragnet's release key. Dragnet's own updater refuses anything this key did not sign; you can check a download by hand the same way.

```bash
# 1. Fetch the checksums, the signature, and the signing key
curl -LO https://github.com/buxjr311/dragnet-app/releases/latest/download/SHA256SUMS
curl -LO https://github.com/buxjr311/dragnet-app/releases/latest/download/SHA256SUMS.asc
curl -LO https://dragnet.buxjr.com/keys/dragnet-public-key.asc

# 2. Verify the checksums were signed by us
gpg --import dragnet-public-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS

# 3. Verify your download matches its checksum
sha256sum -c SHA256SUMS --ignore-missing
```

Release key fingerprint:

```
B140 5F16 C9DE CAA3 761E  1566 C63A F46E 1393 F758
```

## About this repository

This repository hosts release artifacts only: the `.deb`, `.rpm` and `.AppImage` builds and `SHA256SUMS` / `SHA256SUMS.asc` for each release. Dragnet's source is proprietary and lives in a private repository.

## Issues and feedback

Bug reports and feature requests: [Issues](https://github.com/buxjr311/dragnet-app/issues).

Licensing, purchases, and commercial inquiries: dragnet@buxjr.com

## License

Dragnet is proprietary software. See the [EULA](https://dragnet.buxjr.com/eula), or the copy shown on first launch.
