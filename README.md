<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="profile/banner-light.gif">
    <img src="profile/banner-dark.gif" alt="HolyArrs: one self-hosted app for shows, movies, music and downloads" width="100%">
  </picture>
</p>

> [!NOTE]
> **HolyArrs 1.3.32: a desktop Tags menu, 6 fixes and 3 security fixes.** 1.3.31 added Nyaa as a built-in site, Telegram poster photos, delete at once, and 7 more changes.

<h3 align="center">Six apps to watch a show. Now it's one.</h3>

<p align="center"><b>HolyArrs</b> is one self-hosted app for your shows, movies and music.<br>Browse like a streaming app, ask for what you want, and it handles the rest.</p>

<p align="center"><b>About 16.1 MB to download · about 93 MiB of RAM idle on a fresh install · amd64, arm64, armv7</b><br><sub>The six apps it replaces download 685.0 MB together.</sub></p>

<p align="center"><a href="#install">Quick start</a> · <a href="#why">Why</a> · <a href="#what-it-does">What it does</a> · <a href="#moving">Moving from other apps</a> · <a href="#manual">The manual</a></p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="profile/hero-dark.webp"><img src="profile/hero-light.webp" width="100%" alt="HolyArrs Explore: hover a title and the trailer plays" /></picture>
</p>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [HolyArrs-x64.7z](../../releases) | Run installer → launch HolyArrs |
| **Linux x64** | [HolyArrs-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [HolyArrs-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

<a id="why"></a>

## 💡 Why I built it

A normal media server runs six apps: Sonarr, Radarr, Lidarr, Bazarr, Prowlarr and Seerr.

That's six logins, six ports, six update cycles and six API keys to copy between them. When a show doesn't land, you check six places to find out why.

I wanted one app. One login, one port, one place to look.

So I built it.

| App | Download (amd64) | Idle RAM | Ready in |
|---|---|---|---|
| Sonarr, Radarr, Lidarr, Prowlarr, Bazarr and Overseerr | 685.0 MB | 793.4 MiB | 13.73 s |
| **HolyArrs** | **16.1 MB** | **92.9 MiB** | **0.51 s** |

<sub>About 43 times smaller, 8.5 times less RAM, and ready in half a second. Download size as shown on Docker Hub (linuxserver.io images, amd64), measured 2026-11-13. RAM and start-up measured 2026-12-06 on fresh installs, HolyArrs 1.3.28.</sub>

<a id="what-it-does"></a>

## 🎬 Ask for a title, and it shows up in your library

Someone asks for a title. HolyArrs searches your Sources, picks the best release with your Pick rules, sends it to your downloader and files it in your library. Your media server hears about it when it lands.

<picture><source media="(prefers-color-scheme: dark)" srcset="profile/tiles-dark.png"><img src="profile/tiles-light.png" width="100%" alt="Browse like a streaming app. Ask for anything. It finds it. Straight to your downloader. Subtitles kept. Into your library." /></picture>

| | |
|---|---|
| 🍿 **Explore** | Browse like a streaming app. Hover a title and the trailer plays. |
| 🙋 **Requests** | A whole show or one season. You approve, or let trusted people skip the queue. Plex and Pulsarr watchlists can become requests. |
| 🎯 **Pick rules** | You decide which release wins: size, quality, language. |
| 💬 **Subtitles** | In the languages you pick, found on subtitle sites and kept with the file. |
| 📅 **Calendar** | What's airing next for everything you follow. |
| 🔔 **Alerts** | Discord, email, Telegram, ntfy, Gotify, Pushover or a webhook. |
| 🚚 **Import your setup** | From Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, Seerr, Overseerr, qBittorrent and SABnzbd. Pick what comes over, undo it later. |
| 🔌 **Old-app API** | Seerr, Prowlarr, Bazarr, Unpackerr and Homepage keep working once you turn it on. |
| 🗝️ **No API keys needed** | Titles, artwork and charts come from the HolyArrs metadata server. Your own keys or server work too. |
| 🔒 **Encrypted keys** | Stored passwords and keys are locked with a master key that lives in your config folder. |
| 🪶 **Tiny** | An image of about 16.1 MB with nothing but HolyArrs inside. |

<details>
<summary><b>See every page in motion</b></summary>

<table>
<tr>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="profile/clip-home-dark.webp"><img src="profile/clip-home-light.webp" width="100%" alt="Home" /></picture><br><b>Home</b> · <sub>Everything waiting on you, at a glance.</sub></td>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="profile/clip-explore-dark.webp"><img src="profile/clip-explore-light.webp" width="100%" alt="Title page" /></picture><br><b>Title page</b> · <sub>Trailer, cast and one button to ask.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="profile/clip-requests-dark.webp"><img src="profile/clip-requests-light.webp" width="100%" alt="Requests" /></picture><br><b>Requests</b> · <sub>Approve what friends and family ask for.</sub></td>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="profile/clip-downloads-dark.webp"><img src="profile/clip-downloads-light.webp" width="100%" alt="Downloads" /></picture><br><b>Downloads</b> · <sub>Every grab, live, in one table.</sub></td>
</tr>
</table>

</details>

## 🤝 It works with what you already run

<picture><source media="(prefers-color-scheme: dark)" srcset="profile/works-dark.png"><img src="profile/works-light.png" width="100%" alt="Downloaders: qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd, NZBGet. Media servers: Plex, Jellyfin, Emby." /></picture>

- **Downloaders:** qBittorrent, Transmission, Deluge, rTorrent, aria2, SABnzbd, NZBGet
- **Media servers:** Plex, Jellyfin, Emby
- **Sources:** any Torznab or Newznab indexer, or Prowlarr or Jackett
- **Imports your setup from:** Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, Seerr, Overseerr, qBittorrent, SABnzbd

<a id="moving"></a>

## 🚚 Bring your old setup with you

Open **Settings > Import from other apps**, add each old app's address and API key (or a backup zip), pick what comes over, then select **Import**. You can undo an import later.

| From | What comes over |
|---|---|
| Sonarr, Radarr, Lidarr | Library folders, titles, quality profiles as Pick rules, exclusions, naming, indexers and download clients |
| Prowlarr | Indexers as Sources |
| Bazarr | Default subtitle languages |
| Seerr, Overseerr | People and their waiting or approved requests |
| qBittorrent, SABnzbd | Downloaders |

HolyArrs only reads your old apps and changes nothing in them, so you can run both side by side until you trust it.

Keys and passwords stay behind; you type them in again or import them from a file. Custom formats come over as traits of the Pick rules that score them; tags and history don't. Media files never move.

## 🧭 What it doesn't do yet

- **Downloading by itself.** HolyArrs connects to qBittorrent, SABnzbd and the others. It doesn't replace them.
- **Phone and TV apps.** Not built. The web app works on a phone.
- **Music in Explore** is still being built.

What's next is on the roadmap. You vote, I build. Post ideas on the HolyArrs Community.

## ❓ Questions people ask first

**Do I keep qBittorrent or SABnzbd?**
Yes, for now. HolyArrs connects to the downloader you already run. A built-in downloader is planned for a later release.

**Can Sonarr and Radarr keep running while I try it?**
Yes. HolyArrs reads them once and never changes them.

**Is it free?**
Yes. It's free and open source.

---

<a id="manual"></a>

# 📖 The manual

Everything below is reference.

## Application setup

Open `http://your-server:6262` and make the owner account right away. There is no default password. Until you make it, whoever opens HolyArrs first becomes the owner.

The setup that opens next asks for your folders, a downloader and a Source.

## Keep your master key safe

`holyarrs.key` in your config folder is what opens your stored passwords and keys. Backups don't include it, so keep a copy somewhere else. As the owner, open **Settings > Backups** and choose **Download key kit**.

## Security

- The owner account is made at first visit. There is no default password.
- Stored passwords and keys are encrypted with `holyarrs.key`.
- Don't forward port 6262 on your router. Use a VPN such as Tailscale, or a reverse proxy with HTTPS.

## Licence

HolyArrs is free and open source under the GNU AGPL-3.0.

Want to build it into a closed product? Email support@HolyArrs.com for a commercial licence.
