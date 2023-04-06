# How to install

Install the _Serilog.UI_ [NuGet package](https://www.nuget.org/packages/Serilog.UI)
```powershell
Install-Package Serilog.UI
```

Then install one of the providers based upon your sink:

| Provider Name                    | Install                                           | Package                                                                          |
| -------------------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------- |
| Serilog.UI.MsSqlServerProvider   | `Install-Package Serilog.UI.MsSqlServerProvider`  | [NuGet package](https://www.nuget.org/packages/Serilog.UI.MsSqlServerProvider)   |
| Serilog.UI.MySqlProvider         | `Install-Package Serilog.UI.MySqlProvider`        | [NuGet package](https://www.nuget.org/packages/Serilog.UI.MySqlProvider)         |
| Serilog.UI.PostgreSqlProvider    | `Install-Package Serilog.UI.PostgreSqlProvider`   | [NuGet package](https://www.nuget.org/packages/Serilog.UI.PostgreSqlProvider)    |
| Serilog.UI.MongoDbProviderr      | `Install-Package Serilog.UI.MongoDbProvider`      | [NuGet package](https://www.nuget.org/packages/Serilog.UI.MongoDbProvider)       |
| Serilog.UI.ElasticSearchProvider | `Install-Package Serilog.UI.ElasticSearcProvider` | [NuGet package](https://www.nuget.org/packages/Serilog.UI.ElasticSearchProvider) |

Then, add `AddSerilogUi()` to `IServiceCollection` in `Startup.ConfigureServices` method:

```csharp
public void ConfigureServices(IServiceCollection services)
{
    // Register the serilog UI services
    services.AddSerilogUi(options => options.UseSqlServer("ConnectionString", "LogTableName"));
}
```

If you have more than one log table on the database, you add them:
```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddSerilogUi(options => options
        .UseSqlServer(Configuration.GetConnectionString("DefaultConnection"), "Logs")
        .UseSqlServer(Configuration.GetConnectionString("DefaultConnection"), "Logs2")
    );
}
```
This feature is not supported by NoSQL data providers and is limited to `MsSqlServerProvider`, `MySqlProvider` and `PostgreSqlProvider`.

In the `Startup.Configure` method, enable the middleware for serving the log UI. Place a call to the `UseSerilogUi` middleware after authentication and authorization middlewares, otherwise authentication may not work for you:

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    .
    .
    .

    app.UseRouting();
    app.UseAuthentication();
    app.UseAuthorization();
        
    // Enable middleware to serve log-ui (HTML, JS, CSS, etc.).
    app.UseSerilogUi();

    app.UseEndpoints(endpoints =>
    {
        endpoints.MapControllerRoute(
            name: "default",
            pattern: "{controller=Home}/{action=Index}/{id?}");
    });
}
```

# Known Limitations

> * Additional columns are not supported and only main columns can be retrieved.