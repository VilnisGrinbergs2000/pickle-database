# Changelog

All notable changes to this package are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
semantic versioning.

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
