## MSSQL: Behind the scenes

The provider uses [Microsoft.Data.SqlClient](https://github.com/dotnet/sqlclient) and [Dapper](https://github.com/DapperLib/Dapper) to query the database.

### DI registration options

- `connectionString` [required]
- `tableName` [required]
- `schemaName` [optional] (default is `dbo`)
- _[from v2.2.3]_ `dateTimeCustomParsing`: a delegate to customize the Dapper DateTime parse. Delegate signature is `Func<string, DateTime>`. The return value of the signature must have DateTimeKind.UTC or the package will throw InvalidOperationException.

## PostgreSQL: Behind the scenes

The provider uses [Npgsql](https://github.com/npgsql/npgsql) and [Dapper](https://github.com/DapperLib/Dapper) to query the database.

### DI registration options
- _[from v2.3.0]_ `sinkType` [required] (the sink that used to store logs in the PostgreSQL database, [Serilog.Sinks.Postgresql](https://github.com/b00ted/serilog-sinks-postgresql) or [Serilog.Sinks.Postgresql.Alternative](https://github.com/serilog-contrib/Serilog.Sinks.Postgresql.Alternative))
- `connectionString` [required]
- `tableName` [required]
- `schemaName` [optional] (default is `public`)