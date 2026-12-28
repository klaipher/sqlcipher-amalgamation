# sqlcipher-amalgamation (Nanogram)

SQLCipher 4.22.0 on SQLite 3.55.0, as a pre-generated amalgamation: `sqlite3.c` plus the public headers in
`headers/sqlcipher/` (`sqlite3.h`, `sqlite3ext.h`, `sqlite3session.h`). One source for Nanogram iOS, macOS and Android.
Branch `nanogram`. Generated from the official SQLCipher `v4.22.0` tag (commit `9c847bda1c2a`) with
`tools/generate-amalgamation.sh` (checksums in `SHA256SUMS`); the amalgamation is kept pristine, never hand-edited.

Keep SQLite at 3.51.3 or later (WAL-reset corruption fix; the app and the notification extension share one WAL database).

## Regenerating

`tools/generate-amalgamation.sh <sqlcipher checkout>` (needs tclsh). The configure flags do not bake into the output;
every feature is selected by the consumer's `-D` flags. After regenerating, check that `sqlite3.c` has the expected
`#define SQLITE_VERSION` and `CIPHER_VERSION_NUMBER`, update `SHA256SUMS` and the versions in `tools/verify.py`, and run
`python3 -I tools/verify.py`.

## Compile flags per app

With `SQLITE_HAS_CODEC`, sqlcipher.c `#error`s unless `SQLITE_EXTRA_INIT=sqlcipher_extra_init`,
`SQLITE_EXTRA_SHUTDOWN=sqlcipher_extra_shutdown`, `SQLITE_THREADSAFE` in {1,2} and `SQLITE_TEMP_STORE` in {2,3} are
defined. Since 4.21.0, SQLCipher recommends `SQLITE_EXTRA_INIT_MUTEXED=sqlcipher_extra_init` as well: it runs
SQLCipher's setup under `sqlite3_initialize()`'s mutex, before SQLite reports itself initialized, so a connection opened
on another thread cannot reach the codec before the setup finishes. It needs `SQLITE_EXTRA_INIT` too (sqlcipher.c
`#error`s on `_MUTEXED` alone). Without a `SQLCIPHER_CRYPTO_*` define the codec
defaults to OpenSSL. Without `SQLITE_HAS_CODEC` none of this applies and the file compiles as plain SQLite 3.55.0.

| Flag | iOS | macOS | Android |
| --- | --- | --- | --- |
| `SQLITE_HAS_CODEC=1` | yes | yes | no |
| `SQLCIPHER_CRYPTO_CC=1` (CommonCrypto) | yes | yes | no |
| `SQLITE_EXTRA_INIT=sqlcipher_extra_init` | yes | yes | no |
| `SQLITE_EXTRA_INIT_MUTEXED=sqlcipher_extra_init` | yes | yes | no |
| `SQLITE_EXTRA_SHUTDOWN=sqlcipher_extra_shutdown` | yes | yes | no |
| `SQLITE_THREADSAFE=1`, `SQLITE_TEMP_STORE=2`, `SQLITE_OMIT_LOAD_EXTENSION`, `HAVE_USLEEP=1`, `NDEBUG=1` | yes | yes | yes |
| `SQLITE_ENABLE_FTS5`, `SQLITE_DEFAULT_MEMSTATUS=0`, `SQLITE_MAX_MMAP_SIZE=0`, `SQLITE_ENABLE_QPSG` | yes | yes | no |
| `SQLITE_OMIT_DECLTYPE`, `SQLITE_OMIT_PROGRESS_CALLBACK`, `SQLITE_OMIT_DEPRECATED` | yes | yes | no |
| `SQLITE_OMIT_SHARED_CACHE` | yes | yes | no |
| `SQLITE_MAX_EXPR_DEPTH=0`, `SQLITE_LIKE_DOESNT_MATCH_BLOBS`, `SQLITE_USE_ALLOCA` | no | yes | no |

- iOS (Bazel `BUILD`): also `-Wno-ambiguous-macro` and `-Wno-#warnings`. Include path `<sqlcipher/sqlite3.h>`.
- macOS (`Package.swift`, the same module as iOS): the iOS set plus the three Mac-only defines above.
- Android (CMake, `TMessagesProj/jni/CMakeLists.txt`): compiles the amalgamation without `SQLITE_HAS_CODEC`, so the
  SQLCipher codec is compiled out and the library is plain SQLite 3.55.0; Android never sets a key. Do not set
  `SQLITE_DQS=0` or `SQLITE_OMIT_DEPRECATED` (existing Android code relies on legacy behaviour). The include path is
  `headers/`, and the wrapper includes `<sqlcipher/sqlite3.h>`.
