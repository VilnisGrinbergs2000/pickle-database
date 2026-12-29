# pickle-database

Five database drivers for [PickleScript](https://picklescript.xyz):
MySQL, MariaDB, PostgreSQL, SQLite, and MongoDB. They share one small
interface and use nothing outside the standard library.

- **Package:** `vilnisgrinbergs2000/pickle-database`
- **Version:** 0.1.1
- **License:** MIT
- **Toolchain:** PickleScript 0.4.2 or newer (`pickle 0.4.2`)

## Install

```sh
pklc add vilnisgrinbergs2000/pickle-database
```

## Configuration and secrets

PickleScript compiles your code, not your configuration. `pklc build` writes a
self-contained executable, but a database URL is just a string that `open()`
receives at run time. Keep it in a `.env` file (read with
[`pickle-env`](https://picklescript.xyz/packages/vilnisgrinbergs2000/pickle-env))
or in a real environment variable:

```pickle
import { load } from pickle_env
import { open } from pickle_database

fn main() {
    let env = load(".env")
    let conn = open(env.getOr("DATABASE_URL", ""))
    // ...
}
```

Changing `DATABASE_URL` in `.env` takes effect on the next start, with no
rebuild. Two consequences matter:

- **Never compile a credential into source.** A URL written as a literal lives
  in the binary, where anyone who has the file can read it.
- **The process needs the file at run time.** Start the binary from the
  application directory, pass an absolute path, or inject real environment
  variables from the service manager. A compiled binary does not carry `.env`
  with it.

When no scheme is given, a bare path is treated as SQLite, so
`sqlite:///C:/data/app.db` and `C:/data/app.db` both work.

## Quick start

```pickle
import { open, DbValue } from pickle_database

fn main() {
    let conn = open("postgres://app:secret@127.0.0.1:5432/shop?sslmode=disable")

    conn.execute("CREATE TABLE IF NOT EXISTS users (id serial primary key, name text)")

    let inserted = conn.executeParams(
        "INSERT INTO users (name) VALUES ($1)",
        [DbValue.Text("Ada")]
    )
    println(str(inserted.affected))

    let rows = conn.query("SELECT id, name FROM users ORDER BY id")
    for (row in rows.rows) {
        println(str(row.intOr("id", 0)) + " " + row.textOr("name", ""))
    }

    conn.close()
}
```

All five drivers implement the same `Connection` interface, so switching
engines mostly means changing the URL:

```text
mysql://user:pass@host:3306/db
mariadb://user:pass@host:3306/db
postgres://user:pass@host:5432/db
sqlite:///C:/data/app.db
mongodb://user:pass@host:27017/db?authSource=admin
```

## URLs

| Scheme | Default port | Notes |
| --- | --- | --- |
| `mysql` | 3306 | MySQL 4.1 protocol and newer. |
| `mariadb` | 3306 | Uses the MySQL driver. |
| `postgres`, `postgresql`, `pg` | 5432 | PostgreSQL 8.3 and newer. |
| `sqlite`, `sqlite3` | none | The path is the database file. |
| `mongodb`, `mongo` | 27017 | MongoDB 3.6 and newer (OP_MSG, wire version 6). |

Query parameters that every driver understands:

| Parameter | Meaning |
| --- | --- |
| `sslmode`, `ssl-mode`, `ssl_mode` | `disable` turns TLS off. Anything else turns it on. `verify-ca` and `verify-full` also verify the certificate; `require` encrypts without verifying, exactly like libpq. Prefer `verify-full`. |
| `tls`, `ssl` | Boolean form of `sslmode`. |
| `tls_verify`, `ssl_verify` | Whether to verify the server certificate (default `true`). |
| `timeout_ms` | Connect and socket timeout in milliseconds (default `10000`). |
| `connect_timeout` | Connect timeout in seconds. Used when `timeout_ms` is absent. |
| `application_name` | PostgreSQL `application_name`. |
| `authSource`, `authsource`, `auth_source` | MongoDB authentication database (default `admin`). |

Passwords can use percent escapes. `p%40ss` becomes `p@ss`.

## API

### `open(url) -> Connection`

Reads the URL, connects, and authenticates. If anything fails it throws a
string that says what went wrong.

### `tryOpen(url) -> Connection?`

Same as `open`, but returns `none` for a bad URL, bad credentials, or an
unreachable server instead of throwing.

### `queryOne(conn, sql) -> Row?`

Runs a query and gives you the first row, or `none`. Throws if the statement
fails.

### `queryValue(conn, sql) -> DbValue`

Runs a query and returns the first column of the first row, or
`DbValue.Null`. Handy for `SELECT count(*)` and similar one-value queries.

### `Connection`

| Method | Result |
| --- | --- |
| `query(sql)` | Run a statement and return rows. |
| `queryParams(sql, params)` | Bind `?` (MySQL, MariaDB, SQLite) or `$1` (PostgreSQL) placeholders. |
| `execute(sql)` | Run a statement. Changes are reported in `affected` and `last_id`. |
| `executeParams(sql, params)` | Parameterized `execute`. |
| `begin()`, `commit()`, `rollback()` | Transaction control. SQLite and MongoDB return an error; see the driver notes. |
| `ping() -> bool` | Cheap liveness check. |
| `close()` | Close the socket or mark the handle closed. |
| `isOpen() -> bool` | Whether the handle is still usable. |
| `serverVersion() -> string` | Version reported by the server. |
| `kind() -> DbKind` | Which engine is behind the connection. |

### `QueryResult`

| Field / method | Meaning |
| --- | --- |
| `ok: bool` | `false` when the server rejected the statement. |
| `rows: List<Row>` | Returned rows, in server order. |
| `columns: List<Column>` | Column names and type names. |
| `affected: int` | Rows changed by the last command. |
| `last_id: int` | Last inserted id, where the engine reports one. |
| `error: string` | Server error text when `ok` is `false`. |
| `error_code: string` | SQLSTATE or driver code, when known. |
| `count() -> int` | `len(rows)`. |
| `first() -> Row?` | The first row, or `none`. |
| `requireOk() -> QueryResult` | Throws `error` when `ok` is `false`. Otherwise returns itself. |

Server-side failures come back as values, not exceptions. That makes it easy to
show an error without wrapping everything in `try`:

```pickle
let result = conn.execute("DROP TABLE missing_table")
if (!result.ok) {
    println(result.error)
}
```

### `Row`

| Method | Result |
| --- | --- |
| `get(name) -> DbValue` | Value by column name, or `DbValue.Null`. |
| `has(name) -> bool` | Whether the column exists. |
| `at(index) -> DbValue` | Value by position. |
| `len() -> int` | Number of values. |
| `text(name) -> string?` | Text form, or `none` for SQL `NULL`. |
| `textOr(name, fallback)` | Text form with a fallback. |
| `intVal(name) -> int?` | Integer form. |
| `intOr(name, fallback)` | Integer form with a fallback. |
| `floatVal(name) -> float?` | Floating-point form. |
| `floatOr(name, fallback)` | Float form with a fallback. |
| `boolVal(name) -> bool?` | Boolean form. |
| `bytesVal(name) -> List<byte>?` | Binary form. |
| `jsonVal(name) -> string?` | JSON form. |
| `toMap() -> Map<string, DbValue>` | Values keyed by column name. |

`get` is case-sensitive and uses the name exactly as the server returned it.
If you want a predictable name, add `AS` in the SQL.

### `DbValue`

```pickle
enum DbValue {
    Null
    Int(n: int)
    Float(n: float)
    Text(s: string)
    Bool(b: bool)
    Bytes(b: List<byte>)
    Json(s: string)
}
```

`Json` holds JSON text from PostgreSQL `json`/`jsonb`, MySQL `JSON`, and
MongoDB documents in extended JSON. The package does not parse it for you.

## Driver notes

### PostgreSQL

- Uses the simple-query protocol. Parameters are rendered as escaped literals.
- Supports cleartext, SCRAM-SHA-256, and `AuthenticationOk`. MD5 is rejected
  because the standard library has no MD5, so set
  `password_encryption = 'scram-sha-256'` on the server.
- A cleartext-password request is refused unless the connection is wrapped in
  TLS, so the password never crosses the network unprotected.
- After connecting, the driver sets `standard_conforming_strings = on`,
  `client_encoding = UTF8`, and `bytea_output = hex`. It checks the first one
  and refuses to bind literals if the server ignored it.
- TLS is used when `sslmode` is not `disable`. Certificate verification is on by
  default.
- Keep one statement per call. The server will accept more, but only the last
  command's affected count is reported.

### MySQL and MariaDB

- Uses the protocol 4.1 text protocol. Parameters are rendered as escaped
  literals.
- Supports `mysql_native_password` and `caching_sha2_password`. The fast path of
  `caching_sha2_password` works without TLS. Full authentication needs TLS, and
  the driver will not send a password in the clear without it.
- `mysql_clear_password` is refused unless the connection is wrapped in TLS.
- Multi-statements are off, so one call runs one statement.
- Columns with the binary charset become `DbValue.Bytes`. Other character
  columns become `DbValue.Text`, and `JSON` becomes `DbValue.Json`.
- Packets are limited to the protocol's 16 MiB single-packet size. Very large
  rows are not supported.

### SQLite

- Runs the `sqlite3` command-line shell, so `sqlite3` has to be on `PATH`.
- Every statement gets a new process. **Transactions cannot span calls**, and
  `begin()`, `commit()`, and `rollback()` return an error. If you need a
  transaction, put `BEGIN` and `COMMIT` in one statement string.
- Output comes back as JSON, so integers pass through a floating-point
  representation. Values above 2^53 lose precision.
- The shell runs with `-safe`, which disables dot-commands and extension
  loading. The driver also rejects any line that starts with `.` in the final
  bound SQL, including a dot-command hidden in a parameter. SQLite is started
  with an argv list and the SQL is fed on stdin. No shell is involved.
- `last_insert_rowid()` and `changes()` are read in the same process as the
  statement, so `last_id` and `affected` are correct.

### MongoDB

- Uses OP_MSG over TCP or TLS, wire version 6 or newer.
- Supports SCRAM-SHA-256. Servers that only offer SCRAM-SHA-1 are not
  supported. Key derivation runs in the interpreter, so the first connection
  can take several seconds on a slow machine.
- `query` and `execute` take a MongoDB command written as JSON:

  ```pickle
  let rows = conn.query("{{\"find\":\"users\",\"filter\":{{\"age\":{{\"$gt\":30}}}}}}")
  ```

  `$db` is filled in from the URL, so the same text works on any database. The
  JSON parser does not keep object order, so the driver moves a known command
  name (`find`, `insert`, `aggregate`, and so on) to the first field.
- `query` follows the cursor with `getMore`, so a `find` or `aggregate` returns
  every document the server has, not just the first batch. Batches are merged,
  and `execute` reports the command's `n` or `nModified` as `affected`.
- `find(collection, filterJson, limit)`, `findOne`, `insertOne`, `insertMany`,
  `updateOne`, `deleteOne`, and `aggregate` are convenience methods. They live
  on `MongoConnection`, so import that module when you want them:

  ```pickle
  import { parseConfig } from pickle_database
  import { MongoConnection } from pickle_database.mongo

  let conn = MongoConnection.open(parseConfig("mongodb://127.0.0.1:27017/shop"))
  let row = conn.findOne("users", "{{\"name\":\"Ada\"}}")
  ```
- Documents and arrays come back as `DbValue.Json` extended JSON. ObjectId,
  dates, timestamps, binary, and regex values keep their type in the JSON text.
  Decimal128 is returned as `$numberDecimal` with the raw 16-byte hex payload,
  not a formatted decimal string.
- Multi-document transactions are not implemented. `begin`, `commit`, and
  `rollback` return an error.
- Positional parameters are not supported, so embed values in the JSON command.
  The client never treats that JSON as JavaScript. The server can, though, for
  operators such as `$where`, `$function`, and `$accumulator`. Treat command
  text as trusted, the same way you treat SQL text.

## Security

The drivers assume that SQL text and MongoDB command text come from you, and
that values come from users or the network.

- **Parameters are escaped literals.** Text is quoted and single quotes are
  doubled. MySQL also escapes backslashes. PostgreSQL connections force
  `standard_conforming_strings = on` so a backslash cannot escape a quote.
  Binary parameters are hex-encoded. Booleans and numbers are rendered as
  numbers, never built from text.
- **SQL text is trusted.** This is not a full SQL parser. Placeholders inside
  quoted strings, comments, and PostgreSQL dollar-quoted bodies are left alone,
  but arbitrary SQL can still call dangerous server functions. Pass untrusted
  values as parameters, not as SQL.
- **NUL bytes are rejected** in the user, password, host, database, path,
  `authSource`, and `application_name` URL fields, in query text, and in text
  and JSON parameters. A NUL cannot cut a protocol string short or split a
  statement. Use `DbValue.Bytes` for binary data.
- **Wire input is bound-checked.** Every length in a BSON document, MySQL
  packet, and PostgreSQL message is validated before it is used. Documents are
  capped at 16 MiB, strings at 16 MiB, nesting at 64 levels, MySQL result sets
  at 4096 columns, and replies at 256 MiB (PostgreSQL) or 64 MiB (MongoDB). A
  truncated or hostile reply raises a descriptive error instead of reading out
  of bounds or looping.
- **SCRAM is strict.** The server nonce must extend the client nonce, the salt
  is size-checked, `m=` mandatory extensions are rejected, and iteration counts
  below the RFC 7677 floor of 4096 are refused.
- **SQLite shell escapes are blocked.** `-safe` disables dot-commands and
  extension loading, and the final bound SQL is checked for lines starting with
  `.`. That blocks `.shell`, `.load`, `.import`, and friends even when they
  arrive through a parameter. The database path is passed as one argv element
  and may not start with `-`, so it cannot turn into a sqlite3 option.
- **No shell is involved anywhere.** SQLite is started with an argv list and SQL
  goes in on stdin. MongoDB command documents are parsed as JSON and never
  evaluated as JavaScript by the client.
- **MongoDB commands are trusted input.** The server can run JavaScript for
  `$where`, `$function`, and `$accumulator`. Do not build command text by
  concatenating untrusted values.
- **Reads are bounded.** PostgreSQL messages are capped at 256 MiB and MongoDB
  replies at 64 MiB, so a hostile server cannot force unbounded allocation.
  MySQL packets are capped by the protocol's 24-bit length.
- **TLS is opt-in.** Local servers usually have no certificate, so TLS stays off
  until `sslmode` or `tls` asks for it. When it is on, certificate verification
  is on by default (`sslmode=require` is the libpq-compatible exception). Do not
  send credentials over a network you do not trust without TLS; the drivers
  refuse cleartext-password authentication outside TLS for that reason.

Server errors are returned in `QueryResult.error`. They can include schema names
and query fragments, so treat them as developer diagnostics rather than text for
end users.

## Testing

```sh
pklc test
```

The unit tests cover URL parsing, SQL literal binding, BSON, SCRAM, and the
hardening paths in `tests/security_test.pkl` (truncated documents, oversized
lengths, deep nesting, NUL rejection, weak SCRAM parameters).
Integration tests read `tests/live.env` (there is an example next to it) and
skip any engine whose URL is empty or unreachable. That means the suite is safe
to run on a machine without databases.

For SQLite, put `sqlite3` on `PATH` or that test will skip.

`pklc check src\lib.pkl` is not a useful command for this package: the root
module imports the drivers and the drivers import the root for the shared
types, so the checker loads the root twice and reports E0201 for its
declarations. `pklc test` and `pklc run` build the same graph correctly. The
same limitation applies to the driver modules, which sit in that cycle.

## License

MIT. See [LICENSE](LICENSE).
