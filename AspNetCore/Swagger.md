# Swagger UI can be configured for the REST services

nuget the package for Swashbuckle

update the startup

```csharp
   public class Startup
    {
 
        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            // ...
            services.AddSwaggerGen();

            //optionally to include xml comments
            services.ConfigureSwaggerGen(c =>
            {
                c.IncludeXmlComments(GetXmlCommentsPath(PlatformServices.Default.Application));
            });

            // ...
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            // ...

            app.UseSwagger(documentFilter: (swaggerDoc, httpRequest) =>
            {
                swaggerDoc.Host = new HostString(httpRequest.Host);
            });

            app.UseSwaggerUi("swagger/ui", "/swagger/v1/swagger.json");

            // ...
        }

        /// <summary>
        /// The path to use to retrieve the xml comments file.
        /// </summary>
        /// <param name="appEnvironment"></param>
        /// <returns></returns>
        private string GetXmlCommentsPath(ApplicationEnvironment appEnvironment)
        {
            return Path.Combine(appEnvironment.ApplicationBasePath, "your project.xml");
        }
    }
```