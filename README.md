# Library API

API REST desarrollada con **ASP.NET Core (.NET 8)** y **MySQL**.

## Requisitos

- .NET 8 SDK
- MySQL/MariaDB en ejecución

## Configuración

1. **Configurar archivo `.env`** en la carpeta `src/Library.API/`:
   ```
   BD_HOST=localhost
   DB_PORT=3306
   DB_NAME=library_db
   DB_USER=root
   DB_PASSWORD=tu_contraseña
   ```

2. **Ejecutar el proyecto**:
   ```powershell
   cd src\Library.API
   dotnet run
   ```
   
   **Nota**: Al ejecutar por primera vez, la aplicación creará automáticamente:
   - La base de datos `library_db`
   - Todas las tablas necesarias (Books, Loans, ArticulosBaja, ArticulosLiquidacion)

## Acceso

- **API**: http://localhost:5185
- **Swagger**: http://localhost:5185/swagger