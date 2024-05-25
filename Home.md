A simple Serilog log viewer for the following sinks:

- Serilog.Sinks.**MSSqlServer** ([Nuget](https://github.com/serilog/serilog-sinks-mssqlserver))
- Serilog.Sinks.**MySql** ([Nuget](https://github.com/TeleSoftas/serilog-sinks-mariadb)) and Serilog.Sinks.**MariaDB** [Nuget](https://github.com/TeleSoftas/serilog-sinks-mariadb)
- Serilog.Sinks.**Postgresql** ([Nuget](https://github.com/b00ted/serilog-sinks-postgresql)) and Serilog.Sinks.**Postgresql.Alternative** ([Nuget](https://github.com/serilog-contrib/Serilog.Sinks.Postgresql.Alternative))
- Serilog.Sinks.**MongoDB** ([Nuget](https://github.com/serilog/serilog-sinks-mongodb))
- Serilog.Sinks.**ElasticSearch** ([Nuget](https://github.com/serilog/serilog-sinks-elasticsearch))
- Serilog.Sinks.**RavenDB** ([Nuget](https://github.com/ravendb/serilog-sinks-ravendb))

# Versioning Matrix

| Serilog UI Vrs | Dependant Providers |
|--|--|
| v1.x | [MSSQL - MongoDB - PostgreSQL]: v1.x.x |
|  | |
| v2.0.0 => 2.3.x | [MSSQL - PostgreSQL]: v2.x.x => 2.1.x; |
| v2.0.0 => 2.3.x | MongoDB: v2.x.x => 2.2.x |
| v2.0.1 => v2.3.x | ElasticSearch: v1.x.x, v2.x.x => v2.1.x |
| v2.1.0 => v2.3.x | MySQL: v1.x.x, v2.x.x => 2.1.x |
| | |
| v2.4.x => 2.x.x | [MSSQL - PostgreSQL - ElasticSearch - MySQL]: v2.2.x => 2.x.x;  MongoDB: v2.3.x => 2.x.x |
| v2.6.0 => v2.x.x | RavenDB: v1.x.x |
| | |
| v3.x.x | [MSSQL - PostgreSQL - ElasticSearch - MySQL, MongoDB]: v3.x.x;  RavenDB: v2.x.x |

![serilog-ui](https://raw.githubusercontent.com/mo-esmp/serilog-ui/master/assets/serilog-ui-v3.jpg)

![serilog-ui-additional-cols](https://raw.githubusercontent.com/mo-esmp/serilog-ui/master/assets/serilog-ui-v3-additional-cols.jpg)

![serilog-ui-exc](https://raw.githubusercontent.com/mo-esmp/serilog-ui/master/assets/serilog-ui-v3-exception.jpg)