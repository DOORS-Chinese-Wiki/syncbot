<div align="center">

# SyncBot

**Wiki data synchronization toolkit for DOORS Chinese Wiki**

**English** | [简体中文](README_zh-CN.md)

[![License](https://img.shields.io/badge/License-CC%20BY--SA%204.0-B96C00?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-2F1B15?style=flat-square)](#install)
[![Backends](https://img.shields.io/badge/Sync-Wiki%20%7C%20Grist%20%7C%20Tencent%20Docs-5C3A21?style=flat-square)](#features)

[Features](#features) · [Install](#install) · [Configuration](#configuration) · [Commands](#commands) · [License](#license)

</div>

<br>

## Features

Synchronizes templates, Lua modules, achievements, item names, and modifier data across the English wiki, Chinese wiki, Tencent Docs, and Grist. This is a community-maintained project and is not affiliated with LSPLASH, Roblox, or DOORS.

- Syncs `Template:`, `Module:`, and redirects from the English wiki to the Chinese wiki.
- One-way and two-way sync for `Module:BadgeData`, `Module:ItemNames`, `Module:TranslationNotes`, and `Module:ModifierData`.
- Mirrors Tencent Docs into Grist and writes updates back to the Chinese wiki.
- Defaults to dry-run with a preview plan and halts automatic overwrites on two-way conflicts.

```text
English Wiki  ->  Chinese Wiki
Tencent Docs  ->  Grist  <->  Chinese Wiki
```

## Install

Requires **Python 3.10+**:

```bash
git clone https://github.com/DOORS-Chinese-Wiki/syncbot.git
cd syncbot
python -m venv .venv
.venv/bin/pip install -r requirements.txt
```

On Windows, use `.venv\Scripts\pip.exe`.

## Configuration

No credentials are committed to this repository. Create the files you need locally and keep them untracked (templates: `tencent_docs.env.example`, `deploy/grist/.env.example`):

| File | Purpose |
| :--- | :--- |
| `user-config.py` | Pywikibot site and account configuration |
| `user-password.py` | Pywikibot password or bot password |
| `tencent_docs.env` | Tencent Docs credentials and spreadsheet IDs |
| `grist.env` | Grist URL, document ID, and API key |

## Commands

```bash
# Preview achievement sync plan
python scripts/achievements_sync.py sync --backend grist

# Item names and translation notes
python scripts/item_names_sync.py sync --backend grist
python scripts/translation_notes_sync.py --backend grist

# Modifiers
python scripts/modifiers_sync.py sync

# Tencent Docs -> Grist
python scripts/tencent_grist_bridge.py

# English wiki templates & modules (check first, then add --apply)
python scripts/sync_templates.py --check-only
python scripts/sync_templates.py --apply
```

Write operations are disabled by default; add `--apply` after reviewing the dry-run output. See [scripts/README.md](scripts/README.md) for the full script list and [manifests/README.md](manifests/README.md) for push manifests.

<details>
<summary>Offline tests & deployment</summary>

### Offline Tests

```bash
python scripts/test_achievements_sync.py
python scripts/test_item_names_sync.py
python scripts/test_translation_notes_sync.py
```

These tests use local fixtures only and do not contact the wiki, Tencent Docs, or Grist.

### Deployment

`deploy/` contains example systemd units, timers, and a Grist Docker Compose setup (`deploy/grist/README.md`). Update paths, accounts, and environment files before deploying.

</details>

## License

Code is licensed under [CC BY-SA 4.0](LICENSE). Text and templates synced from DOORS Wiki follow CC BY-SA 4.0 as well; game assets are not included in this repository.
