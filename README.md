# MvcMovie - ASP.NET Core MVC Application

Una aplicación web ASP.NET Core MVC para gestionar películas con base de datos SQL Server.

## 📋 Requisitos Previos

- **Docker Desktop** (para ejecutar SQL Server en contenedor)
- **.NET 10.0 SDK** o superior
- **Visual Studio Code**, **Rider**, o **Visual Studio**
- **Acceso a terminal/línea de comandos**

## 🚀 Pasos para Arrancar el Proyecto

### 1. Clonar o Acceder al Proyecto

```bash
cd /home/devojeda/RiderProjects/MvcMovie
```

### 2. Iniciar SQL Server con Docker

Levanta el contenedor de SQL Server usando docker-compose:

```bash
docker-compose up -d
```

Verifica que el contenedor esté corriendo:

```bash
docker ps
```

Deberías ver un contenedor llamado `mvcmovie-sqlserver` ejecutándose.

**Credenciales de SQL Server:**
- Usuario: `sa`
- Contraseña: `YourStrong!Passw0rd`
- Servidor: `localhost,1433`
- Base de datos: `RazorPageMovieContext`

### 3. Restaurar Dependencias NuGet

```bash
dotnet restore
```

### 4. Aplicar Migraciones a la Base de Datos

```bash
cd MvcMovie
dotnet ef database update
```

Si necesitas crear una nueva migración después de cambios en modelos:

```bash
dotnet ef migrations add MigracionName
dotnet ef database update
```

### 5. Ejecutar la Aplicación

```bash
dotnet run
```

La aplicación se ejecutará en: **https://localhost:5001** o **http://localhost:5000**

## 📁 Estructura del Proyecto

```
MvcMovie/
├── Controllers/          # Controladores MVC
├── Views/               # Vistas Razor (HTML)
├── Pages/               # Páginas parciales
├── Models/              # Modelos de datos
├── Data/                # Contexto de Entity Framework
├── Migrations/          # Migraciones de base de datos
├── wwwroot/             # Archivos estáticos (CSS, JS, imágenes)
├── Properties/          # Configuración de lanzamiento
├── appsettings.json     # Configuración general
└── Program.cs           # Punto de entrada de la aplicación
```

## 🗄️ Gestión de Base de Datos

### Ver Base de Datos

Si tienes **SQL Server Management Studio (SSMS)** instalado, conéctate a:
- **Servidor:** `localhost,1433`
- **Usuario:** `sa`
- **Contraseña:** `YourStrong!Passw0rd`

### Detener Base de Datos

```bash
docker-compose down
```

### Limpiar Volúmenes de Base de Datos (⚠️ Borra todos los datos)

```bash
docker-compose down -v
```

## 🛠️ Tareas Comunes

### Generar Controladores y Vistas (Scaffolding)

```bash
dotnet aspnet-codegenerator controller -name MoviesController -m Movie -dc RazorPageMovieContext --relativeFolderPath Controllers
```

### Ver Logs de la Aplicación

Están habilitados en `appsettings.json`:
- Nivel por defecto: `Information`
- AspNetCore: `Warning`

### Limpiar caché de compilación

```bash
dotnet clean
```

## 🐛 Solución de Problemas

### Puerto 1433 ya en uso
Si el puerto SQL Server ya está en uso:
```bash
docker-compose down
```

### Migraciones no aplicadas
```bash
dotnet ef database update -v
```

### Conectar a SQL Server desde terminal
```bash
docker exec -it mvcmovie-sqlserver /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P YourStrong!Passw0rd
```

## 📝 Archivos Importantes

- `appsettings.json` - Cadena de conexión a base de datos
- `Program.cs` - Configuración de servicios y middleware
- `docker-compose.yml` - Configuración de SQL Server en Docker

## 📚 Recursos Útiles

- [Documentación de ASP.NET Core MVC](https://docs.microsoft.com/es-es/aspnet/core/mvc)
- [Entity Framework Core](https://docs.microsoft.com/es-es/ef/core/)
- [Docker Documentation](https://docs.docker.com/)

---

**Última actualización:** Mayo 2026

