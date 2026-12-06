# Nanogram changes

This repository is not a fork of a Git history. It holds the pre-generated SQLCipher amalgamation the Nanogram apps
build, so there is no upstream branch to diff against.

Branch `nanogram`:

| What | Source |
| --- | --- |
| `sqlite3.c` and `headers/sqlcipher/{sqlite3.h,sqlite3ext.h,sqlite3session.h}` | SQLCipher 4.21.0 on SQLite 3.54.1, generated from the official SQLCipher `v4.21.0` tag (commit `367f8d64f425`) with `tools/generate-amalgamation.sh`, unmodified; checksums in `SHA256SUMS`, verified by `python3 -I tools/verify.py` |
| `tools/generate-amalgamation.sh`, `tools/verify.py` | Added here: regenerate and verify the amalgamation |
| `README.md` | Compile flags per app (iOS, macOS, Android) |

The amalgamation is never hand-edited; every feature is chosen by the consumer's compile flags. SQLite must stay at
3.51.3 or later (WAL-reset corruption fix). The Apple apps compile the SQLCipher codec (CommonCrypto); from 4.21.0 they
should define `SQLITE_EXTRA_INIT_MUTEXED=sqlcipher_extra_init` next to `SQLITE_EXTRA_INIT`.

Android compiles this copy without `SQLITE_HAS_CODEC`, so the SQLCipher codec is compiled out and it builds plain
SQLite 3.54.1. It never sets a key, so its databases stay plain SQLite. Before this it used a separate in-tree SQLite.
