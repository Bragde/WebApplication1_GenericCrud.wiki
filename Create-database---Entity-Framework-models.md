Restora en befintlig databas och scaffolda den till ef modeller i .net projektet.
dotnet ef dbcontext scaffold "connection-string" Polemo.EntityFrameworkCore.MySql -o grappe_staging -f

Alt: 
Skapa ef modeller manuellt i .net projektet och skapa databasen via ef migrations.
