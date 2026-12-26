<p align="center">
  <img src="assets/MP3-Library.png" alt="MP3 Library icon" width="128">
</p>

# MP3 Library

A self-hosted web app for searching, playing and organising your MP3 collection, run in Docker.

![Version](https://img.shields.io/badge/version-v1.04-blue)
![Platform](https://img.shields.io/badge/platform-Docker-2496ED?logo=docker&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=nodedotjs&logoColor=white)
![Licence](https://img.shields.io/badge/licence-MIT-green)
![Last commit](https://img.shields.io/github/last-commit/jason4bury/MP3-Library)

MP3 Library scans your music folders, reads the ID3 tags and embedded cover art, matches artist photos from a folder on disk, and keeps it all in a SQLite database. You browse, search and play everything from a browser, from home or (behind HTTPS) from anywhere.

## ✨ Features

- **Library scanning**: walks one or more music folders for `.mp3` files, reads title, artist, album, year, genre, track and disc number, length and bitrate, and pulls out embedded cover art once per album. Rescans only re-read files that changed. If a music folder is offline or empty during a rescan, its tracks are kept (with a warning) rather than removed, so playlists, favourites and history are never lost to an unplugged drive.
- **Artist photos**: matched by folder name from your artist pictures folder (`Artist Pictures/<Artist>/folder.jpg`, or any image in that folder). Matching ignores case, accents, punctuation and a leading "The". Photos are imported into the database, so pages load without reading the disk.
- **Search and filters**: full-text search across title, artist, album and genre, with artist, album, year, genre and favourites filters, sortable columns and live suggestions in the search box.
- **Player**: streams in the browser with seeking, volume, shuffle, keyboard shortcuts (Space, arrow keys) and an optional crossfade. It remembers the track, position and queue when you come back.
- **Now Playing queue**: shows what's coming up for any source (playlist, Tracks tab, album, Shuffle All, Rediscover, Radio, History). Play next, add to queue, remove and drag to reorder.
- **Shuffle All, Rediscover and Radio**: shuffle the whole library, favour tracks you haven't played for a while, or start a radio from any track using similar artists from Last.fm (or the same genre and artist without it).
- **Artist and album pages**: albums, tracks and cover art, plus a Last.fm bio, tags, similar artists and listener stats when a Last.fm key is set.
- **Playlists**: create, rename, reorder, import and export `.m3u`/`.m3u8`, add several tracks at once, smart playlists that update from a saved search, and one-click playlists by artist, genre, year or decade (smart or fixed, all tracks or a random pick).
- **Favourites, play counts and history**: a full play log with a 7-day recap and "On this day" from earlier years.
- **Last.fm scrobbling** (optional): connect your account in Settings to scrobble what you play.
- **Health and Stats tabs**: missing tags, missing cover art and photos, scan errors and possible duplicates, plus totals and breakdowns by decade, year, genre, artist and album.
- **Backups**: one click downloads a consistent copy of the database.
- **Sign-in**: one username and password, sessions that survive a restart, and a lockout after 10 wrong passwords in 15 minutes. A rotating mosaic of your artist photos and covers sits behind the sign-in page.
- **Health check**: `GET /healthz` for Docker, Portainer and uptime monitors.

## 🖼️ Screenshots

![The Tracks tab playing a made-up song, with the Now Playing queue beside it](docs/screenshots/main.png)

![The Albums tab showing cover art for made-up albums](docs/screenshots/second.png)

## 📋 Requirements

- Docker with Docker Compose v2 (Docker Desktop on Windows, or Docker Engine on Linux or a NAS)
- Your music folders and artist pictures folder reachable from the Docker host
- Optional: a free [Last.fm API account](https://www.last.fm/api/account/create) for artist info, Radio and scrobbling
- To run without Docker: Node.js 24 or later

## 📦 Installation

1. Put `docker-compose.yml` and `.env.example` from this repository in a folder on the Docker host (or clone the repository).
2. In `docker-compose.yml`, change `/path/to/music` and `/path/to/artist-pictures` under `volumes` to your own folders (for example `D:/Music` on Windows or `/volume1/music` on a NAS).
3. Copy `.env.example` to `.env` in the same folder and set `APP_USERNAME`, `APP_PASSWORD` and `SESSION_SECRET` (see Configuration below).
4. Start it from that folder:

   ```
   docker compose up -d
   ```

   This pulls `jason4bury/mp3-library` from Docker Hub. To build the image yourself, run `docker build -t jason4bury/mp3-library .` in this repository first.
5. Open `http://<your-server>:3000` and sign in. The first scan starts on its own.

To use a different port on the host, change the first number in `"3000:3000"` in `docker-compose.yml`.

**Updating:** `docker compose pull` then `docker compose up -d`. The database is upgraded in place on start-up; nothing needs rescanning.

## 🚀 Usage

- **Rescan** in the top bar picks up new, changed and removed files. Progress shows next to it.
- Click **▶** on a track to play it. Clicking elsewhere on a row never starts playback, so you can select, browse and open links safely.
- **⬇ Backup** downloads the database as a `.db` file. Keep it somewhere other than the music disk. It holds your Last.fm session if you connected scrobbling, so keep it private.
- **⚙ Settings** has Last.fm scrobbling and crossfade. **Look** switches between Dark, Light and Follow Windows. **Help** explains each tab and button. **About** shows the version, licence and a link to this repository.

### If a scan finds no files

The app can't see anything at the paths you gave it. Check the mount from inside the container:

```
docker compose exec mp3-library ls -la /music/collection1
```

If that's empty, check the music folder path under `volumes` in `docker-compose.yml`. On Windows with Docker Desktop's older Hyper-V backend, also check the drive is shared under Settings > Resources > File sharing (the WSL 2 backend shares all drives).

## ⚙️ Configuration

Your folders and the port are set in `docker-compose.yml`. The app settings live in `.env` next to it, which the compose file passes to the container. `.env` is gitignored; `.env.example` shows every setting.

| Setting | Required | What it does |
| --- | --- | --- |
| `MUSIC_DIR` | | Music folders as the container sees them, comma-separated (default `/music/collection1`) |
| `APP_USERNAME`, `APP_PASSWORD` | Yes | The sign-in account |
| `SESSION_SECRET` | Yes | Random string of 32+ characters that signs session cookies |
| `LASTFM_API_KEY` | | Last.fm artist and album info, and similar-artist Radio |
| `LASTFM_API_SECRET` | | With the key, lets you connect scrobbling in Settings |
| `PUID`, `PGID` | | The user and group the app runs as in the container (default 1000, the image's `node` user), such as `1026` and `100` for a Synology user. The app makes its data folder belong to them when it starts; if they can't write to it or read the music, it runs as root and its log says so |

The app refuses to start if the sign-in settings are missing or still the example values, and says which one in `docker compose logs mp3-library`.

**A second music folder?** Remove the `#` from the `collection2` volume line in `docker-compose.yml`, change its path, and set `MUSIC_DIR=/music/collection1,/music/collection2` in `.env`. More than two? Add a `/music/collection3` volume line the same way and append `/music/collection3` to `MUSIC_DIR`.

### Where data is stored

The database (`library.db`: tracks, cover art, artist photos, playlists, favourites, history, Last.fm cache and sessions) is in the container's `/data` folder, which is the `mp3-library-data` Docker volume. To keep it in a folder instead, replace `mp3-library-data` in that volume line with a path such as `D:/Docker/mp3-library`. It survives rebuilds and updates. The app never writes to your music or pictures folders.

The app runs as an ordinary user, not root: `node` (uid 1000, gid 1000). When the container starts, it hands the data folder to that user, so a folder made by an older version (which ran as root) keeps working. If that user can't write to the data folder or read the music, the app runs as root as before and its log says why. To run as your own user instead, for example on a Synology NAS, add `PUID` and `PGID` to `.env` (such as `PUID=1026` and `PGID=100`). Your music and pictures folders only need to be readable by that user.

### Putting it on the internet

- Put it behind a reverse proxy with HTTPS (Nginx Proxy Manager, Caddy, Traefik, Synology) rather than forwarding the port from your router. The session cookie is marked secure automatically when the proxy forwards HTTPS.
- Use a strong `APP_PASSWORD` and a random `SESSION_SECRET`.
- If you only need it yourself, a WireGuard or Tailscale tunnel avoids exposing it at all.

### Running without Docker

Install Node.js 24 or later, run `npm ci --omit=dev`, set `MUSIC_DIR`, `ARTIST_PICTURES_DIR` and `DATA_DIR` in `.env` to real paths on that machine (the Docker settings are then ignored) and start it with `npm start`. It listens on port 3000 unless `PORT` is set.

### Project layout

```
server/
  index.js               Express app, start-up checks, sessions, security headers
  auth.js                sign-in, sign-out and lockout
  db.js                  SQLite schema and migrations
  scanner.js             scans the music folders and reads tags
  artistPhotos.js        matches and imports artist photos
  lastfm.js              Last.fm info, cache and scrobbling
  loginBackground.js     picks the sign-in page mosaic
  loginPage.js           renders the sign-in page with the mosaic
  sqliteSessionStore.js  keeps sessions in SQLite
  search.js              full-text search query builder
  version.js             shows package.json's version as v1.00
  routes/api.js          every /api endpoint
public/                  the browser app (index.html, login.html, css/, js/app.js, icons)
assets/                  icon and README image
docs/                    history before v1.00
```

Run `npm run lint` (ESLint) before committing.

## 📝 Changelog

See [CHANGELOG.md](CHANGELOG.md). Changes before v1.00 are in [docs/HISTORY-before-1.00.md](docs/HISTORY-before-1.00.md).

## 📄 Licence

MIT, see [LICENSE](LICENSE). Copyright (c) 2026 Jason Rhodes.
