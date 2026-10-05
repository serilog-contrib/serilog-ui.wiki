A simple Serilog log viewer for the following sinks:

- Serilog.Sinks.**MSSqlServer** ([Nuget](https://github.com/serilog/serilog-sinks-mssqlserver))
- Serilog.Sinks.**MySql** ([Nuget](https://github.com/TeleSoftas/serilog-sinks-mariadb)) and Serilog.Sinks.**MariaDB** [Nuget](https://github.com/TeleSoftas/serilog-sinks-mariadb)
- Serilog.Sinks.**Postgresql** ([Nuget](https://github.com/b00ted/serilog-sinks-postgresql)) and Serilog.Sinks.**Postgresql.Alternative** ([Nuget](https://github.com/serilog-contrib/Serilog.Sinks.Postgresql.Alternative))
- Serilog.Sinks.**MongoDB** ([Nuget](https://github.com/serilog/serilog-sinks-mongodb))
- Serilog.Sinks.**ElasticSearch** ([Nuget](https://github.com/serilog/serilog-sinks-elasticsearch))
- Serilog.Sinks.**RavenDB** ([Nuget](https://github.com/ravendb/serilog-sinks-ravendb))
- Serilog.Sinks.**SQLite** ([Nuget](https://github.com/saleem-mirza/serilog-sinks-sqlite/))

# Versioning Matrix

Serilog.UI.Domain | Serilog UI Vrs | Providers | Version Range | 
|--|--|--|--|
|-| v1.x > | MSSQL - MongoDB - PostgreSQL | 1.x > |
|-| --- | --- | --- | --- |
|-| 2.0.0 => 2.3.x | MSSQL - PostgreSQL | 2.0.0 => 2.1.x |
|-| 2.0.0 => 2.3.x | MongoDB | 2.0.0 => 2.2.x |
|-| 2.0.1 => 2.3.x | ElasticSearch | 1.x; 2.0.0 => v2.1.x |
|-| 2.1.0 => 2.3.x | MySQL | 1.x, 2.0.0 => 2.1.x |
| ---| --- | --- | --- | --- |
|-| 2.4.x > | [MSSQL - PostgreSQL - ElasticSearch - MySQL] | 2.2.x > |
|-| 2.4.x > | MongoDB | 2.3.x > |
|-| 2.6.x > | RavenDB | 1.x > |
| --- | --- | --- | --- | --- |
|-| v3.x > | [MSSQL - PostgreSQL - ElasticSearch - MySQL, MongoDB] | 3.x > |
|-| v3.x > | RavenDB | 2.x > |
|-| v3.1.x > | [MSSQL - PostgreSQL - ElasticSearch - MySQL - MongoDB] | 3.1.x > |
|-| v3.1.x > | RavenDB | 2.1.x > |
|-| v3.1.x > | SQLite | 1.x > |
| --- | --- | --- | --- | --- |
| **[NOTE] From v4, Serilog.UI.Core became a public package under id Serilog.UI.Domain **
| v4.x | v4.x > | [MSSQL, ElasticSearch, MySQL, RavenDB] | 4.x.x > |
| v4.x | v4.x > | [PostgreSQL, MongoDB] | 5.x.x > |
| v4.x | v4.x > | SQLite | 2.x > |

![serilog-ui](https://raw.githubusercontent.com/serilog-contrib/serilog-ui/master/assets/serilog-ui-v3.jpg)

![serilog-ui-additional-cols](https://raw.githubusercontent.com/serilog-contrib/serilog-ui/master/assets/serilog-ui-v3-additional-cols.jpg)

![serilog-ui-exc](https://raw.githubusercontent.com/serilog-contrib/serilog-ui/master/assets/serilog-ui-v3-exception.jpg)