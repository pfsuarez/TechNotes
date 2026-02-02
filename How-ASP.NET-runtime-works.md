# How ASP.NET Runtime works

There are three main steps that ASP.NET runtime does
1. Create the builder object ( `WebApplication.CreateBuilder();`  returns __WebApplicationBuilder__ object (__IHostApplicationBuilder__))
2. Build the application ( `builder.build();`  returns __WebApplication__ (__IApplicationBuilder, IHost, IEndpointRouteBuilder__))
3. Run the application ( `app.Run();` )

## What does the __WebApplication.CreateBuilder()__ method do?

1. WebHost
   - Sets the hosting environment by using __ASPNETCORE_ENVIRONMENT__ variable.
     - By default only manages _Development, Staging and Production_ environments.
   - Configures Kestrel
   - Reads URL Bindings  
     Instruct Kestrel which HTTP ports and address to bind to.
     - URL's sections on config files
     - _ASPNETCORE_URLS_ environment variables
     - Development mode: uses _launchsettings.json_ specify urls

2. Configuration
  - Set default configuration sources
    - appsettings.json and appsettings.{environment}.json files.
    - custom environment variables.
    - command line arguments
    - user-secrets.json (only in development)

3. Dependency Injection
   - Initialize official DI
   - Register essential framework services and initialize them.
     - Logging - Routing - Endpoints - HTTP features - Kestrel
    
4. Logging
   - Configure ILoggerFactory and ILogger<T> with default providers (Console, Debug, EventSource)
  
After these 4 steps, Kestrel service is ready to receive HTTP requests  
Pipeline and endpoints are not defined yet.  

#### Another ways of getting the builder
##### By using __HostApplicationBuilder__ object
`HostApplicationBuilder? builder2 = new HostApplicationBuilder(args);`  
- Smaller than using CreateBuilder()
- Get dependency injection without default configuration and logging
- Don't get Kestrel set up
     
##### Without using __HostApplicationBuilder__ object
```csharp
var services = new ServiceCollection();
services.AddSingleton<MyService>();
var serviceProvider = services.BuildServiceProvider();
 
// Configure options
var options = new WebApplicationOptions
{
    Args = args,
    ApplicationName = "Basic App"
};
 
// Create the WebApplication manually
var app = WebApplication.Create(options);
builder.WebHost.UseKestrel();
```

##### Selecting the WebServer
- Kestrel. Default option. It can run alone or behind a reverse proxy.
- HTTP.sys. A Windows-native HTTP server that supports Windows authentication, port sharing and HTTPS certificates.
- IIS/IIS Express. Acts a reverse proxy for Kestrel on Windows
- Nginx/Apache. Commonly used ad a reverse proxies on Linux

###### Reverse proxy
A standard web server that sits in front of another web server and forwards incoming HTTP traffic, can handle TLS/SSL, load balancing and additional security.  
E.g.: Installing __.NET Core Module__ on IIS, enables IIS to forward requests to Kestrel.  
Proxy listens on publicly on ports 80/443, while Kestrel listens on a private port (typically 5000). Proxy adds forwarded headers. E.g.: X-Forwarded-For and X-Forwarded-Proto

## What does the __builder.Build()__ method do?
- Returns __WebApplication__ object (__IApplicationBuilder, IHost, IEndpointRouteBuilder__)
- DI container and builder configuration finished.
- Configures the __request pipeline.__
   - Setups internal structure for the __middleware.__
- Defines placeholder for __endpoints.__

### Request pipeline
- Single, global `public delegate RequestDelegate(HttpContext context)` object
- Pipeline is a chain of RequestDelegate objects.
- Made up of multiple middleware components.

#### Composition of the Middleware
1. Receives a next delegate, that represents the rest of the pipeline.
2. It can execute before calling next (pre-processing).
3. executes await next(context) to pass the control to the next middleware.
4. Executes after next completes, known as post-processing.

#### Adding a middleware
- Using app.Use() method of IApplicationBuilder
  ```csharp
  {
    Console.WriteLine("Middleware: Before calling next");
     
    // Call the next middleware in the chain
    await next(context);
 
    Console.WriteLine("Middleware: After next completed");
   });
  ```
- By encapsulating the logic into a class and adding the middleware in a generic way
```csharp
   public class RequestTimingMiddleware
   {
       private readonly RequestDelegate _next;
    
       public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
       {
           _next = next;
       }
    
       public async Task InvokeAsync(HttpContext context)
       { 
           await _next(context);
       }
   }

   In program.cs
   app.UseMiddleware<RequestTimingMiddleware>();
```

#### Adding endpoints
- Stored in endpoint source
- Each endpoint has:
  - Route pattern
  - HTTP method constraint (GET, POST)
  - Required services or policies
- Minimal API Endpoints
  - MapGet, MapPost, Map*
  - Added by each call Map* is executed
- Controllers
  - Discovered by reflection
  - Inherit from ControllerBase (WebAPI) or Controller (MVC views)
  - Public and not abstract
  - MapControllerRoute() (Conventional and attribute based routing)
  - MapControllers() (Attribute based routing)
- Other endpoints
  - SignalR (MapHub)
  - gRPC services (MapGrpcService)
  - GraphQL (MapGraphQL)
 
## What does the __app.Run()__ method do?
- Builds the final RequestDelegate object. The pipeline is finished.
- Serve starts listening.
- Incoming requests are processed.
