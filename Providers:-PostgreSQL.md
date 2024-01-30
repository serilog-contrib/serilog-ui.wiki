## Behind the scenes

The provider uses [Npgsql](https://github.com/npgsql/npgsql) and [Dapper](https://github.com/DapperLib/Dapper) to query the database.

## DI registration options
- _[from v2.3.0]_ `sinkType` [required] (the sink that used to store logs in the PostgreSQL database, [Serilog.Sinks.Postgresql](https://github.com/b00ted/serilog-sinks-postgresql) or [Serilog.Sinks.Postgresql.Alternative](https://github.com/serilog-contrib/Serilog.Sinks.Postgresql.Alternative))
- `connectionString` [required]
- `tableName` [required]
- `schemaName` [optional] (default is `public`)