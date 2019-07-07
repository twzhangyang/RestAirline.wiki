[Nlog](https://github.com/NLog/NLog/wiki/Getting-started-with-ASP.NET-Core-2) was used in RestAiline for logging
### Install the latest:
- [NLog.Web.AspNetCore](https://www.nuget.org/packages/NLog.Web.AspNetCore/) 4.8+
- Update the [NLog](https://www.nuget.org/packages/NLog/) package if possible

in csproj:

```xml
<PackageReference Include="NLog.Web.AspNetCore" Version="4.8.0" />
<PackageReference Include="NLog" Version="4.5.11" />
```
### Create config file 
Create nlog.config file in root of the api project:

Edit csproj:
```
<ItemGroup>
<Content Update="nlog.config">
    <CopyToOutputDirectory>Always</CopyToOutputDirectory>
</Content>
</ItemGroup>
```
### Update program.cs

### Write logs
