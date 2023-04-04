## .NET Serilog.UI Projects

The test projects are located inside the tests/* folder.

Each Serilog.Ui project has a separate test project.
Each project is based onto the **xUnit** test framework.

**Serilog.Ui.Common.Tests**: tests shared project.

To run the tests, use Test Explorer in Visual Studio or run from the root folder:

```
dotnet test
```

Please notice: to run the tests, you'll need a **running Docker instance** on your sistem!

Integration tests (identified by traits) on MS Sql, MySql, Postgres, use Docker to spin the integration database.

## JS UI assets

Tests are located inside src/Serilog.Ui.Web/assets/__tests__

Tests are based onto Jest test framework, with the help of JSDOM and testing-library packages. Any HTTP request is mocked through [msw](https://mswjs.io/).

Jest configuration can be found in src/Serilog.Ui.Web/jest.config.js; any additional setup item is located inside src/Serilog.Ui.Web/assets/__tests__/util (this folder is excluded from test runs).

To run the tests, open a terminal in src/Serilog.Ui.Web/ and launch one of the following command:

```bash
npm test # watch-mode

npm test:local # simple run

npm test:ci # optimized for CI runs
```
