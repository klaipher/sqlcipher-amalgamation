# sqlcipher-amalgamation changelog

Newest first.

## Unreleased

- README flag table: iOS now defines `SQLITE_OMIT_SHARED_CACHE` too (as macOS already did); no Apple connection uses the
  shared cache. Documentation only, the amalgamation is unchanged.
- SQLCipher 4.22.0 on SQLite 3.55.0, regenerated from the official `v4.22.0` tag (commit `9c847bda1c2a`) with
  `tools/generate-amalgamation.sh`, unmodified (still pristine, no local patch to carry). SQLCipher: `sqlcipher_export()`
  is registered at connection initialization (no startup race, available on every connection); better error handling in
  rekey. SQLite 3.54.1 -> 3.55.0 (2026-12-07) brings the upstream fixes the SQLCipher notice calls out ("especially if
  they open untrusted databases or process user supplied SQL"); the R-Tree extension evaluates constraints more
  precisely (a very small slowdown), which the apps do not use. No new `#error` or compile flag: the flag tables in
  the README are unchanged. Android compiles without `SQLITE_HAS_CODEC`, so only the SQLite part reaches it.
- `SHA256SUMS` and the version check in `tools/verify.py` move to 4.22.0 / 3.55.0.

### Before this (4.21.0, fdc3aca)

- SQLCipher 4.21.0 on SQLite 3.54.1 (dfffb89), regenerated from the official `v4.21.0` tag (commit `367f8d64f425`) with
  `tools/generate-amalgamation.sh`, unmodified. SQLite is unchanged and the three headers are byte-identical; only the
  SQLCipher code in `sqlite3.c` changed. Fixes that matter for the Apple apps, which compile the codec:
  - Process exit no longer tears down codec state while keyed connections are still open (sqlcipher/sqlcipher#637; the
    exit-time cleanup dates from 4.7.0).
  - A `ROLLBACK TO` that undoes a schema change no longer leaves cached pages that make later statements fail with
    `SQLITE_CORRUPT` on an intact database (sqlcipher/sqlcipher#635): journal pages are decrypted before the cached page
    is re-initialized.
  - With a plaintext header, a database whose page size differs from the cipher's page size now stops with an I/O error
    instead of SQLCipher working on mismatched page buffers.
  - New `SQLITE_EXTRA_INIT_MUTEXED=sqlcipher_extra_init` hook: SQLCipher's setup runs under `sqlite3_initialize()`'s
    mutex, so connections opened at the same time cannot race it. Added to the generator's documented CFLAGS and to the
    iOS and macOS rows of the README flag table; the apps should define it next to `SQLITE_EXTRA_INIT`, which is still
    required.
  - Also in 4.21.0: `PRAGMA cipher_migrate` is refused on a read-only main database and keeps URI parameters when it
    reopens it, a salt is generated when a preallocated file is encrypted before its first read, and the CommonCrypto
    provider reads its version more reliably.
  - Android compiles without `SQLITE_HAS_CODEC`, so none of this reaches it: its library stays plain SQLite 3.54.1 (the
    one non-codec change, the order of two steps in pager journal playback, behaves the same without the codec).
- `SHA256SUMS` and the version check in `tools/verify.py` move to 4.21.0 (dfffb89).
- README: per-app flag table. Corrected: Android compiles the amalgamation without `SQLITE_HAS_CODEC` (the earlier text
  said the codec was on). Removed the mention of a release tag that was never pushed.
- Records: `NANOGRAM-CHANGES.md` and this file.

## SQLCipher 4.20.0 (9948d5a)

- SQLCipher 4.20.0 / SQLite 3.54.1 amalgamation, headers, generator, verifier and per-app compile flags.
