[Enable CORS](https://docs.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-2.2)

```
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    //...
    app.UseCors(policy =>
    {
        policy.AllowAnyOrigin()
            .AllowAnyHeader()
            .AllowAnyMethod();
    });
    //...
}
```