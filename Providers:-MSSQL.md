## Behind the scenes

The provider uses [Microsoft.Data.SqlClient] and [Dapper] to query the database.

## DI registration options

- connectionString [required]
- tableName [required]
- schemaName: defaults to "dbo"
- _[unreleased]_ dateTimeCustomParsing: a delegate to customize the Dapper DateTime parse. Delegate signature is `Func<string, DateTime>`. The return value of the signature must have DateTimeKind.UTC or the package will throw InvalidOperationException.