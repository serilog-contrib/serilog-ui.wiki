## Behind the scenes

The provider uses [Microsoft.Data.SqlClient](https://github.com/dotnet/sqlclient) and [Dapper](https://github.com/DapperLib/Dapper) to query the database.

## DI registration options

- `connectionString` [required]
- `tableName` [required]
- `schemaName` [optional] (default is `dbo`)
- _[from v2.2.3]_ `dateTimeCustomParsing`: a delegate to customize the Dapper DateTime parse. Delegate signature is `Func<string, DateTime>`. The return value of the signature must have DateTimeKind.UTC or the package will throw InvalidOperationException.