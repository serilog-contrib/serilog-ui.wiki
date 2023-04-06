
## Options
Options can be found in the [UIOptions](src/Serilog.Ui.Web/Extensions/UiOptions.cs) class.
`internal` properties can generally be set via extension methods, see [SerilogUiOptionBuilderExtensions](src/Serilog.Ui.Web/Extensions/SerilogUiOptionBuilderExtensions.cs)

### Authorization

By default serilog-ui allows access to the log page only for local requests. In order to give appropriate rights for production use, you need to configure authorization. You can add your own implementations of the `IUiAuthorizationFilter` interface, whose Authorize method is used to allow or prohibit a request. The first step is to provide your own implementation:

```csharp
public void Configure(IApplicationBuilder appBuilder)
{
    appBuilder.UseSerilogUi(options =>
    {
        options.Authorization.AuthenticationType = AuthenticationType.Jwt;
        options.Authorization.Filters = new[]
        {
            new CustomAuthorizeFilter()
        };
    });
    // ...
}
```

If you set `AuthenticationType` to `Jwt`, you can set a JWT token and an `Authorization` header will be added to the request and for `Cookie` just login into your website and no extra step is required.

Here is an example of how you can implement your own authentication and authorization:

``` csharp
public class CustomAuthorizeFilter : IUiAuthorizationFilter
{
    public bool Authorize(HttpContext httpContext)
    {
        // Allow all authenticated users to see the Dashboard (potentially dangerous).
        return httpContext.User.Identity is { IsAuthenticated: true };
    }
}
```

### Log page URL

The default url to view the log page is `http://<your-app>/serilog-ui`. If you want to change this url path, just configure the route prefix:

```csharp
app.UseSerilogUi(option => option.RoutePrefix = "logs");
```

### Home url
![image](https://user-images.githubusercontent.com/8641495/185874822-1d4b6f52-864c-4ffb-9064-6fc5ee9a079c.png)

The home button url can be customized by setting the `HomeUrl` property.

``` csharp
app.UseSerilogUi(options =>
{
    options.HomeUrl = "https://example.com/example?q=example";
});
```

### Inject custom Javascript and CSS

For customization of the dashboard UI, custom JS and CSS can be injected. 

CSS gets injected in the `<head>` element.

JS gets injected at the end of the `<body>` element by default. 

To inject JS in the `<head>` element set `injectInHead` to `true`.

``` csharp
app.UseSerilogUi(x =>
{
    x.InjectJavascript(path: "/js/serilog-ui/custom.js", injectInHead: false, type: "text/javascript");
    x.InjectStylesheet(path: "/css/serilog-ui/custom.css", media: "screen");
});
```

Custom JS/CSS files must be served by the backend via [static file middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/static-files).

``` csharp
var builder = WebApplication.CreateBuilder(args);
...
app.UseStaticFiles();
...
```

With the default configuration static files are served under the wwwroot folder, so in the example above the file structure should be:

![image](https://user-images.githubusercontent.com/8641495/185877921-99aaf19a-3e62-4ad9-85c3-47994e7e6ba1.png)

JS code can be ran when loading the file by wrapping the code in a function, and directly running that function like so:
``` js
(function () {
    console.log("custom.js is loaded.");
})();
```