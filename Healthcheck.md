[Health Check](https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/health-checks?view=aspnetcore-2.2)
[Config Readiness and liveness probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-probes/)

### Define health checkin endpoint
```
var healthCheckResponseWriterProvider = new HealthCheckerResponseProvider(env);
app.UseHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = (check) => check.Tags.Contains("ready"),
    ResponseWriter = healthCheckResponseWriterProvider.Writer
});

app.UseHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = (_) => false,
    ResponseWriter = healthCheckResponseWriterProvider.Writer
});
```
### Liveness probes
Liveness endpoint used for indicating application is startup.

Request `/health/live`
```
{
    message: "Hello, Welcome to RestAirline Api",
    environmentName: "Development",
    localDate: "2019-07-12T23:40:26.324795+08:00",
    utcDate: "2019-07-12T15:40:26.324795Z",
    status: "Healthy"
}
```

### Readiness probes
Readiness endpoint used for indicating application is ready to start accepting traffic. 

Request `/health/ready`
```
{
    message: "Hello, Welcome to RestAirline Api",
    environmentName: "Development",
    localDate: "2019-07-12T23:41:45.861611+08:00",
    utcDate: "2019-07-12T15:41:45.861611Z",
    status: "Healthy"
}

```