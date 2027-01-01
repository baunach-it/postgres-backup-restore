---
type: index
title: postgres-backup-restore
updated: 2027-01-01
---

# postgres-backup-restore

Wissens-Layer zum Image `postgres-backup-restore` (kopiert eine Datenbank in einem Lauf in eine andere).

## Inhalt

- `project/research/how-it-works.md` — Ablauf, warum kein S3 und kein Volume, Variablen, Grenze bei großen Datenbanken

## Besonderheit: kein S3, kein Volume

Anders als `postgres-backup` und `postgres-restore` legt dieses Image den Dump nur unter `/tmp` im
Container ab. Anwendungsfall: Migration zwischen Umgebungen in einem Schritt (z.B. Prod → Test).

## Themen mehrerer Images

Sie liegen im Workspace:

- Präfix der Env-Variablen: `../../../.docs/project/research/docker/postgres/env-var-prefix-pattern.md`
- Env-Variablen aller Images: `../../../.docs/project/research/docker/postgres/env-var-conventions.md`
- Tags, Architekturen, CI: `../../../.docs/project/research/docker/postgres/image-conventions.md`
- Überblick zu diesem Image: `../../../.docs/project/research/docker/postgres/postgres-backup-restore.md`

## Doku für Menschen

`../../../docs/src/content/docs/projekte/docker-images/Postgres-Backup-Restore/`
