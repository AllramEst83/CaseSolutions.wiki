### How to migrate the the databases.

1. Open a CLI window or PowerShell in the `CaseSolutions/Database.Service.API` root
2. Enter this command in the window `dotnet ef database update --context AerendeContext`. The other contexts will be auto generated because the AerendeContext depends on the other contexts (InvoiceContext & TypeOfContext).
3. Reapet step 1 and 2 in the `Auth.API` project.
4. When EF Core has worked its magic you can start the solution.
5. Be sure to configure the order in which the projects start up. This can be done in the solution properties page. Right click on the `CaseSolutions` at the top of the file tree.
6. This is the order I prefer from top to bottom. `Auth.API` -> `Database.Service.API` -> `Aerende.Service.API` -> `Faktura.Service.API` -> `Gateway.Service.API`