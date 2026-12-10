<div align="center">

<img src="frontend/public/logo.svg" alt="Logo" width="88" />

# Sistema de Gestión de Transporte

**Plataforma web para gestionar la flota de transporte de una organización:<br/>desde la solicitud de un viaje hasta su cierre, con control de vehículos, conductores, combustible y mantenimiento.**

`.NET 8` · `ASP.NET Core` · `Clean Architecture` · `Vue 3` · `Pinia` · `SQL Server`

<br/>

<img src="docs/screenshots/dashboard.png" alt="Dashboard" width="100%" />

</div>

<br/>

## El problema

En muchas empresas, pedir un vehículo para un viaje de trabajo se gestiona por correo o en hojas de cálculo: no se sabe qué unidad está libre, qué conductor tiene la licencia vigente ni cuánto se gasta en combustible. **Este sistema centraliza todo ese flujo** en una sola aplicación con roles, validaciones de negocio y métricas en tiempo real.

## Funcionalidades principales

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/requests.png" alt="Solicitudes" />
      <p><b>Flujo de solicitudes</b><br/>Ciclo completo: creación → aprobación → asignación → viaje en curso → cierre. Cada transición se valida en el dominio.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/assign.png" alt="Asignación de recursos" />
      <p><b>Asignación inteligente</b><br/>Solo muestra vehículos con capacidad suficiente y conductores libres en ese horario y con licencia vigente.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/schedule.png" alt="Agenda" />
      <p><b>Agenda de viajes</b><br/>Vista mensual, semanal y diaria, con filtros por conductor y vehículo.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/vehicle-detail.png" alt="Detalle de vehículo" />
      <p><b>Ficha de cada vehículo</b><br/>Disponibilidad semanal, historial de viajes, mantenimientos y consumo de combustible.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/fuel.png" alt="Combustible" />
      <p><b>Control de combustible</b><br/>Registro de cargas con cálculo automático de costo, km recorridos y rendimiento (km/gal).</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/maintenance.png" alt="Mantenimiento" />
      <p><b>Mantenimiento preventivo</b><br/>Programación de servicios, alertas por vencimiento e historial con costos por taller.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/screenshots/reports.png" alt="Reportes" />
      <p><b>Reportes y estadísticas</b><br/>KPIs mensuales, tendencias por área, conductor y vehículo, con exportación a PDF y Excel.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/screenshots/login.png" alt="Inicio de sesión" />
      <p><b>Acceso seguro por roles</b><br/>JWT con <i>refresh tokens</i>, confirmación de cuenta y recuperación de contraseña por correo.</p>
    </td>
  </tr>
</table>

**Además:** tres roles (Administrador, Supervisor y Operador) con permisos por módulo, alertas de licencias por vencer y archivado de registros con opción de restaurarlos (*soft delete*).

## Arquitectura

El backend sigue **Clean Architecture** con un dominio rico (**DDD**) y **CQRS** mediante MediatR:

```
backend/src
├── Core.Domain            Agregados, Value Objects, eventos de dominio y reglas de negocio
├── Core.Application       Commands / Queries (MediatR), validaciones (FluentValidation), DTOs
├── Infrastructure
│   ├── Persistence        EF Core + SQL Server, repositorios, Unit of Work
│   ├── Identity           ASP.NET Identity, JWT, refresh tokens, roles
│   └── Shared             Correo (MailKit), reportes PDF (QuestPDF) y Excel (ClosedXML)
└── WebApi                 Controladores REST, manejo global de errores, Swagger
```

El frontend es una SPA en **Vue 3** (Composition API) organizada en vistas, componentes reutilizables, *stores* de Pinia, servicios de API y *composables*.

| Capa | Tecnologías |
| --- | --- |
| Backend | .NET 8, ASP.NET Core Web API, EF Core, MediatR, FluentValidation, ASP.NET Identity, JWT |
| Frontend | Vue 3, Vite, Pinia, Vue Router, Axios, Lucide Icons |
| Datos | SQL Server 2022 (Docker) |
| Reportes | QuestPDF, ClosedXML |

## Ejecutar en local

**Requisitos:** .NET 8 SDK, Node.js 20+, Docker.

```bash
# 1. Base de datos
cd backend && docker compose up -d

# 2. API  (configura ConnectionStrings y JwtSettings en appsettings.Development.json)
dotnet run --project src/TransportSystem.WebApi

# 3. Frontend  (VITE_API_BASE_URL en frontend/.env apuntando a la API)
cd ../frontend && npm install && npm run dev
```

Al iniciar, la API crea los roles y usuarios de prueba. La documentación de los endpoints está disponible en `/swagger`.

---

<div align="center">

Desarrollado por **Alejandro García** · [GitHub](https://github.com/AleGxrcia)

</div>
