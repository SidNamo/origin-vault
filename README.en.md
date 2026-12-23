# OriginVault

[한국어](README.md) | [English](README.en.md)

File storage for personal servers that keeps photos and documents exactly as they were, with no conversion.

## Purpose

Photo backup services sometimes compress files or lose metadata during upload. OriginVault stores the uploaded bytes unchanged and indexes only what browsing and previews need. Even if the service or database is down, the originals can be taken straight from a folder on the server.

## Features

- Folder uploads, resumable uploads, duplicate name handling and a trash folder
- Thumbnails and previews for images, RAW files, videos and PDFs
- Public share links with passwords and expiry dates
- WebDAV limited to selected folders
- Storage quotas per user

## Architecture

```text
Browser / WebDAV ─▶ nginx frontend ─▶ Express API ─┬─▶ Original files (host folder)
                                                 └─▶ PostgreSQL (users, shares, index)
```

## Technical challenges

- **Preserving originals:** The upload stream is written as is while its SHA-256 is calculated, and the temporary file is then renamed atomically.
- **Crash recovery:** Replacing a file leaves a journal and a backup, so files and the database can be reconciled after an interruption.
- **Responsiveness:** Thumbnails are generated in the background after an upload, starting with the items on screen.
- **Path protection:** Every path is checked to be inside the user's storage folder.

## Tech stack

TypeScript, Node.js, Express, PostgreSQL, React, Vite, Docker Compose, ImageMagick, FFmpeg, ExifTool

## Getting started

```sh
cp .env.example .env
cp docker-compose.yml.example docker-compose.yml
# Fill in the required values in .env.
docker compose up -d --build
```

See the [deployment guide](docs/DEPLOYMENT.md) for environment variables and operation, and the [architecture](docs/ARCHITECTURE.md) and [sharing design](docs/SHARING.md) documents for the design.

## Status

- [x] File management, previews, sharing and WebDAV
- [x] Resumable uploads and recovery of interrupted file replacement
- [x] Unit and integration tests
- [ ] Mobile app (`app/` contains only the initial Expo setup)

## TODO

- [ ] Automatic uploads from mobile
- [ ] Run PostgreSQL integration tests in GitHub Actions
