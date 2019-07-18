### Migrate Entity framework read model

If you want to change Entity framework read model, please follow EF migration steps:
* Update data structures in ReadModelDbContext
* Go to `RestAirline/src/RestAirline.ReadModel.EntityFramework` folder
* `dotnet ef migrations add "migration names"`
* `dotnet ef database update`