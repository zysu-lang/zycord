# community

A bot with a song queue, polls, reports, points and a daily task. `zysu run` starts it, with the variables in the
[README of zycord](../../README.md). `zysu test` runs its tests, without Discord or a database.

Points are kept in memory, or in PostgreSQL when `PGHOST` is set. To create the database:

    createdb community
    psql -d community -f tables.sql

Then set `PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD` and `PGDATABASE=community`. The connection has no TLS, so use a local
server, or remove `tls: :off` in `src/store/settings.sz`.
