# Changelog

All notable changes to this package are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
semantic versioning.

## [0.1.1] - 2026-12-29

Targets PickleScript 0.4.2. The public API is unchanged, so this is a patch
release; the fixes only change behaviour for malformed or insecure input.

### Security

- BSON decoding is fully bound-checked. Document sizes, element offsets, string
  lengths, binary payloads, ObjectId and Decimal128 widths are validated before
  use; documents are capped at 16 MiB, strings at 16 MiB, and nesting at 64
  levels. A truncated or hostile reply now raises a descriptive error instead of
  reading out of bounds, slicing with a negative index, or looping backwards
  through a `code with scope` element.
- Protocol readers (`readU8`, `readU16*`, `readU32*`, `readI64*`, `readCString`,
  `readLenEnc*`, `readExact`) reject short buffers and unterminated strings, so
  a malformed MySQL, PostgreSQL, or MongoDB frame cannot crash the client.
- PostgreSQL and MySQL refuse a cleartext password on an unencrypted
  connection; `mysql_clear_password` now requires TLS.
- NUL bytes are rejected in query text and in text/JSON parameters, so a NUL
  cannot truncate a C-string query or split a statement. `DbValue.Bytes` remains
  the binary path.
- SCRAM-SHA-256 rejects `m=` mandatory extensions, a server nonce that does not
  extend the client nonce, empty or oversized salts, and iteration counts below
  the RFC 7677 minimum of 4096.
- MongoDB replies must match the outstanding request id and carry well-formed
  OP_MSG sections; `ok` is also accepted as a boolean.
- `ObjectId` and `Decimal128` values are validated as 24/32 hexadecimal
  characters, and field names containing NUL are rejected when encoding. JSON
  output escapes those values.

### Fixed

- PostgreSQL result sets with more than one statement kept the last statement's
  column names on every row because the shared name list was cleared in place.
  Each result set now gets its own lists.
- PostgreSQL `Infinity`, `-Infinity`, and `NaN` floats were decoded as `0.0`.
- PostgreSQL `E'...'` strings are scanned with backslash escapes, so a `$1`
  inside one is no longer substituted.
- SQLite `[...]` quoted identifiers are scanned, so a `?` inside one is no
  longer substituted.
- `Row.at` is bounds-checked instead of relying on list behaviour.
- MySQL rejects legacy 16 MiB continuation packets explicitly, validates the
  column-definition marker, and caps result sets at 4096 columns.
- The MySQL handshake scramble is length-checked before slicing.
- BSON `$numberDecimal` input is rejected unless it is the 32-hex-digit BSON
  form; it previously encoded as an empty Decimal128.
- `JSON` and `BLOB` parameters are still escaped as literals, but the scanners
  now track every quoting form the engines accept.

### Changed

- `equalsBytes` compares without an early exit.
- `cstring` refuses strings containing NUL.
- The lockfile is version 2 (`stdlib_abi = 1`), as written by `pklc update` on
  PickleScript 0.4.2.

### Tests

- Added `tests/security_test.pkl` with 21 cases for malformed BSON, short
  reads, NUL rejection, SCRAM hardening, and the SQL scanners.
- Fixed `config_rejects_nul`, which used the literal text `\u0000` (never a NUL
  byte) and therefore never exercised the check.

## [0.1.0] - 2026-12-02

### Added

- One `Connection` API over MySQL, MariaDB, PostgreSQL, SQLite, and MongoDB.
- PostgreSQL driver: simple query, cleartext and SCRAM-SHA-256 authentication,
  optional TLS, type decoding, transactions.
- MySQL/MariaDB driver: protocol 4.1, `mysql_native_password` and
  `caching_sha2_password`, optional TLS, text result decoding, transactions.
- SQLite driver through the `sqlite3` shell with JSON output, `-safe` mode,
  dot-command rejection, and `last_insert_rowid`/`changes` reporting.
- MongoDB driver: OP_MSG, SCRAM-SHA-256, cursors, CRUD and aggregate helpers,
  extended JSON bridge.
- URL parsing with percent-decoded credentials, TLS options, timeouts, and
  MongoDB auth source.
- Parameter binding as escaped SQL literals for `?` and `$1` placeholders.
- Unit tests for URL parsing, SQL binding, BSON, and SCRAM; skip-aware live
  tests for every engine.
