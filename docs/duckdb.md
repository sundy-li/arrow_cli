# Query DuckDB with arrow_cli

`arrow_cli` connects to a Flight SQL endpoint, not directly to a `.duckdb` file. In this example, [GizmoSQL](https://github.com/gizmodata/gizmosql) listens on `127.0.0.1:31337` and executes your SQL in DuckDB. You do not need to install DuckDB separately.

## Run a query

You'll need Docker with Compose, OpenSSL and `arrow_cli` from this checkout (`cargo install --path .` from the repository root). Run the following in the same shell, starting at the repository root:

```sh
cd examples/duckdb
export ARROW_CLI_PASSWORD="$(openssl rand -hex 24)"
docker compose up -d
arrow_cli --host 127.0.0.1 --port 31337 -u gizmosql_user --output json -f query.sql
```

The [sample query](../examples/duckdb/query.sql) sums the integers from 1 to 10. Expected output:

```json
{"total":55}
```

If the connection is refused immediately after startup, check `docker compose logs gizmosql` and retry once the server is listening.

## Create a table and query it interactively

In the same shell, connect without `-c` or `-f`:

```sh
arrow_cli --host 127.0.0.1 --port 31337 -u gizmosql_user
```

At the prompt, enter one statement per line. `CREATE TABLE` returns no rows, so the next prompt appears immediately. `INSERT` returns one row from DuckDB: `Count` is the number of records inserted.

```text
127.0.0.1 :) CREATE TABLE abc(a INT, b VARCHAR, c INT);
127.0.0.1 :) INSERT INTO abc VALUES (1, 'apple', 10), (2, 'pear', 20);
+-------+
| Count |
+-------+
| 2     |
+-------+
1 rows in set (tickets received in 0.002 sec, rows received in 0.003 sec)

127.0.0.1 :) SELECT * FROM abc ORDER BY a;
+---+-------+----+
| a | b     | c  |
+---+-------+----+
| 1 | apple | 10 |
| 2 | pear  | 20 |
+---+-------+----+
2 rows in set (tickets received in 0.002 sec, rows received in 0.004 sec)

127.0.0.1 :) SELECT * FROM abc WHERE a = 99;
127.0.0.1 :) exit
Bye
```

The final `SELECT` matches no rows, so it prints neither a table nor a timing summary.

## Use an existing DuckDB file (optional)

The [default service](../examples/duckdb/compose.yaml) uses an in-memory database. To query a file instead, stop the service with `docker compose down`. Place a **copy** of your closed DuckDB database in a dedicated directory (for example `/absolute/path/to/duckdb-data/analytics.duckdb`). Create `compose.override.yaml` next to `compose.yaml`:

```yaml
services:
  gizmosql:
    volumes:
      - /absolute/path/to/duckdb-data:/db
    environment:
      DATABASE_FILENAME: /db/analytics.duckdb
```

Replace the host directory and filename with your own. The container user must be able to read and write that directory. Run `docker compose up -d` again, then use the same connection options with `-c 'SHOW TABLES'` to list your tables. The path is opened by the **server**, not by `arrow_cli`.

## Clean up

```sh
docker compose down
unset ARROW_CLI_PASSWORD
```

Stopping the server discards the in-memory database. A bind-mounted file stays on the host; remove the optional `compose.override.yaml` to switch back to the in-memory example. TLS is disabled for this loopback-only demo. Do not expose this configuration on a public interface.
